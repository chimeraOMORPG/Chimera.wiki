# Server install
## Cosa si intende per server
La parte server viene installata come servizio, che si tratti del gateway, dell'autenticazione o del server di gioco; questo perché solitamente rimane sempre attivo, viene riavviato automaticamente in caso di problemi ed è ottimizzato rispetto al normale avvio da desktop environment tramite doppio click.<br>
Solitamente, a seconda del sistema operativo dell'host, si riesce a controllare le risorse e le preferenze in maniera più granulare, ad esempio il comportamento in caso di arresto improvviso, in che ordine temporale avviare il servizio, a quale altro servizio legarlo etc. etc.<br>
Ovviamente puoi sempre avviarlo con un doppio click ;-)<br>
## LINUX (with systemd)
Consiglio una distribuzione Linux senza Desktop Environmenment, personalmente utilizzo Ubuntu server lts<br>
Potreste utilizzare il seguente script systemd per avviare un server Chimèra:<br>
`sudo nano /etc/systemd/system/chimera_gw_server`<br>
Riempire il file con questo testo (avendo cura di MODIFICARE user e userGroup con i vostri).

`Description=Chimera gateway server under Godot Engine`<br>
`After=network.target`<br>
`Wants=network.target`<br>
`StartLimitIntervalSec=0`<br>
`[Service]`<br>
`Type=simple`<br>
`Restart=always`<br>
`RestartSec=1`<br>
`User=user`<br>
`Group=userGroup`<br>
`WorkingDirectory=path`<br>
`ExecStart=path/gw.sh -v`<br>
`SyslogIdentifier=ChimeraGW`<br>
`StandardOutput=journal`<br>
`StandardError=journal`<br>
`[Install]`<br>
`WantedBy=multi-user.target`<br>
Salvare e chiudere.

Aggiornare il demone systemd sui cambiamenti effettuati:<br>
`sudo systemctl daemon-reload`

Provare ad avviare il server con:<br>
`sudo systemctl start chimera_gw_server`

Se tutto funziona rendere permanenti le modifiche con:<br>
`sudo systemctl chimera_gw_server enable`

Fatto questo modo potete vedere il log utilizzando journal:
`journalctl -u chimera_gw_server`

In tutte le operazioni qui sopra il tasto TAB vi è amico per l'auto completamento ;-)
# setting.ini

Tutti i componenti di Chimèra:
* Gateway-server
* Authentication-server
* Game-server
* Game-client

hanno delle impostazioni di base che possono essere modificate.<br>
La prima volta che queste applicazioni vengono avviate verificano la presenza del file "settings.ini" nella cartella corrente e nel caso mancasse lo creano con i valori di default cioè dei valori medi che nella maggior parte dei casi rappresentano la configurazione migliore, questi dati vengono poi ricaricati ad ogni avvio; in caso si voglia ripristinare i valori di base è sufficiente cancellare questo file.
## Nota per i programmatori
Quando avviate il programma, lo script settings.gd scansiona la sua struttura alla ricerca di variabili il cui nome termina con "INI", allo stesso tempo apre il file settings.ini nella directory corrente e confronta i sui dati con le variabili presenti in tutti gli script del programma.
Il risultato finale è quello di caricare in memoria tutti i valori trovati nel file .ini, sostituirli a quelli di default caricati all'avvio del programma e successivamente salvare nuovamente TUTTE le variabili che terminano con il suffisso "INI" con i rispettivi valori, nel file settings.ini.
Se si effettuano modifiche al codice, ad esempio se si aggiunge una variabile in uno script esistente o in uno nuovo, sarà sufficiente che il suo nome termini con il suffisso "INI" affinché sia possibile modificarne il valore nel fine .ini senza dover riaprire ogni volta il codice.<br>
Questo script deve essere l'ultimo singleton ad avviarsi, per fare si che possa leggere tutti gli script caricati prima di lui.

# Chimèra Networking

## Modello di comunicazione
Chimèra è un gioco multiplayer online quindi per definizione la sua infrastruttura di rete è connessa ad internet e di conseguenza esposta ad ogni tipo di minaccia.<br>
Premesso che le misure che si possono mettere in campo non saranno mai sicure al 100%, si è lavorato molto su questo aspetto, anche a garanzia della riservatezza dei dati personali degli utenti come userID, passwords ed indirizzi email.<br>
Tutti questi dati infatti vengono salvati in maniera criptata, inoltre la struttura di comunicazione delle varie componenti che costituiscono Chimèra è pensata ed ingegnerizzata per dare molto filo da torcere ad eventuali malintenzionati.
Quello che leggete qui normalmente non andrebbe scritto perché agevola il lavoro di malintenzionato, ma sappiamo anche che queste persone sono abbastanza abili da scaricare il codice e capire tutto questo in autonomia, visto che parliamo di un progetto open sources per cui non ci faremo scrupoli nello spiegare come funziona.

## In breve
Il CLIENT DI GIOCO richiede che vengano inseriti:
* USER
* PASSWORD

