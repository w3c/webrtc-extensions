# Current State of Post-Quantum Cryptography (PQC) in WebRTC in Chrome

*Scope: Google Chrome on Windows, macOS, Linux, ChromeOS, Android, and Android WebView. Most of the information here should also apply to other Chromium-based browsers. Chrome for iOS uses WebKit's WebRTC engine and is outside the scope of this document.*

## Executive Summary

Post-quantum **confidentiality** (key exchange) for WebRTC DTLS is **launched and enabled by default in Chrome**, protecting SRTP media keys and SCTP DataChannels against "Harvest Now, Decrypt Later" (HNDL) attacks. Post-quantum **authentication** (peer certificates) is **not yet implemented** and remains on classical ECDSA P-256 (or RSA).

| Layer / Capability | Current Status in Chrome WebRTC | Details |
| :--- | :--- | :--- |
| **DTLS 1.3 (Prerequisite)** | **Launched & Default-Enabled** | Enabled by default in Chrome 142 (Oct 28, 2025; Win/Mac/Linux) and Chrome 143 (Dec 2, 2025; ChromeOS/Android/WebView). |
| **DTLS Key Exchange (`X25519MLKEM768`)** | **Launched & Default-Enabled** | Hybrid FIPS 203 ML-KEM-768 + X25519. Enabled by default in Chrome 149 (Jun 2, 2026) across Desktop, ChromeOS, Android, and WebView. |
| **Enterprise Policy (`WebRtcPostQuantumKeyAgreement`)** | **Active (Desktop & ChromeOS)** | Introduced in Chrome 140 (Sep 2, 2025) as a temporary opt-in/opt-out; planned for removal in **Chrome 168**. Not currently supported on Android. |
| **DTLS Peer Certificates (ML-DSA)** | **Not Implemented** | Classical ECDSA P-256 by default (RSA also supported). Plans exist for ECDSA P-384 via `RTCPeerConnection.generateCertificate()` as a non-PQC mitigation; post-quantum signatures (FIPS 204 ML-DSA) are not yet supported. |
| **SRTP Media Encryption (Symmetric)** | **AES-128 Default; AES-256-GCM Negotiable** | `SRTP_AES128_CM_HMAC_SHA1_80` is preferred by default; `SRTP_AEAD_AES_256_GCM` is supported and negotiated if preferred by the remote peer. |
| **Observability** | **No `getStats()` Key Exchange Group** | `RTCTransportStats` exposes `tlsVersion`, `dtlsCipher`, and `srtpCipher`, but does not yet expose the negotiated TLS key exchange group. |
| **Chrome on iOS** | **Not Applicable** | Uses WebKit's WebRTC engine rather than Chrome's WebRTC stack. |

---

## 1. Prerequisite: DTLS 1.3 in Chrome WebRTC

Post-quantum key exchange (`X25519MLKEM768`) requires DTLS 1.3 (RFC 9147) and is not supported in DTLS 1.2. Chrome enabled DTLS 1.3 for WebRTC as a prerequisite:

- **Windows, macOS, Linux**: Enabled by default in **Chrome 142** (Stable: October 28, 2025).
- **ChromeOS, Android, Android WebView**: Enabled by default in **Chrome 143** (Stable: December 2, 2025).
- **Interoperability**: Backwards-compatible. Chrome negotiates DTLS 1.2 when talking to peers or servers that do not support DTLS 1.3.

---

## 2. DTLS Post-Quantum Key Exchange (`X25519MLKEM768`)

### Cryptographic Mechanism
- **Algorithm**: Hybrid **`X25519MLKEM768`**, combining classical X25519 ECDH with NIST FIPS 203 ML-KEM-768.
- **What It Protects**: Secures the DTLS 1.3 ephemeral key exchange, protecting the derived **DTLS-SRTP** media encryption keys (audio and video) and **SCTP DataChannel** traffic against HNDL attacks.
- **Handshake & Fallback**: Chrome offers DTLS 1.3 with fallback support for DTLS 1.2. In the ClientHello, Chrome sends DTLS 1.3 key shares for `X25519MLKEM768` and `X25519`, and advertises `X25519MLKEM768`, `X25519`, `secp256r1`, and `secp384r1` in `supported_groups`. If a remote peer or media server only supports DTLS 1.2 or does not support `X25519MLKEM768`, Chrome falls back to classical key exchange.

