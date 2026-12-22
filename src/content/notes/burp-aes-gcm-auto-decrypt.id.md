---
title: "Dekripsi Otomatis AES-GCM di Burp Suite: Membalik Envelope Request Kustom"
description: "Cara ekstensi Burp Suite kustom merekonstruksi envelope AES-GCM sebuah aplikasi, mendekripsi request dan response saat itu juga, lalu mengenkripsi ulang hasil edit sebelum diteruskan."
lang: "id"
translationKey: "burp-aes-gcm-auto-decrypt"
category: "security-tools"
tags: ["burp-suite", "kriptografi", "aes-gcm", "java", "mobile-security"]
publishDate: 2026-12-22
draft: false
featured: false
sample: false
author: "Dimas Sahid Abdullah"
translationStatus: "reviewed"
sourceLang: "en"
---

> **Ruang lingkup dan penyamaran.** Catatan ini menjelaskan skema kriptografi dan
> mekanisme ekstensi, bukan target. Nama aplikasi, nama header, nilai parameter,
> key statis, dan setiap payload di sini disamarkan atau hanya ilustrasi.
> Ekstensi dipakai hanya pada pengujian yang berizin dan disimpan internal.

## Kenapa ekstensi Burp, bukan Frida

Klien mobile mengenkripsi body request dan response dengan envelope AES-GCM
kustom. Setiap pengujian manual - mengulang request, mengubah nominal, menghapus
field - jadi harus mengenkripsi ulang payload dengan tangan atau menjaga hook
Frida tetap hidup sepanjang sesi. Hook runtime memang berhasil, tetapi rapuh di
berbagai platform, rusak setiap kali klien diperbarui, dan memperlambat siklus
edit/forward sampai menyiksa.

Ekstensi Burp yang memahami envelope memindahkan masalah ke alat yang sudah
dipakai tester. Setelah envelope berhasil dibalik, Burp menampilkan JSON
plaintext di message editor, bisa diedit seperti request biasa, lalu dienkripsi
ulang saat keluar.

## Envelope secara singkat

| Elemen | Lokasi | Format |
| --- | --- | --- |
| Application key | Tertanam di klien (disamarkan) | 32 karakter ASCII, dipakai sebagai byte key AES mentah |
| Cipher | Body request dan response | `AES/GCM/NoPadding`, tag autentikasi 128 bit |
| Token sequence | Header request khusus | `Base64(AES-GCM(sequence desimal, app key, outer IV))` |
| Outer IV | Di dalam parameter `request` | 16 karakter hex terakhir dari prefix MD5 32 karakter |
| Inner IV | Diturunkan, tidak pernah dikirim | Sequence desimal ber-padding nol + sufiks tetap 4 karakter (16 byte ASCII) |
| Payload request | Parameter form `request` | Prefix hex MD5 32 karakter + ciphertext Base64 ter-URL-encode |
| Payload response | Baris terakhir body response | Prefix hex 32 karakter + ciphertext Base64, tanda kutip dan backslash dihapus |

Dua hal membuat skema ini layak didokumentasikan: IV tidak pernah dikirim sebagai
byte mentah (diturunkan dari ciphertext dan dari sequence), dan nomor sequence
sendiri dikirim terenkripsi di sebuah header sehingga klien dan server sepakat
soal inner IV tanpa perlu round trip tambahan.

## Memulihkan kedua IV (request)

Body request hanya berisi satu parameter form yang memuat semuanya:

```text
request=<32 karakter hex MD5(ciphertext)><ciphertext Base64 ter-URL-encode>
```

16 karakter hex terakhir dari prefix MD5 adalah outer IV. Nilai itu mendekripsi
header khusus, menghasilkan nomor sequence desimal yang kecil. Sequence tersebut,
di-padding nol dan diberi penanda tetap 4 karakter, menjadi inner IV 16 byte untuk
ciphertext body.

