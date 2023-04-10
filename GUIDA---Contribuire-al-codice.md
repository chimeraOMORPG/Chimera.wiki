# DEVMODE per contribuire con il codice
Se volete contribuire nello sviluppo di Chimèra ed in particolare nel disegno/animazione delle scene iniziali bypassando tutta la procedura di login che altrimenti costringerebbe ad avviare e tenere aperte 4 applicazioni che comunicano tra loro contemporaneamente: Authentication server, Gateway server, Game server e Game client.
E' sufficiente abilitare devmode (quindi "devmode=TRUE") su game server e client, nei rispettivi file di configurazione settings.ini (su entrambi altrimenti non funzionerà).
In questo modo il client si collegherà immediatamente al game server in locale (127.0.0.1) come se avesse superato il login.
Questo permette di lavorare agevolmente su client e server tralasciando la parte di networking/multiplayer/security.