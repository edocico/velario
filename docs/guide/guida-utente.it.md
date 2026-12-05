# Guida di Velario

Prima stesura. Questa guida è il "foglio di istruzioni" che l'app mostrerà dal pulsante **Guida** e dal comando `velario help`. Descrive il comportamento previsto dal documento di progetto: va riletta e corretta a ogni tappa, nello stesso cambiamento che modifica il comportamento che descrive. La versione inglese (`user-guide.en.md`) si scrive alla tappa 4.

Tempo di lettura: dieci minuti.

## 1. Cos'è Velario in cinque righe

Velario tiene i tuoi file in una **cassaforte**: una cartella che, quando è chiusa, contiene solo dati illeggibili. Quando la sblocchi con la tua password, la cassaforte compare sul computer come una chiavetta, e ci lavori con i tuoi programmi di sempre. Quando la blocchi, sparisce e torna illeggibile.

**Cosa protegge.** Se ti rubano il computer, perdi una chiavetta, o qualcuno entra nel tuo spazio cloud, nessuno può leggere i file, né sapere come si chiamano.

**Cosa non protegge.** Mentre la cassaforte è aperta, i file sono leggibili da te e quindi anche da un virus o da una persona che sta usando il tuo computer in quel momento. Per questo Velario la richiude da sola quando non la usi.

## 2. Primi passi

### Installare Velario

Questa parte si completa alla tappa dei pacchetti, quando esisteranno i file da scaricare. Conterrà, per Mac e per ciascuna famiglia di Linux: da dove scaricare, come controllare che il file scaricato sia autentico, come installare, come disinstallare (le casseforti non vengono mai toccate). Su Linux serve il componente di sistema FUSE 3 (pacchetto `fuse3`), che molte distribuzioni hanno già: se manca, Velario lo dice al primo avvio con il comando per installarlo. Su Mac serve il componente gratuito macFUSE: Velario ti accompagna passo per passo.

### Creare la prima cassaforte

1. Apri Velario e premi **Nuova**.
2. **Dove tenerla.** Dalle un nome e scegli dove metterla: sul computer, su una chiavetta, o in una cartella del cloud.
3. **Password.** Scegline una lunga. Una frase di più parole è meglio di una parola complicata. Se non sai cosa scegliere, premi **Proponimi una frase sicura**.
4. **Parole di recupero.** Velario ti mostra 24 parole. Scrivile su un foglio, nell'ordine, e mettilo in un posto sicuro lontano dal computer. Sono la tua via di riserva se dimentichi la password. Velario ti chiederà di ridigitarne alcune per avere la certezza che le hai scritte.
5. **Fatto.** La cassaforte si apre da sola.

### Metterci dei file

Trascina i file nella cassaforte aperta, come faresti con una chiavetta. Da quel momento sono protetti ogni volta che la cassaforte è chiusa.

Se i file esistevano già sul computer, l'originale resta dov'era. Puoi chiedere a Velario di eliminarlo dopo la copia, ma sappi che sui dischi moderni un file cancellato può restare recuperabile per un po'. La protezione piena vale per i file creati direttamente dentro la cassaforte. Per il resto, tieni attiva la protezione del disco del tuo sistema (FileVault su Mac, la cifratura del disco su Linux): Velario ti dice se lo è.

### Bloccarla

Premi **Blocca**. La cassaforte sparisce dal computer. Fatto.

## 3. Uso quotidiano

- **Sbloccare:** apri Velario, scegli la cassaforte, premi **Sblocca**, digita la password.
- **Lavorare:** apri, modifica e salva i file dalla cassaforte come da qualsiasi cartella.
- **Bloccare:** premi **Blocca**, oppure **Blocca tutto** dall'icona di Velario in alto (Mac) o nella barra (Linux).

### Il blocco automatico

Velario blocca la cassaforte da sola:

- quando il computer va in sospensione o chiudi il portatile;
- quando si blocca lo schermo;
- dopo 15 minuti in cui non hai usato nessun file della cassaforte;
- quando esci o spegni.

Puoi cambiare questi tempi nel dettaglio della cassaforte. Salva sempre il lavoro prima di allontanarti: se un programma ha un file aperto e non salvato quando scatta il blocco, le modifiche non salvate si perdono.

### Lo sblocco rapido

