# Come abilitare DEVMODE
Per contribuire nello sviluppo di Chimèra ed in particolare nel disegno/animazione delle scene (che è quello di cui abbiamo più bisogno nella fase iniziale) bypassando tutta la procedura di login che altrimenti costringerebbe ad avviare e tenere aperte 4 applicazioni che comunicano tra loro contemporaneamente:
* Authentication server
* Gateway server
* Game server
* Game client

è sufficiente abilitare devmode (quindi "devmode=TRUE") su game server e game client, nei rispettivi file di configurazione settings.ini (su entrambi altrimenti non funzionerà).<br>
In questo modo il client si collegherà immediatamente al game server in locale (127.0.0.1) come se avesse superato il login; questo permetterà di lavorare agevolmente su client e server tralasciando la parte di networking/multiplayer/security.<br>
Per ogni dubbio potete chiedere sul nostro server discord.

# Come creare nuove scene/ambienti
Coming soon