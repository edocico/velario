## Cosa cambia

<!-- Una o due frasi. Quale task di quale piano. -->

## Perché

## Come è stato verificato

<!-- Comandi eseguiti e loro esito reale. -->

- [ ] `cargo fmt --check`
- [ ] `cargo clippy --all-targets -- -D warnings`
- [ ] `cargo test --workspace`
- [ ] `cargo deny check` e `cargo audit`
- [ ] Vettori di prova rigenerati senza differenze (se tocca il formato)

## Controlli di sicurezza

- [ ] Nessuna primitiva o costruzione crittografica nuova
- [ ] Nessun cambiamento al formato, oppure specifica + riferimento + vettori aggiornati e approvazione del proprietario
- [ ] Nessun segreto in log, errori, `Debug`, file temporanei
- [ ] Limiti controllati prima di qualsiasi lavoro su dati non autenticati
- [ ] Nessun test disattivato o indebolito
- [ ] Seconda lettura fatta da chi non ha scritto il codice (obbligatoria per `velario-format`, specifica, riferimento)

## Documentazione

- [ ] Specifica, guida per l'utente, `docs/DECISIONS.md` e stato in `AGENTS.md` aggiornati dove serve

## Scostamenti dal piano

<!-- Nessuno, oppure cosa e perché. -->
