# Registro delle decisioni

Ogni riga è una decisione presa, con chi l'ha presa e perché. Una decisione si cambia solo aggiungendo una riga nuova che la sostituisce, mai modificando quella vecchia. "Edo" significa deciso o approvato esplicitamente dal proprietario del progetto; "Proposta accettata" significa proposta dall'agente di progettazione e approvata con il documento di progetto.

## Prodotto

| N. | Data | Decisione | Chi | Motivo |
| --- | --- | --- | --- | --- |
| P1 | 2026-12-05 | Velario gira su macOS e su ogni distribuzione Linux | Edo | Requisito iniziale |
| P2 | 2026-12-05 | Qualsiasi tipo di file, cartelle comprese | Edo | Requisito iniziale |
| P3 | 2026-12-05 | Protezione massima a cassaforte chiusa; nessuna promessa a cassaforte aperta | Edo | Nessuna app di cifratura può proteggere file aperti da chi controlla la sessione |
| P4 | 2026-12-05 | Modalità principale: cassaforte montata come disco virtuale | Edo | Il contenuto in chiaro non viene mai scritto su disco |
| P5 | 2026-12-05 | Funzione secondaria: file singolo cifrato, anche per altre persone | Edo | Backup e invio |
| P6 | 2026-12-05 | Contenitore unico tipo VeraCrypt scartato | Edo | Incompatibile con cloud, richiede permessi di amministratore |
| P7 | 2026-12-05 | App per Edo, progettata per essere distribuita | Edo | |
| P8 | 2026-12-05 | Finestra e riga di comando, entrambe | Edo | |
| P9 | 2026-12-05 | Le casseforti devono poter stare ovunque | Edo | Dischi, chiavette, cloud, più computer |
| P10 | 2026-12-05 | Nome: Velario | Edo | Scelto tra Scrigno, Forziere, Velario, Custode |
| P11 | 2026-12-05 | Codice aperto, app gratuita | Edo | Una cifratura non ispezionabile non merita fiducia |
| P12 | 2026-12-05 | Su Mac l'app guida l'installazione di macFUSE | Edo | Componente esterno accettato |
| P13 | 2026-12-05 | Usabile con relativa facilità da chi non è esperto; interfaccia chiara | Edo | |
| P14 | 2026-12-05 | Guida ("foglio di istruzioni") chiara e completa dentro l'app | Edo | |
| P15 | 2026-12-05 | Massima compatibilità possibile: macOS ancora aggiornati, Linux kernel 5.4+, tutti i dischi e cloud comuni | Edo | Tabella nel documento di progetto |
| P16 | 2026-12-05 | Telefono possibile in futuro; il formato non deve impedirlo | Edo | |
| P17 | 2026-12-05 | Lingue: italiano e inglese | Proposta accettata | |
| P18 | 2026-12-05 | Punto di montaggio predefinito `~/Velario/<nome>` | Proposta accettata | |
| P19 | 2026-12-05 | Firma dei file singoli rinviata a dopo la 1.0 | Proposta accettata | |
| P20 | 2026-12-05 | Destinatari post-quantistici predefiniti per l'invio ad altri appena la libreria Rust li supporta | Proposta accettata | |
| P21 | 2026-12-05 | Parole per l'utente: "indirizzo Velario" per la chiave pubblica, "codice di verifica" per l'impronta, "serratura della cassaforte" per l'intestazione, "mostra i file" per aprire nel gestore di file una cassaforte già aperta. Mai "identità" nell'interfaccia | Proposta dell'agente dopo la rilettura | "Identità" in age include la chiave privata: chiederla o offrirla sarebbe pericoloso |
| P22 | 2026-12-05 | Nessun pulsante "Stampa" per le parole di recupero | Proposta dell'agente dopo la rilettura, da confermare | La stampa passa dalla coda di stampa e permette "Salva come PDF": contraddice la regola che le parole non vanno mai su disco |

## Sicurezza e chiavi

