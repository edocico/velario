# Velario: progetto dell'app di cifratura file

Dec 5, 2026 · Edo

> **Copia di riferimento.** Questa copia nel repository è quella che fa fede. È stata approvata da Edo il 2026-12-05 e poi allineata, dopo una rilettura indipendente, alla specifica del formato (`docs/format/velario-vault-format-v1.md`) e al registro delle decisioni (`docs/DECISIONS.md`). Per ogni byte e ogni dettaglio crittografico vale la specifica del formato. Dove questo documento dice "fase N", la tabella di marcia (`docs/ROADMAP.md`) dice "tappa N"; la "fase 0" corrisponde alla tappa 0-bis (prototipi) e al Task 1 della tappa 1 (verifica delle librerie).

## Intento

Velario è un'app gratuita e a codice aperto che cifra i file su macOS e su qualsiasi distribuzione Linux. L'utente tiene i file in una cassaforte: una cartella che sul disco contiene solo dati cifrati e che, una volta sbloccata, compare come un disco virtuale usabile da qualsiasi programma.

Nasce per l'uso personale di Edo ed è progettata dal primo giorno per essere distribuita ad altri. L'obiettivo dichiarato è la sicurezza più alta ottenibile per file di qualsiasi tipo, senza rinunciare a poter tenere le casseforti ovunque: disco interno, dischi esterni, chiavette, cartelle sincronizzate con un cloud, più computer.

Il nome viene dal velario, il telo che copriva gli anfiteatri romani.

## Obiettivi e modello di minaccia

Velario protegge i file quando la cassaforte è chiusa. Non può proteggerli da chi controlla il computer mentre è aperta, e lo dice chiaramente all'utente.

### Da cosa protegge

| Avversario | Cosa ha in mano | Cosa ottiene |
| --- | --- | --- |
| Ladro o chi trova il computer, il disco o la chiavetta | La cassaforte chiusa | Nulla: né contenuti, né nomi, né struttura delle cartelle |
| Fornitore del cloud o chi viola l'account cloud | Tutte le versioni dei file cifrati nel tempo | Quante voci ha ogni cartella e di che tipo (file, cartella, link), lunghezza approssimativa dei nomi, dimensioni arrotondate, date di modifica, e quali blocchi da 64 KiB cambiano tra una versione e l'altra |
| Attaccante con grandi risorse che prova le password | La cassaforte chiusa e hardware dedicato | Con i parametri predefiniti ogni tentativo costa circa 1 secondo e 1 GiB di RAM sul computer che ha creato la cassaforte. Il profilo per telefono usa 256 MiB |
| Chi usa il computer con un altro account | Accesso al disco, non alla sessione dell'utente | Nulla, anche a cassaforte aperta, se quell'account non ha privilegi di amministratore (il disco virtuale è visibile solo al proprietario; da verificare per ciascun backend macOS nei prototipi) |
| Chi modifica di nascosto i file cifrati | Accesso in scrittura alla cassaforte | Non può leggere né falsificare contenuti. Può cancellare file, ripristinare vecchie versioni o scambiare due file tra loro: Velario rileva la manomissione dei contenuti, non queste tre azioni |

### Da cosa non protegge

- Malware o persone che agiscono nella sessione dell'utente mentre la cassaforte è aperta.
- Tracce lasciate fuori dalla cassaforte dai programmi che aprono i file: file temporanei, anteprime, elenchi dei file recenti, salvataggi automatici.
- Originali in chiaro esistiti sul disco prima dell'importazione. Su SSD non si possono cancellare con certezza.
- Chi ottiene la password, il foglio di recupero o, se lo sblocco rapido è attivo, l'accesso all'account del sistema operativo.
- Coercizione: non c'è cifratura negabile né cassaforte nascosta.

### Obiettivi

- Stessa cassaforte apribile da macOS e da Linux, su qualsiasi supporto e servizio di sincronizzazione.
- Qualsiasi tipo e dimensione di file, con lettura e scrittura ad accesso casuale (aprire un video da 50 GB non richiede di decifrarlo tutto).
- Nessun contenuto in chiaro scritto su disco da Velario, mai.
- Formato pubblico, documentato e con numero di versione, implementabile da terzi e in futuro da un'app per telefono.
- Uso quotidiano possibile senza terminale; uso da terminale completo per script e server.

### Non-obiettivi della versione 1

- Windows, iOS e Android. Il formato non deve però impedirli.
- Cassaforte condivisa tra più persone con permessi distinti. Più lucchetti sulla stessa cassaforte sono possibili, ma chiunque ne apra uno vede tutto.
- Sincronizzazione propria: Velario si appoggia allo strumento di sincronizzazione dell'utente.
- Nascondere il numero di file o l'esistenza della cassaforte.

### Anti-obiettivi

Velario avrebbe fallito, anche funzionando, se: usasse crittografia inventata; esistesse una via di recupero che l'utente non ha creato lui; un file risultasse illeggibile dopo un aggiornamento; l'utente credesse di essere protetto in una situazione in cui non lo è.

## Vincoli

- **Piattaforme**: macOS (Apple Silicon e Intel) e Linux su x86-64 e ARM64, qualsiasi distribuzione. Su Linux terminale e agente sono un eseguibile statico senza dipendenze oltre a FUSE, presente in ogni kernel moderno. La finestra usa le librerie grafiche del sistema ed è distribuita come AppImage e pacchetti.
- **Un solo linguaggio**: tutto in Rust, interfaccia grafica compresa, senza motore web. Scelta di Edo per ridurre la superficie d'attacco.
- **Codice scritto interamente da agenti AI.** Ne derivano quattro regole vincolanti: nessuna primitiva crittografica scritta in proprio; solo librerie Rust mature e, dove esiste, con revisione indipendente; ogni costruzione presa da uno schema pubblicato; verifica automatica estesa (sezione Verifica).
- **Casseforti ovunque**: il formato su disco non può dipendere da permessi Unix, link simbolici, attributi estesi, distinzione tra maiuscole e minuscole o nomi lunghi. Deve reggere exFAT, APFS, ext4 e i limiti dei servizi cloud.
- **Nessun recupero non voluto**: nessuna chiave lascia mai il dispositivo, nessun servizio in rete, nessuna telemetria.
- **Componente esterno su macOS**: è accettato che l'app guidi l'installazione di macFUSE al primo avvio.

### Compatibilità richiesta alla versione 1.0

Edo chiede la massima compatibilità possibile. Tradotta in un elenco verificabile:

