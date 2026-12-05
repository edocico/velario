# Velario, tappa 1: formato e nucleo crittografico — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produrre la specifica scritta del formato Velario versione 1 e il crate `velario-format`, che implementa tutta la crittografia del formato come puro calcolo, verificato contro vettori ufficiali, un'implementazione di riferimento indipendente, test di manomissione e fuzzing.

**Architecture:** Un workspace Rust con un solo crate in questa tappa. `velario-format` non tocca disco, rete né sistema operativo: riceve byte e chiavi, restituisce byte. Ogni funzione che genera casualità riceve il generatore come parametro, così i test sono deterministici. Un'implementazione di riferimento in Python, scritta dalla sola specifica, genera i vettori di prova che il crate deve riprodurre byte per byte.

**Tech Stack:** Rust stabile (edizione 2021). Crittografia: famiglia RustCrypto (`chacha20poly1305`, `aes-siv`, `argon2`, `hkdf`, `hmac`, `sha2`), `zeroize`, `rand_core`, `unicode-normalization`, `serde`/`serde_json`, `base64`, `data-encoding`. Test: `proptest`, `cargo-fuzz`. Riferimento: Python 3 con `pycryptodome` e `argon2-cffi`. Le versioni esatte e l'eventuale sostituzione di una libreria si decidono nel Task 1.

**Spec:** `docs/superpowers/specs/2026-12-05-velario-design.md`. Dove questo piano fissa un valore che il documento lascia aperto, vale il piano e il Task 2 verifica che la specifica del formato lo riporti.

**Piani successivi (uno per tappa, non in questo documento):** 0-bis prototipi macOS e interfaccia grafica (richiede un Mac); 2 cassaforte e disco virtuale su Linux, agente, CLI; 3 macOS; 4 finestra e guida integrata; 5 lucchetti avanzati; 6 file singolo age; 7 pacchetti; 8 revisione e 1.0.

## Global Constraints

- Nessuna primitiva crittografica scritta in proprio. Solo le librerie approvate nel Task 1.
- `#![forbid(unsafe_code)]` in `velario-format`.
- Il crate non fa I/O: niente `std::fs`, `std::net`, `std::env`, niente orologio. Nessuna dipendenza che li usi al suo posto.
- Ogni funzione che usa casualità riceve `rng: &mut impl rand_core::CryptoRngCore`. Nel codice di produzione il chiamante passa il generatore del sistema operativo.
- Chiavi e password stanno in tipi che si azzerano alla distruzione e non implementano `Debug`/`Display` con il contenuto.
- Ogni errore di autenticazione restituisce `FormatError::AuthFailed` (o `WrongKey` per i lucchetti) senza restituire alcun dato decifrato.
- Ogni dato letto prima dell'autenticazione è soggetto a limiti espliciti (tabella "Costanti del formato").
- Versione del formato: `1`. Un valore diverso produce `FormatError::UnsupportedVersion`.
- Nessun test dipende dall'orologio, dalla rete o dall'ordine di esecuzione.
- Canale Rust: l'ultima versione stabile al momento del Task 1, scritta per esteso (`x.y.z`) in `rust-toolchain.toml` e annotata in `docs/deps/crate-review.md`.
- Messaggi di commit in inglese, stile Conventional Commits.
- Ogni modifica a `velario-format` è riletta da un agente diverso da quello che l'ha scritta, con la specifica davanti.

## Costanti del formato (versione 1)

Questi valori sono decisioni, già riportate nella specifica in bozza. Il Task 2 verifica la corrispondenza; i Task 3-11 li implementano.

| Nome | Valore |
| --- | --- |
| Suite | `VLR1-XC20P-AES256SIV-HKDFSHA256-ARGON2ID` |
| Chiave principale | 32 byte casuali |
| Identificativo cassaforte (`vault_id`) | 16 byte casuali |
| Derivazione sottochiavi | HKDF-SHA-256, `ikm` = chiave principale, `salt` = `vault_id`, `info` = etichetta ASCII |
| Etichetta chiave intestazione (32 byte) | `velario/v1/header-mac` |
| Etichetta chiave nomi (64 byte) | `velario/v1/name` |
| Etichetta chiave percorsi (32 byte) | `velario/v1/dir-path` |
| Etichetta chiave protezione chiavi file (32 byte) | `velario/v1/file-key-wrap` |
| Etichetta chiave record (32 byte) | `velario/v1/record` |
| AEAD | XChaCha20-Poly1305, nonce 24 byte casuale, sigillo 16 byte |
| Blocco in chiaro | 65 536 byte; l'ultimo può essere più corto, mai vuoto |
| Blocco cifrato | nonce (24) + cifrato + sigillo (16); al massimo 65 576 byte |
| AAD del blocco | `velario/v1/chunk` seguito dall'indice del blocco, u64 big-endian |
| Record chiave del file | 76 byte: `VLF1` (4) + nonce (24) + chiave del file cifrata (32) + sigillo (16); chiave: protezione chiavi file; AAD: `velario/v1/file-key` |
| Record lunghezza | 56 byte: nonce (24) + cifrato (16) + sigillo (16); chiave: chiave del file; AAD: `velario/v1/file-len`; in chiaro: lunghezza reale u64 little-endian, poi indicatori u64 little-endian |
| Indicatori | bit 0 = eseguibile; gli altri bit devono essere 0 in scrittura e sono ignorati in lettura |
| Inizio dei blocchi nel file | byte 132 |
| Mascheramento | Padmé sulla lunghezza reale, definito per lunghezze da 0 a 2^63 − 1 (oltre: errore); il riempimento è fatto di byte zero cifrati come contenuto normale |
| Tipi di voce | file = 1 (`.v`), cartella = 2 (`.vd`), link = 3 (`.vs`), copia identificativo = 4 (`dirid.v`) |
| Cifratura dei nomi | AES-256-SIV (RFC 5297) con chiave nomi; componenti associate, in ordine: identificativo cartella genitore (16 byte), un byte con il tipo |
| Normalizzazione dei nomi | se i byte sono UTF-8 valido, forma NFC; altrimenti byte invariati |
| Nome valido | da 1 a 255 byte dopo la normalizzazione, senza `/` né byte zero, diverso da `.` e `..` |
| Codifica dei nomi | base32 RFC 4648, minuscolo, senza riempimento, più l'estensione del tipo |
| Nome lungo | se nome codificato con estensione supera 200 caratteri: cartella `<base32(SHA-256(nome codificato con estensione))>.vl` (52 caratteri + `.vl`) con dentro `name` (nome codificato completo) e `data` (file, link) o `dir` (puntatore) |
| Identificativo cartella | 16 byte casuali; la radice è 16 byte zero |
| Percorso di una cartella | `b = base32(HMAC-SHA-256(chiave percorsi, identificativo)[0..20])` (32 caratteri); percorso `d/` + `b[0..2]` + `/` + `b[2..32]` |
| Record (puntatore, link, copia identificativo) | `VLR1` (4) + nonce (24) + cifrato + sigillo (16); chiave record; AAD: `velario/v1/record` + byte del tipo + identificativo genitore (16) + nome codificato con estensione (ASCII); contenuto massimo 4 096 byte |
| Contenuto del puntatore `.vd` | identificativo della sottocartella (16 byte) |
| Contenuto del link `.vs` | destinazione, byte grezzi |
| `dirid.v` | record di tipo 4 con genitore = identificativo della cartella stessa, nome = `dirid.v`, contenuto = identificativo della cartella genitore (16 byte; per la radice 16 byte zero) |
| File intestazione | JSON UTF-8: `{"velario":1,"protected":"<base64url senza riempimento>","mac":"<base64url senza riempimento>"}` |
| `mac` | HMAC-SHA-256(chiave intestazione, byte esatti decodificati da `protected`) |
| Documento protetto | JSON: `format` (1), `vault_id`, `suite`, `chunk_size` (65536), `padding` (`padme` o `none`), `slots` |
| Lucchetto | `id` (8 byte), `kind`, `label` (max 64 caratteri), `kdf`, `extra` (mappa stringa-stringa, max 16 voci, chiavi max 64 byte, valori max 2 048 byte), `nonce` (24), `wrapped` (48); binari in base64url senza riempimento, solo forma canonica |
| Rigore del JSON | rifiutati: membri sconosciuti (tranne dentro `extra`), membri mancanti, nomi duplicati, numeri non interi o con esponente, BOM, byte dopo l'oggetto; `extra` è obbligatorio e può essere vuoto |
| Tipi di lucchetto (`kind`) | `password`, `recovery-words`, `recovery-shares`, `emergency-password`, `password-fido2`, `quick-unlock` |
| `kdf` | `{"alg":"argon2id","m_kib":…,"t":…,"p":…,"salt":…}` oppure `{"alg":"hkdf-sha256","salt":…}` oppure `{"alg":"none"}`; `salt` 16 byte |
| Cifratura della chiave principale nel lucchetto | XChaCha20-Poly1305 con la chiave del lucchetto; AAD: `velario/v1/slot` + `vault_id` (16) + `id` (8) |
| Chiave da password | Argon2id versione 0x13, password in UTF-8 NFC, uscita 32 byte |
| Chiave da recupero | HKDF-SHA-256, `ikm` = 32 byte di entropia, `salt` = sale del lucchetto, `info` = `velario/v1/recovery` |
| Chiave da password più chiave hardware | HKDF-SHA-256, `ikm` = uscita Argon2id (32) seguita dal segreto hmac-secret (32), `salt` = sale del lucchetto, `info` = `velario/v1/password-fido2` |
| Parole di recupero | BIP-39, lista inglese, 256 bit di entropia, 24 parole |
| Argon2id predefinito | `m_kib` 1 048 576, `t` 3, `p` 4 |
| Argon2id profilo telefono | `m_kib` 262 144, `t` 4, `p` 4 |
| Limiti Argon2id accettati | `m_kib` da 65 536 a 4 194 304; `t` da 3 a 64; `p` da 1 a 16 |
| Limiti dell'intestazione | file al massimo 1 048 576 byte; da 1 a 32 lucchetti |
| Altri limiti | record da 44 a 4 140 byte; nome codificato su disco al massimo 255 caratteri; contenuto di un file `name` al massimo 512 byte; identificativi dei lucchetti unici nell'intestazione |
| File temporanei | suffisso `.vtmp`, ignorati in lettura |

