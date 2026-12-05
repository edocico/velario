# Velario Vault Format, version 1

Status: **draft, not yet independently reviewed**. This document is normative for every byte Velario reads or writes inside a vault. Where it disagrees with code, the code is wrong. Where it disagrees with the design document, stop and ask the project owner.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be interpreted as described in RFC 2119.

## 1. Scope and threat model

A vault is an ordinary directory holding one header file and a flat tree of individually encrypted files. It can live on any filesystem and be copied by any synchronisation tool.

The format protects a **locked** vault against an adversary who can read every stored byte, including every past version (a cloud provider), and against offline password guessing with dedicated hardware. Against an adversary who can also **write** to the vault it guarantees that modified content is detected, with the exceptions listed in section 15.

The format does not protect an unlocked vault against software running as the same user. It provides no deniability and does not hide the existence of the vault or the number of entries.

## 2. Notation

- `||` is byte concatenation. `x[a..b]` is bytes `a` (inclusive) to `b` (exclusive).
- `u64be(n)` / `u64le(n)` is the 8-byte big-endian / little-endian encoding of `n`.
- ASCII string literals such as `"velario/v1/chunk"` denote their bytes without a terminator.
- `b64url(x)` is base64url (RFC 4648 section 5) **without** padding. Decoders MUST reject padding characters, non-alphabet characters and non-canonical encodings (non-zero trailing bits, or a length that is 1 modulo 4).
- `b32(x)` is base32 (RFC 4648 section 6) using the **lower-case** alphabet `a-z2-7` **without** padding. Decoders MUST reject upper-case letters, padding and non-canonical encodings (non-zero trailing bits).
- `random(n)` is `n` bytes from the operating system's cryptographically secure generator.
- All lengths are in bytes unless stated otherwise. KiB = 1024 bytes.

## 3. Cryptographic primitives

| Name | Definition |
| --- | --- |
| AEAD | XChaCha20-Poly1305 (draft-irtf-cfrg-xchacha-03): 32-byte key, 24-byte nonce, 16-byte tag. `seal(key, nonce, aad, pt) -> ct || tag`, `open(key, nonce, aad, ct || tag) -> pt` or failure |
| SIV | AES-256-SIV, i.e. RFC 5297 with a 64-byte key (two AES-256 keys). `siv_seal(key, [ad1, ad2, ...], pt) -> iv(16) || ct`, `siv_open(...) -> pt` or failure |
| HKDF | HKDF-SHA-256 (RFC 5869), extract-then-expand |
| HMAC | HMAC-SHA-256 (RFC 2104) |
| SHA-256 | FIPS 180-4 |
| Argon2id | RFC 9106, version 0x13, no secret, no associated data |

Suite identifier: `VLR1-XC20P-AES256SIV-HKDFSHA256-ARGON2ID`. A reader MUST reject any other value.

The AEAD is not key-committing. This format never relies on key commitment: every key is either derived from the master key or wrapped under a single key-encryption key.

Implementations MUST NOT implement these primitives themselves. Every AEAD nonce MUST be freshly generated with `random(24)` for every seal operation, including every rewrite of the same logical object. MAC and tag comparisons MUST be constant-time.

## 4. Key hierarchy

```text
credential ──KDF──> KEK ──AEAD──> master key (MK, 32 bytes, random(32) at creation)
MK ──HKDF──> header-mac key   (32)   info "velario/v1/header-mac"
MK ──HKDF──> name key         (64)   info "velario/v1/name"
MK ──HKDF──> dir-path key     (32)   info "velario/v1/dir-path"
MK ──HKDF──> file-wrap key    (32)   info "velario/v1/file-key-wrap"
MK ──HKDF──> record key       (32)   info "velario/v1/record"
file-wrap key ──AEAD──> file key (32 bytes, random(32) per file)
```

Each subkey is `HKDF(ikm = MK, salt = vault_id, info = <label>, L = <length>)`, where `vault_id` is the 16-byte vault identifier from the header.

MK never changes for the life of a vault and is never stored unencrypted. Replacing MK means creating a new vault and re-encrypting everything.

## 5. Directory layout

