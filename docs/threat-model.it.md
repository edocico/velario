# Da cosa protegge Velario, in parole semplici

Questo documento spiega a chi usa o valuta Velario cosa può aspettarsi e cosa no. La versione tecnica è nelle sezioni 1 e 15 di `docs/format/velario-vault-format-v1.md`.

## La regola

**I file sono protetti quando la cassaforte è chiusa.** Quando è aperta, sono leggibili da te e da qualsiasi programma che gira con il tuo utente.

## Situazioni concrete

| Situazione | I file sono al sicuro? | Perché |
| --- | --- | --- |
| Ti rubano il portatile spento o con la cassaforte chiusa | Sì | Sul disco ci sono solo dati cifrati. Senza password non si aprono |
| Perdi una chiavetta con una cassaforte | Sì | Come sopra |
| Qualcuno entra nel tuo account cloud | Sì | Vede dati cifrati. Sa quanti file hai, circa quanto pesano e quando li hai modificati, non cosa sono |
| Il fornitore del cloud guarda i tuoi dati | Sì | Come sopra |
| Un tecnico ripara il tuo computer con la cassaforte chiusa | Sì | |
| Un altro utente dello stesso computer curiosa nel disco | Sì, se non è amministratore | Anche a cassaforte aperta, il disco virtuale è visibile solo a te. Un amministratore del computer, invece, può arrivare ai file di una cassaforte aperta |
| Qualcuno prova milioni di password con computer potenti | Sì, se la password è buona | Con le impostazioni normali ogni tentativo costa circa un secondo e molta memoria. Una frase di sei parole casuali resiste; "estate2026" no |
| Lasci il computer acceso e sbloccato con la cassaforte aperta | **No** | Chi si siede al tuo posto vede i file. Per questo esiste il blocco automatico |
| Hai un virus mentre la cassaforte è aperta | **No** | Il virus agisce come te |
| Qualcuno trova il foglio con le parole di recupero | **No** | Quel foglio apre la cassaforte |
| Hai rigenerato le parole di recupero, ma qualcuno ha una copia vecchia della cassaforte | **No**, per quella copia | Le parole vecchie aprono ancora le copie fatte prima: copie di sicurezza e versioni precedenti nel cloud |
| Qualcuno conosce la password del tuo account e hai attivato lo sblocco rapido | **No** | Lo sblocco rapido si fida del tuo account |
| Qualcuno ti obbliga a dire la password | **No** | Velario non ha casseforti nascoste |
| Avevi i file in chiaro sul disco prima di metterli nella cassaforte | In parte | Le copie vecchie possono restare recuperabili sul disco. Attiva la cifratura del disco di sistema |
| Un programma salva una copia temporanea fuori dalla cassaforte | In parte | Alcuni programmi lo fanno (anteprime, file recenti, salvataggi automatici). Velario non può impedirlo |
| Qualcuno con accesso alla cassaforte chiusa la manomette | Non può leggere né falsificare | Può però cancellare file, rimettere una versione vecchia di un file o rimettere un file che avevi eliminato, senza che Velario se ne accorga. Tieni copie di sicurezza |
| Il disco si rompe | **No** | La cifratura non sostituisce le copie di sicurezza |

## Cosa vede chi guarda una cassaforte chiusa

- Che è una cassaforte Velario.
- Quante voci ci sono in ogni cartella, e se sono file, cartelle o collegamenti.
- Più o meno quanto è lungo il nome di ogni file.
- La dimensione di ogni file, arrotondata per eccesso.
- Quando ogni file è stato modificato, e quali parti di un file grande sono cambiate.

Non vede: i contenuti, i nomi, quale cartella sta dentro quale.

## Cosa serve da parte tua

1. Una password lunga, che non usi altrove.
2. Le parole di recupero su carta, al sicuro.
3. Bloccare la cassaforte quando ti allontani (o lasciare attivo il blocco automatico).
4. Tenere attiva la cifratura del disco di sistema (FileVault, LUKS).
5. Una copia di sicurezza della cassaforte su un altro supporto.
6. Tenere il computer aggiornato e libero da programmi sospetti.

## Stato attuale

Velario è in sviluppo e non è ancora stata rivista da un esperto indipendente. Fino a quella revisione non affidarle l'unica copia dei tuoi file.
