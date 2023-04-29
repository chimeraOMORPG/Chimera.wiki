# Cos'è una scena
## Definizione
Una scena è uno spazio virtuale all'interno dell'universo di Chimèra.<br>
L'interno di un bar può essere una scena, come anche un'intera foresta potrebbe esserlo; questo dipende dalle scelte dei designers.<br>
Normalmente è bene razionalizzare le scene in spazi "autosufficienti" con una geografia ben definita per cui normalmente è giusto che l'interno di un bar o di una casa corrispondano ad una scena ma non sarebbe del tutto corretto che un'intera foresta fosse costituita da una sola, a meno che non si tratti di una scena esclusivamente scenografica/ornamentale senza troppe dipendenze e complicazioni.

## Dal punto di vista tecnico
Senza entrare troppo nel dettaglio di ciò che avviene sul game server piuttosto che sul game client, diciamo che una scena è "un'istanza di mondo" ed anche se questa definizione può sembrare complicata, è davvero ciò che più la rappresenta tecnicamente.<br>
Ogni scena ha il suo punto di origine degli assi cartesiani, le sue caratteristiche fisiche e le sue logiche per cui all'interno dello stesso server sarà possibile, anzi sarà normale che 2 personaggi passeggino adiacenti o sulle medesime coordinate senza che si vedano e tanto meno che si scontrino/incontrino. Questo è parte della struttura che abbiamo voluto dare alla geografia delle mappe di gioco, che quindi non prevedono mappe enormi suddivise in parti più piccole, bensì tante piccole parti, rappresentando una struttura tecnica molto più semplice e leggera da gestire.<br>

## Passare da una scena ad un'altra
Questo è possibile tramite dei gateways presenti nella scena di provenienza e degli "spawn points", corrispondenti a dei punti di atterraggio, presenti nella scena di arrivo.<br>
Diversi gateways solitamente indirizzano verso spawn points differenti ma è anche possibile che "teletrasportino" sullo stesso spawn point...<br>
Facciamo un esempio, pensiamo ad una foresta ed ammettiamo che per uscire dalla foresta esistano due strade, magari una più lunga ed una più breve, che però hanno come risultato il medesimo punto di arrivo; come vedete gateways diversi possono avere uno spawn point condiviso.

