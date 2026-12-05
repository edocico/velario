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

## Questioni aperte

| N. | Questione | Chi decide | Quando serve |
| --- | --- | --- | --- |
| A1 | Come eseguire il piano della tappa 1: un agente per task con revisore, oppure una sola sessione | Edo | Prima di iniziare il codice |
| A2 | Backend macOS definitivo e libreria grafica | Edo, su relazione dei prototipi | Tappa 0-bis |
| A3 | Conferma della decisione T17 | Edo | Prima della tappa 2 |
| A4 | Account Apple Developer | Edo | Tappe 5 (Touch ID) e 7 |
| A5 | Revisione esterna: a pagamento o volontaria | Edo | Tappa 8 |
| A6 | Quando rendere pubblico il repository | Edo | Al più tardi alla tappa 7 |
| A7 | Su quali computer e servizi cloud Edo eseguirà le prove manuali | Edo | Tappa 8 |
| A8 | Due nomi che differiscono solo per maiuscole (o per forma Unicode) nella stessa cartella: su Linux sono due file, su macOS il disco virtuale non può mostrarli entrambi. Va deciso come presentarli su Mac | Edo, su proposta nel piano | Tappa 3 |
| A9 | Il documento di progetto dice "casseforti note" nell'elenco: va deciso dove l'app ricorda l'elenco delle casseforti e come si aggiunge una cassaforte esistente | Edo, su proposta nel piano | Tappa 2 |