Puoi scegliere di sbloccare con l'impronta (Mac) o senza ridigitare la password (Linux). È comodo, ma significa che chi riesce a entrare nel tuo account sul computer può aprire la cassaforte. È spento finché non lo attivi tu, cassaforte per cassaforte.

## 4. Password e parole di recupero

**Nessuno può recuperare la tua password al posto tuo.** Non esiste un "password dimenticata" via email. È ciò che rende la cassaforte sicura.

| Hai | Puoi aprire la cassaforte? |
| --- | --- |
| La password | Sì |
| Le parole di recupero | Sì, e scegli una password nuova |
| Né l'una né le altre | No. I file sono persi per sempre |

**Dove tenere le parole di recupero.** Su carta, in un posto dove le troveresti tu e non un estraneo: una cassetta di sicurezza, un cassetto chiuso a chiave, da una persona di cui ti fidi. Non in una foto sul telefono, non in un file sul computer, non in una email.

**Chi trova il foglio può aprire la cassaforte.** Se temi che qualcuno l'abbia visto, apri il dettaglio della cassaforte e premi **Rigenera** accanto a "Parole di recupero": da quel momento le parole vecchie non aprono più questa cassaforte. Attenzione: aprono ancora le copie fatte prima, cioè le copie di sicurezza e le versioni precedenti conservate dal cloud. Se quelle copie possono finire in mani sbagliate, crea una cassaforte nuova e spostaci i file.

**Opzioni avanzate** (non servono per cominciare):

- **Recupero diviso in pezzi:** invece di un solo foglio, ne ottieni per esempio tre, e ne bastano due qualsiasi. Un foglio da solo non serve a niente a chi lo trova.
- **Password d'emergenza:** una seconda password, lunga e casuale, da tenere in un gestore di password.
- **Chiave hardware:** un piccolo dispositivo USB da inserire insieme alla password. Senza la chiave hardware, la password da sola non basta.

## 5. Se qualcosa va storto

| Cosa succede | Cosa fare |
| --- | --- |
| Ho dimenticato la password | Nella finestra di sblocco premi **Ho dimenticato la password** e inserisci le 24 parole. Poi scegli una password nuova |
| "Password non corretta" ma sono sicuro che è giusta | Controlla il blocco maiuscole e la lingua della tastiera. I tuoi file sono al sicuro |
| La cassaforte non compare nell'elenco | Se sta su un disco esterno o una chiavetta, collegalo. Altrimenti premi **Nuova**, poi **Apri una cassaforte che esiste già**, e indica la cartella |
| "Manca la serratura della cassaforte" | Il piccolo file che contiene le serrature è andato perso o si è rovinato. Premi **Ripristina** e indica la copia che avevi salvato (capitolo 8) |
| "Un file della cassaforte è danneggiato" | Gli altri file non sono coinvolti. Ripristina quel file da una copia di sicurezza. Per un controllo completo premi **Controlla integrità** |
| Vedo due copie dello stesso file, una con scritto "conflitto" | Hai modificato lo stesso file da due computer. Aprile entrambe, tieni quella giusta, elimina l'altra |
| "Un programma sta ancora usando dei file" quando blocco | Chiudi quel programma e riprova. Se blocchi comunque, le modifiche non salvate si perdono |
| Su Mac: "macFUSE non è installato" | Velario ha bisogno di un componente gratuito per mostrare le casseforti. Segui i passi a schermo: scarica, installa, torna a Velario |
| Il computer si è spento all'improvviso | Riapri la cassaforte. Può mancare l'ultimo salvataggio del file su cui lavoravi; gli altri file non sono toccati |

## 6. Casseforti su cloud, chiavette e più computer

- **Cloud:** metti la cassaforte dentro la cartella del tuo servizio (iCloud Drive, Dropbox, Google Drive, OneDrive, Nextcloud e simili). Il servizio vede solo dati illeggibili. Imposta la cartella come "sempre disponibile su questo dispositivo": i file "solo online" non funzionano.
- **Più computer:** installa Velario su ognuno e apri la stessa cassaforte con la stessa password. Evita di modificare lo stesso file su due computer nello stesso momento.
- **Chiavette e dischi esterni:** blocca la cassaforte prima di scollegare. Sulle chiavette più vecchie (formato FAT32) un singolo file non può superare 4 GB: Velario ti avvisa.
- **Cosa vede chi guarda la cassaforte chiusa:** quanti file e cartelle ci sono, più o meno quanto è lungo ogni nome, più o meno quanto è grande ogni file, e quando è stato modificato. Non vede i nomi, i contenuti, né quale cartella sta dentro quale.

