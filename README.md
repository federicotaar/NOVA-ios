<p align="center">
  <img src="assets/1-icon1024.png" width="104" alt="NOVA">
</p>
<h1 align="center">NOVA</h1>
<p align="center"><strong>Studio, persone e giornata. In un unico posto.</strong></p>
<p align="center">Una dashboard per iPhone con compiti, voti, orario, assistente AI e chat.</p>
<p align="center">
  <a href="#installazione">Installazione</a> · <a href="#anteprima">Anteprima</a> · <a href="#stato-del-progetto">Stato del progetto</a> · <a href="#privacy-e-controllo">Privacy</a>
</p>

---


## La tua giornata, a colpo d'occhio

NOVA riunisce il lavoro scolastico e gli strumenti per organizzarlo: compiti e verifiche, calendario, voti, orario e promemoria. L'assistente AI è una chat a cui chiedere aiuto; amici e gruppi hanno conversazioni separate.

Il progetto è finito e resta aperto solo alle segnalazioni di bug. Una build disponibile al download non significa che ogni funzione sia stata verificata su ogni dispositivo.

## Anteprima

<table>
  <tr>
    <td align="center"><img src="assets/1-chat-list.png" width="250" alt="Elenco chat NOVA con contenuti dimostrativi"><br><strong>Chat</strong><br>Assistente e conversazioni in un solo elenco.</td>
    <td align="center"><img src="assets/2-composer-preview.png" width="250" alt="Anteprima del composer Liquid Glass in sviluppo, con tastiera e messaggi sintetici"><br><strong>Liquid Glass · In sviluppo</strong><br>Anteprima del composer nativo.</td>
  </tr>
</table>

Screenshot reali di una build di sviluppo nel simulatore iOS, con dati e messaggi sintetici. Non sono chat di utenti reali. Il secondo screenshot mostra lavoro in corso, non una promessa che ogni release abbia già lo stesso risultato su iPhone.

## Già presente nell'app

| Area | Cosa offre |
| --- | --- |
| **Dashboard** | Compiti manuali, calendario, prossime verifiche, batteria e meteo su richiesta. |
| **Scuola** | Collegamento a ClasseViva per importare dati del registro, voti e orario modificabile. |
| **Assistente** | Chat AI con provider a scelta e chiave personale; lettura della foto dell'orario con i provider compatibili e permessi per le azioni. |
| **Persone** | Account NOVA, username, profili, richieste di amicizia, messaggi e gruppi. |
| **Mappa amici** | Condivisione della posizione facoltativa e modalità Fantasma. Nessuna condivisione da attivare per usare il resto dell'app. |
| **Widget** | Orario, lezioni, fine scuola e calendario. La disponibilità dei dati dipende dalla firma e dall'accesso all'App Group. |
| **Notifiche** | Promemoria locali e integrazione ntfy per avvisi sociali. Richiedono configurazione e permessi; non sono un servizio push nativo APNs. |

"Presente" descrive la funzione disponibile nel progetto, non una garanzia di assenza di bug. Per i limiti pratici, leggi le note di installazione e lo stato qui sotto.

## Stato del progetto

| Stato | Attività | Verifica |
| --- | --- | --- |
| ✅ **Completato** | Implementazione Liquid Glass | Composer, navigazione con lente Apple, rifrazione ai bordi e controlli della mappa. Controlli automatici su simulatore in CI; la resa su iPhone si conferma con l'uso. |
| ✅ **Completato** | Impostazioni organizzate | Pagina opaca a sezioni, scorrimento sotto l'intestazione separato, interruttori nativi Apple e controlli glass. Controlli automatici su simulatore in CI. |
| ✅ **Completato** | Avvisi al centro | Messaggi di stato poco sopra il centro con vetro nativo, lontani dalla barra. Controlli automatici su simulatore in CI. |
| ✅ **Completato** | Pulsanti glass in tutta l'app | Superfici native Apple per i pulsanti di azione e selezione, con tocchi e permessi invariati. Controlli automatici su simulatore in CI. |
| ✅ **Completato** | Ritorno dalla chat AI all'elenco | Visibilità dell'elenco corretta; test di navigazione automatici in CI. |
| ✅ **Completato** | Avatar e isolamento account | Foto del profilo nella navigazione, visibilità tra amici accettati e credenziali legate al singolo account, con test automatici in CI. |
| ✅ **Completato** | Foto, vocali e notifiche | Controlli automatici su simulatore per riproduzione, chat e avvisi. |
| ✅ **Completato** | Consegna delle correzioni | Correzioni pubblicate nelle release versionate fino alla 2026.11.9.1. |