### Launch Status & User Controls
- **Full Launch**: Enabled by default in **Chrome 149** (Stable: June 2, 2026) across Windows, macOS, Linux, ChromeOS, Android, and Android WebView.
- **Chrome Platform Status**: [Post-quantum cryptography for DTLS in WebRTC](https://chromestatus.com/feature/5191443735642112).
- **User Flag**: Available for testing or manual override at `chrome://flags/#webrtc-pqc-for-dtls` ("WebRTC PQC for DTLS").

### Network & Interoperability Behavior
- Because the `X25519MLKEM768` key share is larger than classical X25519, a PQC DTLS ClientHello spans **2 UDP packets** instead of 1 (with a DTLS MTU of 1200 bytes).
- Compliant DTLS peers and network equipment handle this without issue. However, broken firewalls, middleboxes, or legacy DTLS endpoints that mishandle fragmented DTLS handshakes or unrecognized key-exchange groups may fail to connect. Enterprises running into these devices can use the temporary enterprise policy below while updating affected equipment.

---

## 3. Enterprise Policy (`WebRtcPostQuantumKeyAgreement`)

- **Policy Documentation**: [WebRtcPostQuantumKeyAgreement](https://chromeenterprise.google/policies/#WebRtcPostQuantumKeyAgreement).
- **Introduced**: **Chrome 140** (Stable: September 2, 2025).
- **Supported Platforms**: Windows, macOS, Linux, and ChromeOS.
- **Behavior**: Per-profile boolean policy with dynamic refresh (no browser restart required):
  - **Enabled (`true`)**: Forces Chrome to offer `X25519MLKEM768` for WebRTC DTLS.
  - **Disabled (`false`)**: Stops Chrome from offering `X25519MLKEM768` for WebRTC DTLS.
  - **Unset**: Uses Chrome's default behavior (enabled by default as of Chrome 149).
- **Android Gap**: The policy is currently **not supported on Android**.
- **Planned Removal**: This is a temporary policy scheduled to be **removed in Chrome 168**.
- **Relationship to `PostQuantumKeyAgreementEnabled`**: The separate `PostQuantumKeyAgreementEnabled` policy applied only to standard browser TLS (not WebRTC DTLS) and was deprecated/removed after Chrome 146.

---

## 4. Web Platform Observability

- `RTCTransportStats` (exposed via `RTCPeerConnection.getStats()` and visible in `chrome://webrtc-internals`) reports `tlsVersion`, `dtlsCipher`, and `srtpCipher`, but **does not currently expose the negotiated TLS key exchange group**.
- Web applications therefore cannot tell from `getStats()` whether a DTLS 1.3 connection negotiated `X25519MLKEM768` or fell back to a classical key exchange group.

---

## 5. Gaps & Future Work in Chrome WebRTC

### 5.1 DTLS Peer Certificates / Authentication (ML-DSA, P-384, and SDP HPKE)
- **Current State**: Not implemented for PQC. Chrome WebRTC authenticates DTLS-SRTP handshakes using ephemeral self-signed **ECDSA (NIST P-256)** certificates by default (and supports **RSA** via `RTCPeerConnection.generateCertificate()`), bound to signaling via SDP SHA-256 fingerprints.
- **Why It Matters**: `X25519MLKEM768` provides post-quantum *confidentiality* (mitigating HNDL), not post-quantum *authentication*. Upgrading peer certificates to **ML-DSA** (NIST FIPS 204) is needed for post-quantum peer authentication.
- **Interim Mitigation (ECDSA P-384, Not PQC)**: Supporting **ECDSA P-384** certificates (for example via `RTCPeerConnection.generateCertificate()`) is a planned near-term mitigation to provide a larger classical security margin than NIST P-256. P-384 is **not** post-quantum and remains vulnerable to quantum computers, so it is only an interim step while post-quantum authentication is worked out.
- **ML-DSA**: Supporting ML-DSA peer certificates in Chrome WebRTC will require backwards-compatible negotiation with peers that only support ECDSA/RSA, testing of larger multi-packet DTLS 1.3 certificate flights under packet loss, and W3C WebRTC / WebCrypto alignment if JavaScript-level ML-DSA certificate generation or selection via `RTCPeerConnection.generateCertificate()` is exposed.
- **Alternative (SDP HPKE)**: [SDP HPKE (`draft-lennox-avtcore-sdp-hpke`)](https://jonathanlennox.github.io/sdp-hpke/draft-lennox-avtcore-sdp-hpke.html) is a potential alternative that uses Hybrid Public Key Encryption (RFC 9180) in SDP signaling to establish keying material directly over signaling instead of relying only on DTLS peer certificates.

### 5.2 Symmetric Media Encryption (SRTP AES-256-GCM)
- **Current State**: Chrome offers `SRTP_AES128_CM_HMAC_SHA1_80` first by default, followed by `SRTP_AEAD_AES_256_GCM` and `SRTP_AEAD_AES_128_GCM`.
- **Behavior**: Chrome-to-Chrome calls default to 128-bit AES, while Chrome negotiates **256-bit `SRTP_AEAD_AES_256_GCM`** when the remote peer or media server prefers it.
- **Why It Is Not the Default**: `SRTP_AEAD_AES_256_GCM` is not preferred by default due to its higher per-packet overhead, though it is widely used by media servers.

### 5.3 Other Notes
- **Application-Layer E2EE**: The Web Platform's WebRTC Encoded Transform API is cipher-agnostic; any PQC key agreement or signatures for end-to-end encryption (such as SFrame or MLS) are handled at the web application / WebCrypto layer rather than by Chrome's WebRTC transport stack.
- **Android Policy Parity**: `WebRtcPostQuantumKeyAgreement` is not currently available to Android enterprise administrators (though planned for removal overall in Chrome 168).