| N. | Data | Decisione | Chi | Motivo |
| --- | --- | --- | --- | --- |
| S1 | 2026-12-05 | Password principale con Argon2id, circa 1 secondo e 1 GiB per tentativo | Proposta accettata | Rende impraticabile la forza bruta |
| S2 | 2026-12-05 | Recupero proposto alla creazione e rifiutabile con avviso: 24 parole di default, pezzi divisi come opzione avanzata, password d'emergenza aggiungibile | Edo | Equilibrio tra rischio di perdita e rischio di ritrovamento |
| S3 | 2026-12-05 | Copia di sicurezza dell'intestazione sempre presente, più esportazione | Edo | Un'intestazione corrotta equivale a perdere tutto |
| S4 | 2026-12-05 | Chiave hardware supportata ma facoltativa | Edo | Edo non ne possiede una |
| S5 | 2026-12-05 | Chiave hardware secondo lo standard FIDO2, usata insieme alla password; aggiungendola sostituisce il lucchetto con sola password | Proposta accettata | Con entrambi i lucchetti la chiave non aggiunge protezione |
| S6 | 2026-12-05 | Blocco automatico: sospensione, blocco schermo, cambio utente, 15 minuti di inattività, uscita | Edo | |
| S7 | 2026-12-05 | Sblocco rapido spento di default, attivabile per cassaforte con avviso | Edo | Chi entra nell'account apre la cassaforte |
| S8 | 2026-12-05 | Livello di riservatezza 2: nomi cifrati, struttura appiattita, dimensioni mascherate | Edo | Compatibile con cloud; il livello 3 richiederebbe un contenitore unico |
| S9 | 2026-12-05 | Nessuna crittografia inventata; solo librerie verificate; formato pubblico; revisione umana prima della 1.0 | Proposta accettata | Il codice è scritto da agenti AI |
| S10 | 2026-12-05 | Un file o blocco riportato a una versione precedente valida non viene rilevato | Proposta accettata | Rilevarlo rallenta le scritture e moltiplica i conflitti; stesso limite di Cryptomator |
| S11 | 2026-12-05 | Importazione: copia, verifica, eliminazione degli originali solo su richiesta, con avviso sugli SSD | Proposta accettata | Sugli SSD la cancellazione sicura non è garantibile |
| S12 | 2026-12-05 | Parole di recupero dalla lista inglese BIP-39 | Proposta accettata | La più diffusa |
| S13 | 2026-12-05 | Niente rete, telemetria o aggiornamento automatico | Proposta accettata | |
| S14 | 2026-12-05 | Mai l'estensione kernel di macFUSE | Proposta accettata | Obbliga ad abbassare la sicurezza di avvio del Mac |
| S15 | 2026-12-05 | Password di almeno 12 caratteri, senza regole su maiuscole o simboli; stima della robustezza; proposta di una frase casuale di 6 parole | Proposta accettata | |
| S16 | 2026-12-05 | Le parole di recupero compaiono una sola volta e si confermano ridigitandone tre; mai salvate su disco né copiate negli appunti | Proposta accettata | |
| S17 | 2026-12-05 | L'ultimo lucchetto non si può togliere; togliere l'ultimo lucchetto di recupero richiede conferma | Proposta accettata | |
| S18 | 2026-12-05 | Un lucchetto compromesso richiede `rekey`: cassaforte nuova con chiave principale nuova | Proposta accettata | Un'intestazione vecchia con quel lucchetto resta valida |
| S19 | 2026-12-05 | La protezione verso altri utenti del computer vale per utenti senza privilegi di amministratore | Rilettura indipendente | Un amministratore può sempre arrivare ai file di una cassaforte aperta |
| S20 | 2026-12-05 | Il costo "1 secondo e 1 GiB per tentativo" si dichiara solo per i parametri predefiniti | Rilettura indipendente | Il profilo per telefono usa 256 MiB |

## Tecnica