Il progetto è considerato finito: resta aperto solo alle segnalazioni di bug, dall'app (scuoti il telefono) o dai canali di supporto. Le istruzioni sono in [SUPPORT.md](SUPPORT.md). Le verifiche automatiche girano su simulatore con dati sintetici e non sostituiscono la conferma su ogni dispositivo.

## Installazione

1. Apri [Releases](https://github.com/federicotaar/NOVA-ios/releases) e scegli una versione, leggendo le sue note. Le versioni precedenti restano disponibili.
2. Scarica il file `.ipa` della versione scelta. È **non firmato**: serve un metodo di sideloading, per esempio AltStore o Sideloadly.
3. Per aggiornare, mantieni lo stesso identificativo dell'app e installa sopra la copia esistente. Non cancellare l'app come primo tentativo per correggere un problema.

**Requisiti:** iOS 17 o successivo. I nuovi controlli Liquid Glass richiedono iOS 26; sui sistemi precedenti resta l'interfaccia alternativa.

La firma gratuita ha limiti di durata e di App ID. I widget possono richiedere un App ID aggiuntivo. La sincronizzazione tra app e widget può essere limitata se l'App Group non è disponibile con la firma usata.

## Privacy e controllo

- L'account NOVA può salvare online configurazione e dati dell'app per il ripristino. Il progetto non va descritto come "tutto solo sul telefono".
- Credenziali ClasseViva e chiavi dei servizi restano sul dispositivo e non fanno parte del backup NOVA. Le richieste ai servizi usati dall'app passano ai rispettivi fornitori.
- Le conversazioni sociali usano il backend NOVA. Non sono dichiarate cifrate end-to-end.
- La condivisione della posizione è facoltativa. Fantasma disattiva la visibilità; gli orari di aggiornamento contano, e una posizione vecchia non è una posizione in diretta.
- Il codice ntfy personale è privato: non pubblicarlo in screenshot o segnalazioni.

## Limiti da conoscere

- iOS decide quando concedere attività in background. Non c'è una promessa di controllo continuo del registro o di aggiornamenti istantanei ad app chiusa.
- Promemoria e notifiche dipendono dai permessi e dalla configurazione del dispositivo. L'integrazione ntfy richiede l'app ntfy e l'iscrizione al proprio codice.
- Dalla versione 2026.11.28.2, in **Impostazioni > Servizi > Assistente AI**, scegli Groq, Gemini, OpenAI, Anthropic o Ollama Cloud. Inserisci la chiave del provider scelto e tocca **Verifica e salva chiave**. Serve una connessione; Ollama Cloud non supporta la ricerca web o la lettura delle immagini in NOVA. Le risposte AI possono sbagliare: controlla i dati importanti prima di usarli.
- Le immagini del simulatore non sostituiscono una verifica sul telefono. Le release di prova possono avere difetti aperti.

## Struttura

```text
Sources/NOVA/NOVAApp.swift    Interfaccia e integrazioni native iOS
Sources/NOVA/nova.html        Dashboard e logica dell'app locale
Sources/NOVAWidget/           Widget iOS
.github/workflows/           Build e controlli automatici
```

Le build vengono pubblicate come release versionate. Le vecchie release vengono conservate, non sostituite dal file di una nuova versione.

### Verifica contratto backend

Dalla radice del repository, esegui `python3 Scripts/check_backend_contract.py`. Il controllo distingue i campi rifiutati dal backend (uscita 1) da un endpoint irraggiungibile o una risposta non valida (uscita 2). Non richiede credenziali.

### Verifica sincronizzazione foto

Il ripristino del profilo attende il backup account prima di confrontare la foto locale con quella condivisa agli amici. I due caricamenti non partono più in parallelo; le copie in conflitto restano da scegliere, senza sovrascritture automatiche. Se il profilo sul server non contiene una foto, la nuova versione può sincronizzare la foto già conservata sul telefono del proprietario. Non ricostruisce immagini assenti e non copia foto da altri account.

I pulsanti nativi rispettano la dimensione del testo del controllo originale e restano sotto la barra di navigazione, senza spostare i bersagli di tocco. Le schermate di verifica restano separate dai dati reali.

### Copertura controlli personalizzati

La migrazione include il pulsante Nuova chat, giorni del calendario, azioni dei compiti, scelte a chip, reazioni e pulsanti testuali. Le righe chat con foto e anteprima conservano il contenuto originale: la loro presentazione resta da verificare separatamente. Nessun bersaglio di tocco, conferma o permesso viene sostituito.


---

## Note di rilascio

### 2026.11.28.2 - Assistente: provider AI a scelta, risposte con grassetto e link tappabili
In Impostazioni > Servizi > Assistente AI ora scegli il cervello dell'assistente tra Groq, Gemini, OpenAI, Anthropic e Ollama Cloud: salvi una o piu chiavi API, che restano solo nel Portachiavi dell'iPhone e vanno solo al provider scelto, mai ai server NOVA. L'app verifica la chiave contro il provider prima di salvarla e puoi cambiare scelta quando vuoi; Groq resta il default e la chiave gia salvata continua a valere senza fare niente. Le risposte del bot ora mostrano il grassetto e i link si toccano per aprirli, e gli errori Groq spiegano la causa. Controlli: compilazione, contratto backend e navigazione legacy verdi, menu provider fotografato dal simulatore, percorso Groq completo con ricerca web reale, autenticazione dei 5 endpoint verificata dal vivo (chiavi errate riconosciute correttamente), modello Ollama confermato dalla lista live. Non verificato: le conversazioni con chiavi Gemini, OpenAI, Anthropic e Ollama vere si confermano alla prima chiave inserita; Ollama Cloud non ha ricerca web ne lettura immagini. Dati, impostazioni e chat preservati; installare sopra la stessa app senza disinstallare.

### 2026.11.28.1 - Assistente: orbe vero di ThinkingOrbs e ricerca su tutto internet
L'orbe dell'assistente ora è quello vero di ThinkingOrbs (libreria aperta con licenza MIT, importata dal sito ufficiale libraries.dev): sfere e forme di puntini animate diverse per ogni stato (sta pensando, cerca sul web, collegando, ti ascolto), al posto della copia fatta in casa. La ricerca ora va su tutto internet, non solo su Wikipedia e Notizie Google: cerca con DuckDuckGo e, se non risponde, con Bing, sempre dal telefono e senza costi, quindi l'assistente risponde anche a domande su persone e fatti pubblici citando le fonti per nome. Controlli automatici: compilazione, contratto backend e test su simulatore verdi (run 46133665211), orbe fotografato dal simulatore in ogni stato, motori di ricerca verificati dal vivo con la query reale. Non verificato su iPhone reale: le animazioni in movimento e il giro completo della ricerca dall'IP del telefono si confermano con questa build. Dati, impostazioni e chat preservati; installare sopra la stessa app senza disinstallare.

### 2026.11.27.3 - Assistente: cerca davvero sul web, orbe piu leggibile, foto profilo auto-riparata
L'assistente NOVA ora cerca davvero sul web quando servono informazioni attuali o pubbliche: interroga Wikipedia in italiano e Notizie Google direttamente dal telefono (senza costi aggiuntivi), l'orbe mostra "Cerco sul web…" mentre cerca e la risposta cita le fonti per nome. L'orbe resta visibile almeno un secondo e mezzo anche quando la risposta arriva subito, cosi lo stato si legge. Se la foto profilo salvata in precedenza e troppo grande, l'app la ridimensiona da sola all'apertura del profilo e Salva torna a funzionare. Controlli automatici: compilazione e contratto backend verdi (run 46073670261), endpoint di ricerca verificati dal vivo. Non verificato su iPhone reale: il giro completo della ricerca (domanda, orbe che cambia, risposta con fonti) si conferma con questa build. Dati, impostazioni e chat preservati; installare sopra la stessa app senza disinstallare.

### 2026.11.27.2 - Assistente: orbe diverso per stato, fotocamera scanner, bolle ridisegnate
Assistente NOVA nell'app (nella build precedente il rinnovamento era solo nel bot lab di prova): orbe animato in testa alla chat, con un disegno diverso per ogni stato (barre verticali per sta pensando, sfera di punti per cerca sul web, arco aperto rotante per collegando, sfera di punti con calotta luminosa per ti ascolto), fotocamera scanner a metà schermo in stile lettore QR dal nuovo pulsante nel campo di scrittura, e bolle ridisegnate (i tuoi messaggi a destra con il colore dell'app, quelli di NOVA a sinistra). Quando invii un messaggio l'orbe mostra collegando e poi sta pensando; gli stati cerca sul web e ti ascolto esistono ma in questa build l'assistente non li attiva ancora. Controlli automatici su simulatore con screenshot dell'assistente reale in ogni stato e di ogni schermata con dati sintetici (run 45970562566). Non verificato su iPhone reale: la fotocamera reale nello scanner (sul simulatore l'anteprima è nera) e le animazioni in movimento si confermano con questa build. Dati, impostazioni e chat preservati; installare sopra la stessa app senza disinstallare.

