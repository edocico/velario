# Sicurezza / Security

## Stato

Velario è in sviluppo e **non è ancora stata sottoposta a una revisione di sicurezza indipendente**. Non affidarle l'unica copia dei tuoi file.

Velario is under development and **has not yet had an independent security review**. Do not trust it with the only copy of your files.

## Segnalare una vulnerabilità / Reporting a vulnerability

Non aprire una issue pubblica per un problema di sicurezza. Usa la segnalazione privata di GitHub: scheda **Security** del repository, poi **Report a vulnerability**.

(Il proprietario deve attivare la segnalazione privata nelle impostazioni del repository quando diventa pubblico.)

Please do not open a public issue for a security problem. Use GitHub private vulnerability reporting: the repository's **Security** tab, then **Report a vulnerability**.

Indica: versione o commit, sistema operativo, passi per riprodurre, e l'effetto (cosa può leggere, alterare o bloccare un attaccante).

## Cosa rientra / Scope

- Lettura di contenuti o nomi di una cassaforte chiusa senza credenziali.
- Accettazione di dati alterati come validi, oltre i limiti dichiarati.
- Perdita di chiavi o password su disco, nei log o verso altri processi.
- Crash o blocco causati da una cassaforte o un'intestazione costruite ad arte.
- Indebolimento della derivazione delle chiavi o dei lucchetti.
- Errori nella specifica del formato (`docs/format/`).

## Limiti dichiarati, non vulnerabilità / Documented limitations

Elencati in `docs/format/velario-vault-format-v1.md`, sezione 15, e in `docs/threat-model.it.md`: accesso ai file a cassaforte aperta da parte di software dello stesso utente; metadati visibili (numero e tipo di voci, lunghezza dei nomi, dimensioni arrotondate, date); ritorno a versioni precedenti, scambio e cancellazione di file da parte di chi può scrivere nella cassaforte; tracce lasciate da altri programmi.

## Versioni supportate / Supported versions

Prima della 1.0 è supportato solo l'ultimo commit del ramo principale.