## Review Focus

Ingressi che il documento di progetto implica e che un utente incontrerà. Ognuno ha il suo test nel task indicato.

1. Nome di file che non è UTF-8 valido (frequente su Linux): deve cifrarsi e decifrarsi identico, byte per byte. Task 9.
2. Stesso nome scritto in forma composta e decomposta (macOS contro Linux): deve dare lo stesso nome cifrato. Task 9.
3. Password con caratteri accentati digitata su due sistemi con forme Unicode diverse: deve aprire lo stesso lucchetto. Task 5.
4. File vuoto e file di lunghezza esattamente multipla di 65 536: nessun blocco vuoto, lunghezze fisiche corrette. Task 8.
5. Intestazione manomessa con parametri Argon2id enormi o migliaia di lucchetti: rifiutata prima di qualsiasi calcolo costoso. Task 7.

## File Structure

```text
Cargo.toml                         workspace
rust-toolchain.toml                canale stabile fissato
deny.toml                          regole cargo-deny
.github/workflows/ci.yml           fmt, clippy, test, deny, audit, fuzz breve
AGENTS.md                          istruzioni per gli agenti
LICENSE-MIT, LICENSE-APACHE
README.md
docs/superpowers/specs/2026-12-05-velario-design.md   copia del documento di progetto
docs/superpowers/plans/2026-12-05-velario-format.md   questo piano
docs/deps/crate-review.md          scheda di verifica delle librerie (candidati presenti)
docs/ROADMAP.md                    tabella di marcia di tutte le tappe
docs/DECISIONS.md                  registro delle decisioni
docs/format/velario-vault-format-v1.md                specifica del formato (bozza presente)
crates/velario-format/
  Cargo.toml
  src/lib.rs        forbid(unsafe_code), moduli, riesportazioni
  src/error.rs      FormatError
  src/secret.rs     Secret<N>
  src/keys.rs       VaultId, SubKeys, derive_subkeys
  src/padme.rs      padme
  src/kdf.rs        Argon2Params, password_kek, recovery_kek, password_fido2_kek
  src/slot.rs       KeySlot, SlotKind, SlotKdf, wrap/unwrap
  src/header.rs     VaultHeader, parse_header, encode_header
  src/file.rs       record chiave, record lunghezza, blocchi, calcolo posizioni
  src/name.rs       cifratura e codifica dei nomi, nomi lunghi
  src/dir.rs        DirId, storage_path, record
  src/recovery.rs   parole BIP-39
  tests/vectors.rs  confronto con i vettori del riferimento
  tests/tamper.rs   inversione di ogni bit
  tests/props.rs    proprietà con proptest
  testdata/v1/vectors.json
  fuzz/             cargo-fuzz: header, key_record, len_record, chunk, name, record
tools/refimpl/velario_ref.py       implementazione di riferimento
tools/refimpl/gen_vectors.py       genera testdata/v1/vectors.json
tools/refimpl/requirements.txt
tools/refimpl/NOTES.md             ambiguità incontrate scrivendo il riferimento
.gitattributes                     fine riga LF per la lista BIP-39
```

---

### Task 1: Workspace, controlli automatici e verifica delle librerie

**Files:**
- Create: `Cargo.toml`, `rust-toolchain.toml`, `deny.toml`, `.github/workflows/ci.yml`, `crates/velario-format/Cargo.toml`, `crates/velario-format/src/lib.rs`
- Modify: `docs/deps/crate-review.md` (esiste con i candidati e le colonne da compilare), `README.md`, `AGENTS.md` (sezione "Stato del progetto")
- Già presenti, da non ricreare: `LICENSE-MIT`, `LICENSE-APACHE`, `.gitignore`, `SECURITY.md`, `CONTRIBUTING.md`, `.github/PULL_REQUEST_TEMPLATE.md`

**Interfaces:**
- Produces: l'elenco delle dipendenze approvate con versione esatta, in `docs/deps/crate-review.md` e in `crates/velario-format/Cargo.toml`. I task successivi usano solo quelle.