```text
<vault>/
  vault.velario            header (section 6)
  vault.velario.bak        byte-identical copy of the header
  d/
    <p2>/<p30>/            one storage directory per user directory (section 9)
      dirid.v              directory id backup record (section 11)
      <name>.v             regular file (section 12)
      <name>.vd            directory pointer record (section 11)
      <name>.vs            symbolic link record (section 11)
      <hash>.vl/           long-name entry (section 10)
        name               full encoded name, ASCII
        data               file content or symlink record
        dir                directory pointer record
```

All storage directories sit at the same depth regardless of the user-visible hierarchy.

Names ending in `.vtmp` are temporary files of an interrupted write and MUST be ignored by readers and MAY be deleted when the vault is opened for writing. Any other entry that does not match this layout is **foreign**: readers MUST ignore it at this layer and MUST NOT delete it. (Higher layers recognise sync-conflict copies among foreign entries.)

### 5.1 Classifying an entry in a storage directory

Apply the first rule that matches the on-disk name:

1. Exactly `dirid.v`: the directory id backup (section 11). It is never treated as an encrypted name.
2. Ends in `.vtmp`: temporary, ignored.
3. Ends in `.vl` and is a directory: long-name entry (section 10).
4. Ends in `.vd`, `.vs` or `.v` (tested in that order), is at most 200 characters long, and the part before the suffix is canonical `b32` decoding to at least 17 bytes: an encrypted name (section 9.3). If decryption of the name fails, the entry is reported as an **authentication failure**, not ignored.
5. Anything else is foreign.

A name that matches rule 4's suffix but not its other conditions is foreign (rule 5).

The format relies on no filesystem feature beyond regular files, directories, and names of at most 255 ASCII characters. It does not rely on case sensitivity, permissions, symbolic links, hard links, extended attributes or sparse files.

## 6. Vault header file

### 6.1 Outer document

`vault.velario` is a UTF-8 JSON object:

```json
{"velario":1,"protected":"<b64url>","mac":"<b64url>"}
```

- `velario`: integer container version, MUST be `1`.
- `protected`: `b64url` of the exact bytes of the protected document (6.2).
- `mac`: `b64url` of `HMAC(header-mac key, protected_bytes)`, 32 bytes.

The MAC covers the exact decoded bytes of `protected`, so no canonical JSON form is needed. Writers MAY serialise the protected document in any valid way; consequently two conforming writers can produce different header bytes for the same content, and header test vectors are verified by parsing and authenticating, not by byte comparison.

The outer document itself is not authenticated: it carries nothing but the container version, the protected bytes and their MAC.

### 6.1.1 JSON strictness

These rules apply to the outer document and to the protected document. A reader MUST reject (as malformed) a document that:

- is not valid UTF-8, starts with a byte order mark, or has anything other than JSON whitespace before or after the single top-level object;
- contains the same member name twice in any object;
- contains a member not defined in this specification, in any object except `extra`;
- omits any member defined in this specification (all are mandatory; `extra` MAY be an empty object);
- gives a number that is not an integer written without fraction or exponent (`1.0` and `1e0` are rejected), or that is negative or exceeds 2^53 - 1;
- gives a value of the wrong JSON type.

### 6.2 Protected document

A UTF-8 JSON object with these members:

| Member | Type | Value |
| --- | --- | --- |
| `format` | integer | `1` |
| `vault_id` | string | `b64url` of 16 bytes, `random(16)` at creation |
| `suite` | string | the suite identifier of section 3 |
| `chunk_size` | integer | `65536` |
| `padding` | string | `"padme"` or `"none"` |
| `slots` | array | 1 to 32 key slots (6.3) |

Unknown members are rejected (6.1.1). Extension data belongs in a slot's `extra` map or in a new format version.

### 6.3 Key slot

| Member | Type | Value |
| --- | --- | --- |
| `id` | string | `b64url` of 8 bytes, `random(8)`, unique within the header |
| `kind` | string | one of `password`, `recovery-words`, `recovery-shares`, `emergency-password`, `password-fido2`, `quick-unlock` |
| `label` | string | user-visible label, at most 64 Unicode scalar values |
| `kdf` | object | see 7 |
| `extra` | object | string-to-string map, at most 16 entries, each key at most 64 bytes and each value at most 2048 bytes; see 7. Readers MUST ignore keys they do not know and writers MUST preserve them |
| `nonce` | string | `b64url` of 24 bytes |
| `wrapped` | string | `b64url` of 48 bytes |

`wrapped = seal(KEK, nonce, "velario/v1/slot" || vault_id || id, MK)`.

### 6.4 Reading a header