| N. | Data | Decisione | Chi | Motivo |
| --- | --- | --- | --- | --- |
| T1 | 2026-12-05 | Tutto in Rust, interfaccia grafica compresa, senza motore web | Edo | Riduce la superficie d'attacco |
| T2 | 2026-12-05 | Codice scritto interamente da agenti AI | Edo | |
| T3 | 2026-12-05 | Formato proprio, non compatibile con Cryptomator | Edo | Servono più lucchetti, chiave hardware, dimensioni mascherate |
| T4 | 2026-12-05 | Contenuti: XChaCha20-Poly1305, blocchi da 64 KiB, nonce casuali da 24 byte | Proposta accettata | Nonce casuali sicuri, veloce senza accelerazione hardware |
| T5 | 2026-12-05 | Nomi: AES-256-SIV legato a cartella e tipo, base32 minuscolo | Proposta accettata | Valido su dischi che ignorano maiuscole e minuscole |
| T6 | 2026-12-05 | Chiave del file separata dalla lunghezza e mai riscritta | Proposta accettata | Una scrittura interrotta non può rendere illeggibile il file (rilievo del revisore) |
| T7 | 2026-12-05 | Tipo e posizione di ogni voce autenticati | Proposta accettata | Impedisce di trasformare file in link e di creare cicli (rilievo del revisore) |
| T8 | 2026-12-05 | Limiti su tutti i parametri letti prima dell'autenticazione | Proposta accettata | Un'intestazione manomessa non deve bloccare il computer (rilievo del revisore) |
| T9 | 2026-12-05 | Mascheramento Padmé senza modifiche, anche sui file molto grandi | Proposta accettata | Non si modificano schemi pubblicati |
| T10 | 2026-12-05 | Un processo agente possiede chiavi e dischi; finestra e terminale sono clienti | Proposta accettata | La libreria grafica resta lontana dalle chiavi |
| T11 | 2026-12-05 | Linux: FUSE tramite `fuser`; macOS: macFUSE con FSKit da 15.4, FUSE-T sulle precedenti | Proposta accettata | Da confermare con il prototipo |
| T12 | 2026-12-05 | Libreria grafica tra Slint e iced, da scegliere con un prototipo | Proposta accettata | |
| T13 | 2026-12-05 | File singolo nel formato standard age | Proposta accettata | Chi riceve non deve installare Velario |
| T14 | 2026-12-05 | Terminale e agente statici su Linux; finestra con le librerie grafiche del sistema | Proposta accettata | Una finestra statica non può caricare Wayland, X11 o OpenGL |
| T15 | 2026-12-05 | Nessun file di blocco; i conflitti di sincronizzazione sono mostrati all'utente | Proposta accettata | I file di blocco non sono affidabili nelle cartelle sincronizzate |
| T16 | 2026-12-05 | Segnaposto "solo online" dei cloud non supportati | Proposta accettata | |
| T18 | 2026-12-05 | Nessun collegamento fisico; proprietario e permessi non salvati, tranne il bit di eseguibilità | Proposta accettata | |
| T19 | 2026-12-05 | Dalla 1.0 il formato 1 resta leggibile per sempre | Proposta accettata | |
| T20 | 2026-12-05 | Al massimo 32 lucchetti per cassaforte; sigla della suite `VLR1-XC20P-AES256SIV-HKDFSHA256-ARGON2ID` | Piano della tappa 1 | |
| T21 | 2026-12-05 | Cinque sottochiavi (aggiunta la chiave dei record); AAD del lucchetto = identificativo cassaforte + identificativo lucchetto; base64url canonico | Specifica, dopo la rilettura | Il resto dei parametri del lucchetto è coperto dal `mac` dell'intestazione |
| T22 | 2026-12-05 | JSON dell'intestazione rigoroso: rifiutati membri sconosciuti (tranne in `extra`), duplicati, numeri non interi, BOM, byte in coda | Rilettura indipendente | Due implementazioni devono accettare e rifiutare le stesse intestazioni |
| T23 | 2026-12-05 | I vettori dell'intestazione si verificano leggendo e autenticando, non byte per byte | Rilettura indipendente | La serializzazione JSON non è canonica |
| T24 | 2026-12-05 | Padmé definito fino a 2^63 − 1; oltre, errore | Rilettura indipendente | Evita il trabocco vicino a 2^64 |
| T25 | 2026-12-05 | Lucchetti `recovery-shares`, `password-fido2`, `quick-unlock`: derivazione della chiave definitiva, contenuto di `extra` provvisorio fino alla tappa 5 | Rilettura indipendente | Parametri SLIP-39 e FIDO2 non ancora fissati |
| T26 | 2026-12-05 | Password in un tipo dedicato `Password` azzerato alla distruzione | Rilettura indipendente | `Secret<N>` ha lunghezza fissa |
| T27 | 2026-12-05 | Se una libreria prevista è da rifiutare ci si ferma e si chiede a Edo; nessuna sostituzione automatica | Rilettura indipendente | Non è verificato che un'alternativa unica copra tutte le primitive |
| T17 | 2026-12-05 | Se il record della lunghezza è danneggiato, la lettura normale dà errore; solo la riparazione esplicita espone il contenuto alla lunghezza arrotondata | Proposta dell'agente, da confermare | Il documento di progetto dice che il file "si apre comunque"; la specifica restringe questo alla riparazione per non restituire in silenzio zeri in coda |

## Progetto e processo

| N. | Data | Decisione | Chi | Motivo |
| --- | --- | --- | --- | --- |
| O1 | 2026-12-05 | Licenza: MIT oppure Apache-2.0 | Edo ha delegato la scelta | Consuetudine Rust, compatibile con le librerie, non ostacola una futura app per iPhone |
| O2 | 2026-12-05 | Le prove su hardware reale le esegue Edo a sviluppo concluso | Edo | |
| O3 | 2026-12-05 | Account Apple Developer: se ne occupa Edo più avanti | Edo | Fino ad allora restano in sospeso Touch ID e distribuzione su Mac |
| O4 | 2026-12-05 | Repository `edocico/velario`, privato | Edo | Si rende pubblico per decisione di Edo |
| O5 | 2026-12-05 | I documenti devono essere il più dettagliati possibile | Edo | |
| O6 | 2026-12-05 | Prima di scrivere codice, documenti completi e repository pronto | Edo | |
| O7 | 2026-12-05 | Sviluppo a tappe, un piano approvato per tappa | Proposta accettata | |
| O8 | 2026-12-05 | Rilettura indipendente di tutti i documenti prima di portarli sul ramo principale | Edo | Due revisori: crittografia e coerenza |
| O9 | 2026-12-05 | La copia del documento di progetto nel repository è quella che fa fede | Proposta dell'agente | Evita due versioni divergenti |

