# Tabella di marcia di Velario

Ogni tappa ha un proprio piano in `docs/superpowers/plans/`, scritto e approvato da Edo prima di iniziare, e si chiude solo quando il suo criterio di uscita è verificato. Le tappe si eseguono nell'ordine indicato, salvo dove la colonna "Dipende da" permette di procedere in parallelo.

## Quadro d'insieme

| Tappa | Nome | Dipende da | Serve hardware reale | Piano |
| --- | --- | --- | --- | --- |
| 1 | Formato e nucleo crittografico | nulla | no | `2026-12-05-velario-format.md` (scritto) |
| 0-bis | Prototipi: disco virtuale su macOS, libreria grafica | nulla | un Mac con macOS 15.4 o successivo | da scrivere |
| 2 | Cassaforte su Linux: archivio, disco virtuale, agente, terminale | 1 | no | da scrivere |
| 3 | macOS e blocco automatico | 2, 0-bis | un Mac | da scrivere |
| 4 | Finestra e guida integrata | 2 (3 per la parte Mac) | no per Linux, un Mac per macOS | da scrivere |
| 5 | Lucchetti avanzati | 2 | chiave FIDO2 per la prova finale | da scrivere |
| 6 | File singolo cifrato e contatti | 1 | no | da scrivere |
| 7 | Pacchetti e rilasci | 4, 5, 6 | account Apple Developer per macOS | da scrivere |
| 8 | Revisione esterna e versione 1.0 | 7 | no | da scrivere |

La tappa 0-bis è separata dalla 1 perché richiede un Mac, mentre la 1 si può fare interamente in un ambiente Linux senza hardware.

## Tappa 1: formato e nucleo crittografico

**Obiettivo.** La specifica del formato e il crate `velario-format`: tutta la crittografia del formato come puro calcolo.

**Cosa produce.**
- `docs/format/velario-vault-format-v1.md` rivista e completata.
- `crates/velario-format` con: sottochiavi, Padmé, derivazione delle chiavi dei lucchetti, lucchetti, intestazione, formato dei file, nomi, cartelle e record, parole di recupero.
- `tools/refimpl/`: implementazione di riferimento in Python scritta dalla sola specifica, e i vettori di prova.
- Test di manomissione, test di proprietà, sei bersagli di fuzzing, integrazione continua.
- `docs/deps/crate-review.md` compilata.

**Criterio di uscita.** Tutti i comandi di verifica passano; i vettori coincidono byte per byte tra Rust e Python; ogni bersaglio di fuzzing gira 30 minuti senza crash; specifica e codice riletti da un agente diverso dall'autore senza rilievi aperti.

**Fuori dalla tappa.** Qualsiasi lettura o scrittura su disco, il disco virtuale, l'interfaccia.

## Tappa 0-bis: prototipi

**Obiettivo.** Togliere i due rischi tecnici principali prima di costruirci sopra. Il codice prodotto si butta.

**Domande a cui risponde.**
1. Un filesystem scritto in Rust si monta su macOS tramite macFUSE con backend FSKit, senza estensione kernel, da macOS 15.4? Con quali limiti (punto di montaggio, prestazioni, Spotlight, `.DS_Store`)?
2. FUSE-T funziona come alternativa, e fino a quale versione di macOS all'indietro?
3. Quale libreria grafica tra Slint e iced rende meglio su macOS e Linux, è accessibile, ha un campo password che non lascia copie in memoria, e ha una licenza compatibile con MIT/Apache-2.0?
4. Quale crate per l'icona nella barra di sistema funziona su macOS, GNOME, KDE?

**Cosa produce.** Una relazione scritta in `docs/spikes/` con risposte, misure, e la decisione proposta per backend macOS e libreria grafica.

**Criterio di uscita.** Edo approva le due decisioni.

## Tappa 2: cassaforte su Linux

**Obiettivo.** Una cassaforte reale, usabile ogni giorno da terminale su Linux.

**Cosa produce.**
- `velario-vault`: creare, aprire, leggere, scrivere, troncare, rinominare, eliminare, cartelle, link, nomi lunghi; scritture atomiche; riconoscimento delle copie in conflitto; `check` e `check --repair`; importazione verificata.
- `velario-mount` per Linux con il crate `fuser`, montaggio senza permessi di amministratore tramite `fusermount3`, accessibile al solo proprietario, `nosuid`, `nodev`.
- `velario-agent`: processo per utente, socket Unix con permessi 0600 e verifica del chiamante, memoria bloccata, core dump disattivati.
- `velario-cli`: `create`, `unlock`, `lock`, `list`, `check`, `key list|add|remove|change` per password e 24 parole, `header export|restore`, `import`, `config`, uscita `--json`.
- Test di confronto con una cartella normale, test su exFAT, ext4, btrfs.

