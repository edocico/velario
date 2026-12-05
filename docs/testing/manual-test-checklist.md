# Lista delle prove manuali su hardware reale

Queste prove non si possono automatizzare: richiedono computer, dischi, servizi cloud e chiavette veri. Le esegue Edo a sviluppo concluso (decisione O2), prima della versione 1.0. Ogni prova dice cosa fare, cosa deve succedere, e ha una casella da spuntare.

**Come si usa.** Copia questo file in `docs/testing/results/AAAA-MM-GG-<computer>.md`, compila la tabella dell'ambiente, esegui le prove nell'ordine, e per ognuna segna **OK**, **KO** (con una riga su cosa è successo) oppure **N/A** (con il motivo). Una prova KO è un difetto da correggere o un'eccezione da documentare.

**Regola di sicurezza per le prove.** Usa solo file di prova, mai l'unica copia di file importanti.

Stato: bozza. Va completata a ogni tappa con le prove delle funzioni aggiunte. Le prove marcate (T5), (T6), (T7) esistono solo dopo la tappa indicata.

## Ambiente

| Voce | Valore |
| --- | --- |
| Data | |
| Versione di Velario (commit) | |
| Computer e processore | |
| Sistema operativo e versione | |
| Ambiente grafico (Linux) | |
| Versione di macFUSE o FUSE-T (Mac) | |
| Cifratura del disco di sistema attiva | sì / no |

## A. Installazione

- [ ] A1. (T7) Installa Velario seguendo solo il capitolo "Installare Velario" della guida. *Deve riuscire senza cercare aiuto altrove.* Prima della tappa 7: compila dal sorgente seguendo il README e annota ogni passo poco chiaro.
- [ ] A1b. (Linux) Su un sistema senza `fuse3` installato, avvia Velario. *L'app dice cosa manca e come installarlo.*
- [ ] A2. (Mac) Al primo avvio segui l'installazione guidata di macFUSE. *Velario si accorge da sola quando è pronto. Non viene chiesto di abbassare la sicurezza del Mac né di riavviare in modalità di recupero.*
- [ ] A3. Avvia `velario --version` dal terminale. *Stampa la versione.*
- [ ] A4. Controlla che l'icona di Velario compaia nella barra di sistema.

## B. Creazione e primo uso

- [ ] B1. Crea una cassaforte "Prova" sul disco interno premendo sempre **Avanti**. *Quattro passi, nessun termine tecnico, la cassaforte si apre da sola alla fine.*
- [ ] B2. Durante la creazione prova una password di 5 caratteri. *Viene rifiutata con una spiegazione.*
- [ ] B3. Scrivi le 24 parole su carta. Alla verifica sbaglia apposta una parola. *L'app lo segnala e fa riprovare.*
- [ ] B4. Copia nella cassaforte: un documento, una foto, un video di almeno 1 GB, una cartella con sottocartelle, un file con nome accentato (`città è.txt`), un file con nome di oltre 150 caratteri.
- [ ] B5. Apri ciascun file con il suo programma abituale, modificane uno e salva. *Tutto funziona come in una cartella normale.*
- [ ] B6. Blocca. *La cassaforte sparisce dal gestore di file.*
- [ ] B7. Guarda la cartella della cassaforte chiusa con il gestore di file. *Si vedono solo `vault.velario`, `vault.velario.bak` e una cartella `d` con nomi incomprensibili. Nessun nome o contenuto leggibile.*
- [ ] B8. Sblocca con la password. *Tutti i file ci sono, identici.*
- [ ] B9. Sblocca con una password sbagliata. *Messaggio chiaro, attesa di circa un secondo, nessun danno.*

## C. Recupero

- [ ] C1. Premi **Ho dimenticato la password**, inserisci le 24 parole, scegli una password nuova. *La cassaforte si apre; la password vecchia non funziona più.*
- [ ] C2. Inserisci le 24 parole con una parola che non esiste (per esempio `zzzz`). *L'app dice quale parola non è valida.*
- [ ] C2b. Inserisci le 24 parole scambiandone due di posto. *L'app dice che le parole non corrispondono e invita a ricontrollare l'ordine, senza indicare una parola precisa.*
- [ ] C3. Salva la copia della serratura. Chiudi Velario, rinomina `vault.velario` e `vault.velario.bak`, riapri. *L'app dice che manca la serratura della cassaforte e offre di ripristinarla dalla copia salvata. Dopo il ripristino la cassaforte si apre.*
- [ ] C4. Crea una seconda cassaforte rifiutando le parole di recupero. *L'app chiede conferma con un avviso esplicito sulla perdita dei file.*
- [ ] C5. (T5) Crea un recupero diviso 2 su 3. Recupera con i fogli 1 e 3. *Funziona. Con un solo foglio non funziona.*
- [ ] C6. (T5) Aggiungi una password d'emergenza e apri la cassaforte con quella.