- [ ] **Step 1:** Crea il workspace con il crate `velario-format` (licenza `MIT OR Apache-2.0`, `#![forbid(unsafe_code)]`, un test `smoke` che verifica `2 + 2 == 4`).
- [ ] **Step 2:** Leggi `AGENTS.md`, `docs/superpowers/specs/2026-12-05-velario-design.md`, `docs/format/velario-vault-format-v1.md`, `docs/ROADMAP.md` e `docs/DECISIONS.md`, già presenti nel repository.
- [ ] **Step 3:** Per ogni riga della tabella "Tappa 1" e "Riferimento Python" di `docs/deps/crate-review.md` compila tutte le colonne seguendo la sezione "Come si verifica una libreria" dello stesso file: versione corrente su crates.io, data dell'ultimo rilascio, manutenzione, revisioni di sicurezza indipendenti (con link), avvisi RustSec, uso di `unsafe`, dipendenze transitive, licenza, verdetto (approvata, sostituita da, rifiutata). Aggiorna la riga "Stato attuale" in cima al file. Applica i criteri di rifiuto scritti in quel file. Se una primitiva crittografica risulta rifiutata, fermati e chiedi a Edo presentando le alternative trovate: non sostituirla di tua iniziativa.
- [ ] **Step 4:** Aggiungi le dipendenze approvate a `Cargo.toml` con versione esatta (`=x.y.z`) e committa `Cargo.lock`.
- [ ] **Step 5:** Configura `deny.toml`: licenze ammesse MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, Unicode-3.0, Zlib; avvisi di sicurezza come errore; sorgenti solo crates.io.
- [ ] **Step 6:** Scrivi `ci.yml` con i job: `cargo fmt --check`; `cargo clippy --all-targets -- -D warnings`; `cargo test --workspace`; `cargo deny check`; `cargo audit`.
- [ ] **Step 7: Verifica**

Run: `cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test --workspace && cargo deny check && cargo audit`
Expected: tutti i comandi terminano con codice 0; `test smoke ... ok`.

- [ ] **Step 8: Commit** `chore: scaffold workspace, CI and dependency review`

### Task 2: Revisione e chiusura della specifica del formato

La specifica esiste già in bozza (`docs/format/velario-vault-format-v1.md`), scritta in fase di progetto. Questo task la verifica riga per riga prima che qualsiasi codice vi si appoggi.

**Files:**
- Modify: `docs/format/velario-vault-format-v1.md`

**Interfaces:**
- Consumes: tabella "Costanti del formato" di questo piano; sezioni "Formato della cassaforte" e "Chiavi e recupero" del documento di progetto; `docs/DECISIONS.md`.
- Produces: il documento normativo, senza ambiguità. Il Task 12 scrive l'implementazione di riferimento leggendo solo questo file.

- [ ] **Step 1: Confronto con le costanti.** Per ogni riga della tabella "Costanti del formato" trova il punto corrispondente nella specifica e verifica che nome, valore, lunghezza, ordine dei campi, endianness ed etichette coincidano carattere per carattere. Annota ogni differenza in un elenco.
- [ ] **Step 2: Confronto con le fonti.** Apri RFC 5297, RFC 5869, RFC 9106, draft-irtf-cfrg-xchacha, RFC 4648, BIP-0039, SLIP-0039, la specifica CTAP 2.1 per `hmac-secret` e l'articolo su Padmé. Verifica che la specifica usi ogni primitiva come la fonte prescrive (ordine degli argomenti di HKDF, dimensione della chiave di AES-SIV, ordine dei dati associati di SIV, codifica dei bit di BIP-39, formula di Padmé). Annota ogni differenza.
- [ ] **Step 3: Ricalcolo degli esempi.** Ricalcola a mano o con uno script usa e getta gli esempi numerici delle sezioni 12.4 e 12.5 (`padme` e `physical_len`). I valori attesi sono:

```text
padme(0)=0  padme(1)=1  padme(2)=2  padme(1000)=1024
padme(65536)=65536  padme(1000000)=1015808
padme(53687091200)=53687091200  padme(53687091201)=54223962112
physical_len: 0->132  1->173  65536->65708  65537->65749  131072->131284
```

- [ ] **Step 4: Caccia alle ambiguità.** Rileggi ogni sezione chiedendoti: due persone che leggono solo questo testo scriverebbero gli stessi byte? Controlla in particolare: i byte esatti di ogni AAD; cosa succede con nomi che terminano in più suffissi; l'ordine dei controlli in lettura (limiti, autenticazione, uso); i casi limite (file vuoto, lunghezza multipla di 65 536, nome di 255 byte, intestazione con 32 lucchetti); il comportamento con campi JSON duplicati (devono essere rifiutati) e con numeri non interi. Dove il testo lascia una scelta, scrivi la regola.
- [ ] **Step 5: Correzioni.** Applica alla specifica le correzioni degli Step 1-4. Se una correzione cambia una costante di questo piano, fermati e chiedi a Edo: è una modifica del formato.
- [ ] **Step 6: Seconda lettura.** Un agente diverso dall'autore delle correzioni rilegge la specifica con la tabella delle costanti accanto e conferma per iscritto che ogni riga è presente e non contraddetta, e che non trova ambiguità residue. Ogni rilievo si chiude nella specifica.
- [ ] **Step 7:** Aggiorna `docs/DECISIONS.md` con ogni decisione nuova presa in questo task.
- [ ] **Step 8: Commit** `docs: review and finalise vault format v1 specification`

### Task 3: Errori, segreti e sottochiavi

**Files:**
- Create: `crates/velario-format/src/error.rs`, `src/secret.rs`, `src/keys.rs`
- Modify: `crates/velario-format/src/lib.rs`

**Interfaces:**
- Produces:

```rust
pub enum FormatError {
    UnsupportedVersion(u32), UnsupportedSuite, Malformed(&'static str),
    LimitExceeded(&'static str), AuthFailed, WrongKey,
    InvalidName(&'static str), InvalidWord { index: usize }, BadChecksum,
}
pub struct Secret<const N: usize>(/* privato */);
impl<const N: usize> Secret<N> {
    pub fn from_bytes(bytes: [u8; N]) -> Self;
    pub fn random(rng: &mut impl CryptoRngCore) -> Self;
    pub fn expose(&self) -> &[u8; N];
}
/// Segreto di lunghezza variabile (password). Azzerato alla distruzione, senza Clone né Debug del contenuto.
pub struct Password(/* privato */);
impl Password {
    pub fn new(text: String) -> Self;          // prende possesso e azzera alla distruzione
    pub fn expose(&self) -> &str;
}
pub type MasterKey = Secret<32>;
pub type Kek = Secret<32>;
pub type FileKey = Secret<32>;
pub struct VaultId(pub [u8; 16]);
pub struct SubKeys { /* privato */ }
impl SubKeys {
    pub fn header_mac(&self) -> &Secret<32>;
    pub fn name(&self) -> &Secret<64>;
    pub fn dir_path(&self) -> &Secret<32>;
    pub fn file_wrap(&self) -> &Secret<32>;
    pub fn record(&self) -> &Secret<32>;
}
pub fn derive_subkeys(mk: &MasterKey, vault_id: &VaultId) -> SubKeys;
```