## Questioni aperte

| N. | Questione | Chi decide | Quando serve |
| --- | --- | --- | --- |
| A1 | Come eseguire il piano della tappa 1. La seconda lettura e l'indipendenza del Task 12a richiedono comunque agenti distinti: la scelta è tra un agente nuovo per ogni task oppure una sessione principale che delega solo riletture e Task 12a | Edo | Prima di iniziare il codice |
| A2 | Backend macOS definitivo e libreria grafica | Edo, su relazione dei prototipi | Tappa 0-bis |
| A3 | Conferma della decisione T17 | Edo | Prima della tappa 2 |
| A4 | Account Apple Developer | Edo | Tappe 5 (Touch ID) e 7 |
| A5 | Revisione esterna: a pagamento o volontaria | Edo | Tappa 8 |
| A6 | Quando rendere pubblico il repository | Edo | Al più tardi alla tappa 7 |
| A7 | Su quali computer e servizi cloud Edo eseguirà le prove manuali | Edo | Tappa 8 |
| A8 | Due nomi che differiscono solo per maiuscole (o per forma Unicode) nella stessa cartella: su Linux sono due file, su macOS il disco virtuale non può mostrarli entrambi. Va deciso come presentarli su Mac | Edo, su proposta nel piano | Tappa 3 |
| A10 | Chi esegue il lavoro su Mac (tappe 0-bis, 3 e parte della 4) e quando: gli agenti lavorano su Linux e senza un Mac devono fermarsi. Possibilità: Edo collega il suo Mac al progetto quando servono quelle tappe; oppure si usano macchine macOS in affitto o di integrazione continua, con limiti da verificare | Edo | Prima della tappa 0-bis |
| A11 | Conferma di P22 (nessun pulsante Stampa per le parole di recupero) | Edo | Tappa 4 |
| A12 | Blocco per inattività quando un programma tiene aperto un file ma non legge né scrive da 15 minuti. Proposta: l'inattività si misura su letture e scritture, quindi si blocca comunque, con un avviso un minuto prima; sospensione e blocco schermo forzano sempre | Edo, su proposta nel piano | Tappa 2 |
| A13 | Lista di parole e lingua della frase casuale proposta come password. Proposta: lista italiana di parole comuni se la lingua dell'app è l'italiano, lista inglese EFF altrimenti; da verificare l'esistenza di una lista italiana adatta | Edo, su proposta nel piano | Tappa 2 |
| A14 | Parametri SLIP-39 e disponibilità di una libreria matura. Se non esiste, implementarlo dalla specifica contrasta con la regola "nessuna crittografia scritta in proprio": servirebbe una decisione esplicita, oppure rinunciare al recupero a pezzi nella 1.0 | Edo | Tappa 5 |
| A15 | FIDO2: identificativo del servizio (`rp_id`) e politica di verifica dell'utente (PIN della chiave sì o no) | Edo, su proposta nel piano | Tappa 5 |
| A16 | Supporto dei destinatari post-quantistici nella libreria Rust `age`: da verificare sulle note di rilascio ufficiali, non su articoli di terzi | Agente, poi Edo | Tappa 6 |
| A17 | Pacchetto Flatpak sì o no | Edo, su proposta nel piano | Tappa 7 |
| A18 | Passi esatti dell'installazione guidata su Mac (il bozzetto mostra solo il passo 1 di 3) e variante con FUSE-T | Agente, dopo i prototipi | Tappa 3 |
| A19 | Attivare la segnalazione privata di vulnerabilità su GitHub (Settings, Security) | Edo | Quando il repository diventa pubblico |
| A20 | Creazione guidata, passo 1: nome e posizione sono due campi nella stessa schermata, mentre la regola è "una sola decisione per schermata". Proposta: proporre già nome e posizione predefiniti, così chi preme Avanti non deve decidere nulla | Edo | Tappa 4 |
| A9 | Il documento di progetto dice "casseforti note" nell'elenco: va deciso dove l'app ricorda l'elenco delle casseforti e come si aggiunge una cassaforte esistente | Edo, su proposta nel piano | Tappa 2 |