### 2026.11.27.1 - Pacchetto scuola e chat, assistente rinnovato
Scuola: agenda dei compiti e orario delle lezioni importati da ClasseViva, sezione assenze nel registro (recuperate al login), obiettivo voto per materia, grafico dell'andamento dei voti e avviso quando arriva un voto nuovo. Pagella condivisibile e, solo se attivata dall'utente, medie visibili agli amici (spenta di default). Chat: ricerca nella conversazione, messaggi salvati, sondaggi da 2 a 4 opzioni, segnalazione e blocco utente con lista bloccati nelle impostazioni, stato del profilo. Temi: colore dell'app a scelta nelle impostazioni. Home: verifiche di gruppo e selettore badge nel profilo. Assistente NOVA: chat rinnovata con orbe animato di punti che mostra lo stato (sta pensando, cerca sul web, collegando, ti ascolto) e fotocamera scanner a metà schermo in stile lettore QR per fotografare pagine ed esercizi. Controlli automatici su simulatore con dati sintetici e screenshot di ogni schermata (run 45958002809 e precedenti). Non verificato su iPhone reale in questa build: l'avviso voto-nuovo (notifica), la fotocamera reale nello scanner (sul simulatore l'anteprima è nera) e le animazioni in movimento; il comportamento si conferma installando questa build. Dati e impostazioni preservati; installare sopra la stessa app senza disinstallare.

### 2026.11.26.1 - Tour iniziale e conto alla rovescia delle verifiche nei gruppi
Novità: quattro schede di presentazione al primo avvio dopo la configurazione (Home, registro, chat, mappa). Si saltano con Salta e si rivedono da Impostazioni > Tour dell'app; restano sul telefono e non inviano dati. Nei gruppi, chi gestisce il gruppo imposta la prossima verifica con materia e data da Info gruppo > Verifica: il conto alla rovescia compare per tutti i membri in cima al gruppo e nell'elenco chat, e si modifica o rimuove dalla stessa schermata. Il server conserva solo materia e data impostate, visibili ai membri del gruppo. Controlli automatici su simulatore con dati sintetici: percorso completo del tour con flag salvati solo sul telefono, ciclo imposta-modifica-aggiorna della verifica con trasporto sintetico, screenshot di ogni schermata (run 45666414530). Il comportamento sul tuo iPhone si conferma con questa build. Dati e impostazioni preservati; installare sopra la stessa app senza disinstallare.

### 2026.11.9.1 - Widget orario: tolleranza ai dati non validi
Segnalazione widget senza orari delle lezioni su Home e blocco schermo: una lezione con orario non valido o campi mancanti poteva azzerare l'intero orario del widget invece di saltare solo quella lezione. Ora il widget ignora la lezione non valida e mostra le altre; se i dati dell'orario mancano o non sono leggibili, il widget lo dichiara invece di sembrare aggiornato. Controlli automatici su simulatore 25/25 con dati sintetici: decodifica con lezioni non valide, payload vuoti o tronchi, stati vuoto e non valido espliciti, entry per Home e blocco schermo, resa PNG di ogni famiglia di widget (run 42614818059). Non confermato che questa fosse la causa della segnalazione: il comportamento si conferma sul dispositivo con questa build. Dati e impostazioni preservati; installare sopra la stessa app senza disinstallare.

Aggiornamenti nell'app: il controllo delle nuove versioni non riconosceva più le release dopo il cambio di nome dell'account GitHub, quindi nessuna build installata mostrava l'avviso di aggiornamento. Ora accetta il nome attuale e quello precedente del repository ufficiale, e solo quelli. Controlli automatici 15/15 su simulatore: nome attuale accettato, nome precedente accettato, repository o account esterni rifiutati, collegamento non sicuro rifiutato. Le build già installate non mostrano l'avviso per questa versione: questa va installata manualmente una volta; da questa in poi l'avviso torna a funzionare.
