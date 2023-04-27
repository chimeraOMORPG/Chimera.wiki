##  Un universo variegato, un team compatto

Per chiunque fosse interessato a contribuire graficamente alla trama principale di Chimera sarà opportuno seguire alcune regole stilistiche che sono riportate nel paragrafo successivo. Questa scelta organizzativa ovviamente non è dovuta ad una qualche forma di limitazione della creatività, ma ha lo scopo di evitare inconsistenze visive durante lo svolgimento della storia che potrebbero generare una cattiva impressione o disorientare il giocatore.

## Non troppo semplice, non troppo complesso

A livello visivo, la trama principale di Chimera utilizzerà uno stile molto simile a quello adottato da altri RPG come ad esempio ®Chrono Trigger (Square.co 1955) e ®Star Ocean (Tri-Ace 1996, pubblicato da Square Enix).
Le caratteristiche principali sono quindi: 

1- Grafica pixelart 2D.

2- Contorni scuri e netti.

3- Capelli divisi in ciuffi definiti e nasi semplificati (derivanti dallo stile anime).

4- Visuale a volo d'uccello.

5- Pochissimi chiaroscuri.

6- Spazio suddiviso in blocchi quadrati chiamati tiles o mattonelle.

7- Tonalità pastello come colori predominanti.

La dimensione di ogni tile sarà 32x32 e lo sprite di ogni essere umano sarà costituito da due mattonelle verticali e quindi avrà grandezza massima 32x64.
Gli edifici e gli alberi inoltre saranno molto bassi con conseguente prevalenza della larghezza sull'altezza.

## Per chi lavora in 3D

Chi è più abile nell'ambito tridimensionale e quindi utilizza principalmente gli editor 3D (ad esempio Blender, Maya, Zbrush ed Houdini) non deve sentirsi scoraggiato dal format 2D che è stato scelto. Infatti è possibile contribuire alla creazione di pixelart tramite specifici filtri e metodi di shading che trasformano il rendering in maniera rapida e versatile. Ciò ovviamente non toglie nulla a coloro che lavorano direttamente in 2D che anch'essi sono una parte fondamentale del progetto: i metodi di conversione servono solo per permettere anche agli artisti 3D di partecipare al lato grafico in maniera compatibile con gli standard scelti.
Queste tecniche possono rivelarsi estremamente utili per "disegnare" personaggi o altre entità che appaiono frequentemente nelle cutscenes o che richiedono numerose animazioni da diverse angolazioni.
Online si può reperire una buona quantità guide inerenti a questo tipo di conversione.

![3D to 2D](https://user-images.githubusercontent.com/122832213/234991844-4a3440fe-2679-4007-8759-94223f8f8c65.png)

Nel paragrafo che segue, verrà illustrato brevemente come applicare in blender uno dei metodi per ottenere il risultato mostrato nell'immagine.

## Pixelart 2D in Blender

Nota: per poter comprendere al meglio questo tutorial è necessario avere delle conoscenze basilari inerenti al suddetto editor 3D (Muoversi tra i menù e nello spazio, creare shaders con l'uso dei nodi, ecc.) ed aver impostato Eevee come motore di rendering.

Iniziamo col definire l'inquadratura caratteristica del gioco. Moltissimi RPG fanno uso di una visuale "aerea" del mondo di gioco la quale determina l'effetto prospettico di schiacciamento verticale dello sprite con uno spicco delle parti superiori del corpo. Una tecnica efficace è disporre personaggi e telecamere come nella seguente figura (per soggetti di statura differente basta effettuare qualche semplice conversione con le proporzioni).

![Dummy-camera-Measures](https://user-images.githubusercontent.com/122832213/234992423-00b79162-1de7-40c7-b1a6-037ae8bcbb6d.png)

Ora che abbiamo stabilito la nostra visuale, è opportuno concentrarsi sulle impostazioni di rendering.
Selezioniamo la telecamera e, controllando che le sue impostazioni corrispondano a quelle standard, passiamo al pannello "Proprietà di output".

![Proprietà di rendering fix](https://user-images.githubusercontent.com/122832213/234992601-d4d01e84-f1b1-4301-9cea-803595030ad9.png)

Nella zona cerchiata in rosso si può osservare un aspetto importantissimo della modalità di rendering ovvero le dimensioni delle immagini e dei video che verranno generati. Come precedentemente detto, una tile avrà dimensioni 32x32 quindi devo riadattare il rendering a tale standard. In questo caso voglio che il mio personaggio sia costituito da due blocchi quadrati posti uno sopra l'altro, quindi imposto larghezza (X) ed atezza (Y) della mia immagine rispettivamente a 32 e 64 pixel.
Il risultato di questo step sarà analogo al seguente:

![Wrong render 1](https://user-images.githubusercontent.com/122832213/234992830-4e9a8110-6c51-4461-b91f-5cbb37b47d19.png)

Questa immagine è ben lontana dal risultato desiderato per due semplici motivi:

1- Vanno modificate alcune impostazioni per rimuovere l'antialiasing.

2- Il modello 3D non è nella grafica cartoon tipica della pixeart.

Per risolvere la prima questione ed in parte la seconda basta alterare le proprietà di rendering (il menù chiamato dal pulsante raffigurante una fotocamera localizzato esattamente sopra a quello delle proprietà di output) come segue:

![Render alter 1](https://user-images.githubusercontent.com/122832213/234992970-6d511763-d47e-469d-a429-20f66664d8aa.png)

![Render alter 2](https://user-images.githubusercontent.com/122832213/234992989-8c64aaa5-6e28-4e98-aee8-6721946f1073.png)

L'opzione freestyle in particolare è quella che applica automaticamente un contorno nero agli oggetti. A seconda della distanza della telecamera può essere necessario cambiare il valore "Line Thickness" che determina lo spessore delle linee.
L'ultimo passo rimanente è la creazione di uno shader che renda i colori più omogenei e compatti come se fossero stati presi da una palette ben definita.
Per fare ciò è sufficiente aggiungere una fonte di luce che crei molto contrasto tra luci ed ombre del modello 3D e realizzare uno o più shaders che utilizzano la seguente conformazione:

![Nodi_Toon_shader](https://user-images.githubusercontent.com/122832213/234993182-7210527a-67dd-4a2d-929f-b514a11c5565.png)

Il nodo cerchiato in verde serve a controllare il colore di base, mentre quello in azzurro si occupa di determinare l'impatto che avrà la luce esterna sullo sprite.
Se tutto è andato a buon fine, ora dovreste avere il vostro filtro per il rendering in pixelart. 

![Examples](https://user-images.githubusercontent.com/122832213/234993291-f1dc09ec-2175-4feb-b30b-a75339e8f226.png)
