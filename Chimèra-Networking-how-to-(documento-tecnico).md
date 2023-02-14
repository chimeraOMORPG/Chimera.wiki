# Modello di comunicazione
Chimèra è un gioco multiplayer online quindi per definizione la sua infrastruttura di rete è connessa ad internet e di conseguenza esposta ad ogni tipo di minaccia.
Premesso che le misure messe in atto non saranno mai sicure al 100%, ad ogni modo si è lavorato molto su questo aspetto, anche a garanzia della riservatezza dei dati personali degli utenti come userID, passwords ed indirizzi email.</n>
Tutti questi dati infatti vengono salvati in maniera criptata, inoltre la struttura di comunicazione delle varie componenti che costituiscono Chimèra è pensata ed ingegnerizzata per dare molto filo da torcere ad eventuali malintenzionati.
Quello che leggete qui, normalmente non andrebbe scritto perché agevola il lavoro di un hacker, ma sappiamo anche che queste persone sono abbastanza abili da scaricare il codice e capire tutto questo in autonomia, visto che parliamo di un progetto open sources.

## In breve
Il CLIENT DI GIOCO richiede che vengano inseriti:
* USER
* PASSWORD
* Indirizzo del server di gioco

Questi 3 dati sono necessari, se anche soltanto uno manca non sarà possibile procedere.
Premendo il pulsante di connessione verrà inviata una richiesta di autenticazione ad un server GATEWAY (il suo numero dipende dal numero di giocatori esistenti e quindi dal carico/affollamento che questi determinano) che, fatte le opportune verifiche di congruità sul client, se ritiene che non si tratti di una minaccia, passa i dati al server di AUTENTICAZIONE.
Qui sono contenuti i dati degli utenti (attenzione non i dati dei personaggi controllati dagli utenti, bensì i dati personali quali USER, PASSWORD, indirizzo email etc.) e quindi è qui che avviene effettivamente l'autenticazione. 
Fatta la verifica, il risultato viene inviato indietro al GATEWAY che a sua volta lo rimanda al CLIENT DI GIOCO; in caso l'autenticazione abbia fallito, lui non potrà connettersi al SERVER DI GIOCO.
Nel caso l'autenticazione abbia avuto successo, viene inviato indietro assieme alla risposta, anche un TOKEN, cioè una stringa univoca che permetterà al CLIENT DI GIOCO di autenticarsi e connettersi al SERVER DI GIOCO.
Inoltre il server di AUTENTICAZIONE invia i TOKEN generati a tutti i SERVER DI GIOCO dell'universo/multiverso Chimèra per cui a quel punto ci si potrà connettere al SERVER DI GIOCO indicato in fase di richiesta ed autenticarsi tramite TOKEN.
### Il CLIENT DI GIOCO
Il CLIENT DI GIOCO, che è ciò di cui il 99% di voi si servirà direttamente, viene eseguito solitamente su normali PC desktop o potenti PC configurati appositamente per il gaming; travandosi in una LAN la sua sicurezza dipende dalla configurazione della sua rete e dei suoi apparati e comunque non è sotto il controllo di Chimèra che può  soltanto  richiedere all'utente USER, PASSWORD ed indirizzo del SERVER DI GIOCO ed una volta ricevuti inviarli per la verifica al server GATEWAY per poi attendere la sua risposta emtro un termine temporale congruo ma comunque stabilito, che potrà arriverà negativa oppure positiva ed accompagnata dal TOKEN con cui effettuerà poi l'autenticazione/connessione sul/al SERVER DI GIOCO.
### Il server di AUTENTICAZIONE
Forse la parte più semplice dell'intera infrastruttura di rete; riceve la richiesta di verifica dell'autenticazione da parte del server GATEWAY, risponde negativamente o positivamente allegando eventualmente il TOKEN a seconda dell'esito.
Nel caso di autenticazione positiva invia a tutti i SERVER DI GIOCO il TOKEN generato in maniera che quel CLIENT DI GIOCO e soltanto quello, possa connettersi.








il server di AUTENTICAZIONE quindi non è direttamente esposto ad una WAN e può stabilire connessioni soltanto con i/il server GATEWAY.