- [ ] **Step 1: Scrivi i test che falliscono** in `src/keys.rs` e `src/secret.rs`:
  - `hkdf_rfc5869_case1`: con i valori del caso di prova 1 della RFC 5869 (IKM 22 byte `0x0b`, salt `000102…0c`, info `f0f1…f9`, L=42) l'uscita è `3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865`. Il test chiama la stessa funzione interna di HKDF usata da `derive_subkeys`.
  - `subkeys_are_distinct`: le cinque sottochiavi derivate da una chiave principale di 32 byte `0x01` e `vault_id` di 16 byte `0x02` sono tutte diverse tra loro.
  - `subkeys_depend_on_vault_id`: cambiando un bit di `vault_id` cambiano tutte e cinque.
  - `secret_debug_hides_content`: `format!("{:?}", Secret::<32>::from_bytes([0xAB; 32]))` non contiene `ab` né `AB` né `171`.
  - `password_debug_hides_content`: `format!("{:?}", Password::new("girasole".into()))` non contiene `girasole`.
- [ ] **Step 2:** Run `cargo test -p velario-format -- keys secret` — Expected: FAIL, simboli non definiti.
- [ ] **Step 3:** Implementa i tre moduli. `Secret` e `Password` si azzerano in `Drop` tramite `zeroize`, non implementano `Clone`/`Copy`, e `Debug` stampa solo il nome del tipo.
- [ ] **Step 4:** Run `cargo test -p velario-format -- keys secret` — Expected: PASS, 5 test.
- [ ] **Step 5: Commit** `feat(format): add error type, secret wrapper and subkey derivation`

### Task 4: Padmé

**Files:**
- Create: `crates/velario-format/src/padme.rs`

**Interfaces:**
- Produces: `pub fn padme(len: u64) -> Result<u64, FormatError>` — `LimitExceeded` se `len > 2^63 − 1`.

`pub const MAX_FILE_LEN: u64 = (1 << 63) - 1;` nello stesso modulo.

- [ ] **Step 1: Scrivi i test che falliscono:**
  - `padme_examples`: gli otto esempi di `padme` del Task 2, Step 3.
  - proprietà `padme_never_shrinks`: per ogni `len <= MAX_FILE_LEN`, `padme(len)? >= len`.
  - proprietà `padme_overhead_bounded`: per ogni `2 <= len <= MAX_FILE_LEN`, calcolando in `u128`, `(padme(len)? - len) * 100 <= len * 12`.
  - proprietà `padme_idempotent`: per ogni `len <= 2^62`, `padme(padme(len)?)? == padme(len)?`.
  - `padme_domain`: `padme(MAX_FILE_LEN) == Ok(1 << 63)`; `padme(1 << 63)` e `padme(u64::MAX)` restituiscono `LimitExceeded` senza panico.
- [ ] **Step 2:** Run `cargo test -p velario-format padme` — Expected: FAIL.
- [ ] **Step 3:** Implementa `padme` con lo pseudocodice della sezione 12.4 della specifica. Il controllo del dominio viene prima del calcolo; nel dominio la somma non può traboccare.
- [ ] **Step 4:** Run `cargo test -p velario-format padme` — Expected: PASS, 5 test.
- [ ] **Step 5: Commit** `feat(format): add Padme length padding`

### Task 5: Derivazione delle chiavi dei lucchetti

**Files:**
- Create: `crates/velario-format/src/kdf.rs`

**Interfaces:**
- Consumes: `Secret`, `Kek`, `FormatError` (Task 3).
- Produces:

```rust
pub struct Argon2Params { pub m_kib: u32, pub t: u32, pub p: u32 }
impl Argon2Params {
    pub const DEFAULT: Self; // 1_048_576, 3, 4
    pub const MOBILE: Self;  // 262_144, 4, 4
    pub fn validate(&self) -> Result<(), FormatError>;
}
pub fn password_kek(password: &Password, salt: &[u8; 16], params: &Argon2Params) -> Result<Kek, FormatError>;
pub fn recovery_kek(entropy: &Secret<32>, salt: &[u8; 16]) -> Kek;
pub fn password_fido2_kek(password: &Password, salt: &[u8; 16], params: &Argon2Params,
                          hmac_secret: &Secret<32>) -> Result<Kek, FormatError>;
```

- [ ] **Step 1: Scrivi i test che falliscono:**
  - `argon2id_rfc9106_vector`: il vettore Argon2id della sezione 5.3 della RFC 9106 (password 32 byte `0x01`, salt 16 byte `0x02`, secret 8 byte `0x03`, dati associati 12 byte `0x04`, m=32 KiB, t=3, p=4, uscita 32 byte) dà `0d640df58d78766c08c037a34a8b53c9d01ef0452d75b65eb52520e96b01e659`. Il test usa la libreria direttamente, per provare che la libreria scelta è conforme.
  - `params_limits`: `validate` accetta `DEFAULT`, `MOBILE`, `{65_536,3,1}`, `{4_194_304,64,16}`; rifiuta con `LimitExceeded` `{65_535,3,1}`, `{4_194_305,3,1}`, `{65_536,2,1}`, `{65_536,65,1}`, `{65_536,3,0}`, `{65_536,3,17}`.
  - `password_kek_rejects_bad_params_before_work`: con `{u32::MAX,3,4}` restituisce `LimitExceeded` (se la validazione non venisse prima, la libreria tenterebbe di allocare 4 TiB e il test fallirebbe con un altro errore o per esaurimento di memoria).
  - `password_unicode_forms_agree` (Review Focus 3): con parametri `{65_536,3,1}`, la password `"perché"` scritta con `é` precomposta (U+00E9) e con `e` + accento combinante (U+0065 U+0301) dà la stessa chiave.
  - `recovery_kek_depends_on_salt`: due sali diversi danno chiavi diverse.
  - `fido2_kek_depends_on_both`: cambiare la password oppure `hmac_secret` cambia la chiave.
- [ ] **Step 2:** Run `cargo test -p velario-format kdf` — Expected: FAIL.
- [ ] **Step 3:** Implementa il modulo. `password_kek` chiama `validate` prima di tutto, poi normalizza la password in NFC dentro un buffer che viene azzerato.
- [ ] **Step 4:** Run `cargo test -p velario-format kdf` — Expected: PASS, 6 test.
- [ ] **Step 5: Commit** `feat(format): add key-encryption-key derivation`

### Task 6: Lucchetti

**Files:**
- Create: `crates/velario-format/src/slot.rs`

**Interfaces:**
- Consumes: `MasterKey`, `Kek`, `VaultId`, `Argon2Params`.
- Produces:

```rust
pub enum SlotKind { Password, RecoveryWords, RecoveryShares, EmergencyPassword, PasswordFido2, QuickUnlock }
pub enum SlotKdf { Argon2id { params: Argon2Params, salt: [u8; 16] }, Hkdf { salt: [u8; 16] }, None }
pub struct KeySlot {
    pub id: [u8; 8], pub kind: SlotKind, pub label: String, pub kdf: SlotKdf,
    pub extra: BTreeMap<String, String>, pub nonce: [u8; 24], pub wrapped: [u8; 48],
}
pub fn wrap_master_key(mk: &MasterKey, kek: &Kek, vault_id: &VaultId, slot_id: &[u8; 8],
                       rng: &mut impl CryptoRngCore) -> ([u8; 24], [u8; 48]);
pub fn unwrap_master_key(slot: &KeySlot, kek: &Kek, vault_id: &VaultId) -> Result<MasterKey, FormatError>;
```

