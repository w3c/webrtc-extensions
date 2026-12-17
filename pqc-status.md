# Post-Quantum Cryptography (PQC) in WebRTC

*This document tracks the current state of Post-Quantum Cryptography (and related cryptographic profile details) in WebRTC across browsers, along with a shared section on future work.*

## 1. Current Browser Behavior

### 1.1 Chrome (Chromium)
*Scope: Google Chrome on Windows, macOS, Linux, ChromeOS, Android, and Android WebView. Most of the information here should also apply to other Chromium-based browsers. Chrome for iOS uses WebKit's WebRTC engine and is covered under Safari (WebKit).*

#### Summary

Post-quantum **confidentiality** (key exchange) for WebRTC DTLS is **launched and enabled by default in Chrome**, protecting SRTP media keys and SCTP DataChannels against "Harvest Now, Decrypt Later" (HNDL) attacks. Post-quantum **authentication** (peer certificates) is **not yet implemented** and remains on classical ECDSA P-256 (or RSA).

| Layer / Capability | Current Status in Chrome WebRTC | Details |
| :--- | :--- | :--- |
| **DTLS 1.3 (Prerequisite)** | **Launched & Default-Enabled** | Enabled by default in Chrome 142 (Oct 28, 2025; Win/Mac/Linux) and Chrome 143 (Dec 2, 2025; ChromeOS/Android/WebView). |
| **DTLS Key Exchange (`X25519MLKEM768`)** | **Launched & Default-Enabled** | Hybrid FIPS 203 ML-KEM-768 + X25519. Enabled by default in Chrome 149 (Jun 2, 2026) across Desktop, ChromeOS, Android, and WebView. |
| **Enterprise Policy (`WebRtcPostQuantumKeyAgreement`)** | **Active (Desktop & ChromeOS)** | Introduced in Chrome 140 (Sep 2, 2025) as a temporary opt-in/opt-out; planned for removal in **Chrome 168**. Not currently supported on Android. |
| **DTLS Peer Certificates (ML-DSA)** | **Not Implemented** | Classical ECDSA P-256 by default (RSA also supported). Plans exist for ECDSA P-384 via `RTCPeerConnection.generateCertificate()` as a non-PQC mitigation; post-quantum signatures (FIPS 204 ML-DSA) are not yet supported. |
| **Certificate Fingerprints** | **SHA-256 Local; SHA-1/224/256/384/512 Remote** | `RTCCertificate.getFingerprints()` returns `sha-256`. Remote SDP `a=fingerprint` accepts `sha-1`, `sha-224`, `sha-256`, `sha-384`, and `sha-512`. |
| **SRTP Media Encryption (Symmetric)** | **AES-128 Default; AES-256-GCM Negotiable** | `SRTP_AES128_CM_HMAC_SHA1_80` is preferred by default; `SRTP_AEAD_AES_256_GCM` is supported and negotiated if preferred by the remote peer. |
| **STUN / TURN Integrity** | **HMAC-SHA1 (STUN); HMAC-SHA1/SHA256 (TURN)** | ICE STUN checks use `HMAC-SHA1`. TURN long-term authentication supports both `HMAC-SHA1` and RFC 8489 `HMAC-SHA256`. |
| **Web Platform Observability** | **No `getStats()` Key Exchange Group** | `RTCTransportStats` exposes `tlsVersion`, `dtlsCipher`, and `srtpCipher`, but does not yet expose the negotiated TLS key exchange group. |

#### Prerequisite: DTLS 1.3

Post-quantum key exchange (`X25519MLKEM768`) requires DTLS 1.3 (RFC 9147) and is not supported in DTLS 1.2. Chrome enabled DTLS 1.3 for WebRTC as a prerequisite:

- **Windows, macOS, Linux**: Enabled by default in **Chrome 142** (Stable: October 28, 2025).
- **ChromeOS, Android, Android WebView**: Enabled by default in **Chrome 143** (Stable: December 2, 2025).
- **Interoperability**: Backwards-compatible. Chrome negotiates DTLS 1.2 when talking to peers or servers that do not support DTLS 1.3.

#### DTLS Post-Quantum Key Exchange (`X25519MLKEM768`)