1. If the file is larger than 1 048 576 bytes, fail with a limit error **before parsing**.
2. Parse the outer document under the rules of 6.1.1. Fail with unsupported version if `velario` is an integer other than `1`.
3. Decode `protected` and `mac`. Fail if `mac` is not 32 bytes.
4. Parse the protected document. Fail if `format != 1` (unsupported version), `suite` differs (unsupported suite), `chunk_size != 65536`, `padding` is unknown, or `slots` has fewer than 1 or more than 32 entries.
5. Validate every slot: binary lengths exact, `label` and `extra` within limits, `kind` known, `kdf` consistent with `kind` (section 7), Argon2id parameters within the limits of section 14, slot ids unique.
6. Everything read so far is **unauthenticated**. Use it only to select a slot and derive a KEK.
7. `MK = open(KEK, nonce, "velario/v1/slot" || vault_id || id, wrapped)`. Failure means wrong credential.
8. Derive the subkeys and verify `mac` in constant time. Failure means the header was tampered with: the vault MUST NOT be opened and MK MUST be discarded.

`vault.velario.bak` is never read automatically. If `vault.velario` is missing or malformed, an implementation MUST report it and MAY offer the user to restore from the backup or from an exported copy; the restored file then goes through steps 1 to 8 like any header.

### 6.5 Writing a header

Serialise the protected document, compute the MAC, write the outer document to `vault.velario.vtmp`, flush it to stable storage, rename it over `vault.velario`, then update `vault.velario.bak` the same way. A writer MUST refuse to produce a header a reader would reject.

## 7. Key slots and key derivation

| `kind` | `kdf` | KEK |
| --- | --- | --- |
| `password`, `emergency-password` | `{"alg":"argon2id","m_kib":M,"t":T,"p":P,"salt":S}` | `Argon2id(password, S, m=M KiB, t=T, p=P, out=32)` |
| `recovery-words` | `{"alg":"hkdf-sha256","salt":S}` | `HKDF(ikm = entropy(32), salt = S, info = "velario/v1/recovery", L = 32)` |
| `recovery-shares` | `{"alg":"hkdf-sha256","salt":S}` | as `recovery-words`, where `entropy` is the 32-byte secret reconstructed from SLIP-39 shares |
| `password-fido2` | `{"alg":"argon2id",...}` | `HKDF(ikm = Argon2id(...)(32) || hmac_secret(32), salt = S, info = "velario/v1/password-fido2", L = 32)` |
| `quick-unlock` | `{"alg":"none"}` | 32 bytes, `random(32)`, held by the operating system's credential store |

`S` is `b64url` of 16 bytes, `random(16)` per slot.

**Password encoding.** The password is the UTF-8 encoding of its Unicode Normalization Form C. No trimming, case folding or other transformation is applied.

**Recovery words.** `entropy` is `random(32)`, shown as 24 words using BIP-39 with the English word list: append the first 8 bits of `SHA-256(entropy)` to the 256 entropy bits and split into 24 groups of 11 bits, each indexing the 2048-word list. On input, words are matched case-insensitively after trimming whitespace; a wrong word count, an unknown word and a checksum mismatch are three distinct errors. The BIP-39 seed derivation (PBKDF2) is **not** used.

**Recovery shares (provisional).** A separate `random(32)` secret, independent of any `recovery-words` slot, split with SLIP-0039. `extra` carries `threshold` and `share_count` as decimal strings. The SLIP-0039 parameters (passphrase, iteration exponent, extendable flag, group layout) are fixed in the stage 5 plan and then written here.