## D. Blocco automatico

Per ognuna: apri la cassaforte, esegui l'azione, poi verifica che la cassaforte sia chiusa.

- [ ] D1. Metti il computer in sospensione e riattivalo.
- [ ] D2. Chiudi e riapri il coperchio del portatile.
- [ ] D3. Blocca lo schermo.
- [ ] D4. Cambia utente senza uscire.
- [ ] D5. Imposta l'inattività a 2 minuti e aspetta senza toccare i file. *Si blocca dopo 2 minuti.*
- [ ] D6. Con l'inattività a 2 minuti, riproduci un video dalla cassaforte per 5 minuti. *Non si blocca mentre il file è in uso.*
- [ ] D7. Esci dalla sessione e rientra.
- [ ] D8. Spegni il computer con la cassaforte aperta, riaccendi. *La cassaforte è chiusa e integra.*
- [ ] D9. Apri un documento della cassaforte in un editor, non salvare, premi **Blocca**. *L'app avvisa che un programma sta usando dei file.*

## E. Dischi e chiavette

Per ogni supporto disponibile: crea una cassaforte, copia i file della prova B4, blocca, scollega, ricollega, sblocca, controlla i file.

- [ ] E1. Chiavetta formattata exFAT.
- [ ] E2. Chiavetta formattata FAT32. *Copiando un file oltre 4 GB l'app avvisa prima di scrivere.*
- [ ] E3. Disco esterno APFS (Mac) oppure ext4 (Linux).
- [ ] E4. Disco esterno NTFS.
- [ ] E5. Cartella di rete (NAS, SMB).
- [ ] E6. Scollega la chiavetta con la cassaforte aperta. *L'app segnala l'errore senza bloccarsi; ricollegando e riaprendo, i file salvati ci sono.*

## F. Tra Mac e Linux

- [ ] F1. Crea una cassaforte su Linux su una chiavetta exFAT, aprila su Mac. *Stessi file, stessi nomi, accenti compresi.*
- [ ] F2. Fai il contrario: crea su Mac, apri su Linux.
- [ ] F3. Su Linux crea due file `Prova.txt` e `prova.txt` nella stessa cartella della cassaforte, poi apri la cassaforte su Mac. *Entrambi i file esistono e si aprono, oppure l'app spiega chiaramente il limite.*

## G. Cloud e più computer

Per ogni servizio che usi (iCloud Drive, Dropbox, Google Drive, OneDrive, Nextcloud, Syncthing, altro):

- [ ] G1. Crea la cassaforte nella cartella sincronizzata, copia i file, blocca, attendi la sincronizzazione. Sul secondo computer sblocca. *Tutti i file ci sono.*
- [ ] G2. Con la cassaforte aperta su entrambi, crea un file sul primo. *Compare sul secondo entro pochi secondi dalla fine della sincronizzazione.*
- [ ] G3. Scollega la rete su entrambi, modifica lo stesso file su tutti e due, ricollega. *Compaiono due versioni, una marcata come conflitto, entrambe leggibili.*
- [ ] G4. Cambia la password sul primo computer. *Dopo la sincronizzazione, sul secondo funziona solo la nuova.*
- [ ] G5. Imposta la cartella come "solo online" (dove il servizio lo permette) e prova ad aprire. *L'app avvisa che i file devono essere scaricati.*
- [ ] G6. Guarda la cassaforte dal sito web del servizio. *Solo nomi incomprensibili.*

## H. Robustezza

- [ ] H1. Copia nella cassaforte una cartella con almeno 10 000 file piccoli. *Completa senza errori; `Controlla integrità` non trova problemi.*
- [ ] H2. Copia un file di almeno 20 GB e riproducilo saltando avanti e indietro. *Lo spostamento è immediato.*
- [ ] H3. Durante la copia di un file grande, stacca la corrente o forza lo spegnimento. *Alla riapertura la cassaforte si apre; al più manca il file in copia. `Controlla integrità` lo segnala o non trova problemi.*
- [ ] H4. A cassaforte chiusa, modifica un byte di un file cifrato con un editor esadecimale. Sblocca e apri quel file. *Errore chiaro su quel file; gli altri file si aprono.*
- [ ] H5. A cassaforte chiusa, rinomina un file cifrato. *Quel file non compare o è segnalato; nessun crash.*
- [ ] H6. Riempi il disco fino a esaurire lo spazio mentre copi nella cassaforte. *Errore chiaro, nessun file esistente danneggiato.*
- [ ] H7. Tieni la cassaforte aperta e in uso per un'intera giornata di lavoro. *Nessun rallentamento o crescita anomala della memoria.*