| Ambito | Deve funzionare | Note |
| --- | --- | --- |
| macOS | Le versioni ancora aggiornate da Apple al momento del rilascio, su Apple Silicon e Intel | Da 15.4 in poi con macFUSE e FSKit. Sulle versioni precedenti con FUSE-T, se il prototipo (tappa 0-bis) lo conferma. Mai con l'estensione kernel |
| Linux | Qualsiasi distribuzione con kernel 5.4 o successivo, x86-64 e ARM64, con o senza ambiente grafico | Finestra su X11 e Wayland. Provata su Debian, Ubuntu, Fedora, Arch e openSUSE |
| Dischi | APFS, HFS+, ext4, btrfs, XFS, exFAT, NTFS, FAT32, condivisioni di rete SMB e NFS | Su FAT32 un file non può superare 4 GB: l'app lo dice prima di scrivere |
| Sincronizzazione | iCloud Drive, Dropbox, Google Drive, OneDrive, Nextcloud, Syncthing, pCloud, MEGA, rsync | Il formato non dipende da nessuno di questi. Per ciascuno si riconosce lo schema dei nomi delle copie in conflitto |
| Tra sistemi | Una cassaforte creata su un sistema si apre su tutti gli altri senza conversioni | Vale anche tra versioni diverse di Velario con lo stesso formato |

Le prove automatiche coprono Linux, i dischi e gli schemi dei conflitti. Le combinazioni con hardware e servizi reali entrano nella lista di controllo che Edo esegue a sviluppo concluso.

## Approcci considerati

Edo ha scelto un formato proprio, cifrato file per file e montato come disco, più la cifratura del file singolo come funzione secondaria.

