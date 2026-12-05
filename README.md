# Velario

Velario cifra i file su macOS e Linux. I file stanno in una **cassaforte**: una cartella di file cifrati che, una volta sbloccata con la password, compare come un disco. Gratuita e a codice aperto.

> **Stato: fase di documentazione. Non esiste ancora codice.** Velario non è stata sottoposta a revisione di sicurezza indipendente. Non affidarle l'unica copia dei tuoi file.

## Documenti

| Documento | A cosa serve | Per chi |
| --- | --- | --- |
| [Documento di progetto](docs/superpowers/specs/2026-12-05-velario-design.md) | Cosa deve fare Velario e perché: obiettivi, architettura, formato, chiavi, interfacce, bozzetti delle schermate | Tutti |
| [Da cosa protegge, in parole semplici](docs/threat-model.it.md) | Situazioni concrete: quando i file sono al sicuro e quando no | Utenti |
| [Guida per l'utente](docs/guide/guida-utente.it.md) | Il "foglio di istruzioni" che l'app mostrerà (prima stesura) | Utenti |
| [Specifica del formato, versione 1](docs/format/velario-vault-format-v1.md) | Ogni byte della cassaforte, normativa (bozza, in inglese) | Sviluppatori, revisori |
| [Tabella di marcia](docs/ROADMAP.md) | Le tappe, cosa produce ciascuna, come si chiude | Tutti |
| [Registro delle decisioni](docs/DECISIONS.md) | Cosa è stato deciso, da chi, perché; questioni aperte | Tutti |
| [Piano della tappa 1](docs/superpowers/plans/2026-12-05-velario-format.md) | Formato e nucleo crittografico, in 15 task | Sviluppatori |
| [Verifica delle librerie](docs/deps/crate-review.md) | Le sole librerie ammesse e come si approvano | Sviluppatori |
| [Prove manuali](docs/testing/manual-test-checklist.md) | Lista delle prove su hardware reale | Chi collauda |
| [AGENTS.md](AGENTS.md) | Regole vincolanti per chi scrive il codice | Agenti e sviluppatori |
| [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) | Come contribuire e come segnalare una vulnerabilità | Tutti |

## In breve

- **Piattaforme:** macOS (versioni ancora aggiornate da Apple) e Linux (kernel 5.4 o successivo).
- **Come si usa:** sblocchi la cassaforte e ci lavori come con una chiavetta; quando la blocchi, o da sola dopo un po', torna illeggibile.
- **Dove può stare:** disco interno, dischi esterni, chiavette, cartelle del cloud, più computer.
- **Cosa nasconde:** contenuti, nomi dei file, struttura delle cartelle, dimensioni esatte.
- **Recupero:** parole di recupero su carta, proposte alla creazione. Nessuna via di recupero che l'utente non abbia creato.
- **Tecnologia:** tutto in Rust. XChaCha20-Poly1305, AES-256-SIV, Argon2id, HKDF-SHA-256. Nessuna crittografia inventata.
- **Rete:** nessuna. Velario non contatta server e non raccoglie dati.

## Licenza

A scelta tra [MIT](LICENSE-MIT) e [Apache-2.0](LICENSE-APACHE).