Questi dati sono necessari, se uno manca non sarà possibile procedere.<br>
Premendo il pulsante di connessione verrà inviata una richiesta di autenticazione ad un server GATEWAY (il suo numero dipende dal numero di giocatori esistenti e quindi dal carico/affollamento che questi determinano) che, fatte le opportune verifiche di congruità sul client, se lo ritiene affidabile passa i dati al server di AUTENTICAZIONE.<br>
Qui sono contenuti i dati degli utenti (attenzione non i dati di gioco dei personaggi controllati dagli utenti, bensì i dati personali quali USER, PASSWORD, indirizzo email etc.) e quindi è qui che avviene effettivamente l'autenticazione.<br>
Fatta la verifica, il risultato viene inviato indietro al GATEWAY che a sua volta lo rimanda al CLIENT DI GIOCO; in caso l'autenticazione abbia fallito, quest'ultimo non potrà connettersi al SERVER DI GIOCO.<br>
Nel caso l'autenticazione abbia avuto successo, vengono inviati indietro assieme all'esito dell'autenticazione, anche una lista dei SERVER DI GIOCO disponibili (che in gioco corrispondono ai pianeti dell'universo aderenti alla Federazione Chimèra) ed un TOKEN, cioè una stringa univoca che identificherà il CLIENT DI GIOCO e gli permetterà di connettersi al SERVER DI GIOCO che sceglierà<br>
Inoltre il server di AUTENTICAZIONE invia i TOKEN generati a tutti i SERVER DI GIOCO dell'universo/multiverso Chimèra per cui a quel punto ci si potrà connettere al SERVER DI GIOCO preferito.
### Il CLIENT DI GIOCO
Il CLIENT DI GIOCO, che è ciò di cui il 99% degli utenti si servirà direttamente, viene eseguito solitamente su normali PC desktop o potenti PC configurati appositamente per il gaming; trovandosi  questi in una LAN la loro sicurezza dipende dalla configurazione della rete e dei suoi apparati e comunque non è una responsabilità di Chimèra che una volta eseguito si limita a richiedere all'utente USER, PASSWORD ed indirizzo del SERVER DI GIOCO ed una volta ricevuti, ad inviarli per la verifica al server GATEWAY per poi attendere la sua risposta entro un termine temporale congruo ma comunque limitato; questa potrà arriverà negativa oppure positiva ed accompagnata dal TOKEN con cui effettuerà poi l'autenticazione/connessione sul/al SERVER DI GIOCO.<br>
### Il server di AUTENTICAZIONE
Forse la parte più semplice dell'intera infrastruttura di rete ma anche la più delicata perché raccoglie i dati sensibili degli utenti; non esposto ad una WAN su nessuna porta logica non può ricevere connessioni se non sulla LAN da parte del server GATEWAY per le richieste di verifica dell'autenticazione e gli risponde negativamente o positivamente allegando l'eventuale TOKEN a seconda dell'esito, dopodiché interrompe immediatamente la connessione.<br>
Nel caso di autenticazione positiva invia a tutti i SERVER DI GIOCO il TOKEN generato in maniera che quel CLIENT DI GIOCO e soltanto quello, possa connettersi al SERVER DI GIOCO indicato.
### Il server GATEWAY
Questa è la parte più importante dal punto di vista tecnico dell'intera struttura di rete; è qui che si connettono direttamente gli utenti con i loro CLIENT DI GIOCO ed è qui che si connettono eventuali hacker e malintenzionati poiché rimane sempre in ascolto...<br>
Questo server infatti è costantemente in attesa di connessioni su una specifica porta logica; quando riceve una richiesta di connessione comincia la procedura di checking del chiamante, che consiste in una serie di verifiche (quante e quali è a discrezione dell'amministratore del sistema) messe a disposizione per cercare di evitare attacchi di natura Denial of Service, Brute Force e simili o comunque connessioni anonime o provenienti da indirizzi IP non affidabili.<br>
Ricordando che l'intero progetto Chimèra è open sources, è quindi possibile implementare qualsiasi strategia per mettersi al riparo dai rischi, ad ogni modo, di base il server GATEWAY offre già un livello avanzato di protezione.<br>
In caso venga rilevata una minaccia le contromisure che il server GATEWAY può mettere in atto sono:
* BAN interno semplice, cioè valido fino al riavvio del file eseguibile,
* BAN interno permanente, cioè valido fino a quando non si cancella il file che mantiene la lista degli indirizzi IP indesiderati,
* BAN esterno, cioè aggiunta di una regola al firewall dell'host per cui le conseguenze e la sua durata dipenderanno dalla configurazione data dall'amministratore di sistema, solitamente valido fino al riavvio del sistema operativo.

Stabilito invece che la richiesta di connessione è valida e sicura, vengono presi i dati inviati dal CLIENT DI GIOCO, viene aperta una connessione via LAN con il server di AUTENTICAZIONE a cui vengono "passati" per la verifica.
La connessione viene mantenuta aperta fintanto che arriva la risposta, che sarà accompagnata dal TOKEN nel caso di esito positivo; nel caso in cui il server GATEWAY non la riceva entro un termine temporale congruo ma comunque limitato, tutte le connessioni in uscita ed in entrata verranno interrotte.
### Il SERVER DI GIOCO
Come indica il nome stesso, questo server contiene il gioco vero e proprio; non è assolutamente possibile stabilire connessioni durature con questi server se non si possiede un TOKEN valido, non scaduto, generato da un server di AUTENTICAZIONE.<br>
Su questa piattaforma software non risiede nessun dato personale dell'utente, soltanto dati di gioco dei personaggi giocanti.<br>
Il SERVER DI GIOCO è sempre in ascolto, come il server GATEWAY, non appena riceve una connessione richiede immediatamente un TOKEN, in mancanza del quale antro un tempo congruo ma stabilito o in presenza di uno non valido, chiude la connessione; anche qui sono presenti i meccanismi di protezione e le contromisure che agiscono sul server GATEWAY.<br>
Accetta connessioni dai server di AUTENTICAZIONE e ne riceve i TOKEN appena generati, che mantiene sino alla loro scadenza.