- [ ] **Step 1: Scrivi i test che falliscono:**
  - `wrap_unwrap_roundtrip`: la chiave riottenuta è uguale all'originale.
  - `wrong_kek_is_wrong_key`: con un'altra chiave del lucchetto l'errore è `WrongKey`.
  - `slot_bound_to_vault`: stesso lucchetto, `vault_id` diverso: `WrongKey`.
  - `slot_bound_to_id`: cambiando `slot.id` dopo la cifratura: `WrongKey`.
  - `xchacha_draft_vector`: il vettore dell'appendice A.3.1 della bozza `draft-irtf-cfrg-xchacha` per XChaCha20-Poly1305 (testo "Ladies and Gentlemen of the class of '99…", chiave `8081…9f`, nonce `4041…57`, AAD `50515253c0c1c2c3c4c5c6c7`) produce il sigillo `c0875924c1c7987947deafd8780acf49`. Usa la libreria direttamente.
- [ ] **Step 2:** Run `cargo test -p velario-format slot` — Expected: FAIL.
- [ ] **Step 3:** Implementa il modulo con l'AAD della tabella.
- [ ] **Step 4:** Run `cargo test -p velario-format slot` — Expected: PASS, 5 test.
- [ ] **Step 5: Commit** `feat(format): add key slots`

### Task 7: Intestazione della cassaforte

**Files:**
- Create: `crates/velario-format/src/header.rs`

**Interfaces:**
- Consumes: `KeySlot`, `SubKeys`, `VaultId`.
- Produces:

```rust
pub enum Padding { Padme, None }
pub struct VaultHeader { pub vault_id: VaultId, pub padding: Padding, pub slots: Vec<KeySlot> }
pub struct ParsedHeader { pub header: VaultHeader, /* byte protetti e mac, privati */ }
pub fn parse_header(bytes: &[u8]) -> Result<ParsedHeader, FormatError>; // non autenticato, applica i limiti
impl ParsedHeader { pub fn verify(&self, subkeys: &SubKeys) -> Result<(), FormatError>; }
pub fn encode_header(header: &VaultHeader, subkeys: &SubKeys) -> Result<Vec<u8>, FormatError>;
```

- [ ] **Step 1: Scrivi i test che falliscono:**
  - `encode_parse_verify_roundtrip`: un'intestazione con due lucchetti (uno `Password` con Argon2id, uno `RecoveryWords` con HKDF) si codifica, si rilegge uguale e `verify` riesce.
  - `verify_detects_protected_change`: decodifica `protected`, cambia `"padme"` in `"none"`, ricodifica: `parse_header` riesce, `verify` dà `AuthFailed`.
  - `verify_detects_mac_change`: un bit del `mac` invertito: `AuthFailed`.
  - `rejects_other_version`: `"velario":2` oppure `"format":2`: `UnsupportedVersion(2)`.
  - `rejects_other_suite`: `UnsupportedSuite`.
  - `rejects_wrong_chunk_size`: `chunk_size` 4096: `Malformed`.
  - `rejects_oversized_file` (Review Focus 5): ingresso di 1 048 577 byte: `LimitExceeded`, senza interpretare il JSON.
  - `rejects_too_many_slots` (Review Focus 5): 33 lucchetti: `LimitExceeded`; zero lucchetti: `Malformed`.
  - `rejects_argon_out_of_range` (Review Focus 5): `m_kib` 8 388 608: `LimitExceeded`.
  - `rejects_bad_lengths`: `nonce` di 23 byte, `wrapped` di 47 byte, `salt` di 15 byte, `id` di 7 byte, `label` di 65 caratteri, `extra` con 17 voci, chiave di `extra` di 65 byte, valore di `extra` di 2 049 byte: ognuno `Malformed` o `LimitExceeded`.
  - `rejects_unknown_fields`: un membro sconosciuto nel documento esterno, nel documento protetto, in un lucchetto o in `kdf`: `Malformed`.
  - `rejects_missing_fields`: togliendo a turno ciascun membro obbligatorio (compreso `extra`): `Malformed`.
  - `rejects_duplicate_keys`: `{"velario":1,"velario":1,…}` e un `kind` ripetuto in un lucchetto: `Malformed`.
  - `rejects_non_integer_numbers`: `"format":1.0`, `"format":1e0`, `"t":3.0`, `"m_kib":-1`: `Malformed`.
  - `rejects_bom_and_trailing_bytes`: BOM iniziale, oppure `}` seguito da `x`: `Malformed`; spazi e a capo prima e dopo sono accettati.
  - `rejects_noncanonical_base64`: `mac` con i bit finali non a zero, con `=` di riempimento, con `+` o `/`: `Malformed`.
  - `preserves_unknown_extra_keys`: una chiave sconosciuta dentro `extra` sopravvive a lettura e riscrittura.
  - `rejects_duplicate_slot_ids`: due lucchetti con lo stesso `id`: `Malformed`.
  - `garbage_never_panics`: `parse_header` su `b""`, `b"{"`, `b"null"`, 1 000 byte casuali restituisce `Err`.
- [ ] **Step 2:** Run `cargo test -p velario-format header` — Expected: FAIL.
- [ ] **Step 3:** Implementa il modulo. `parse_header` controlla la dimensione prima di chiamare il parser JSON. Il rigore del JSON (duplicati, numeri, membri sconosciuti) va ottenuto esplicitamente: i parser comuni accettano i duplicati tenendo l'ultimo valore, quindi serve un visitatore o un controllo dedicato. `encode_header` rifiuta intestazioni che `parse_header` rifiuterebbe.
- [ ] **Step 4:** Run `cargo test -p velario-format header` — Expected: PASS, 19 test.
- [ ] **Step 5: Commit** `feat(format): add vault header encoding and authentication`

### Task 8: Formato dei file

**Files:**
- Create: `crates/velario-format/src/file.rs`

**Interfaces:**
- Consumes: `FileKey`, `SubKeys`, `padme`.
- Produces:

```rust
pub const CHUNK_PLAIN: usize = 65_536;
pub const CHUNK_OVERHEAD: usize = 40;
pub const KEY_RECORD_LEN: usize = 76;
pub const LEN_RECORD_LEN: usize = 56;
pub const DATA_OFFSET: u64 = 132;
pub const FLAG_EXECUTABLE: u64 = 1;
pub struct FileMeta { pub len: u64, pub flags: u64 }
pub fn seal_key_record(file_key: &FileKey, subkeys: &SubKeys, rng: &mut impl CryptoRngCore) -> [u8; 76];
pub fn open_key_record(record: &[u8; 76], subkeys: &SubKeys) -> Result<FileKey, FormatError>;
pub fn seal_len_record(meta: &FileMeta, file_key: &FileKey, rng: &mut impl CryptoRngCore) -> [u8; 56];
pub fn open_len_record(record: &[u8; 56], file_key: &FileKey) -> Result<FileMeta, FormatError>;
pub fn seal_chunk(plain: &[u8], index: u64, file_key: &FileKey, rng: &mut impl CryptoRngCore) -> Result<Vec<u8>, FormatError>;
pub fn open_chunk(cipher: &[u8], index: u64, file_key: &FileKey) -> Result<Vec<u8>, FormatError>;
pub fn chunk_offset(index: u64) -> u64;                 // DATA_OFFSET + index * 65_576
pub fn physical_len(padded_len: u64) -> u64;            // lunghezza del file cifrato
pub fn padded_len_from_physical(physical: u64) -> Result<u64, FormatError>;
```