```java
// 1. Pisahkan envelope menjadi prefix dan ciphertext
String prefix = param.substring(0, 32);                    // MD5(ciphertext) dalam hex
String cipher = URLDecoder.decode(param.substring(32), "UTF-8");
String outerIv = prefix.substring(16, 32);                 // paruh kedua digest

// 2. Buka token sequence terenkripsi dari header khusus
String seqStr = AES.decrypt(sequenceHeader, APP_KEY, "AES/GCM/NoPadding", outerIv);
int seq = Integer.parseInt(seqStr);

// 3. Turunkan IV payload dari sequence lalu dekripsi body
String payloadIv = String.format("%012dXXXX", seq);        // XXXX = penanda tetap, disamarkan
String plaintext = AES.decrypt(cipher, APP_KEY, "AES/GCM/NoPadding", payloadIv);
```

Helper AES sengaja dibuat kecil - satu key, satu transformation, IV dikirim
pemanggil:

```java
public static String decrypt(String data, String key, String transformation, String iv) throws Exception {
    SecretKeySpec keySpec = new SecretKeySpec(key.getBytes(StandardCharsets.UTF_8), "AES");
    GCMParameterSpec spec = new GCMParameterSpec(128, iv.getBytes(StandardCharsets.UTF_8));
    Cipher cipher = Cipher.getInstance(transformation);
    cipher.init(Cipher.DECRYPT_MODE, keySpec, spec);
    return new String(cipher.doFinal(Base64.getDecoder().decode(data)), StandardCharsets.UTF_8);
}
```

## Mendekripsi response

Response membawa envelope yang lebih pendek. Ciphertext-nya ada di baris terakhir
body, dibungkus tanda kutip, dengan garis miring yang di-escape. 8 karakter
pertama dari prefix 32 karakternya digabung dengan nomor sequence ber-padding nol
dari request pasangannya untuk membentuk IV; ciphertext dimulai di offset 32.

```java
String[] lines = response.split("\\r?\\n");
String last = lines[lines.length - 1].replace("\"", "");
String ivSeed = last.substring(0, 8);                      // 8 karakter pertama prefix
String cipher = last.substring(32).replace("\\", "");      // payload Base64
String iv = ivSeed + String.format("%08d", sequence);      // 16 byte ASCII
String plaintext = AES.decrypt(cipher, APP_KEY, "AES/GCM/NoPadding", iv);
```

Konsekuensi pentingnya: response hanya bisa didekripsi bersama request-nya.
Ekstensi tidak pernah menebak sequence - ia selalu mem-parse ulang request yang
berpasangan dengan message atau editor controller yang sama.

## Menyambung ke Burp

Ekstensi ini satu proyek Java terhadap Burp Extender API. Tiga interface sudah
cukup:

```java
public class CryptoExtension implements IBurpExtender, IMessageEditorTabFactory, IProxyListener {

    @Override
    public void registerExtenderCallbacks(IBurpExtenderCallbacks callbacks) {
        this.callbacks = callbacks;
        this.helpers = callbacks.getHelpers();
        callbacks.setExtensionName("AES-GCM Auto-Decrypt");
        callbacks.registerMessageEditorTabFactory(this);   // dekripsi di editor
        callbacks.registerProxyListener(this);             // dekripsi/enkripsi ulang di intercept
    }
}
```

Sebuah request dianggap "ditangani" jika membawa parameter form terenkripsi dan
header sequence khusus. Response selalu memenuhi syarat, karena saat tab dibuat
ekstensi belum tahu host atau path message tersebut.

## Tab message editor yang mendekripsi saat dimuat

`IMessageEditorTabFactory.createNewInstance` mengembalikan tab dengan method
standar `setMessage`, `getMessage`, `isModified`, dan `getTabCaption`. Saat
`setMessage`, tab langsung bekerja otomatis:

- **Request**: buka parameter `request`, dekripsi header sequence, turunkan inner
  IV, dekripsi body, lalu rapikan JSON-nya. Header asli dan nilai header
  terenkripsi disimpan per editor controller agar tab bisa membangun ulang
  request yang valid nanti.
- **Response**: ambil request dari `controller.getRequest()`, dekripsi header
  sequence-nya lagi (dengan fallback ke sequence yang di-cache bila controller
  tidak menyediakan request), lalu dekripsi body response.