- **Algorithm**: Hybrid **`X25519MLKEM768`**, combining classical X25519 ECDH with NIST FIPS 203 ML-KEM-768.
- **What It Protects**: Secures the DTLS 1.3 ephemeral key exchange, protecting the derived **DTLS-SRTP** media encryption keys (audio and video) and **SCTP DataChannel** traffic against HNDL attacks.
- **Handshake & Fallback**: Chrome offers DTLS 1.3 with fallback support for DTLS 1.2. In the ClientHello, Chrome sends DTLS 1.3 key shares for `X25519MLKEM768` and `X25519`, and advertises `X25519MLKEM768`, `X25519`, `secp256r1`, and `secp384r1` in `supported_groups`. If a remote peer or media server only supports DTLS 1.2 or does not support `X25519MLKEM768`, Chrome falls back to classical key exchange.
- **Full Launch**: Enabled by default in **Chrome 149** (Stable: June 2, 2026) across Windows, macOS, Linux, ChromeOS, Android, and Android WebView ([Chrome Platform Status](https://chromestatus.com/feature/5191443735642112)).
- **User Flag**: Available for testing or manual override at `chrome://flags/#webrtc-pqc-for-dtls` ("WebRTC PQC for DTLS").
- **Network & Interoperability Behavior**:
  - Because the `X25519MLKEM768` key share is larger than classical X25519, a PQC DTLS ClientHello spans **2 UDP packets** instead of 1 (with a DTLS MTU of 1200 bytes).
  - Compliant DTLS peers and network equipment handle this without issue. However, broken firewalls, middleboxes, or legacy DTLS endpoints that mishandle fragmented DTLS handshakes or unrecognized key-exchange groups may fail to connect. Enterprises running into these devices can use the temporary enterprise policy below while updating affected equipment.

#### Enterprise Policy (`WebRtcPostQuantumKeyAgreement`)

- **Policy Documentation**: [WebRtcPostQuantumKeyAgreement](https://chromeenterprise.google/policies/#WebRtcPostQuantumKeyAgreement).
- **Introduced**: **Chrome 140** (Stable: September 2, 2025).
- **Supported Platforms**: Windows, macOS, Linux, and ChromeOS.
- **Behavior**: Per-profile boolean policy with dynamic refresh (no browser restart required):
  - **Enabled (`true`)**: Forces Chrome to offer `X25519MLKEM768` for WebRTC DTLS.
  - **Disabled (`false`)**: Stops Chrome from offering `X25519MLKEM768` for WebRTC DTLS.
  - **Unset**: Uses Chrome's default behavior (enabled by default as of Chrome 149).
- **Android Gap**: The policy is currently **not supported on Android**.
- **Planned Removal**: Temporary transition policy scheduled to be **removed in Chrome 168**.
- **Relationship to `PostQuantumKeyAgreementEnabled`**: The separate `PostQuantumKeyAgreementEnabled` policy applied only to standard browser TLS (not WebRTC DTLS) and was deprecated/removed after Chrome 146.

#### DTLS Peer Certificates & Fingerprints

- **Certificates**: Chrome WebRTC authenticates DTLS-SRTP handshakes using ephemeral self-signed **ECDSA (NIST P-256)** certificates by default (and supports **RSA** via `RTCPeerConnection.generateCertificate()`), bound to signaling via SDP certificate fingerprints.
- **Local Fingerprints**: `RTCCertificate.getFingerprints()` returns `sha-256` for Chrome-generated certificates.
- **Remote Fingerprints**: Remote SDP `a=fingerprint` attributes accept `sha-1`, `sha-224`, `sha-256`, `sha-384`, and `sha-512`.

#### Symmetric Media Encryption (SRTP)

- Chrome offers `SRTP_AES128_CM_HMAC_SHA1_80` first by default, followed by `SRTP_AEAD_AES_256_GCM` and `SRTP_AEAD_AES_128_GCM`.
- Chrome-to-Chrome calls default to 128-bit AES, while Chrome negotiates **256-bit `SRTP_AEAD_AES_256_GCM`** when the remote peer or media server prefers it.
- `SRTP_AEAD_AES_256_GCM` is not preferred by default due to its higher per-packet overhead, though it is widely used by media servers.

#### STUN and TURN Integrity

- ICE STUN connectivity checks use **`HMAC-SHA1`** (`MESSAGE-INTEGRITY`).
- TURN long-term authentication supports both legacy **`HMAC-SHA1`** and RFC 8489 **`HMAC-SHA256`** (`MESSAGE-INTEGRITY-SHA256`) when advertised by the TURN server via `PASSWORD-ALGORITHMS`.

#### Web Platform Observability

- `RTCTransportStats` (exposed via `RTCPeerConnection.getStats()` and visible in `chrome://webrtc-internals`) reports `tlsVersion`, `dtlsCipher`, and `srtpCipher`, but **does not currently expose the negotiated TLS key exchange group**.
- Web applications therefore cannot tell from `getStats()` whether a DTLS 1.3 connection negotiated `X25519MLKEM768` or fell back to a classical key exchange group.

---

### 1.2 Firefox (Gecko)

**DTLS 1.3 (Prerequisite)**: Enabled since Firefox 127 (briefly disabled in Firefox 137–139).

If ML-KEM is disabled, Nightly prefers P-384 since Firefox 164 (the patch is riding the trains to Release); Release will prefer P-384 as well starting with Firefox 164. Otherwise, Firefox uses X25519 and P-256.

**DTLS Post-Quantum Key Exchange (`X25519MLKEM768`)**:
- **`supported_groups`**: `X25519MLKEM768` advertised since Firefox 145.
- **Key share**: `X25519MLKEM768` key share sent by default in Firefox 146–157; not sent by default since Firefox 158 due to middlebox issues encountered after enabling it. Sending the key share by default is expected to return in Firefox 165.
- **Prefs**: `media.webrtc.enable_pq_hybrid_kex` controls advertising `X25519MLKEM768` in `supported_groups` (default `true`); `media.webrtc.send_mlkem_keyshare` controls sending the `X25519MLKEM768` key share (default `false`).

---

### 1.3 Safari (WebKit)

- `DTLS 1.3` is enabled by default in Safari 27.
- `X25519` is the default key exchange for WebRTC DTLS in shipping Safari.
- `X25519MLKEM768` is the default key exchange for WebRTC DTLS in WebKit ToT only as of this writing.

---

## 2. Future Work and Common Direction

This section outlines shared areas for future work across browsers and WebRTC implementations.

### 2.1 Higher-Security Post-Quantum Key Exchange (`SecP384r1MLKEM1024`)
- **`SecP384r1MLKEM1024`** is a potential follow-up to `X25519MLKEM768` for deployments requiring a higher post-quantum key-exchange security level.

### 2.2 DTLS Peer Certificates and Authentication (ML-DSA, P-384, and SDP HPKE)
- **Why It Matters**: `X25519MLKEM768` provides post-quantum *confidentiality* (mitigating HNDL), not post-quantum *authentication*. Upgrading peer authentication is needed for full post-quantum security.
- **Interim Mitigation (ECDSA P-384, Not PQC)**: Supporting **ECDSA P-384** certificates (for example via `RTCPeerConnection.generateCertificate()`) is a planned near-term mitigation to provide a larger classical security margin than NIST P-256. P-384 is **not** post-quantum and remains vulnerable to quantum computers, so it is only an interim step while post-quantum authentication is worked out.
- **Post-Quantum Signatures (ML-DSA / FIPS 204)**: Supporting ML-DSA peer certificates in WebRTC will require backwards-compatible negotiation with peers that only support ECDSA/RSA, testing of larger multi-packet DTLS 1.3 certificate flights under packet loss, and W3C WebRTC / WebCrypto alignment if JavaScript-level ML-DSA certificate generation or selection via `RTCPeerConnection.generateCertificate()` is exposed.
- **Alternative (SDP HPKE)**: [SDP HPKE (`draft-lennox-avtcore-sdp-hpke`)](https://jonathanlennox.github.io/sdp-hpke/draft-lennox-avtcore-sdp-hpke.html) is a potential alternative that uses Hybrid Public Key Encryption (RFC 9180) in SDP signaling to establish keying material directly over signaling instead of relying only on DTLS peer certificates.

### 2.3 Certificate Fingerprint Hashes
- `RTCCertificate.getFingerprints()` currently assumes `sha-256` across browsers, while remote SDP `a=fingerprint` parsing supports additional hashes (including legacy `sha-1` as well as `sha-384` and `sha-512`).
- Browsers should align on supported and deprecated fingerprint hash algorithms, and on whether `getFingerprints()` should support stronger hashes (such as `sha-384` or `sha-512`).

### 2.4 Symmetric Media Encryption (SRTP AES-256-GCM)
- Browsers and media servers may evaluate whether to prefer 256-bit `SRTP_AEAD_AES_256_GCM` more broadly by default, weighing its higher per-packet overhead against the stronger symmetric key margin.

### 2.5 Web Platform Observability
- Exposing the negotiated TLS/DTLS key exchange group in `RTCTransportStats` so web applications can observe whether PQC key exchange was negotiated.

### 2.6 Broader WebRTC Cryptographic Profile
- Beyond PQC, there is value in documenting a shared WebRTC cryptographic profile across browsers (and WebRTC client/server libraries) covering related algorithms such as `HMAC-SHA1` vs. `HMAC-SHA256` usage in STUN/TURN and deprecation of legacy algorithms.

### 2.7 Application-Layer E2EE
- The Web Platform's WebRTC Encoded Transform API is cipher-agnostic; any PQC key agreement or signatures for end-to-end encryption (such as SFrame or MLS) are handled at the web application / WebCrypto layer rather than by the browser's WebRTC transport stack.