**Criterio di uscita.** Edo, o in sua vece un test automatico di scenario completo, crea una cassaforte, ci lavora, la blocca, la riapre con la password e con le 24 parole; la suite di confronto con una cartella normale passa.

**Decisioni da prendere nel piano.** Protocollo tra agente e clienti; durata della cache degli elenchi; schema dei nomi delle copie in conflitto per ciascun servizio.

## Tappa 3: macOS e blocco automatico

**Obiettivo.** La stessa cassaforte si apre su Mac, e si chiude da sola su entrambe le piattaforme.

**Cosa produce.** Backend macOS scelto in 0-bis; installazione guidata di macFUSE; esclusione da Spotlight, niente `.DS_Store` e `._`; blocco automatico per sospensione, blocco schermo, cambio utente, inattività, uscita; rilevamento di FileVault e LUKS.

**Criterio di uscita.** Una cassaforte in una cartella sincronizzata viene modificata alternativamente da un Mac e da un Linux senza perdite; ogni condizione di blocco automatico ha un test.

**Limite noto.** Senza account Apple Developer l'app su Mac si usa compilata in locale.

## Tappa 4: finestra e guida integrata

**Obiettivo.** Tutto ciò che fa il terminale si fa dalla finestra, ed è usabile da chi non è esperto.

**Cosa produce.** `velario-gui` con le schermate dei bozzetti del documento di progetto; icona nella barra di sistema; italiano e inglese; guida integrata (da `docs/guide/`) consultabile senza rete; scheda stampabile di una pagina; aiuti brevi accanto ai campi.

**Criterio di uscita.** Una persona non esperta, senza aiuto, crea una cassaforte, salva un file, la blocca, la riapre e la recupera con le parole di recupero. Ogni punto in cui si ferma è un difetto.

## Tappa 5: lucchetti avanzati

**Cosa produce.** Recupero diviso in pezzi (SLIP-39); password d'emergenza; chiave FIDO2 con `hmac-secret`; sblocco rapido con Secret Service su Linux e Portachiavi su macOS; comando `rekey`.

**Criterio di uscita.** Ogni tipo di lucchetto ha test di andata e ritorno; rimuovere e aggiungere lucchetti non tocca mai i file; `rekey` produce una cassaforte nuova verificata con `check`.

**Limite noto.** Lo sblocco con Touch ID richiede un'app firmata, quindi l'account Apple Developer.

## Tappa 6: file singolo cifrato e contatti

**Cosa produce.** `velario-age`: cifratura con password e verso destinatari in formato age; cartelle come `tar.age`; identità dell'utente; rubrica dei contatti con impronta da verificare; codici QR; destinatari post-quantistici se la libreria Rust li supporta.

**Criterio di uscita.** Un file cifrato da Velario si apre con lo strumento `age` di riferimento e viceversa.

## Tappa 7: pacchetti e rilasci

**Cosa produce.** Eseguibili statici Linux (x86-64, ARM64) per terminale e agente; AppImage, `.deb`, `.rpm`, ricetta AUR per la finestra; `.dmg` universale firmato e autenticato; formula Homebrew; compilazioni riproducibili; somme di controllo e firme; guida pubblicata.

**Criterio di uscita.** Installazione pulita verificata su macOS e su Debian, Ubuntu, Fedora, Arch, openSUSE.

**Serve da Edo.** Account Apple Developer; decisione di rendere pubblico il repository.

## Tappa 8: revisione esterna e 1.0

**Cosa produce.** Revisione della specifica e di `velario-format` da parte di un esperto indipendente; correzioni; lista delle prove manuali (`docs/testing/manual-test-checklist.md`) eseguita da Edo; versione 1.0 con formato congelato.

**Criterio di uscita.** Nessun rilievo aperto di gravità alta; tutte le prove manuali superate o con eccezione documentata.

## Dopo la 1.0

Firma dei file singoli; app per iPhone e Android sullo stesso formato; Windows.