Caption tab dan nama ekstensi pada build asli merujuk ke aplikasi klien;
keduanya diganti label generik di sini.

Tab bersifat read-only secara default. Menekan **Edit Mode** membuka text area
berisi plaintext yang sudah dirapikan; **Save Changes** mengecilkan JSON,
mengenkripsi ulang, dan menuliskan message yang diperbarui kembali ke editor -
itulah yang membuat Repeater bisa dipakai lagi.

## Intercept: dekripsi saat ditahan, enkripsi ulang saat diteruskan

`processProxyMessage` dipanggil lebih dari sekali untuk message yang sama, jadi
listener menyimpan objek state kecil per identitas message:

```java
@Override
public void processProxyMessage(boolean messageIsRequest, IInterceptedProxyMessage message) {
    if (!messageIsRequest) return;

    IHttpRequestResponse info = message.getMessageInfo();
    byte[] request = info.getRequest();
    if (!shouldInterceptRequest(request)) return;      // parameter "request=" + header sequence

    int messageId = System.identityHashCode(message);
    int action = message.getInterceptAction();

    if (action != IInterceptedProxyMessage.ACTION_FOLLOW_RULES
        && action != IInterceptedProxyMessage.ACTION_DROP) {
        // Request sedang ditahan: dekripsi sekali, lalu ganti body dengan plaintext
        if (!interceptStates.containsKey(messageId)) {
            InterceptState state = new InterceptState();
            interceptStates.put(messageId, state);
            String plaintext = decryptInterceptedRequest(request, state);
            if (plaintext != null && state.wasDecrypted) {
                List<String> headers = helpers.analyzeRequest(request).getHeaders();
                info.setRequest(helpers.buildHttpMessage(headers, plaintext.getBytes(StandardCharsets.UTF_8)));
            }
        }
    } else if (action == IInterceptedProxyMessage.ACTION_FOLLOW_RULES) {
        // Tester menekan Forward: enkripsi ulang body yang sekarang ada di message
        InterceptState state = interceptStates.get(messageId);
        if (state != null && state.wasDecrypted) {
            byte[] current = info.getRequest();
            int bodyOffset = helpers.analyzeRequest(current).getBodyOffset();
            String body = new String(Arrays.copyOfRange(current, bodyOffset, current.length), StandardCharsets.UTF_8);

            String[] parts = encryptRequest(body, state.ivHex, state.sequence).split("\n", 2);
            List<String> headers = replaceSequenceHeader(state.headers, parts[0]);
            info.setRequest(helpers.buildHttpMessage(headers, parts[1].getBytes(StandardCharsets.UTF_8)));
            interceptStates.remove(messageId);
        }
    }
}
```

Dalam praktiknya tester kini melihat JSON yang terbaca di tab Intercept,
mengeditnya, lalu menekan Forward. Proxy listener mengenkripsi ulang body hasil
edit sebelum request meninggalkan Burp.

## Detail enkripsi ulang

Enkripsi ulang adalah skema yang sama dijalankan terbalik, dengan dua catatan:
JSON dikecilkan lebih dulu, dan outer IV dibentuk ulang dari ciphertext baru.

```java
String clean = plain.replaceAll("\\s+", "");                       // kecilkan JSON
String innerIv = String.format("%012dXXXX", seq);                  // sequence sama, inner IV sama
String cipher = AES.encrypt(clean, APP_KEY, "AES/GCM/NoPadding", innerIv);
String md5 = md5Hex(cipher);                                       // 32 karakter hex
String outerIv = md5.substring(16, 32);                            // outer IV baru
String sequenceHeader = AES.encrypt(String.valueOf(seq), APP_KEY, "AES/GCM/NoPadding", outerIv);
String body = "request=" + URLEncoder.encode(md5 + cipher, "UTF-8");
```

Header asli dipertahankan dalam urutan semula; hanya baris header sequence yang
diganti. `helpers.buildHttpMessage` menghitung ulang `Content-Length`, jadi ukuran
body bebas berubah setelah diedit.

## Catatan implementasi dan jebakan