## I. Riservatezza sul computer

- [ ] I1. Con la cassaforte aperta, accedi con un altro utente del computer **senza privilegi di amministratore** e prova a leggere il disco virtuale. *Accesso negato.* Ripeti su Mac con ciascun backend disponibile (macFUSE con FSKit, FUSE-T).
- [ ] I2. (Mac) Cerca con Spotlight una parola contenuta solo in un documento della cassaforte. *Nessun risultato, sia a cassaforte aperta sia chiusa.*
- [ ] I3. Dopo aver bloccato, controlla l'elenco dei file recenti del sistema. *Annota cosa resta visibile: è un limite dichiarato, deve corrispondere a quanto dice la guida.*
- [ ] I4. Digita la password nella finestra e prova a copiarla dal campo. *Non si può copiare.*
- [ ] I5. Mentre la cassaforte è aperta, esegui `ps aux` nel terminale. *Nessuna password o chiave negli argomenti dei processi.*

## J. Chiave hardware e sblocco rapido (T5)

- [ ] J1. Aggiungi una chiave FIDO2. Sblocca con password e chiave. *Funziona.*
- [ ] J2. Prova a sbloccare con la sola password, senza chiave. *Non funziona.*
- [ ] J3. Sblocca senza chiave usando le parole di recupero. *Funziona.*
- [ ] J4. Attiva lo sblocco rapido. *L'app mostra l'avviso sul rischio.* Blocca e sblocca con l'impronta (Mac) o senza password (Linux).
- [ ] J5. Disattiva lo sblocco rapido. *Torna a chiedere la password.*
- [ ] J6. Copia la cassaforte con sblocco rapido attivo su un altro computer. *Lì lo sblocco rapido non funziona; la password sì.*

## K. File singolo e contatti (T6)

- [ ] K1. Cifra un file con password, poi decifralo. *Identico all'originale.*
- [ ] K2. Copia il tuo indirizzo Velario, scambialo con quello di una seconda persona (o di un secondo computer), aggiungila ai contatti confrontando il codice di verifica.
- [ ] K3. Cifra un file per quel contatto. *Lui lo apre; tu, senza essere tra i destinatari, no.*
- [ ] K4. Apri con lo strumento `age` ufficiale un file cifrato da Velario, e viceversa.
- [ ] K5. Cifra una cartella intera e riaprila.

## L. Facilità d'uso con una persona non esperta

Chiedi a una persona che non ha mai visto Velario di fare, **senza aiuto e senza guida a voce**, quanto segue. Osserva e annota ogni punto in cui si ferma, esita o sbaglia: ognuno è un difetto.

- [ ] L1. Creare una cassaforte.
- [ ] L2. Metterci un file.
- [ ] L3. Bloccarla e riaprirla.
- [ ] L4. Fingere di aver dimenticato la password e rientrare con le parole di recupero.
- [ ] L5. Spiegare con parole sue quando i file sono protetti e quando no. *La risposta deve corrispondere alla regola: protetti a cassaforte chiusa.*
- [ ] L6. Trovare nella guida cosa fare se compaiono due copie dello stesso file.

## M. Terminale

- [ ] M1. `velario create`, `unlock`, `list`, `lock` su una cassaforte nuova.
- [ ] M2. `velario check` su una cassaforte integra e su quella della prova H4.
- [ ] M3. `velario list --json`. *Uscita JSON valida.*
- [ ] M4. Su un computer Linux senza ambiente grafico (o via SSH): crea, sblocca, usa, blocca.

## N. Pacchetti (T7)

- [ ] N1. Installa e disinstalla da pacchetto su ciascun sistema disponibile. *Dopo la disinstallazione non restano processi attivi; le casseforti non vengono toccate.*
- [ ] N2. Verifica la firma e la somma di controllo del pacchetto seguendo la guida.
- [ ] N3. (Mac) Apri il `.dmg` scaricato da internet. *Nessun avviso di sicurezza bloccante.*

## Riepilogo

| Sezione | OK | KO | N/A | Note |
| --- | --- | --- | --- | --- |
| A | | | | |
| B | | | | |
| C | | | | |
| D | | | | |
| E | | | | |
| F | | | | |
| G | | | | |
| H | | | | |
| I | | | | |
| J | | | | |
| K | | | | |
| L | | | | |
| M | | | | |
| N | | | | |
