---
title: "Automatic AES-GCM Decryption in Burp Suite: Reversing a Custom Request Envelope"
description: "How a custom Burp Suite extension reconstructs an application's AES-GCM envelope, decrypts requests and responses on the fly, and re-encrypts edits before they are forwarded."
lang: "en"
translationKey: "burp-aes-gcm-auto-decrypt"
category: "security-tools"
tags: ["burp-suite", "cryptography", "aes-gcm", "java", "mobile-security"]
publishDate: 2026-12-22
draft: false
featured: false
sample: false
author: "Dimas Sahid Abdullah"
translationStatus: "original"
---

> **Scope and redaction.** This note explains the cryptographic scheme and the
> extension mechanics, not a target. Application names, header names, parameter
> values, the static key and every payload shown here are redacted or
> illustrative. The extension was used only during an authorized engagement and
> is kept internal.

## Why a Burp extension instead of Frida

The mobile client encrypts its request and response bodies with a custom AES-GCM
envelope. Every manual test - replaying a request, changing an amount, removing a
field - therefore meant re-encrypting the payload by hand or keeping a Frida hook
alive for the whole session. Runtime hooking works, but it is fragile across
platforms, breaks on every client update, and slows the edit/forward loop down to
a crawl.

A Burp extension that understands the envelope moves the problem to the tool the
tester already uses. Once the envelope is reversed, Burp shows plaintext JSON in
the message editor, lets me edit it like any other request, and re-encrypts it on
the way out.

## The envelope at a glance

| Element | Location | Format |
| --- | --- | --- |
| Application key | Embedded in the client (redacted) | 32 ASCII characters, used as raw AES key bytes |
| Cipher | Request and response bodies | `AES/GCM/NoPadding`, 128-bit authentication tag |
| Sequence token | Custom request header | `Base64(AES-GCM(decimal sequence, app key, outer IV))` |
| Outer IV | Inside the `request` parameter | Last 16 hex characters of the 32-character MD5 prefix |
| Inner IV | Derived, never transmitted | Zero-padded decimal sequence + fixed 4-character suffix (16 ASCII bytes) |
| Request payload | `request` form parameter | 32-character MD5 hex prefix + URL-encoded Base64 ciphertext |
| Response payload | Last line of the response body | 32-character hex prefix + Base64 ciphertext, quotes and backslashes stripped |

Two details make the scheme worth documenting: the IVs are never sent as raw
bytes (they are derived from the ciphertext and from the sequence), and the
sequence number itself travels encrypted in a header so that the client and the
server agree on the inner IV without an extra round trip.

## Recovering the two IVs (requests)

The request body is a single form parameter that contains everything:

```text
request=<32 hex chars of MD5(ciphertext)><URL-encoded Base64 ciphertext>
```

The last 16 hex characters of the MD5 prefix are the outer IV. It decrypts the
custom header, which yields a small decimal sequence number. That sequence,
zero-padded and suffixed with a fixed 4-character marker, becomes the 16-byte
inner IV for the body ciphertext.

```java
// 1. Split the envelope into prefix and ciphertext
String prefix = param.substring(0, 32);                    // MD5(ciphertext) as hex
String cipher = URLDecoder.decode(param.substring(32), "UTF-8");
String outerIv = prefix.substring(16, 32);                 // second half of the digest

// 2. Unwrap the encrypted sequence token from the custom header
String seqStr = AES.decrypt(sequenceHeader, APP_KEY, "AES/GCM/NoPadding", outerIv);
int seq = Integer.parseInt(seqStr);

// 3. Derive the payload IV from the sequence and decrypt the body
String payloadIv = String.format("%012dXXXX", seq);        // XXXX = fixed marker, redacted
String plaintext = AES.decrypt(cipher, APP_KEY, "AES/GCM/NoPadding", payloadIv);
```

The AES helper is deliberately small - one key, one transformation, the IV passed
in by the caller:

```java
public static String decrypt(String data, String key, String transformation, String iv) throws Exception {
    SecretKeySpec keySpec = new SecretKeySpec(key.getBytes(StandardCharsets.UTF_8), "AES");
    GCMParameterSpec spec = new GCMParameterSpec(128, iv.getBytes(StandardCharsets.UTF_8));
    Cipher cipher = Cipher.getInstance(transformation);
    cipher.init(Cipher.DECRYPT_MODE, keySpec, spec);
    return new String(cipher.doFinal(Base64.getDecoder().decode(data)), StandardCharsets.UTF_8);
}
```

## Decrypting responses

Responses carry a shorter envelope. The ciphertext is on the last line of the
body, wrapped in quotes, with escaped slashes. The first 8 characters of its
32-character prefix are combined with the zero-padded sequence number from the
paired request to form the IV; the ciphertext starts at offset 32.

```java
String[] lines = response.split("\\r?\\n");
String last = lines[lines.length - 1].replace("\"", "");
String ivSeed = last.substring(0, 8);                      // first 8 chars of the prefix
String cipher = last.substring(32).replace("\\", "");      // Base64 payload
String iv = ivSeed + String.format("%08d", sequence);      // 16 ASCII bytes
String plaintext = AES.decrypt(cipher, APP_KEY, "AES/GCM/NoPadding", iv);
```

The important consequence: a response can only be decrypted together with its
request. The extension never tries to guess the sequence - it re-parses the
request that belongs to the same message or editor controller every time.

## Hooking into Burp

The extension is a single Java project against the Burp Extender API. Three
interfaces are enough:

```java
public class CryptoExtension implements IBurpExtender, IMessageEditorTabFactory, IProxyListener {

    @Override
    public void registerExtenderCallbacks(IBurpExtenderCallbacks callbacks) {
        this.callbacks = callbacks;
        this.helpers = callbacks.getHelpers();
        callbacks.setExtensionName("AES-GCM Auto-Decrypt");
        callbacks.registerMessageEditorTabFactory(this);   // decrypt in the editor
        callbacks.registerProxyListener(this);             // decrypt/re-encrypt in intercept
    }
}
```

A request is considered "handled" when it carries the encrypted form parameter
and the custom sequence header. Responses are always eligible, because at tab
creation time the extension does not yet know which host or path the message
belongs to.

## A message editor tab that decrypts on load

`IMessageEditorTabFactory.createNewInstance` returns a tab with the standard
`setMessage`, `getMessage`, `isModified` and `getTabCaption` methods. On
`setMessage` the tab does the work automatically:

- **Requests**: unwrap the `request` parameter, decrypt the sequence header,
  derive the inner IV, decrypt the body, then pretty-print the JSON. The
  original headers and the encrypted header value are stored per editor
  controller so the tab can rebuild a valid request later.
- **Responses**: pull the request from `controller.getRequest()`, decrypt its
  sequence header again (falling back to a cached sequence when the controller
  does not expose a request), then decrypt the response body.

The tab caption and the extension name in the real build reference the client
application; both are replaced with generic labels here.

The tab is read-only by default. Pressing **Edit Mode** unlocks the text area
with the pretty-printed plaintext; **Save Changes** minifies the JSON,
re-encrypts it, and writes an updated message back to the editor, which is what
makes Repeater usable again.

## Intercept: decrypt on hold, re-encrypt on forward

`processProxyMessage` is called more than once for the same intercepted message,
so the listener keeps a small state object per message identity:

```java
@Override
public void processProxyMessage(boolean messageIsRequest, IInterceptedProxyMessage message) {
    if (!messageIsRequest) return;

    IHttpRequestResponse info = message.getMessageInfo();
    byte[] request = info.getRequest();
    if (!shouldInterceptRequest(request)) return;      // "request=" parameter + sequence header

    int messageId = System.identityHashCode(message);
    int action = message.getInterceptAction();

    if (action != IInterceptedProxyMessage.ACTION_FOLLOW_RULES
        && action != IInterceptedProxyMessage.ACTION_DROP) {
        // Request is being held: decrypt once, then swap the body for plaintext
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
        // Tester pressed Forward: re-encrypt whatever body is in the message now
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

In practice the tester now sees readable JSON in the Intercept tab, edits it, and
hits Forward. The proxy listener re-encrypts the edited body before the request
leaves Burp.

## Re-encryption details

Re-encryption is the same scheme run backwards, with two twists: the JSON is
minified first, and the outer IV is regenerated from the new ciphertext.

```java
String clean = plain.replaceAll("\\s+", "");                       // minify JSON
String innerIv = String.format("%012dXXXX", seq);                  // same sequence, same inner IV
String cipher = AES.encrypt(clean, APP_KEY, "AES/GCM/NoPadding", innerIv);
String md5 = md5Hex(cipher);                                       // 32 hex characters
String outerIv = md5.substring(16, 32);                            // new outer IV
String sequenceHeader = AES.encrypt(String.valueOf(seq), APP_KEY, "AES/GCM/NoPadding", outerIv);
String body = "request=" + URLEncoder.encode(md5 + cipher, "UTF-8");
```

The original headers are kept in their original order; only the sequence header
line is replaced. `helpers.buildHttpMessage` recalculates `Content-Length`, so the
body can change size freely after an edit.

## Implementation notes and pitfalls

- **State per editor controller, not per extension.** Burp reuses one controller
  per tool tab, so headers, the encrypted sequence token and the last known
  sequence live in `Map<IMessageEditorController, ...>`. Editing a request in one
  Repeater tab cannot leak into another.
- **Responses always re-read the request.** A cached sequence is only a fallback
  for controllers that do not expose a request. After a Repeater resend the
  sequence in the request may change, and a stale cache would silently decrypt
  garbage.
- **Obfuscated internals.** Burp's controller classes ship with obfuscated names,
  so `instanceof` and class-name checks are useless. Whether the Edit Mode and
  Save Changes buttons appear is decided by behaviour instead: request-only
  context is treated as intercept, a UI hierarchy mentioning history or log is
  treated as read-only, and Repeater is inferred from request/response
  availability and response shape.
- **The tab keeps the ciphertext in place.** Read-only viewing never modifies the
  message. Edit Mode unlocks the text area, Save Changes re-encrypts and hands
  the new bytes back through `getMessage()`, and `isModified()` compares editor
  text with the original plaintext so Burp knows when a request was edited.
- **Pretty-printing must respect JSON strings.** The formatter is a small
  hand-written state machine that tracks quotes and escapes; a naive
  regex-based beautifier corrupts values that contain braces or commas.
- **Sequence cleanup.** Intercept state is removed as soon as the message is
  forwarded, otherwise message identity reuse leaks stale state into later
  requests.

## Security observations about the scheme

Working through this was also a useful review of the scheme itself:

- **Static application key in the client.** Anyone who unpacks the app can
  extract the key and encrypt or decrypt the envelope. Confidentiality is only as
  strong as the client hardening, and the server cannot treat a valid envelope as
  proof of authenticity.
- **Nonce derivation is not random.** GCM needs a unique IV for every encryption
  under the same key. Here the inner IV is a deterministic function of a small,
  predictable sequence number, and the extension's re-encryption intentionally
  reuses the sequence already present in the intercepted request. If a server
  accepts a modified payload under a reused sequence, the same key and IV encrypt
  two different plaintexts - the exact condition that breaks GCM.
- **MD5 as obfuscation.** The MD5 prefix is only a carrier for the outer IV and
  adds no integrity; the GCM tag already covers integrity for that message.
- **Better construction.** A random 96-bit nonce sent next to the ciphertext,
  per-session keys from a real handshake, and a server-side sequence or replay
  check would remove almost every weakness above without changing the workflow.

## Takeaway

A message editor tab plus a proxy listener is enough to turn an opaque encrypted
API back into an editable one. The extension is deliberately small - it knows
one envelope, one key and two IV derivations - which is why it was quick to build
and easy to reason about. The same pattern applies to any custom body encryption
you meet during authorized mobile or API testing: reverse the envelope, hook
Burp's message editor for passive viewing, hook the proxy listener for the
edit/re-encrypt loop, and keep the key out of anything you publish.

The project also has a short entry on the [portfolio](/portfolio/) page.


