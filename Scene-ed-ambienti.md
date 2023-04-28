# Cos'è una scena
## Definizione
Una scena è uno spazio virtuale all'interno dell'universo di Chimèra.<br>
L'interno di un bar può essere una scena, come anche un'intera foresta potrebbe esserlo; questo dipende dalle scelte dei designers.<br>
Normalmente è bene razionalizzare le scene in spazi "autosufficienti" con una geografia ben definita per cui normalmente è bene che l'interno di un bar o di una casa corrispondano ad una scena ma non sarebbe del tutto corretto che un'intera foresta sia costituita da una sola, a meno che non si tratti di una scena esclusivamente scenografica/ornamentale senza troppe dipendenze e complicazioni.

## Dal punto di vista tecnico
Senza entrare troppo nel dettaglio di ciò che avviene sul game server piuttosto che sul game client, diciamo che una scena è "un'istanza di mondo" ed anche se questa definizione può sembrare complicata, è davvero ciò che più la rappresenta tecnicamente.<br>
Ogni scena ha il suo punto di origine degli assi cartesiani, le sue caratteristiche fisiche e le sue logiche per cui all'interno dello stesso server sarà possibile, anzi sarà normale che 2 personaggi passeggino adiacenti o sulle medesime coordinate senza che si vedano e tanto meno che si scontrino/incontrino. Questo è parte della struttura che abbiamo voluto dare alla geografia delle mappe di gioco, che quindi non prevedono mappe enormi suddivise in parti più piccole, bensì direttamente tanti piccole parti, rappresentando una struttura tecnica molto più semplice e leggera da gestire.<br>

## Passare da una scena ad un'altra
Questo è possibile tramite dei gateways presenti nella scena di provenienza e degli "spawn points", corrispondenti a dei punti di atterraggio, presenti nella scena di arrivo.<br>
Diversi gateways solitamente indirizzano verso spawn points differenti ma è anche possibile che "teletrasportino" sullo stesso spawn point...<br>
Facciamo un esempio, pensiamo ad una foresta ed ammettiamo che per uscire dalla foresta esistano due strade, magari una più lunga ed una più breve, che però hanno come risultato il medesimo punto di arrivo; come vedete gateways diversi possono avere uno spawn point condiviso.

# Come creare una scena in Godot GE   
## Morfologia (tecnica) di una scena
![Schermata a 2023-04-28 22-08-03](https://user-images.githubusercontent.com/7826178/235243886-d9cee4f8-449e-42c4-9445-0ee97be067f5.png)

Una scena o ambiente si presenta come sopra, nella fattispecie, partendo dall'alto:
* i primi 2 nodi creano l'istanza del mondo di cui sopra e la viewport dove questo si renderizzerà
* map è un nodo tilemap in cui andare a costruire la geografia, anche fisica della scena
* Characters è semplicemente un nodo contenitore in cui verranno istanziati i giocatori
* Gateways, come sopra, un contenitore di altri nodi, in questo caso i gateways presenti nella scena:

soffermiamoci un attimo su questi parte...

![Schermata a 2023-04-28 22-18-05](https://user-images.githubusercontent.com/7826178/235245515-f15b27b6-445d-4c73-bd0f-cf9a139f4b0e.png)