| Approccio | Cosa offre | Perché sì o no |
| --- | --- | --- |
| **Formato proprio, file per file, montato come disco** (scelto) | Tutto ciò che è stato deciso: più lucchetti, Argon2id, chiave hardware, struttura appiattita, dimensioni mascherate | Richiede di specificare e verificare un formato nuovo. Il rischio si contiene ricalcando schemi già collaudati e usando solo primitive standard |
| Adottare il formato di [Cryptomator](https://docs.cryptomator.org/security/vault/) | App per telefono già esistenti, formato collaudato da anni | Non maschera le dimensioni, ha un solo file di chiave protetto da password, non prevede chiave hardware né recupero a pezzi |
| Adottare il formato di gocryptfs | Semplice e veloce su Linux | Non appiattisce la struttura delle cartelle, non maschera le dimensioni, pensato per Linux |
| Contenitore unico tipo VeraCrypt | Nasconde anche numero e dimensione dei file | Incompatibile con cloud e sincronizzazione, richiede permessi di amministratore, fragile su macOS |
| Solo cifratura file per file su richiesta | Nessun componente di sistema | Per usare un file bisogna scriverne una copia in chiaro su disco: contrario all'obiettivo |

Il formato proprio riprende da Cryptomator la struttura appiattita delle cartelle, la cifratura dei nomi legata alla cartella e i file divisi in blocchi autenticati, e da LUKS2 l'idea dei lucchetti multipli sulla stessa chiave.

## Architettura

Un solo processo, l'agente, possiede le chiavi e i dischi montati. Riga di comando e finestra sono clienti dell'agente e non vedono mai la chiave principale.

### Componenti (un workspace Rust, un crate ciascuno)

| Crate | Compito | Note |
| --- | --- | --- |
| `velario-format` | Il formato: intestazione, lucchetti, cifratura di file e nomi, mascheramento delle dimensioni | Puro calcolo, nessun accesso a disco o sistema. È il pezzo da sottoporre a revisione e quello riusabile su telefono |
| `velario-vault` | Operazioni sulla cassaforte sopra un'astrazione di archiviazione: creare, aprire, leggere, scrivere, rinominare, verificare, riparare | Scritture atomiche, gestione conflitti |
| `velario-mount` | Espone una cassaforte aperta come filesystem. Un backend per sistema dietro un'interfaccia comune | Linux: FUSE tramite il crate `fuser`. macOS: vedi sotto |
| `velario-agent` | Processo in background per utente. Tiene le chiavi in memoria protetta, monta e smonta, applica il blocco automatico | Ascolta su un socket Unix con permessi 0600 e verifica l'identità del processo chiamante |
| `velario-cli` | Il comando `velario` | Avvia l'agente se non è attivo |
| `velario-gui` | Finestra e icona nella barra di sistema | Avvia l'agente se non è attivo |
| `velario-age` | File singolo cifrato e identità, sopra la libreria `age` | Indipendente dal resto |

L'agente è separato dalla finestra perché la libreria grafica è la parte più grande e meno verificabile del programma: tenendola in un altro processo, un suo difetto non espone le chiavi. La password viene comunque digitata nella finestra e passata all'agente sul socket.

### Disco virtuale su Linux

`fuser` parla direttamente con il FUSE del kernel e può essere compilato senza la libreria libfuse ([README di fuser](https://docs.rs/crate/fuser/0.18.0/source/README.md)). Il montaggio avviene tramite `fusermount3`, senza permessi di amministratore. Punto di montaggio predefinito: `~/Velario/<nome>`, accessibile al solo proprietario, con opzioni `nosuid` e `nodev`.

### Disco virtuale su macOS: il rischio tecnico principale

Su Apple Silicon l'estensione kernel classica di macFUSE obbliga l'utente ad abbassare la sicurezza di avvio del Mac, cosa inaccettabile per un'app di sicurezza. macFUSE 5.1 offre un backend basato su FSKit di Apple che gira in spazio utente: i volumi locali funzionano da macOS 15.4, quelli non locali richiedono macOS 26, e si attiva con l'opzione `backend=fskit` per i filesystem basati su libfuse3 ([annuncio macFUSE 5.1.0](https://macfuse.github.io/2025/10/30/macfuse-5.1.0.html)). Il crate `fuser` dichiara macOS come piattaforma non collaudata.

Decisione: da macOS 15.4 il backend usa macFUSE con FSKit, collegandosi a libfuse3 di macFUSE. Sulle versioni precedenti usa FUSE-T. La tappa 0-bis è un prototipo usa e getta che verifica proprio questo. Se macFUSE con FSKit non regge la prova, FUSE-T diventa l'unico backend macOS: [FUSE-T](https://github.com/macos-fuse-t/fuse-t), che non usa estensioni kernel ed espone il disco tramite un server NFS locale. L'interfaccia comune di `velario-mount` rende la sostituzione indolore per il resto del codice.

### Interfaccia grafica

Candidati: Slint e iced. La scelta si fa nella tappa 0-bis con un prototipo di una schermata, valutando resa su macOS e Linux, accessibilità, campo password sicuro e licenza. L'icona nella barra di sistema usa un crate dedicato, indipendente dalla libreria scelta.

## Formato della cassaforte (versione 1)

Una cassaforte è una cartella normale che contiene un file di intestazione e un albero piatto di file cifrati singolarmente. Tutte le primitive sono standard: XChaCha20-Poly1305 per i contenuti, AES-256-SIV per i nomi, HKDF-SHA-256 e HMAC-SHA-256 per derivare e autenticare, Argon2id per le password.

### Aspetto su disco

```text
MiaCassaforte/
  vault.velario            intestazione: parametri e lucchetti
  vault.velario.bak        copia dell'intestazione
  d/
    k7/
      q2m4...x9a/          una cartella dell'utente (nome = codice opaco)
        dirid.v            copia cifrata dell'identificativo della cartella
        mfzwc...4q.v       un file
        ob2gs...ya.vd      puntatore a una sottocartella
        nrxw6...5i.vs      link simbolico
        3hd9...p2.vl/      voce con nome troppo lungo
          name             nome cifrato completo
          data             contenuto
    r3/
      b81c...e0f/          un'altra cartella, senza relazione visibile con la prima
```

Tutte le cartelle dell'utente stanno allo stesso livello sotto `d/`, qualunque sia la loro profondità reale. Un osservatore vede quante voci ha ogni cartella, non quale cartella sta dentro quale.

### Gerarchia delle chiavi

1. **Chiave principale**: 32 byte casuali generati dal sistema operativo alla creazione. Non cambia mai e non è mai salvata in chiaro.
2. **Sottochiavi**, derivate con HKDF-SHA-256 usando l'identificativo della cassaforte come sale e un'etichetta diversa per ciascuna: chiave dell'intestazione, chiave dei nomi (64 byte), chiave dei percorsi, chiave di protezione delle chiavi dei file, chiave dei record (puntatori, link, copie degli identificativi).
3. **Chiave del file**: 32 byte casuali per ogni file, salvati cifrati nell'intestazione del file stesso.

### Intestazione `vault.velario`

File JSON con tre campi: `velario`, la versione del contenitore; `protected`, i byte esatti di un documento JSON codificati in base64url; e `mac`, un HMAC-SHA-256 di quei byte con la chiave dell'intestazione. Autenticare i byte esatti evita di dover definire una forma canonica del JSON.

Il documento protetto contiene: versione del formato, identificativo casuale della cassaforte (16 byte), sigla della suite crittografica, dimensione dei blocchi, schema di mascheramento, e l'elenco dei lucchetti. Ogni lucchetto ha identificativo, tipo, etichetta, parametri di derivazione, sale, e la chiave principale cifrata con XChaCha20-Poly1305 sotto la chiave del lucchetto, con identificativo della cassaforte e identificativo del lucchetto come dati autenticati. Gli altri parametri del lucchetto sono coperti dal `mac` dell'intestazione.

L'intestazione pesa pochi kilobyte. Ogni modifica la riscrive in modo atomico e aggiorna la copia `.bak`. Perdere entrambe significa perdere la cassaforte, quindi l'app invita a esportarne una terza copia.

### File

| Parte | Dimensione | Contenuto |
| --- | --- | --- |
| Chiave del file | 76 byte | Sigla `VLF1`, nonce casuale da 24 byte e la chiave del file cifrata. Scritta una sola volta alla creazione e mai più modificata |
| Lunghezza | 56 byte | Nonce casuale da 24 byte e un pacchetto cifrato con la chiave del file: lunghezza reale e 8 byte di indicatori (per esempio il bit di eseguibilità). Riscritta quando la lunghezza cambia |
| Blocco | fino a 65.576 byte | Nonce casuale da 24 byte, 64 KiB di contenuto cifrato, sigillo di autenticazione da 16 byte. Il numero d'ordine del blocco è un dato autenticato, quindi i blocchi non si possono riordinare né spostare in un altro file |

Leggere o scrivere in un punto qualsiasi tocca solo i blocchi interessati. Ogni riscrittura usa un nonce nuovo. La chiave del file è separata dalla lunghezza perché una scrittura interrotta non possa mai renderla illeggibile: se la parte della lunghezza risulta danneggiata, la lettura normale segnala il file come danneggiato, e il comando di riparazione può recuperarne il contenuto alla lunghezza arrotondata, con zeri in coda (decisione T17, da confermare).

### Dimensioni mascherate

Il contenuto viene allungato con zeri fino alla lunghezza data dallo schema Padmé (Nikitin e altri, 2019), che arrotonda in modo che file di grandezza simile risultino identici. Il costo massimo è circa il 12% e scende al crescere del file. Si può disattivare alla creazione della cassaforte. Sui file molto grandi che crescono un po' alla volta lo scaglione è ampio (512 MiB per un file da 50 GB), quindi ogni tanto una scrittura in coda richiede qualche secondo in più: lo schema è applicato senza modifiche.

### Nomi

Il nome, normalizzato in Unicode NFC quando è testo valido, è cifrato con AES-256-SIV usando come dati autenticati l'identificativo della cartella che lo contiene e il tipo della voce (file, cartella o link): lo stesso nome in due cartelle dà risultati diversi, e un file non può essere spostato di nascosto in un'altra cartella. Il risultato è scritto in base32 minuscolo, che resta valido anche sui dischi che non distinguono maiuscole e minuscole. Oltre i 200 caratteri la voce diventa una cartella `.vl` con il nome completo all'interno.

### Cartelle e link

Ogni cartella ha un identificativo casuale da 16 byte; la radice ne ha uno fisso. Il suo percorso su disco è l'HMAC-SHA-256 dell'identificativo con la chiave dei percorsi, in base32, troncato a 160 bit. Nella cartella genitore un file `.vd` contiene l'identificativo cifrato. I link simbolici sono file `.vs` con la destinazione cifrata. I collegamenti fisici non sono supportati. Proprietario e permessi non vengono salvati: a cassaforte aperta tutto appartiene all'utente che l'ha montata.

Tipo e posizione di ogni voce sono autenticati, non dedotti dall'estensione. Rinominare un file cifrato da `.v` a `.vs` lo rende illeggibile, non lo trasforma in un link. Il contenuto di puntatori, link e `dirid.v` è cifrato con XChaCha20-Poly1305 e ha come dati autenticati il tipo, l'identificativo della cartella genitore e il nome cifrato: un puntatore copiato altrove non è valido, quindi non si possono creare cartelle doppie o cicli. I link simbolici con destinazione assoluta o che esce dalla cassaforte vengono mostrati ma non seguiti.

### Limiti noti del formato

- Le date di modifica dei file cifrati restano visibili: servono agli strumenti di sincronizzazione.
- Chi può scrivere nella cassaforte può rimettere una versione precedente di un file o di un blocco senza essere rilevato. Lo stesso vale per Cryptomator e gocryptfs.
- Il contenuto di un file non è legato al suo nome, così rinominare è immediato e i file in conflitto creati dal cloud restano leggibili.

## Chiavi e recupero

La chiave principale è chiusa dentro uno o più lucchetti indipendenti: aprirne uno qualsiasi sblocca la cassaforte. Aggiungere, togliere o cambiare un lucchetto riscrive solo l'intestazione, non i file.

| Lucchetto | Come si ricava la sua chiave | Quando si crea |
| --- | --- | --- |
| Password | Argon2id sulla password, con sale casuale da 16 byte | Sempre, alla creazione |
| Recupero a 24 parole | 256 bit casuali mostrati come 24 parole (lista BIP-39), passati in HKDF. Niente Argon2id: l'entropia è già piena | Proposto alla creazione, rifiutabile con avviso |
| Recupero diviso in pezzi | Un segreto da 256 bit proprio, indipendente dalle 24 parole, diviso con lo schema di Shamir nel formato standard SLIP-39: N fogli di parole, ne bastano K | Opzione avanzata, per esempio 2 su 3 |
| Password d'emergenza | Come la password, pensata per essere lunga, casuale e tenuta in un gestore di password | Aggiungibile in qualsiasi momento |
| Password più chiave hardware | Argon2id sulla password, combinato tramite HKDF con il segreto restituito dalla chiave FIDO2 (estensione hmac-secret) | Facoltativo, per chi possiede una chiave. Funziona con qualsiasi chiave FIDO2, non solo YubiKey |

### Parametri di Argon2id

Predefinito: 1 GiB di memoria, 3 passate, 4 thread. Alla creazione l'app misura il computer e alza le passate finché lo sblocco dura almeno 1 secondo. Minimo accettato in lettura: 64 MiB e 3 passate, cioè il secondo profilo raccomandato dalla RFC 9106. Massimo accettato: 4 GiB, 64 passate e 16 thread, per impedire che un'intestazione manomessa blocchi il computer. Chi prevede di aprire la cassaforte da telefono può scegliere un profilo da 256 MiB con più passate.

### Password

Minimo 12 caratteri, con stima della robustezza mostrata durante la digitazione e proposta di una frase casuale di 6 parole generata dall'app. Nessuna regola su maiuscole o simboli.

### Regole sul recupero

- Le parole di recupero compaiono una sola volta, a schermo, e l'utente deve ridigitarne alcune per confermare di averle scritte. Non vengono mai salvate su disco né copiate negli appunti.
- Con la chiave hardware attiva, l'app chiede di avere anche un lucchetto di recupero, perché la chiave può rompersi o perdersi.
- Togliere l'ultimo lucchetto è impossibile. Togliere l'ultimo lucchetto di recupero richiede conferma esplicita.
- Se un lucchetto è stato compromesso, toglierlo non basta contro chi ha già una copia vecchia dell'intestazione. Il comando `velario rekey` crea una cassaforte nuova con una chiave principale nuova e vi ricifra tutto.

Quando si aggiunge la chiave hardware, il lucchetto con la sola password viene sostituito da quello con password più chiave. Tenerli entrambi è possibile, ma l'app avverte che in quel caso la chiave non aggiunge protezione.

## Comportamento a cassaforte aperta

Una cassaforte aperta è un disco visibile solo all'utente che l'ha sbloccata, e torna chiusa da sola appena smette di servire.

### Blocco automatico

Attivo di default, regolabile per cassaforte:

- sospensione del computer o chiusura del portatile;
- blocco dello schermo o cambio utente;
- 15 minuti senza letture né scritture nella cassaforte;
- chiusura dell'agente, uscita dalla sessione, spegnimento.

Al blocco l'agente smonta il disco e azzera le chiavi. Se un programma ha ancora file aperti, l'app lo segnala e offre di forzare. Sospensione e blocco schermo forzano sempre.

### Protezione della memoria

- Chiavi e password stanno in memoria bloccata (`mlock`), che non finisce nello swap, e vengono azzerate dopo l'uso.
- L'agente disattiva i core dump e impedisce ad altri processi dello stesso utente di ispezionarlo (su Linux `PR_SET_DUMPABLE`, su macOS `PT_DENY_ATTACH`).
- I contenuti decifrati transitano in memoria e nella cache del sistema, mai su disco per mano di Velario. Contro l'ibernazione, che scrive tutta la RAM su disco, l'app raccomanda la cifratura del disco di sistema (FileVault, LUKS).
- Su macOS il disco virtuale è escluso da Spotlight e non riceve file `.DS_Store` né file `._`.

### Sblocco rapido

Spento di default. Si attiva per singola cassaforte, dopo un avviso che spiega il rischio: chi entra nell'account del sistema apre la cassaforte.

- **macOS**: una chiave del lucchetto dedicata è custodita nel Portachiavi, legata a questo dispositivo e rilasciata solo dopo Touch ID o password dell'account.
- **Linux**: la stessa chiave è custodita nel portachiavi di sistema tramite Secret Service (GNOME Keyring, KWallet). Dove non esiste, la funzione non è disponibile.

Lo sblocco rapido è un lucchetto in più, di tipo proprio: disattivarlo lo rimuove dall'intestazione e dal portachiavi.

### Cosa l'app dice all'utente

Alla prima apertura di ogni cassaforte una schermata breve spiega tre cose: i file sono protetti solo a cassaforte chiusa; i programmi possono lasciare copie fuori dalla cassaforte; conviene attivare la cifratura del disco di sistema. L'app verifica se FileVault o LUKS sono attivi e lo mostra.

## Sincronizzazione, integrità e importazione

Velario non sincronizza nulla: scrive file ordinari che qualsiasi strumento (iCloud, Dropbox, Google Drive, Nextcloud, Syncthing, rsync) può copiare, e regge il fatto che quello strumento lavori mentre la cassaforte è aperta.

### Scritture

- File nuovi e riscritture dell'intestazione: scrittura su file temporaneo nella stessa cartella, `fsync`, poi rinomina atomica.
- Modifiche dentro un file esistente: scrittura diretta dei blocchi toccati, poi aggiornamento dell'intestazione del file. Un'interruzione può lasciare l'ultimo salvataggio incompleto, come su un disco normale, ma non corrompe il resto del file.
- I file temporanei hanno un suffisso riconoscibile e vengono ripuliti all'apertura.

### Più computer sulla stessa cassaforte

Due computer possono tenerla aperta insieme. Non esistono file di blocco, perché nelle cartelle sincronizzate non sono affidabili. Ogni file è indipendente, quindi modifiche a file diversi non si disturbano.

Le modifiche portate dallo strumento di sincronizzazione mentre la cassaforte è aperta compaiono nel disco virtuale entro pochi secondi, al successivo accesso: Velario non tiene in memoria l'elenco delle cartelle oltre quel tempo e non sorveglia i file. Un file sostituito mentre un programma lo tiene aperto va riaperto. La cartella della cassaforte deve essere scaricata per intero sul dispositivo: i segnaposto "solo online" di iCloud e Dropbox non sono supportati, e l'app avvisa se ne trova.

Se due computer modificano lo stesso file, lo strumento di sincronizzazione crea una copia in conflitto con un nome alterato, per esempio `mfzwc...4q (copia in conflitto).v`. Velario riconosce questi schemi, decifra la parte originale del nome e mostra la copia come `relazione (conflitto 2026-12-05).docx` accanto all'originale. Decide l'utente quale tenere. Lo stesso meccanismo vale per l'intestazione: se ne compaiono due versioni, l'app lo segnala e chiede quale tenere.

### Integrità e riparazione

Ogni blocco, nome e intestazione è autenticato: un dato alterato o danneggiato produce un errore di lettura. Fa eccezione un blocco sostituito con una sua versione precedente valida, per manomissione o per una sincronizzazione interrotta a metà: Velario non lo rileva. Rilevarlo richiederebbe un sigillo unico per tutto il file, che rallenta le scritture e moltiplica i conflitti di sincronizzazione. Il comando `velario check` percorre la cassaforte e riporta blocchi illeggibili, cartelle orfane, puntatori senza destinazione e file estranei. `velario check --repair` ricollega le cartelle orfane usando la copia `dirid.v` e sposta ciò che non riesce a collocare in una cartella `Recuperati`.

### Importazione di file esistenti

1. Copia nella cassaforte aperta.
2. Rilettura e confronto con l'originale.
3. Solo se l'utente lo ha chiesto, eliminazione dell'originale: sovrascrittura e cancellazione sui dischi magnetici, semplice cancellazione sugli SSD.
4. Avviso chiaro: sugli SSD l'originale può restare recuperabile, quindi la protezione piena vale per i file nati nella cassaforte e per i dischi di sistema cifrati.

### Copie di sicurezza

La cassaforte chiusa si copia come una cartella qualsiasi. Il documento per l'utente raccomanda almeno una copia su un supporto diverso, perché la cifratura protegge dalla lettura, non dalla perdita.

## File singolo cifrato e invio ad altri

Per cifrare un file o una cartella da mettere in un backup o da mandare a qualcuno, Velario produce file nel formato standard [age](https://github.com/FiloSottile/age), tramite la libreria Rust `age`. Chi riceve può aprirli con Velario o con qualsiasi altro programma compatibile, su qualunque sistema.

- **Per sé**: cifratura con password. Risultato: `foto.jpg.age`.
- **Per altri**: cifratura verso uno o più destinatari, ciascuno identificato dalla propria chiave pubblica. Solo loro possono aprire il file.
- **Cartelle**: impacchettate in un archivio tar e poi cifrate, risultato `cartella.tar.age`.

### Identità e rubrica

- Ogni utente ha un'identità: una coppia di chiavi creata al primo uso. La chiave privata è salvata cifrata con password nella cartella di configurazione dell'app.
- La chiave pubblica è una riga di testo che comincia con `age1`. Si condivide come testo o come codice QR.
- La rubrica associa un nome a una chiave pubblica. All'aggiunta l'app mostra un'impronta breve da confrontare a voce o di persona, perché una chiave ricevuta per email può essere stata sostituita.

### Resistenza ai computer quantistici

Le casseforti usano solo crittografia simmetrica a 256 bit, considerata resistente. Per l'invio ad altri, age 1.3 ha introdotto destinatari ibridi post-quantistici (ML-KEM-768 con X25519, chiavi che cominciano con `age1pq1`), come riportato nella [presentazione della versione 1.3.0](https://www.x-cmd.com/blog/251230). Velario li adotta come predefiniti appena la libreria Rust li supporta. Questo è da verificare in fase 0, perché ho controllato solo l'implementazione di riferimento in Go.

### Cosa non fa

Non firma i file: il destinatario sa che il file è per lui, non chi lo ha mandato. La firma è rinviata a una versione successiva.

## Interfacce

Riga di comando e finestra fanno le stesse cose, perché entrambe parlano con lo stesso agente. Lingue alla prima versione: italiano e inglese.

### Riga di comando

| Comando | Effetto |
| --- | --- |
| `velario create <cartella>` | Crea una cassaforte: chiede la password, propone il recupero |
| `velario unlock <cartella> [--mount <punto>]` | Sblocca e monta |
| `velario lock [<nome>]` oppure `velario lock --all` | Blocca e smonta una cassaforte, o tutte |
| `velario list` | Casseforti note e loro stato |
| `velario key list <cassaforte>` | Elenca i modi per aprirla (lucchetti) |
| `velario key add <cassaforte> --kind <tipo>` | Aggiunge un lucchetto: `password`, `recovery-words`, `recovery-shares`, `emergency-password`, `fido2`, `quick-unlock` |
| `velario key remove <cassaforte> <id>` | Toglie un lucchetto (mai l'ultimo) |
| `velario key change <cassaforte> <id>` | Cambia la password di un lucchetto, o rigenera le parole di recupero |
| `velario header export <cassaforte> <file>` | Salva una copia esterna dell'intestazione |
| `velario header restore <cassaforte> <file>` | Ripristina l'intestazione da una copia |
| `velario check [--repair]` | Verifica e riparazione |
| `velario rekey <cartella> <nuova>` | Ricifra tutto con una chiave principale nuova |
| `velario import <file...> --into <nome>` | Importazione verificata, con `--delete-originals` facoltativo |
| `velario encrypt <file> [--to <contatto>]... [--password]` | Cifra un file o una cartella in formato age |
| `velario decrypt <file.age>` | Decifra un file in formato age |
| `velario identity` e `velario contact` | Identità propria e rubrica |
| `velario config` | Blocco automatico e altre impostazioni |
| `velario open <cartella>` | Aggiunge all'elenco una cassaforte che esiste già |
| `velario help [comando]` | Mostra la guida integrata o l'aiuto di un comando |
| `velario --version` | Stampa la versione |

Le password si leggono dal terminale senza eco, oppure da un descrittore di file per gli script. Mai da argomenti della riga di comando, che restano visibili nell'elenco dei processi. Ogni comando ha un'uscita `--json`.

### Finestra

```text
+--------------------------------------------------------------+
|  Velario                                          [ + Nuova ] |
+--------------------------------------------------------------+
|  Documenti        ~/Dropbox/Documenti.velario                 |
|  (aperta)      si blocca tra 12 min  [Mostra i file] [Blocca]  |
|--------------------------------------------------------------|
|  Foto             /Volumes/Esterno/Foto                       |
|  (chiusa)                                       [Sblocca]     |
|--------------------------------------------------------------|
|  Archivio         ~/Archivio                                  |
|  (chiusa)         disco non collegato                         |
+--------------------------------------------------------------+
|  [Cifra un file...]   [Contatti]   [Impostazioni]             |
+--------------------------------------------------------------+
```

Schermate: elenco delle casseforti; creazione guidata (posizione, password, recupero con conferma delle parole, opzioni avanzate); sblocco; dettaglio di una cassaforte (lucchetti, blocco automatico, sblocco rapido, verifica, esportazione dell'intestazione); cifra e decifra file singolo con trascinamento; contatti; impostazioni; prima installazione, con la guida a macFUSE su macOS.

L'icona nella barra di sistema mostra quante casseforti sono aperte e offre "Blocca tutto". Il campo della password non è copiabile e viene azzerato dopo l'invio.

## Facilità d'uso e guida integrata

Una persona non esperta deve poter creare una cassaforte, usarla e richiuderla senza leggere nulla e senza incontrare un termine tecnico. La guida completa è dentro l'app, consultabile senza rete.

### Regole per la finestra

- **Linguaggio comune**: cassaforte, password, parole di recupero, blocca, sblocca. Parole come chiave principale, lucchetto, Argon2id o FUSE compaiono solo nelle impostazioni avanzate e nella guida tecnica.
- **Un percorso guidato alla creazione**, in quattro passi: dove tenerla, scegli la password, scrivi le parole di recupero, fatto. Ogni passo ha una sola decisione e una spiegazione di due righe.
- **Scelte predefinite sicure**: chi preme sempre "Avanti" ottiene una cassaforte con tutte le protezioni attive. Le opzioni avanzate (recupero a pezzi, chiave hardware, parametri) stanno dietro un pulsante separato.
- **Dopo lo sblocco la cassaforte si apre da sola** nel gestore di file, come una chiavetta appena inserita.
- **Errori che dicono cosa fare**: ogni messaggio spiega cosa è successo, se i file sono al sicuro e qual è il passo successivo. Mai codici o testo tecnico senza spiegazione.
- **Azioni irreversibili sempre confermate**, con le conseguenze scritte in chiaro: rifiutare il recupero, togliere un lucchetto, eliminare gli originali.
- **Stato sempre visibile**: aperta o chiusa, e tra quanto si blocca.
- **Installazione su Mac accompagnata passo per passo**, con immagini, per il componente macFUSE.

### Il foglio di istruzioni

L'app contiene una guida in italiano e in inglese, raggiungibile dal pulsante "Guida" in ogni schermata e dal comando `velario help`. È scritta per chi non è tecnico e si legge in dieci minuti.

1. **Cos'è Velario in cinque righe**: cosa protegge e cosa no.
2. **Primi passi**: creare la prima cassaforte, metterci dei file, bloccarla.
3. **Uso quotidiano**: sbloccare, lavorare, bloccare; il blocco automatico.
4. **Password e parole di recupero**: come sceglierle, dove conservarle, cosa succede se si perdono.
5. **Se qualcosa va storto**: password dimenticata, cassaforte che non si apre, file in conflitto, disco scollegato.
6. **Casseforti su cloud, chiavette e più computer**.
7. **Mandare un file cifrato a un'altra persona**.
8. **Copie di sicurezza**: perché servono comunque.
9. **Domande frequenti e glossario**.

La stessa guida è pubblicata nel repository. Una scheda di una pagina, stampabile, riassume i punti 2, 3 e 4. Oltre alla guida, ogni schermata ha aiuti brevi accanto ai campi.

### Come si verifica

Prima della 1.0 una persona non esperta, senza aiuto, deve riuscire a creare una cassaforte, salvarci un file, bloccarla, riaprirla e recuperarla con le parole di recupero. Ogni punto in cui si ferma è un difetto da correggere.

## Bozzetti delle schermate

I bozzetti fissano contenuto, ordine e parole di ogni schermata. Colori, caratteri e icone restano a chi costruisce. La schermata principale è nella sezione Interfacce.

### Creazione, passo 1 di 4: dove tenerla

```text
+--------------------------------------------------------------+
|  Nuova cassaforte                              Passo 1 di 4  |
+--------------------------------------------------------------+
|  Come vuoi chiamarla?                                        |
|  [ Documenti                                    ]            |
|                                                              |
|  Dove vuoi tenerla?                                          |
|  [ ~/Documenti/Documenti.velario        ] [Scegli...]        |
|                                                              |
|  (i) Puoi metterla dove vuoi: sul computer, su una           |
|      chiavetta o in una cartella del cloud. I file           |
|      dentro restano illeggibili per chiunque altro.          |
|                                                              |
|  [Guida]                             [Annulla]  [Avanti >]   |
+--------------------------------------------------------------+
```

### Creazione, passo 2 di 4: la password

```text
+--------------------------------------------------------------+
|  Nuova cassaforte                              Passo 2 di 4  |
+--------------------------------------------------------------+
|  Scegli una password                                         |
|  [ ************************            ] [Mostra]            |
|  Robustezza:  [##########------]  buona                      |
|                                                              |
|  Ripetila                                                    |
|  [ ************************            ]                     |
|                                                              |
|  [Proponimi una frase sicura]                                |
|                                                              |
|  (!) Nessuno può recuperare questa password al posto tuo.    |
|      Al prossimo passo prepariamo una via di riserva.        |
|                                                              |
|  [Guida]                            [< Indietro] [Avanti >]  |
+--------------------------------------------------------------+
```

### Creazione, passo 3 di 4: le parole di recupero

```text
+--------------------------------------------------------------+
|  Nuova cassaforte                              Passo 3 di 4  |
+--------------------------------------------------------------+
|  Scrivi queste 24 parole su un foglio, in ordine.            |
|  Servono per rientrare se dimentichi la password.            |
|                                                              |
|   1 abandon    7 orbit     13 velvet    19 stone             |
|   2 river      8 candle    14 marble    20 ocean             |
|   3 ...        9 ...       15 ...       21 ...               |
|   (24 parole in quattro colonne)                             |
|                                                              |
|  (!) Chi trova il foglio può aprire la cassaforte.           |
|      Conservalo in un posto sicuro, non sul computer.        |
|                                                              |
|  [Opzioni avanzate...]   [Non voglio una via di riserva]     |
|                                                              |
|  [Guida]                    [< Indietro] [Le ho scritte >]   |
+--------------------------------------------------------------+
```

"Le ho scritte" porta a una verifica: l'app chiede tre parole a caso, per esempio la 4, la 11 e la 20. "Non voglio una via di riserva" apre una conferma che dice: "Se dimentichi la password i file saranno persi per sempre. Nessuno potrà recuperarli."

### Creazione, passo 4 di 4: fatto

```text
+--------------------------------------------------------------+
|  Nuova cassaforte                              Passo 4 di 4  |
+--------------------------------------------------------------+
|  La cassaforte "Documenti" è pronta ed è aperta.             |
|                                                              |
|  Come si usa:                                                |
|   1. Metti i file nella cartella che si è appena aperta.     |
|   2. Lavoraci come con una cartella normale.                 |
|   3. Quando hai finito premi "Blocca". Si blocca anche       |
|      da sola dopo 15 minuti o quando chiudi il computer.     |
|                                                              |
|  (i) I file sono protetti quando la cassaforte è chiusa.     |
|                                                              |
|  [Leggi la guida]                               [Ho capito]  |
+--------------------------------------------------------------+
```

### Sblocco

```text
+----------------------------------------------+
|  Sblocca "Documenti"                         |
+----------------------------------------------+
|  Password                                    |
|  [ ********************     ] [Mostra]       |
|                                              |
|  [Ho dimenticato la password]                |
|                                              |
|                     [Annulla]  [Sblocca]     |
+----------------------------------------------+
```

"Ho dimenticato la password" porta all'inserimento delle parole di recupero e poi alla scelta di una password nuova. Con password sbagliata: "Password non corretta. I tuoi file sono al sicuro. Riprova."

### Dettaglio di una cassaforte

```text
+--------------------------------------------------------------+
|  < Indietro     Documenti                     (aperta)       |
+--------------------------------------------------------------+
|  Posizione      ~/Documenti/Documenti.velario                |
|  Si blocca   tra 12 minuti    [Mostra i file]  [Blocca ora]   |
|--------------------------------------------------------------|
|  Modi per aprirla                                            |
|   Password                  attiva           [Cambia]        |
|   Parole di recupero        attive           [Rigenera]      |
|   Password d'emergenza      non attiva       [Aggiungi]      |
|   Chiave hardware           non attiva       [Aggiungi]      |
|   Sblocco rapido            spento           [Attiva]        |
|--------------------------------------------------------------|
|  Blocco automatico                                           |
|   [x] Quando il computer va in stop                          |
|   [x] Quando si blocca lo schermo                            |
|   [x] Dopo [ 15 ] minuti senza uso                           |
|--------------------------------------------------------------|
|  Manutenzione                                                |
|   [Controlla integrità]  [Salva copia dell'intestazione]     |
|   [Importa file...]      [Rimuovi dall'elenco]               |
+--------------------------------------------------------------+
```

### Cifra un file da mandare o archiviare

```text
+--------------------------------------------------------------+
|  Cifra un file                                               |
+--------------------------------------------------------------+
|  +--------------------------------------------------------+  |
|  |   Trascina qui un file o una cartella  [Scegli...]     |  |
|  +--------------------------------------------------------+  |
|                                                              |
|  Chi deve poterlo aprire?                                    |
|   ( ) Solo io, con una password                              |
|   (o) Queste persone:   [x] Mario Rossi   [ ] Anna Bianchi   |
|                         [+ Aggiungi contatto]                |
|                                                              |
|  Risultato:  relazione.pdf.age   in  ~/Scrivania             |
|                                                              |
|  [Guida]                              [Annulla]  [Cifra]     |
+--------------------------------------------------------------+
```

### Primo avvio su Mac

```text
+--------------------------------------------------------------+
|  Benvenuto in Velario                          Passo 1 di 3  |
+--------------------------------------------------------------+
|  Per mostrare le casseforti come dischi, Velario ha          |
|  bisogno di un componente gratuito chiamato macFUSE.         |
|                                                              |
|   1. Premi "Scarica macFUSE": si apre il sito ufficiale.     |
|   2. Apri il file scaricato e segui l'installazione.         |
|   3. Torna qui: Velario si accorge da sola quando è pronta.  |
|                                                              |
|  Stato:  macFUSE non ancora installato                       |
|                                                              |
|  [Guida con immagini]                    [Scarica macFUSE]   |
+--------------------------------------------------------------+
```

### Icona nella barra di sistema

```text
  [V]  2 casseforti aperte
  ------------------------------
   Documenti      si blocca tra 12 min
   Foto           si blocca tra 3 min
  ------------------------------
   Blocca tutto
   Apri Velario
   Guida
   Esci (blocca tutto)
```

### Esempio di messaggio d'errore

```text
+--------------------------------------------------------------+
|  Un file della cassaforte è danneggiato                      |
+--------------------------------------------------------------+
|  "bilancio-2025.xlsx" non si può leggere: i dati sul disco   |
|  sono stati alterati o rovinati.                             |
|                                                              |
|  Gli altri file non sono coinvolti.                          |
|                                                              |
|  Cosa puoi fare: ripristina questo file da una copia di      |
|  sicurezza, oppure controlla tutta la cassaforte.            |
|                                                              |
|  [Dettagli tecnici]      [Controlla la cassaforte]  [Chiudi] |
+--------------------------------------------------------------+
```

## Verifica e qualità

Poiché il codice è scritto da agenti AI e un errore crittografico non si vede a occhio, nessuna modifica entra nel ramo principale senza superare tutti i controlli seguenti, eseguiti in automatico a ogni proposta.

### Librerie crittografiche

| Funzione | Libreria prevista | Stato della verifica |
| --- | --- | --- |
| XChaCha20-Poly1305 | `chacha20poly1305` (RustCrypto) | Revisione di NCC Group pubblicata nel febbraio 2020 su AES-GCM e ChaCha20-Poly1305 di RustCrypto ([rapporto](https://www.nccgroup.com/research/public-report-rustcrypto-aesgcm-and-chacha20pluspoly1305-implementation-review/)) |
| AES-256-SIV | `aes-siv` (RustCrypto) | Da verificare nel Task 1 della tappa 1 |
| Argon2id | `argon2` (RustCrypto) | Da verificare nel Task 1 della tappa 1 |
| HKDF, HMAC, SHA-256 | `hkdf`, `hmac`, `sha2` (RustCrypto) | Da verificare nel Task 1 della tappa 1 |
| Numeri casuali | Generatore del sistema operativo tramite `getrandom` | Da verificare nel Task 1 della tappa 1 |
| Azzeramento della memoria | `zeroize`, `secrecy` | Da verificare nel Task 1 della tappa 1 |
| Parole di recupero, SLIP-39, FIDO2, portachiavi | Da scegliere | Da scegliere nel piano della tappa che le usa |

"Da verificare" significa: versione corrente, manutenzione attiva, revisioni indipendenti esistenti, avvisi di sicurezza noti. Dove una libreria non convince, l'alternativa è `aws-lc-rs` o `ring`. Le versioni sono fissate e ogni aggiornamento passa da una revisione esplicita.

### Controlli automatici

- **Vettori di prova ufficiali** per ogni primitiva: RFC 8439 e bozza XChaCha, RFC 5297, RFC 9106, RFC 5869, vettori BIP-39 e SLIP-39.
- **Vettori di prova del formato**: una raccolta di casseforti di esempio con chiavi note, pubblicata con la specifica. Ogni versione futura deve aprirle tutte.
- **Test basati su proprietà**: qualsiasi sequenza di scritture, letture, troncamenti e rinomine sulla cassaforte dà lo stesso risultato della stessa sequenza su una cartella normale.
- **Fuzzing** di tutto ciò che legge dati non fidati: intestazione, intestazioni dei file, blocchi, nomi. Obiettivo: mai un crash, mai contenuto accettato senza autenticazione.
- **Test di manomissione**: ogni bit alterato in ogni parte del formato deve produrre un errore.
- **Test del filesystem** sul disco montato: una suite di conformità POSIX dove applicabile, più scenari reali (salvataggio da editor, copia di alberi grandi, file da decine di gigabyte, interruzione improvvisa).
- **Test su supporti reali**: exFAT, APFS, ext4, e una cartella sincronizzata tra un Mac e un Linux.
- **Dipendenze**: `cargo audit` e `cargo deny` a ogni modifica, `cargo vet` per tracciare chi ha rivisto cosa. `unsafe` vietato in `velario-format` e `velario-vault`.
- **Seconda lettura**: ogni modifica a `velario-format` è riletta da un agente diverso da quello che l'ha scritta, con il solo compito di cercare errori rispetto alla specifica.

### Revisione umana

Prima della versione 1.0 pubblica, un esperto indipendente di crittografia applicata rivede la specifica del formato e il crate `velario-format`. Fino ad allora ogni rilascio è marcato come anteprima, con l'avviso di non affidargli l'unica copia dei propri file. Edo può usarla prima, tenendo copie di sicurezza.

### Stabilità del formato

Dalla 1.0 il formato versione 1 resta leggibile per sempre. Cambiamenti incompatibili prendono un nuovo numero di versione e uno strumento di migrazione.

## Distribuzione e fasi di sviluppo

Velario è gratuita e a codice aperto, sviluppata in un repository pubblico su GitHub. Ogni fase termina con qualcosa di usabile e collaudato.

### Fasi

| Fase | Cosa produce | Si chiude quando |
| --- | --- | --- |
| 0. Prototipi | Disco virtuale di prova su macOS con macFUSE e FSKit; una schermata in Slint e una in iced; scheda di verifica di ogni libreria | È scelto il backend macOS, la libreria grafica e l'elenco delle librerie. Il codice dei prototipi si butta |
| 1. Formato | Specifica scritta del formato versione 1; `velario-format` con vettori di prova, fuzzing e test di manomissione | Tutti i controlli della sezione Verifica passano sul crate |
| 2. Cassaforte su Linux | `velario-vault`, `velario-mount` per Linux, agente, comandi `create`, `unlock`, `lock`, `list`, `check`, lucchetti password e 24 parole | Edo usa una cassaforte reale su Linux per il lavoro quotidiano |
| 3. macOS | Backend macOS, installazione guidata di macFUSE, blocco automatico su entrambe le piattaforme | La stessa cassaforte si apre da Mac e da Linux tramite una cartella sincronizzata |
| 4. Finestra | `velario-gui` completa, icona nella barra di sistema, italiano e inglese | Tutto ciò che fa il terminale si fa dalla finestra |
| 5. Lucchetti avanzati | Recupero a pezzi SLIP-39, password d'emergenza, chiave FIDO2, sblocco rapido, `rekey` | Ogni tipo di lucchetto ha i suoi test di andata e ritorno |
| 6. File singolo | `velario-age`, identità, rubrica, codici QR | Un file cifrato da Velario si apre con lo strumento `age` di riferimento e viceversa |
| 7. Pacchetti | Rilasci firmati e riproducibili per tutte le piattaforme | Installazione pulita verificata su macOS e su Debian, Ubuntu, Fedora, Arch e openSUSE |
| 8. Revisione e 1.0 | Revisione esterna, correzioni, versione 1.0 | Il revisore non ha rilievi aperti di gravità alta |

Telefono e Windows vengono dopo la 1.0.

### Pacchetti

- **Linux**: eseguibili statici (musl) per x86-64 e ARM64, che girano su qualsiasi distribuzione; in aggiunta AppImage, pacchetti `.deb` e `.rpm`, e una ricetta per AUR. Flatpak solo se il montaggio FUSE dall'interno del suo isolamento risulta praticabile.
- **macOS**: immagine `.dmg` universale, firmata e autenticata da Apple, più una formula Homebrew.
- **Rilasci**: compilazioni riproducibili, somme di controllo e firme pubblicate con ogni versione, così chiunque può verificare che l'eseguibile corrisponde al codice.
- **Aggiornamenti**: l'app non si aggiorna da sola e non contatta la rete. Un controllo delle nuove versioni è facoltativo e spento di default.

### Documentazione

Specifica del formato, modello di minaccia in linguaggio semplice, guida per l'utente in italiano e inglese, guida al recupero da seguire in emergenza, politica per la segnalazione di vulnerabilità.

## Decisioni, proposte e punti aperti

### Deciso da Edo

- macOS e ogni distribuzione Linux; qualsiasi tipo di file; sicurezza massima a cassaforte chiusa, con il limite dichiarato a cassaforte aperta.
- Cassaforte montata come disco, più file singolo cifrato, anche per altre persone.
- Recupero proposto alla creazione e rifiutabile: 24 parole di default, pezzi divisi come opzione avanzata, password d'emergenza aggiungibile. Copia di sicurezza dell'intestazione sempre presente.
- Chiave hardware supportata ma facoltativa.
- Finestra e terminale. Tutto in Rust. Codice scritto da agenti AI.
- Casseforti ovunque. Nomi cifrati, struttura appiattita, dimensioni mascherate.
- Blocco automatico con i tempi indicati. Sblocco rapido spento di default, attivabile per cassaforte.
- Formato proprio. Telefono possibile in futuro.
- Nome Velario. Codice aperto, gratuita, installazione guidata di macFUSE.

### Proposte mie, da confermare leggendo

| Scelta | Proposta | Alternativa |
| --- | --- | --- |
| Cifrario dei contenuti | XChaCha20-Poly1305: nonce casuali sicuri, veloce anche senza accelerazione hardware | AES-256-GCM |
| Codifica dei nomi | Base32 minuscolo, sicuro sui dischi che ignorano maiuscole e minuscole | Base64, nomi più corti ma a rischio di collisione su exFAT e APFS |
| Parametri della password | Argon2id con 1 GiB di memoria, almeno 1 secondo | Profilo da 256 MiB per chi prevede il telefono |
| Lingua delle parole di recupero | Lista inglese BIP-39, la più diffusa | Lista italiana BIP-39 |
| Chiave hardware | Standard FIDO2, usata insieme alla password | Usata da sola, senza password |
| Processo separato per le chiavi | Agente in background, finestra e terminale come clienti | Un solo processo, più semplice ma con le chiavi accanto alla libreria grafica |
| macOS minimo | Versioni ancora aggiornate da Apple: macFUSE con FSKit da 15.4, FUSE-T sulle precedenti | Solo da 15.4 in poi, con un solo backend da mantenere |
| File singolo | Formato age, firma dei file rinviata | Formato proprio |
| Licenza | MIT oppure Apache-2.0 a scelta di chi usa il codice. Edo ha lasciato la scelta a me. È la consuetudine in Rust, è compatibile con tutte le librerie previste e non ostacola una futura app per iPhone, cosa che la GPL renderebbe difficile sull'App Store | GPL-3.0, che obbliga chi modifica e ridistribuisce a pubblicare il codice |
| Lingue | Italiano e inglese | Solo inglese |

### Punti aperti che spettano a Edo

- **Account Apple Developer**: firmare e far autenticare l'app per macOS richiede un'iscrizione annuale a pagamento presso Apple. Senza, gli utenti Mac vedono un blocco di sicurezza all'installazione. Edo se ne occupa più avanti. Fino ad allora su Mac l'app si compila e si usa in locale, e restano in sospeso lo sblocco con Touch ID e la distribuzione ad altri utenti Mac.
- **Revisione esterna**: ha un costo, da preventivare in fase 8. In alternativa si resta in anteprima e si cerca una revisione volontaria della comunità.
- **Licenza**: decisa, MIT oppure Apache-2.0.

Le prove su hardware reale (chiavette, sincronizzazione tra due computer, chiave hardware) le esegue Edo a sviluppo concluso, seguendo una lista di controllo prodotta insieme al codice. Fino ad allora la verifica è solo automatica.

### Lasciato a chi costruisce

Codifica esatta dei campi dell'intestazione; protocollo tra agente e clienti; struttura interna dei crate; scelta delle librerie non crittografiche; schemi dei nomi delle copie in conflitto per ciascun servizio cloud; dettagli grafici delle schermate.

### Fonti

- [Architettura di sicurezza delle casseforti Cryptomator](https://docs.cryptomator.org/security/vault/)
- [Annuncio di macFUSE 5.1.0](https://macfuse.github.io/2025/10/30/macfuse-5.1.0.html)
- [README di fuser 0.18.0](https://docs.rs/crate/fuser/0.18.0/source/README.md)
- [Rapporto NCC Group su AES-GCM e ChaCha20-Poly1305 di RustCrypto](https://www.nccgroup.com/research/public-report-rustcrypto-aesgcm-and-chacha20pluspoly1305-implementation-review/)
- [Presentazione di age 1.3.0](https://www.x-cmd.com/blog/251230)

Padmé, RFC 9106, SLIP-39, BIP-39 e FIDO2 hmac-secret sono citati a memoria e vanno riletti alla fonte in fase 1.