# Come creare una scena in Godot GE   
## Morfologia (tecnica) di una scena sul game server
![Schermata a 2023-04-28 22-08-03](https://user-images.githubusercontent.com/7826178/235243886-d9cee4f8-449e-42c4-9445-0ee97be067f5.png)<br>
Una scena o ambiente si presenta come sopra, nella fattispecie, partendo dall'alto:
* i primi 2 nodi creano l'istanza del mondo di cui sopra e la viewport dove questo si renderizzerà
* map è un nodo tilemap in cui andare a costruire la geografia, anche fisica della scena
* Characters è semplicemente un nodo contenitore in cui verranno istanziati i giocatori
* Gateways, come sopra, un contenitore di altri nodi, in questo caso i gateways presenti nella scena:

soffermiamoci un pò di più su questa parte...<br>
![Schermata a 2023-04-28 22-18-05](https://user-images.githubusercontent.com/7826178/235245515-f15b27b6-445d-4c73-bd0f-cf9a139f4b0e.png)<br>
## La nomenclatura è importante...<br>
...ai fini del funzionamento del sistema di passaggio da una scena all'altra, vediamo meglio come e perché:<br>
I Gateways sono nodi del tipo "Aread2D" accompagnanti dal necessario collider come nodo figlio e servono a rilevare l'ingresso nei loro confini da parte di altri nodi come ad esempio personaggi di gioco, infatti all'interno dello script ad essi collegato troviamo:<br>
![Schermata a 2023-04-28 22-29-14](https://user-images.githubusercontent.com/7826178/235248502-6ef5a1ab-d04d-4bf7-9db4-ddebd97bea1a.png)<br>
che fa sì che ogni volta che avviene una collisione con un corpo venga chiamata la funzione "sceneChange" accompagnata dall'identificativo del corpo che l'ha generata.<br>
Il nome del gateway stesso è importante, il numero iniziale indica il numero sequenziale del gateway, dall'alto in basso dovrebbe crescere, anche se potrebbe non determinare un malfunzionamento; la parte del nome delimitata dai trattini bassi indica il nome del nodo di destinazione ed il numero alla fine rappresenta l'indice della lista dei punti di spawn che ogni nodo di destinazione deve avere.<br>
Ciascuna delle 3 parti che compongono il nome del gateway è suddivisa quindi da un trattino basso "_", per cui:
1. 01_crystal-rock_01 rappresenta il primo gateway tra quelli nella lista della scena corrente e trasporterà il character sulla scena di nome "crystal-rock", facendolo apparire sulle coordinate definite nello script a corredo della scena di destinazione, che andiamo ad analizzare:<br>
![Schermata a 2023-04-28 22-47-32](https://user-images.githubusercontent.com/7826178/235251456-cfffe5ed-7666-4c3d-acf9-fd74ecde3b35.png)<br>
ai fini della nostra analisi è sufficiente trovare questo piccolo codice che rappresenta una lista (array) di punti di atterraggio, rappresentati da coordinate su di un piano cartesiano; all'indice interessato troviamo le coordinate x:660px, y:58px, è qui che comparirà il personaggio dopo aver attraversato il gateway.
2. 02_crystal-rock rappresenta il secondo gateway tra quelli nella lista della scena corrente e trasporterà il character sulla scena di nome "crystal-rock"; questa volta non viene fornito un punto di atterraggio per cui verrà utilizzato il "common spawn point" della scena di destinazione corrispondente sempre all'indice 0 della sua lista di spawn points.

## Morfologia (tecnica) di una scena sul game client
![Schermata a 2023-04-28 23-47-01](https://user-images.githubusercontent.com/7826178/235259844-1000acd2-2aa5-42ca-affc-8ed97bf3403c.png)<br>
La stessa scena sul client si presenterà in questo modo, come si nota la struttura è notevolmente più semplice poiché la logica viene gestita esclusivamente sul game server.

## Sul client o sul server?
Risposta breve: su entrambi.<br>
Risposta corretta: La parte logica sul server, la parte grafica sul client.<br>
Entrando nello specifico, sappiamo che la logica, quindi la fisica cioè i triggers, i movimenti, le collisioni etc. ect. vengono gestiti dal server, in modo che non siano modificabili maliziosamente come invece potrebbe accadere se avvenisse sul client; il server però, ragionando in termini logici, non ha bisogno di grafica per cui occorrerà che le medesime scene si trovino su entrambi, con le seguenti indicazioni:
* Rimuovere dalla scena destinata al game server tutti gli assets grafici e sonori, comprese animazioni di qualsiasi tipo.
* Rimuovere dalla scena destinata al game client tutti gli elementi logici come i colliders.  

## Ricapitolando
Per creare una nuova scena potreste procedere nel seguente modo:<br>
* Duplicate una tra le scene già presenti dandogli il nome che preferite (server e client)
* Modificate il nome del primo nodo in alto del tipo "SubViewportContainer" in modo che sia identico al nome della scena in cui si trova (server e client)
* Definite quanti e quali gateways preferite, modificando i loro nomi secondo lo schema descritto sopra* (server)
* Spostate i nodi del/i gateway/s scena appena creata secondo le vostre necessità (server)
* Create uno script che abbia lo stesso nome della vostra scena e sostituitelo al primo nodo in alto senza cancellare quello che risulta attualmente collegato, poiché si tratta di quello necessario alla scena da cui avete duplicato la vostra (server)
* Definite la lista spawnPoints nello script al punto precedente avendo cura che abbia almeno un valore, che corrisponderà al common spawn point della vostra nuova scena. (server)
* Ottimizzate togliendo ed aggiungendo ciò che va sul client e ciò che va sul server come spiegato nel precedente paragrafo.

*) Se desiderate che uno dei vostri gateway porti ad un nuovo spawn point della scena di destinazione contattate lo staff tecnico per concordarne l'aggiunta, per quanto di vostra competenza, delimitatevi a realizzare la nuova scena senza modificare quelle esistenti. 
 


