# Modello di comunicazione
Chimèra è un gioco multiplayer online quindi per definizione la sua infrastruttura di rete è connessa ad internet e quindi esposta ad ogni tipo di minaccia.
Premesso che le misure messe in atto non saranno mai sicure al 100%, ad ogni modo si è lavorato molto su questo aspetto, anche a garanzia della riservatezza dei dati personali degli utenti come gli "users", le passwords e gli indirizzi email.
Tutti questi dati infatti vengono salvati in maniera criptata, inoltre la struttura di comunicazione delle varie componenti che costituiscono Chimèra è pensata ed ingegnerizzata per dare molto filo da torcere ad eventuali malintenzionati.
Quello che leggete qui, normalmente non andrebbe scritto perché agevola il lavoro di un hacker, ma sappiamo anche che queste persone sono abbastanza abili da scaricare il codice e capire tutto questo in autonomia, visto che parliamo di un progetto open sources.

## Il client di gioco
Il client di gioco, che è ciò di cui il 99% di voi si servirà direttamente, richiede che vengano inseriti:
* USER
* PASSWORD
* Indirizzo del server di gioco

Questi 3 dati sono necessari, se anche soltanto uno manca non sarà possibile procedere.
premendo il pulsante di connessione verrà inviata una richiesta di autenticazione al server GATEWAY che, fatte le opportune verifiche di congruità sulla provenienza del client, se ritiene che non si tratti di una minaccia, passa i dati al server di AUTENTICAZIONE.
Qui sono contenuti i dati degli utenti (attenzione non i dati dei personaggi controllati dagli utenti, bensì i dati personali quali USER, PASSWORD, indirizzo email etc.); il server di AUTENTICAZIONE quindi non è direttamente esposto ad una WAN e può stabilire connessioni soltanto con i/il server GATEWAY.