**FIDO2 (provisional).** `hmac_secret` is the 32-byte output of the CTAP2 `hmac-secret` extension. `extra` carries `credential_id` (`b64url`), `rp_id` and `hmac_salt` (`b64url` of 32 bytes, `random(32)`). The relying-party identifier and the user-verification policy (which selects one of the authenticator's two secrets) are fixed in the stage 5 plan and then written here.

**Quick unlock (provisional).** `extra` carries `store` (`macos-keychain` or `secret-service`) and `device` (a user-visible device label). The KEK is never written to the vault.

The three kinds marked provisional are reserved in version 1: their KEK derivation above is final, their `extra` contents become final when their stage closes, before the format is frozen at Velario 1.0. A reader that does not implement a slot kind MUST still accept the header and simply cannot use that slot.

The word index reported for an unknown recovery word is 0-based.

Default Argon2id parameters: `m_kib = 1048576`, `t = 3`, `p = 4`. Mobile profile: `m_kib = 262144`, `t = 4`, `p = 4`. A creator SHOULD raise `t` until one derivation takes at least one second on the creating machine.

## 8. Entry kinds

| Kind | Byte | On-disk suffix | Stored as |
| --- | --- | --- | --- |
| file | `0x01` | `.v` | file format (section 12) |
| directory | `0x02` | `.vd` | record (section 11) |
| symlink | `0x03` | `.vs` | record (section 11) |
| directory id backup | `0x04` | fixed name `dirid.v` | record (section 11) |

The kind is authenticated (sections 9 and 11); it is never trusted from the suffix alone.

## 9. Directories and names

### 9.1 Directory identifiers and storage paths

Every user directory has a 16-byte identifier: `random(16)` when created, sixteen zero bytes for the root.

```text
h    = HMAC(dir-path key, dir_id)
p    = b32(h[0..20])                 # 32 characters
path = "d/" || p[0..2] || "/" || p[2..32]
```

### 9.2 Name normalisation and validity

A cleartext name is a byte string. If it is valid UTF-8 it is converted to Unicode Normalization Form C; otherwise it is used unchanged. After normalisation a name MUST be 1 to 255 bytes long, MUST NOT contain `0x2F` (`/`) or `0x00`, and MUST NOT be `.` or `..`.

### 9.3 Name encryption

```text
c       = siv_seal(name key, [parent_dir_id, kind_byte], normalised_name)   # 16 + len bytes
encoded = b32(c) || suffix(kind)
```

`parent_dir_id` is the identifier of the directory containing the entry; `kind_byte` is from section 8 (`0x01`, `0x02` or `0x03`).

Decryption: split the suffix (`.vd`, `.vs`, then `.v`), map it to a kind, `b32`-decode the rest, and `siv_open` with the same associated data. A failure means the entry was renamed, moved to another directory, or had its suffix changed; it MUST be reported as an authentication failure.

After a successful `siv_open` the reader MUST check that the result satisfies 9.2 (length, forbidden bytes, not `.` or `..`, and, if valid UTF-8, already in NFC) and MUST report a malformed entry otherwise. Normalisation uses the Unicode version of the implementation's library; names containing code points unassigned in that version are passed through unchanged by NFC.

Because normalisation can lengthen a name, the 255-byte limit applies after normalisation.

Name encryption is deterministic: the same name, parent and kind always yield the same encoded name. This is required for lookups and reveals only equality within a directory, which the directory listing already reveals.

## 10. Long names

If `encoded` (including the suffix) is longer than 200 characters, the entry is stored as a directory:

```text
<b32(SHA-256(encoded))>.vl/        # 52 characters + ".vl"
  name                             # the bytes of `encoded`, nothing else
  data                             # for files and symlinks
  dir                              # for directories
```

The long form MUST be used when, and only when, `encoded` is longer than 200 characters. A reader MUST treat as foreign: a `.vl` directory whose `name` file is missing, longer than 512 bytes, or holds an `encoded` of 200 characters or fewer; a `.vl` directory holding both `data` and `dir`, or neither, or whose member does not match the kind given by the suffix of `encoded` (`data` for `.v` and `.vs`, `dir` for `.vd`).

A reader MUST verify that `SHA-256` of the contents of `name` matches the directory name before using it, and MUST then treat `encoded` exactly as if it had been the on-disk name (including as associated data in section 11). This layer adds no security; it exists for filesystem and cloud name-length limits.

## 11. Records

A record is a small authenticated blob used for directory pointers, symlinks and directory-id backups.

```text
record = "VLR1" || nonce(24) || seal(record key, nonce, aad, payload)
aad    = "velario/v1/record" || kind_byte || parent_dir_id(16) || encoded_name
```

`payload` is at most 4096 bytes, so a record is 44 to 4140 bytes. A reader MUST reject (as malformed) a record outside that range before decrypting, and a record whose first four bytes are not `VLR1`. The payload sizes in the table below are checked after decryption, by the layer that interprets the record; a wrong size is malformed.

| Record | `kind_byte` | `parent_dir_id` | `encoded_name` | `payload` |
| --- | --- | --- | --- | --- |
| directory pointer | `0x02` | containing directory | the entry's encoded name with `.vd` | the child's `dir_id` (exactly 16 bytes) |
| symlink | `0x03` | containing directory | the entry's encoded name with `.vs` | the link target, raw bytes, 1 to 4096 |
| directory id backup | `0x04` | the directory's **own** id | the ASCII string `dirid.v` | the **parent** directory's id (16 bytes; sixteen zero bytes for the root) |

Because type, parent and name are authenticated, a pointer copied elsewhere does not verify: directories cannot be aliased or made into cycles by copying ciphertext, and a file cannot be turned into a symlink by renaming.

Creating a directory: choose `dir_id = random(16)`, create its storage directory, write `dirid.v` inside it, then write the pointer in the parent.

Symlink targets are data. An implementation MUST NOT follow a target that is absolute or that resolves outside the mounted vault.

## 12. File format

```text
offset 0     key record     76 bytes   written once, never rewritten
offset 76    length record  56 bytes   rewritten when length or flags change
offset 132   chunk 0, chunk 1, ...
```

### 12.1 Key record

```text
"VLF1" || nonce(24) || seal(file-wrap key, nonce, "velario/v1/file-key", file_key(32))
```

The key record is written when the file is created and MUST NOT be rewritten afterwards, so that an interrupted write can never destroy the file key. A key record whose first four bytes are not `VLF1` is malformed; one that fails to open is an authentication failure.

### 12.2 Length record

```text
nonce(24) || seal(file_key, nonce, "velario/v1/file-len", u64le(real_len) || u64le(flags))
```

`flags` bit 0 means "executable". Writers MUST set all other bits to zero; readers MUST ignore them. `real_len` MUST NOT exceed 2^63 - 1; a reader MUST treat a larger value as malformed.

### 12.3 Chunks

The padded content (12.4) is split into chunks of 65 536 bytes; the last chunk MAY be shorter but MUST NOT be empty. A file whose padded length is zero has no chunks.

```text
chunk_i = nonce(24) || seal(file_key, nonce, "velario/v1/chunk" || u64be(i), plain_i)
offset(chunk_i) = 132 + i * 65576
```

A reader MUST reject a stored chunk shorter than 41 bytes or longer than 65 576 bytes. Every rewrite of a chunk uses a new nonce.

### 12.4 Padding

```text
padded_len = padme(real_len)   if padding = "padme"
padded_len = real_len          if padding = "none"
```

Bytes from `real_len` to `padded_len` are zero bytes, encrypted like any other content. Padmé (Nikitin et al., "Reducing Metadata Leakage from Encrypted Files and Communication with PURBs", 2019):

```text
padme(L): if L <= 1 return L
          E = floor(log2(L)); S = floor(log2(E)) + 1
          mask = 2^(E - S) - 1
          return (L + mask) AND NOT mask
```

`padme` is defined for `0 <= L <= 2^63 - 1`; its largest result is 2^63, which fits in 64 bits. Implementations MUST reject larger inputs rather than wrap or saturate.

Examples: `padme(0)=0`, `padme(1)=1`, `padme(2)=2`, `padme(1000)=1024`, `padme(65536)=65536`, `padme(1000000)=1015808`, `padme(53687091200)=53687091200`, `padme(53687091201)=54223962112`. The overhead never exceeds 12 %. The scheme is used unmodified.

### 12.5 Sizes

```text
physical_len(padded) = 132 + floor(padded / 65536) * 65576
                           + (padded mod 65536 == 0 ? 0 : padded mod 65536 + 40)
```

Examples: `0 -> 132`, `1 -> 173`, `65536 -> 65708`, `65537 -> 65749`, `131072 -> 131284`.

The inverse MUST reject physical lengths below 132 and lengths that imply an empty trailing chunk (a remainder of 1 to 40 bytes after the last full chunk).

### 12.6 Reading a file

1. Read and open the key record. Failure: the file is unreadable (authentication failure).
2. Read and open the length record. If it fails, report the file as damaged. A dedicated repair operation MAY then expose the content at `padded_len` derived from the physical length; normal reads MUST NOT.
3. Fail if `real_len` exceeds the padded length derived from the physical size.
4. To read a byte range, open only the chunks that cover it and return only bytes below `real_len`. A chunk that fails to open is an error for that range; no partial plaintext of that chunk is returned.

### 12.7 Writing a file

- Create: write key record, length record and chunks to a `.vtmp` file, flush, rename.
- Modify in place: write the affected chunks (new nonces), extend padding if needed, then rewrite the length record.
- Grow (write past the end, or extend): every chunk up to the new padded length MUST be written as a sealed chunk of zero bytes. Filesystem holes are not valid chunks and fail authentication.
- Shrink: rewrite the length record first, then re-seal the new last chunk if it is now partial, then truncate the physical file to `physical_len(new padded length)`.
- An interrupted in-place write can leave the last save incomplete. It cannot make the rest of the file unreadable.

## 13. Vault creation

1. `MK = random(32)`, `vault_id = random(16)`.
2. Build at least one key slot (section 7) and write the header (6.5).
3. Create the root storage directory at `storage_path(zero id)` and write its `dirid.v`.

## 14. Limits on unauthenticated input

These checks happen before any expensive computation or large allocation.

| Item | Limit |
| --- | --- |
| Header file size | at most 1 048 576 bytes |
| Key slots | 1 to 32 |
| Argon2id `m_kib` | 65 536 to 4 194 304 |
| Argon2id `t` | 3 to 64 |
| Argon2id `p` | 1 to 16 |
| `label` | at most 64 Unicode scalar values |
| `extra` | at most 16 entries, keys at most 64 bytes, values at most 2048 bytes |
| Record | 44 to 4140 bytes on disk |
| Stored chunk | 41 to 65 576 bytes |
| Encoded name on disk | at most 255 characters |
| Contents of a long-name `name` file | at most 512 bytes |

## 15. Known limitations

These are deliberate and MUST be stated honestly in user documentation.

1. **Visible metadata.** An observer sees: the number of entries in each storage directory and each entry's kind (from the suffix); the approximate length of each name; file sizes rounded by Padmé (exact sizes if padding is `none`); modification times; and, across versions, which 64 KiB chunks changed.
2. **Rollback.** An adversary with write access can replace a file, or an individual chunk, with an earlier valid version of the same file without detection. A synchronisation tool interrupted mid-upload can produce the same mix of old and new chunks.
3. **Swap, deletion and restoration.** File content is not bound to its name, so two files' contents can be swapped by renaming ciphertext; any entry can be deleted; and a previously deleted entry, or an old version of a directory pointer or symlink, can be put back, all without detection. (Names themselves are bound to their directory and kind.)
4. **Header rollback.** An earlier valid header, with a slot the user has since removed, verifies. Removing a compromised slot therefore requires creating a new vault with a new master key.
5. **Password-guessing cost depends on the slot's parameters.** The "about one second and 1 GiB per guess" figure holds for the default profile on the creating machine. The mobile profile uses 256 MiB, and the minimum a reader accepts is 64 MiB.
6. **Wrong credential versus tampered header** are distinguishable to someone who can submit guesses; this reveals nothing useful about the master key.
7. **No ownership or permissions** are stored except the executable bit. No hard links.
8. **Filesystem limits** apply to ciphertext: for example, FAT32 cannot hold a stored file larger than 4 GiB minus one byte, so the largest cleartext file is somewhat smaller (padding and per-chunk overhead).

## 16. Versioning

`format` identifies this specification. A reader MUST refuse a vault whose `format` or `suite` it does not implement, and MUST NOT attempt partial reads. After Velario 1.0, format 1 is frozen: vaults in format 1 remain readable forever, and any incompatible change takes a new `format` number and a migration tool.

## 17. Test vectors

`crates/velario-format/testdata/v1/vectors.json` holds known-answer tests for every operation in this document, generated by the reference implementation in `tools/refimpl/`, which is written from this document alone. The Rust implementation MUST reproduce every vector byte for byte, except header vectors, which are checked by parsing and authenticating the reference output (6.1). A change to this document that changes any vector is a format change.

## 18. References

- RFC 2104 (HMAC), RFC 4648 (base encodings), RFC 5297 (AES-SIV), RFC 5869 (HKDF), RFC 8439 (ChaCha20-Poly1305), RFC 9106 (Argon2)
- draft-irtf-cfrg-xchacha-03 (XChaCha20-Poly1305)
- BIP-0039 (mnemonic words), SLIP-0039 (Shamir shares), CTAP 2.1 (`hmac-secret`)
- Nikitin, Barman, Lueks, Underwood, Hubaux, Ford: "Reducing Metadata Leakage from Encrypted Files and Communication with PURBs", PoPETs 2019