## 7. Mandare un file cifrato a un'altra persona

1. Premi **Cifra un file** e trascina il file o la cartella.
2. Scegli chi deve poterlo aprire:
   - **Solo io, con una password**: per una copia di sicurezza o una chiavetta.
   - **Queste persone**: scegli dai tuoi contatti. Solo loro potranno aprirlo.
3. Premi **Cifra**. Ottieni un file che finisce in `.age`, da mandare come vuoi.

**Aggiungere un contatto.** Fatti mandare il suo **indirizzo Velario**: una riga di testo che comincia con `age1`, oppure un codice QR. Lo trova in Velario alla voce **Il mio indirizzo**. Un indirizzo si può dare a chiunque: serve solo a cifrare file per quella persona, non ad aprirli. Quando lo aggiungi, Velario mostra un **codice di verifica**: confrontalo con il tuo contatto a voce o di persona, per avere la certezza che nessuno abbia sostituito l'indirizzo lungo la strada.

**Il tuo indirizzo.** Per ricevere file, manda agli altri il tuo indirizzo Velario. Non ti verrà mai chiesto altro: se qualcuno ti chiede un file segreto o una password per "aggiungerti", non darglieli.

Chi riceve può aprire il file con Velario o con qualsiasi programma compatibile con lo standard "age".

## 8. Copie di sicurezza

Velario protegge i file da chi non deve leggerli. **Non li protegge dalla perdita.** Se il disco si rompe, la cassaforte si rompe con lui.

- Tieni almeno una copia della cassaforte su un altro supporto. Si copia come una cartella qualsiasi, anche da chiusa.
- Dal dettaglio della cassaforte premi **Salva copia della serratura** e conserva quel piccolo file in un altro posto. La serratura è ciò che collega la tua password ai file: senza di essa la password non basta. La copia non permette a nessuno di aprire la cassaforte senza la password.

## 9. Domande frequenti

**Velario manda qualcosa su internet?** No. Non contatta nessun server e non raccoglie dati.

**Qualcuno, Velario compreso, può aprire la mia cassaforte senza password?** No. Non esiste una chiave di servizio.

**Posso cambiare la password?** Sì, dal dettaglio della cassaforte. È immediato, i file non vengono toccati.

**Posso avere più casseforti?** Sì, quante vuoi, ognuna con la sua password.

**Quanto spazio occupa in più?** Fino a circa il 12% in più, per nascondere la dimensione reale dei file.

**Posso aprire la cassaforte dal telefono?** Non ancora.

**Posso usarla senza la finestra?** Sì, con il comando `velario` dal terminale. `velario help` mostra tutti i comandi.

## Glossario

- **Cassaforte:** la cartella protetta che contiene i tuoi file.
- **Aperta / chiusa:** se è aperta la vedi come un disco e i file sono leggibili; se è chiusa è illeggibile per chiunque.
- **Parole di recupero:** 24 parole che aprono la cassaforte se dimentichi la password.
- **Blocco automatico:** la chiusura che Velario fa da sola quando non usi la cassaforte.
- **Sblocco rapido:** aprire con l'impronta o senza ridigitare la password.
- **Contatto:** una persona a cui puoi mandare file che solo lei può aprire.
- **Serratura della cassaforte:** il piccolo file che collega la tua password ai file. Nei documenti tecnici si chiama intestazione.
- **Indirizzo Velario:** la riga di testo che dai agli altri perché possano mandarti file cifrati.
- **Codice di verifica:** un codice breve per controllare a voce che un indirizzo sia quello giusto.
- **Chiave hardware:** un piccolo dispositivo USB da usare insieme alla password.

## Scheda di una pagina (da stampare)

1. **Sblocca:** apri Velario, scegli la cassaforte, digita la password.
2. **Lavora:** usa la cassaforte come una chiavetta.
3. **Blocca:** premi Blocca quando hai finito. Si blocca anche da sola.
4. **Password:** nessuno può recuperarla per te.
5. **Parole di recupero:** su carta, in un posto sicuro, mai sul computer.
6. **Copia di sicurezza:** tieni una copia della cassaforte altrove.
7. **Ricorda:** i file sono protetti quando la cassaforte è chiusa.