- [ ] **Step 1: Scrivi i test che falliscono:**
  - `key_record_roundtrip` e `len_record_roundtrip` (con `len` 123 456 e `FLAG_EXECUTABLE`).
  - `key_record_bad_magic`: primi 4 byte diversi da `VLF1`: `Malformed`.
  - `key_record_other_vault`: aperto con le sottochiavi di un'altra cassaforte: `AuthFailed`.
  - `len_record_other_file`: aperto con la chiave di un altro file: `AuthFailed`.
  - `chunk_roundtrip_sizes`: per lunghezze 1, 100, 65 535, 65 536 il blocco cifrato misura lunghezza + 40 e si riapre uguale.
  - `chunk_rejects_empty_and_oversize`: `seal_chunk` con 0 byte o 65 537 byte: `Malformed`; `open_chunk` con meno di 41 byte o più di 65 576: `Malformed`.
  - `chunk_bound_to_index`: cifrato con indice 0, aperto con indice 1: `AuthFailed`.
  - `chunk_bound_to_file`: aperto con la chiave di un altro file: `AuthFailed`.
  - `physical_len_values` (Review Focus 4): `physical_len(0) == 132`; `physical_len(1) == 173`; `physical_len(65_536) == 132 + 65_576`; `physical_len(65_537) == 132 + 65_576 + 41`; `physical_len(131_072) == 132 + 2 * 65_576`.
  - proprietà `physical_padded_inverse`: per ogni `n` fino a 2^40, `padded_len_from_physical(physical_len(n)) == Ok(n)`.
  - `padded_len_rejects_impossible`: `padded_len_from_physical` con 131, con `132 + 40`, con `132 + 65_576 + 40`: `Malformed` (un blocco non può essere vuoto).
  - `fresh_nonce_each_seal`: due chiamate a `seal_chunk` con lo stesso contenuto e un generatore reale danno uscite diverse.
- [ ] **Step 2:** Run `cargo test -p velario-format file` — Expected: FAIL.
- [ ] **Step 3:** Implementa il modulo secondo la tabella delle costanti.
- [ ] **Step 4:** Run `cargo test -p velario-format file` — Expected: PASS, 13 test.
- [ ] **Step 5: Commit** `feat(format): add file key record, length record and chunks`

### Task 9: Nomi

**Files:**
- Create: `crates/velario-format/src/name.rs`
- Create (tipo usato qui, completato nel Task 10): `crates/velario-format/src/dir.rs` con il solo `DirId`

**Interfaces:**
- Consumes: `SubKeys`.
- Produces:

```rust
pub struct DirId(pub [u8; 16]);           // in dir.rs
impl DirId { pub const ROOT: DirId; pub fn random(rng: &mut impl CryptoRngCore) -> DirId; }
pub enum EntryKind { File = 1, Dir = 2, Symlink = 3 }
pub fn normalize_name(raw: &[u8]) -> Vec<u8>;
pub fn encrypt_name(name: &[u8], parent: &DirId, kind: EntryKind, subkeys: &SubKeys) -> Result<String, FormatError>;
pub fn decrypt_name(encoded: &str, parent: &DirId, subkeys: &SubKeys) -> Result<(Vec<u8>, EntryKind), FormatError>;
pub const LONG_NAME_THRESHOLD: usize = 200;
pub fn is_long(encoded: &str) -> bool;
pub fn long_dir_name(encoded: &str) -> String; // 52 caratteri base32 + ".vl"
```

`encrypt_name` normalizza da sé e restituisce il nome codificato con estensione. `decrypt_name` ricava il tipo dall'estensione e lo autentica.

- [ ] **Step 1: Scrivi i test che falliscono:**
  - `aes_siv_rfc5297_a1`: il vettore A.1 della RFC 5297 (chiave `fffefdfc…f0f0f1…ff`, AD `101112…27`, testo `112233…ee`) dà `85632d07c6e8f37f950acd320a2ecc9340c02b9690c4dc04daef7f6afe5c`. Verifica la conformità della libreria; usa la variante a 256 bit di chiave totale solo per questo test. La variante usata dal formato (chiave da 64 byte, due componenti associate) è coperta dai vettori del Task 12.
  - `name_roundtrip`: `relazione finale.docx` come file sotto la radice torna uguale con tipo `File`.
  - `output_alphabet`: il nome codificato contiene solo `a-z`, `2-7` e un'estensione tra `.v`, `.vd`, `.vs`.
  - `deterministic_within_dir`: stesso nome, stessa cartella, stesso tipo: stessa uscita.
  - `differs_across_dirs`: stesso nome in due cartelle: uscite diverse.
  - `bound_to_parent`: decifrato con un altro genitore: `AuthFailed`.
  - `bound_to_kind`: cifrato come `File`, estensione cambiata a mano da `.v` a `.vs`: `AuthFailed`.
  - `nfc_and_nfd_agree` (Review Focus 2): `città` in forma composta e decomposta danno lo stesso nome codificato.
  - `non_utf8_roundtrip` (Review Focus 1): i byte `[0x66, 0xFF, 0xFE, 0x2E, 0x74, 0x78, 0x74]` tornano identici.
  - `invalid_names`: vuoto, `.`, `..`, con `/`, con byte zero, di 256 byte: `InvalidName`.
  - `max_name_ok`: un nome di 255 byte si cifra, `is_long` è vero, `long_dir_name` restituisce 55 caratteri che terminano in `.vl`.
  - `short_name_not_long`: un nome di 20 byte dà `is_long == false`.
  - `decrypt_garbage`: stringhe vuote, senza estensione, con caratteri fuori alfabeto, in maiuscolo, con bit finali non a zero, che decodificano in meno di 17 byte: `Malformed`.
  - `rejects_decrypted_invalid_name`: un testo cifrato costruito nel test (chiamando la primitiva SIV direttamente) il cui contenuto è `a/b`, oppure `..`, oppure una stringa UTF-8 non in NFC: `decrypt_name` restituisce `Malformed`.
- [ ] **Step 2:** Run `cargo test -p velario-format name` — Expected: FAIL.
- [ ] **Step 3:** Implementa il modulo secondo la tabella.
- [ ] **Step 4:** Run `cargo test -p velario-format name` — Expected: PASS, 14 test.
- [ ] **Step 5: Commit** `feat(format): add name encryption and encoding`

### Task 10: Cartelle e record

**Files:**
- Modify: `crates/velario-format/src/dir.rs`

