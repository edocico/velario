# Verifica delle librerie

Nessuna libreria può essere usata nel codice di Velario senza una riga **approvata** in questa tabella. La verifica si esegue nel Task 1 della tappa 1 e si ripete a ogni aggiornamento di versione.

**Stato attuale: nessuna libreria è ancora stata verificata.** Le righe sotto sono i candidati scelti in fase di progetto.

## Come si verifica una libreria

Per ogni libreria si compilano tutte le colonne, leggendo le fonti e non a memoria:

| Colonna | Cosa scrivere | Dove guardare |
| --- | --- | --- |
| Versione | Versione esatta che verrà fissata | crates.io |
| Ultimo rilascio | Data | crates.io |
| Manutenzione | Numero di manutentori, attività degli ultimi 12 mesi | repository |
| Revisioni indipendenti | Chi, quando, su quale versione, link al rapporto | sito del progetto, rapporti pubblici |
| Avvisi | Avvisi RustSec aperti o passati rilevanti | rustsec.org, `cargo audit` |
| `unsafe` | Presente o no, e dove | `cargo geiger` o lettura del codice |
| Dipendenze | Numero di dipendenze transitive aggiunte | `cargo tree` |
| Licenza | Deve essere tra quelle ammesse | `Cargo.toml` della libreria |
| Verdetto | approvata / sostituita da … / rifiutata, con motivo | |

**Criteri di rifiuto:** avviso RustSec aperto senza correzione; progetto dichiarato non più mantenuto, oppure segnalazioni di sicurezza rimaste senza risposta (un progetto maturo e stabile senza rilasci recenti non è per questo rifiutato); licenza non ammessa; per una primitiva crittografica, assenza di vettori di prova ufficiali superati nel nostro test.

**Se una libreria è rifiutata:** ci si ferma e si chiede a Edo, presentando le alternative trovate e verificate con gli stessi criteri. Non è detto che un'alternativa unica copra tutto: per esempio va verificato, e non dato per scontato, quali tra XChaCha20-Poly1305, AES-SIV e Argon2id siano offerti da `aws-lc-rs`, `ring` o `libsodium`. La scelta si annota in `docs/DECISIONS.md`.

**Licenze ammesse:** MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, Unicode-3.0, Zlib.

## Tappa 1: nucleo crittografico

| Funzione | Candidato | Versione | Ultimo rilascio | Manutenzione | Revisioni indipendenti | Avvisi | `unsafe` | Licenza | Verdetto |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| XChaCha20-Poly1305 | `chacha20poly1305` (RustCrypto) | da verificare | | | NCC Group, febbraio 2020, su AES-GCM e ChaCha20-Poly1305 di RustCrypto ([rapporto](https://www.nccgroup.com/research/public-report-rustcrypto-aesgcm-and-chacha20pluspoly1305-implementation-review/)); da verificare a quale versione si applica | | | | da verificare |
| AES-256-SIV | `aes-siv` (RustCrypto) | da verificare | | | da cercare | | | | da verificare |
| Argon2id | `argon2` (RustCrypto) | da verificare | | | da cercare | | | | da verificare |
| HKDF-SHA-256 | `hkdf` (RustCrypto) | da verificare | | | da cercare | | | | da verificare |
| HMAC-SHA-256 | `hmac` (RustCrypto) | da verificare | | | da cercare | | | | da verificare |
| SHA-256 | `sha2` (RustCrypto) | da verificare | | | da cercare | | | | da verificare |
| Confronto a tempo costante | `subtle` | da verificare | | | da cercare | | | | da verificare |
| Azzeramento della memoria | `zeroize` | da verificare | | | da cercare | | | | da verificare |
| Interfaccia del generatore casuale | `rand_core` | da verificare | | | | | | | da verificare |
| Generatore del sistema operativo | `getrandom` | da verificare | | | | | | | da verificare |
| Normalizzazione Unicode | `unicode-normalization` | da verificare | | | | | | | da verificare |
| JSON | `serde`, `serde_json` | da verificare | | | | | | | da verificare |
| Base64 | `base64` | da verificare | | | | | | | da verificare |
| Base32 | `data-encoding` | da verificare | | | | | | | da verificare |
| Test di proprietà (solo test) | `proptest` | da verificare | | | | | | | da verificare |
| Fuzzing (solo test) | `libfuzzer-sys` tramite `cargo-fuzz` | da verificare | | | | | | | da verificare |

## Riferimento Python (solo per i vettori di prova)

| Funzione | Candidato | Versione | Verdetto |
| --- | --- | --- | --- |
| XChaCha20-Poly1305, AES-SIV, HKDF, HMAC, SHA-256 | `pycryptodome` | da verificare | da verificare |
| Argon2id | `argon2-cffi` | da verificare | da verificare |

Il riferimento deve usare librerie **diverse** da quelle del codice Rust: è ciò che rende significativo il confronto.

## Tappe successive (candidati, da verificare nel piano della tappa)

| Tappa | Funzione | Candidati |
| --- | --- | --- |
| 2 | FUSE su Linux | `fuser` (dichiara macOS non collaudato: [README](https://docs.rs/crate/fuser/0.18.0/source/README.md)) |
| 2 | Memoria bloccata, limiti di processo | `rustix` o `libc`, `secrecy`, `memsec` |
| 2 | Riga di comando | `clap`, `rpassword` |
| 3 | Disco virtuale su macOS | libfuse3 di macFUSE con backend FSKit; FUSE-T |
| 4 | Interfaccia grafica | Slint, iced |
| 4 | Icona nella barra di sistema | `tray-icon`, `ksni` |
| 5 | SLIP-39 | da cercare; in assenza di libreria matura, implementazione da specifica con i vettori ufficiali e revisione dedicata, previa approvazione di Edo |
| 5 | FIDO2 `hmac-secret` | `ctap-hid-fido2`, `authenticator` |
| 5 | Portachiavi di sistema | `keyring`, `security-framework`, `secret-service` |
| 6 | Formato age | `age` (progetto rage) |
| 6 | Codici QR | `qrcode` |

## Storico

| Data | Libreria | Da | A | Motivo | Chi ha verificato |
| --- | --- | --- | --- | --- | --- |
| | | | | | |