- **State per editor controller, bukan per ekstensi.** Burp memakai satu
  controller per tab tool, sehingga header, token sequence terenkripsi, dan
  sequence terakhir disimpan di `Map<IMessageEditorController, ...>`. Mengedit
  request di satu tab Repeater tidak bocor ke tab lain.
- **Response selalu membaca ulang request.** Sequence yang di-cache hanya
  fallback untuk controller yang tidak menyediakan request. Setelah resend lewat
  Repeater, sequence di request bisa berubah, dan cache yang basi akan diam-diam
  menghasilkan dekripsi sampah.
- **Internal yang terobfuscate.** Class controller Burp dirilis dengan nama
  terobfuscate, jadi `instanceof` dan pengecekan nama class tidak berguna.
  Apakah tombol Edit Mode dan Save Changes muncul ditentukan lewat perilaku:
  konteks yang hanya punya request dianggap intercept, hierarki UI yang menyebut
  history atau log dianggap read-only, dan Repeater disimpulkan dari
  ketersediaan request/response serta bentuk response.
- **Tab membiarkan ciphertext tetap di tempat.** Melihat dalam mode read-only
  tidak pernah mengubah message. Edit Mode membuka text area, Save Changes
  mengenkripsi ulang dan menyerahkan byte baru lewat `getMessage()`, dan
  `isModified()` membandingkan teks editor dengan plaintext asli agar Burp tahu
  kapan request diedit.
- **Pretty-printing harus menghormati string JSON.** Formatter-nya adalah state
  machine kecil buatan sendiri yang melacak kutip dan escape; beautifier berbasis
  regex yang naif akan merusak nilai yang mengandung kurung kurawal atau koma.
- **Pembersihan sequence.** State intercept dihapus begitu message diteruskan;
  kalau tidak, penggunaan ulang identitas message membawa state basi ke request
  berikutnya.

## Pengamatan keamanan atas skemanya

Mengerjakan ini sekaligus menjadi tinjauan berguna atas skema itu sendiri:

- **Key aplikasi statis di dalam klien.** Siapa pun yang membongkar aplikasi bisa
  mengambil key dan mengenkripsi atau mendekripsi envelope. Kerahasiaan hanya
  sekuat pengerasan klien, dan server tidak bisa menganggap envelope yang valid
  sebagai bukti keaslian.
- **Derivasi nonce tidak acak.** GCM butuh IV unik untuk setiap enkripsi dengan
  key yang sama. Di sini inner IV adalah fungsi deterministik dari nomor sequence
  yang kecil dan mudah ditebak, dan enkripsi ulang oleh ekstensi sengaja memakai
  sequence yang sudah ada di request yang ditahan. Jika server menerima payload
  yang diubah dengan sequence yang sama, key dan IV yang sama mengenkripsi dua
  plaintext berbeda - kondisi persis yang mematahkan GCM.
- **MD5 sekadar penyamaran.** Prefix MD5 hanya pembawa outer IV dan tidak
  menambah integritas; tag GCM sudah mencakup integritas untuk message itu.
- **Konstruksi yang lebih baik.** Nonce acak 96 bit yang dikirim bersama
  ciphertext, key per sesi dari handshake sungguhan, serta pengecekan sequence
  atau replay di sisi server akan menghapus hampir semua kelemahan di atas tanpa
  mengubah alur kerja.

## Inti pelajaran

Satu tab message editor ditambah satu proxy listener sudah cukup untuk mengubah
API terenkripsi yang buram menjadi API yang bisa diedit. Ekstensi ini sengaja
dibuat kecil - hanya mengenal satu envelope, satu key, dan dua derivasi IV -
karena itu cepat dibuat dan mudah dinalar. Pola yang sama berlaku untuk enkripsi
body kustom apa pun yang Anda temui saat pengujian mobile atau API berizin:
balik envelope-nya, pasang hook di message editor Burp untuk melihat, pasang hook
di proxy listener untuk siklus edit/enkripsi ulang, dan jangan pernah ikut
menerbitkan key-nya.

Proyek ini juga punya entri singkat di halaman [portofolio](/portfolio/).