**Interfaces:**
- Consumes: `DirId`, `SubKeys`.
- Produces:

```rust
pub fn storage_path(id: &DirId, subkeys: &SubKeys) -> String; // "d/xx/" + 30 caratteri
pub enum RecordKind { DirPointer = 2, Symlink = 3, DirIdBackup = 4 }
pub const RECORD_MAX_PAYLOAD: usize = 4096;
pub const DIRID_FILE_NAME: &str = "dirid.v";
pub fn seal_record(kind: RecordKind, parent: &DirId, encoded_name: &str, payload: &[u8],
                   subkeys: &SubKeys, rng: &mut impl CryptoRngCore) -> Result<Vec<u8>, FormatError>;
pub fn open_record(kind: RecordKind, parent: &DirId, encoded_name: &str, bytes: &[u8],
                   subkeys: &SubKeys) -> Result<Vec<u8>, FormatError>;
```

- [ ] **Step 1: Scrivi i test che falliscono:**
  - `storage_path_shape`: l'uscita corrisponde a `^d/[a-z2-7]{2}/[a-z2-7]{30}$`.
  - `storage_path_deterministic_and_distinct`: stesso identificativo, stessa uscita; identificativi diversi o casseforti diverse, uscite diverse.
  - `hmac_rfc4231_case2`: HMAC-SHA-256 con chiave `Jefe` e dato `what do ya want for nothing?` dà `5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843`.
  - `record_roundtrip`: un puntatore con contenuto di 16 byte torna uguale.
  - `record_bad_magic`: `Malformed`.
  - `record_too_short`: 43 byte: `Malformed`, prima di decifrare.
  - `record_bound_to_kind`: sigillato come `DirPointer`, aperto come `Symlink`: `AuthFailed`.
  - `record_bound_to_parent`: aperto con un altro genitore: `AuthFailed`.
  - `record_bound_to_name`: aperto con un altro nome codificato: `AuthFailed`.
  - `record_payload_limit`: 4 097 byte in `seal_record`: `LimitExceeded`; `open_record` con più di 4 096 + 44 byte: `LimitExceeded` prima di decifrare.
  - `symlink_target_bytes_preserved`: una destinazione con byte non UTF-8 torna identica.
- [ ] **Step 2:** Run `cargo test -p velario-format dir` — Expected: FAIL.
- [ ] **Step 3:** Implementa il modulo secondo la tabella.
- [ ] **Step 4:** Run `cargo test -p velario-format dir` — Expected: PASS, 11 test.
- [ ] **Step 5: Commit** `feat(format): add directory paths and authenticated records`

### Task 11: Parole di recupero

**Files:**
- Create: `crates/velario-format/src/recovery.rs`, `crates/velario-format/src/bip39_english.txt` (lista ufficiale, 2 048 parole, fine riga LF), `.gitattributes` con la riga `crates/velario-format/src/bip39_english.txt text eol=lf`

**Interfaces:**
- Consumes: `Secret<32>`, `FormatError`.
- Produces:

```rust
pub fn entropy_to_words(entropy: &Secret<32>) -> [&'static str; 24];
pub fn words_to_entropy(words: &[&str]) -> Result<Secret<32>, FormatError>;
```

La lista è inclusa nel crate; se nel Task 1 è stata approvata una libreria BIP-39, la si usa al posto della lista locale mantenendo le stesse firme.

