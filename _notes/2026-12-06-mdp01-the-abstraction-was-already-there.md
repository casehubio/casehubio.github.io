---
layout: post
title: "The Abstraction Was Already There"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [signing, pkcs11, hsm, spi, dss]
---

# The Abstraction Was Already There

The best refactoring is the one where the library already did the hard work and you just need to surface it.

`DssDocumentSigningService` was hardcoded to PKCS#12. It injected `KeyStoreManager`, which constructed a `Pkcs12SignatureToken` in its constructor and stored it as a concrete field. The signing flow — `getDataToSign()`, `token.sign()`, `signDocument()` — went through that one token and no other.

But DSS 6.2 already has a clean abstraction for this. `SignatureTokenConnection` is the interface that every token type implements: `Pkcs12SignatureToken`, `Pkcs11SignatureToken`, `JKSSignatureToken`, the macOS Keychain token, the Windows MSCAPI token. The signing service was already calling `getToken()` and getting back a `SignatureTokenConnection`. The concrete coupling was one layer up — in construction, not in use.

![Before and after: DssDocumentSigningService injecting KeyStoreManager directly vs injecting SignatureTokenProvider with pluggable implementations](images/2026-12-06-signing-token-before-after.svg)

The refactoring was straightforward. A `SignatureTokenProvider` interface with five methods — `isAvailable()`, `getToken()`, `resolveKey()`, `getKeys()`, and `resolveCertificateChain()`. `KeyStoreManager` implements it. `DssDocumentSigningService` and the certificate expiry monitoring classes inject the interface instead of the concrete class. `KeyStoreRotationService` and `TenantKeyStoreResolver` stay untouched — they're PKCS#12-specific infrastructure that works through `KeyStoreManager` directly, and that's fine.

The fifth method — `resolveCertificateChain()` — is where it gets interesting. With PKCS#12, the certificate chain lives inside the keystore alongside the private key. The key entry has everything. With PKCS#11/HSM, that's not guaranteed. Some HSMs store only the private key; the certificate chain is public data that lives on the filesystem. So the token provider needs a way to supply an external chain when the key's built-in chain is empty.

```java
default CertificateToken[] resolveCertificateChain(DSSPrivateKeyEntry key) {
    return key.getCertificateChain();
}
```

The default delegates to the key — which is what `KeyStoreManager` wants. The PKCS#11 provider overrides it to return a chain loaded from a local PEM or PKCS#12 file when one is configured. The signing service calls `tokenProvider.resolveCertificateChain(key)` instead of `key.getCertificateChain()` directly. One indirection, and the external chain case just works.

The new `platform-signing-pkcs11` module is a thin CDI wrapper around DSS's `Pkcs11SignatureToken`. `@Alternative @Priority(APPLICATION+1)` displaces `KeyStoreManager` when on the classpath — the same pattern as `memory-inmem` vs `memory-jpa`. All config properties are `Optional` so the module can sit on the classpath without blowing up SmallRye Config validation at startup.

Code review caught one thing worth noting: `Pkcs11SignatureToken` wraps native PKCS#11 session resources and implements `AutoCloseable`, but the CDI bean had no cleanup. A missing `@PreDestroy` means the native sessions leak when the application scope closes. It's the kind of resource-lifecycle bug that only shows up in integration environments — unit tests create and discard providers in method scope, so GC handles it. Production CDI beans live for the application lifetime and get destroyed at shutdown. Without `@PreDestroy`, the token's `close()` never fires.

The abstraction that DSS already had — `SignatureTokenConnection` — did most of the heavy lifting. The platform-level `SignatureTokenProvider` adds the layer that DSS doesn't provide: availability checks, tenant-aware key resolution, and external certificate chain support. One new interface, one new module, and document signing is no longer married to a file on disk.
