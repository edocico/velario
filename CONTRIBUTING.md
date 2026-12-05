# Contribuire a Velario

Velario è sviluppata da agenti AI sotto la direzione del proprietario del progetto. Le regole complete, vincolanti per agenti e persone, sono in [AGENTS.md](AGENTS.md). Questo file ne riassume i punti essenziali per chi arriva da fuori.

## Prima di cominciare

1. Leggi il [documento di progetto](docs/superpowers/specs/2026-12-05-velario-design.md), la [tabella di marcia](docs/ROADMAP.md) e il [registro delle decisioni](docs/DECISIONS.md).
2. Per tutto ciò che tocca byte e crittografia, la fonte è la [specifica del formato](docs/format/velario-vault-format-v1.md).
3. Il lavoro segue i piani in `docs/superpowers/plans/`. Proposte fuori piano si discutono in una issue prima di scrivere codice.

## Regole che non si negoziano

- Nessuna primitiva crittografica scritta in proprio e nessuna costruzione nuova.
- Nessuna modifica al formato senza aggiornare insieme specifica, implementazione di riferimento e vettori di prova, e senza approvazione del proprietario.
- Nessun test disattivato o indebolito per far passare un controllo.
- Nessuna funzione di rete, telemetria o via di recupero non creata dall'utente.
- Nessun segreto nei log, negli errori o nel repository.

## Flusso di lavoro

- Un ramo per modifica: `feat/…`, `fix/…`, `docs/…`. Mai commit diretti su `main`.
- Commit piccoli, in inglese, stile Conventional Commits.
- Prima il test che fallisce, poi il codice.
- Ogni modifica al nucleo crittografico è riletta da qualcuno che non l'ha scritta.
- Prima di proporre una modifica devono passare: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test --workspace`, `cargo deny check`, `cargo audit`.

## Dipendenze

Ogni dipendenza nuova o aggiornata richiede una riga in [docs/deps/crate-review.md](docs/deps/crate-review.md). Licenze ammesse: MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, Unicode-3.0, Zlib.

## Lingue

Codice, commenti, commit e specifica del formato in inglese. Documenti di progetto, piani e guida in italiano. Testi dell'interfaccia in italiano e inglese.

## Licenza dei contributi

Contribuendo accetti che il tuo contributo sia distribuito con doppia licenza MIT oppure Apache-2.0, come il resto del progetto.

## Vulnerabilità

Non aprire issue pubbliche: vedi [SECURITY.md](SECURITY.md).