- [ ] **Step 1: Scrivi i test che falliscono:**
  - `wordlist_integrity`: 2 048 parole, prima `abandon`, ultima `zoo`, SHA-256 del file uguale a `2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda`.
  - `bip39_vector_zero`: entropia di 32 byte zero dà 23 volte `abandon` seguita da `art`.
  - `bip39_vector_ff`: entropia di 32 byte `0xff` dà 23 volte `zoo` seguita da `vote`.
  - `bip39_vector_7f`: entropia di 32 byte `0x7f` dà `legal winner thank year wave sausage worth useful legal winner thank year wave sausage worth useful legal winner thank year wave sausage worth title`.
  - proprietà `words_roundtrip`: per ogni entropia, `words_to_entropy(entropy_to_words(e)) == e`.
  - `wrong_count`: 23 o 25 parole: `Malformed`.
  - `unknown_word`: una parola fuori lista come sesta parola: `InvalidWord { index: 5 }` (l'indice parte da 0).
  - `bad_checksum`: 24 volte `abandon` (la ventiquattresima corretta sarebbe `art`): `BadChecksum`.
  - `tolerates_case_and_spaces`: parole in maiuscolo o con spazi attorno sono accettate.
- [ ] **Step 2:** Run `cargo test -p velario-format recovery` — Expected: FAIL.
- [ ] **Step 3:** Implementa il modulo.
- [ ] **Step 4:** Run `cargo test -p velario-format recovery` — Expected: PASS, 9 test.
- [ ] **Step 5: Commit** `feat(format): add BIP-39 recovery words`

### Task 12a: Implementazione di riferimento e vettori di prova

Questo task è assegnato a un agente che **non ha visto il codice Rust** e riceve solo `docs/format/velario-vault-format-v1.md` e questo task. Non deve aprire `crates/`.

**Files:**
- Create: `tools/refimpl/velario_ref.py`, `tools/refimpl/gen_vectors.py`, `tools/refimpl/requirements.txt`, `crates/velario-format/testdata/v1/vectors.json`

**Interfaces:**
- Consumes: la specifica del formato.
- Produces: `vectors.json`, un oggetto con le chiavi `subkeys`, `padme`, `password_kek`, `recovery_kek`, `fido2_kek`, `slot`, `header`, `key_record`, `len_record`, `chunk`, `name`, `storage_path`, `record`, `words`. Ogni voce è una lista di casi; ogni caso è un oggetto con `inputs` (campi con il nome usato nella specifica, binari in esadecimale), `nonce` dove serve casualità, e `output` in esadecimale. Per `header` ogni caso contiene `master_key`, il file intestazione completo come stringa, e i campi attesi dopo la lettura.
- Comando unico: `python3 tools/refimpl/gen_vectors.py --out crates/velario-format/testdata/v1/vectors.json` scrive il file; `python3 tools/refimpl/gen_vectors.py --check crates/velario-format/testdata/v1/vectors.json` termina con codice 0 se il file è identico a quello che genererebbe.

- [ ] **Step 1:** Scrivi `velario_ref.py` dalla sola specifica, con `pycryptodome` (XChaCha20-Poly1305, AES-SIV, HKDF, HMAC, SHA-256) e `argon2-cffi`, nelle versioni approvate in `docs/deps/crate-review.md`. Una funzione per ogni operazione del formato.
- [ ] **Step 2:** Scrivi `gen_vectors.py`: almeno 5 casi per chiave, con chiavi e nonce fissi scritti nel file. Per `password_kek` usa parametri `{65_536, 3, 1}` per tenere i test rapidi. Includi tra i casi: nome non UTF-8, nome in forma decomposta, nome di 255 byte, file vuoto, blocco da 65 536 byte, blocco da 1 byte, intestazione con tutti e sei i tipi di lucchetto, intestazione con 32 lucchetti.
- [ ] **Step 3:** Run il comando con `--out`, poi con `--check` — Expected: file JSON valido con le 14 chiavi; `--check` termina con codice 0.
- [ ] **Step 4:** Annota in un file `tools/refimpl/NOTES.md` ogni punto in cui la specifica ti ha costretto a una scelta non scritta. Ogni voce è un'ambiguità da chiudere nella specifica prima del Task 12b.
- [ ] **Step 5: Commit** `test(format): add independent Python reference implementation and vectors`

### Task 12b: Confronto del crate con i vettori

Assegnato a un agente diverso da quello del Task 12a.

**Files:**
- Create: `crates/velario-format/tests/vectors.rs`
- Modify: `.github/workflows/ci.yml`, `docs/format/velario-vault-format-v1.md` (solo per chiudere le ambiguità annotate in `tools/refimpl/NOTES.md`)

**Interfaces:**
- Consumes: tutte le funzioni pubbliche dei Task 3-11; `vectors.json` del Task 12a.

- [ ] **Step 1:** Per ogni voce di `tools/refimpl/NOTES.md` aggiungi alla specifica la regola mancante. Se la regola cambia una costante o un comportamento già implementato, fermati e chiedi a Edo.
- [ ] **Step 2:** Scrivi `tests/vectors.rs`: un test per chiave. Per ogni caso chiama la funzione Rust con un generatore che restituisce il nonce del caso e confronta l'uscita byte per byte; per i casi di decifratura, decifra l'uscita del riferimento e confronta con l'ingresso. Eccezione: i casi `header` non si confrontano byte per byte (la serializzazione JSON non è canonica): il test legge l'intestazione prodotta dal riferimento con `parse_header`, la autentica con `verify` usando la `master_key` del caso e confronta i campi; poi codifica con `encode_header`, rilegge e verifica di nuovo.
- [ ] **Step 3:** Run `cargo test -p velario-format --test vectors` — Expected: PASS, 14 test. Se un test fallisce, la discrepanza si risolve leggendo la specifica: si corregge la parte che non la rispetta, oppure la specifica se è ambigua. Ogni correzione della specifica è annotata nel commit e in `docs/DECISIONS.md`.
- [ ] **Step 4:** Aggiungi a `ci.yml` un job che esegue `gen_vectors.py --check`.
- [ ] **Step 5: Commit** `test(format): check the crate against the reference vectors`

### Task 13: Test di manomissione e di proprietà

**Files:**
- Create: `crates/velario-format/tests/tamper.rs`, `crates/velario-format/tests/props.rs`

**Interfaces:**
- Consumes: tutte le funzioni pubbliche.

- [ ] **Step 1: Scrivi `tamper.rs`:** per ciascuno di questi oggetti, costruiscine uno valido, poi per **ogni bit** invertilo e verifica che l'apertura restituisca `Err`: record chiave (76 byte), record lunghezza (56 byte), blocco di 1 000 byte, record puntatore, nome codificato (qui si sostituisce ogni carattere con ogni altro carattere dell'alfabeto), lucchetto (`nonce` e `wrapped`), intestazione (ogni bit dei byte decodificati di `protected` e di `mac`, ricodificati in base64url canonico, verificata con `parse_header` seguito da `verify`: almeno uno dei due deve fallire). Un test per oggetto: 7 test.
- [ ] **Step 2: Scrivi `props.rs`** con proptest:
  - `chunk_roundtrip_any`: contenuto casuale da 1 a 65 536 byte, indice casuale.
  - `name_roundtrip_any`: byte casuali da 1 a 255 (anche non UTF-8), senza `/` né zero, genitore e tipo casuali. Se `normalize_name` dell'ingresso supera 255 byte ci si aspetta `InvalidName`; altrimenti il risultato decifrato è uguale a `normalize_name` dell'ingresso.
  - `record_roundtrip_any`: contenuto da 0 a 4 096 byte (i vincoli di dimensione per tipo si applicano nello strato superiore, non in `seal_record`/`open_record`).
  - `header_roundtrip_any`: da 1 a 32 lucchetti casuali validi.
  - `truncated_inputs_error`: qualsiasi prefisso proprio di un blocco, record o intestazione validi restituisce `Err`, mai panico.
- [ ] **Step 3:** Run `cargo test -p velario-format --test tamper --test props` — Expected: PASS, 12 test. Ogni fallimento è un difetto del crate, da correggere nel modulo responsabile con un test mirato aggiunto al suo task.
- [ ] **Step 4: Commit** `test(format): add bit-flip tamper tests and property tests`

### Task 14: Fuzzing

**Files:**
- Create: `crates/velario-format/fuzz/Cargo.toml`, `fuzz/fuzz_targets/{header,key_record,len_record,chunk,name,record}.rs`
- Modify: `.github/workflows/ci.yml`

**Interfaces:**
- Consumes: `parse_header`, `open_key_record`, `open_len_record`, `open_chunk`, `decrypt_name`, `open_record`.

- [ ] **Step 1:** Crea i sei bersagli. Ognuno passa i byte del fuzzer alla funzione corrispondente con chiavi fisse e verifica due cose: nessun panico; se il risultato è `Ok`, i byte non possono provenire dal fuzzer, quindi il bersaglio va in panico con il messaggio `forgery`. Il bersaglio `header` chiama anche `verify`, ed è `verify` che non deve mai riuscire. Il corpus iniziale non deve contenere dati validi cifrati con le chiavi fisse dei bersagli, altrimenti `forgery` scatterebbe a torto.
- [ ] **Step 2:** Run `cargo +nightly fuzz run header -- -max_total_time=60` e lo stesso per gli altri cinque — Expected: nessun crash, nessun `forgery`.
- [ ] **Step 3:** Aggiungi a `ci.yml` un job che esegue ogni bersaglio per 60 secondi a ogni proposta di modifica, e un job settimanale da 30 minuti per bersaglio.
- [ ] **Step 4:** Aggiorna `README.md` con: scopo del crate, come eseguire test, vettori e fuzzing, e l'avviso "anteprima non ancora sottoposta a revisione indipendente".
- [ ] **Step 5: Commit** `test(format): add fuzz targets and CI fuzzing`

---

## Criterio di chiusura della tappa

- `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test --workspace`, `cargo deny check`, `cargo audit` passano.
- I 14 test dei vettori passano contro il riferimento Python, e `tools/refimpl/NOTES.md` non ha voci aperte.
- I sei bersagli di fuzzing girano 30 minuti ciascuno senza crash.
- La specifica e il codice sono stati riletti da un agente che non li ha scritti, senza rilievi aperti.

## Valori da ricontrollare alla fonte durante l'esecuzione

I vettori ufficiali citati nei Task 3, 5, 6, 9, 10 e 11 e l'impronta della lista BIP-39 sono stati confrontati con le fonti da un revisore il 2026-12-05 e risultano corretti (le cinque RFC tramite uno strumento che riassume la pagina, la lista BIP-39 scaricata e ricalcolata). Chi esegue il task li confronta comunque con il documento originale (RFC 5869, RFC 9106, draft-irtf-cfrg-xchacha, RFC 5297, RFC 4231, repository BIP-39) prima di scrivere il test. Se un valore qui differisce dalla fonte, vale la fonte e lo si annota nel commit.
