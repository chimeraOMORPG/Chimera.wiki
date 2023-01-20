## Premesse:
Per comprendere il progetto Chimèra occorre avere un minimo di conoscenze tecnico-informatiche oltre che di logica delle reti per calcolatori; senza di queste Chimèra non risulterebbe tanto diverso da un normale videogioco RPG.


L’idea nasce a novembre 2022 ed il progetto arriva pochi giorni dopo assieme al suo repository su Github, coerentemente al suo principio cardine, infatti sin da subito viene stabilito che sarà Open Source e rimarrà tale, motivo per cui viene rilasciato sotto licenze GPL v.3 e AGPL v.3.


Come piattaforma di sviluppo viene scelto Godot v.4 per la sua natura altrettanto open source oltre che per la particolare semplicità del suo linguaggio di programmazione GDScript.


Questo gioco consiste in un Role Playing Game ambientato in un mondo virtuale persistente, sempre online, cioè sempre a disposizione dei giocatori, che quindi possono autenticarsi effettuando il login e riprendere il gioco da dove l'avevano lasciato, salvo particolari casi comunque non degni di nota.


## Federazione, fediverso e cose simili:

Il mondo virtuale di gioco consiste in un intero “universo federato” in continua espansione; per via della sua natura open source infatti chiunque potrà aggiungere all’universo di Chimèra il proprio server di gioco che avrà pari importanza e visibilità di tutti quelli già esistenti.
Quanto appena espresso è il significato intrinseco di <a href="https://en.wikipedia.org/wiki/Fediverse">"fediverso"</a> in ambito social network, per cui tante unità chiamate istanze, di per sé indipendenti interagendo tra loro si uniscono in una federazione a formare l’universo intero.
Per quanto questo possa sembrare il normale comportamento di un gioco Massively Multiplayer Online Role-Playing Game comunemente detto “MMORPG”, le meccaniche sono parecchio diverse; brevemente, si prenda ad esempio World of Warcraft:<br>
### 1) Confronto con <a href="https://worldofwarcraft.com">World of Warcraft</a> e simili:
<img src="https://user-images.githubusercontent.com/7826178/213744211-24644d67-b217-4cf0-8710-df2f7365c267.jpg" alt="mmorpg standard network diagram"><br>
Si immagini di effettuare il login su server differenti: si entrerebbe in mondi persistenti differenti (come nella figura subito sopra) per cui ad esempio io potrei avere un personaggio nano, Melgrim, seduto sulla sponda di un fiume sul server “A”, dopodichè, uscendo potrei entrare nel server “B” e notare che del mio personaggio anzidetto non v’è traccia, a quel punto potrei anche creare un nuovo personaggio e quindi mandare avanti due esperienze di gioco diverse sui server differenti benché la geografia del territorio appaia la stessa così come le quest ed i compiti da svolgere; inoltre i miei “colleghi” personaggi giocanti molto probabilmente non saranno gli stessi che potrei incontrare sull’altro server per cui anche dal punto di vista “social” l’esperienza non sarebbe la stessa.
### 2) Confronto con <a href="https://www.minecraft.net">Minecraft</a> e simili:
Il confronto ha poco senso ma per dovere di cronaca lo riportiamo comunque.
In questo genere di giochi solitamente il client di gioco svolge anche la funzione di server di gioco per cui esiste un server centrale (non di gioco) che mantiene una lista aggiornata di server di gioco disponibili cioè in attesa di giocatori; ogni client che decida (quando occorre farlo, in taluni casi è automatico) di avviare una nuova partita multiplayer comunica al server centrale (non di gioco) di essere un server di gioco disponibile.
Ogni client invece che decida di unirsi ad una partita multiplayer, viene indirizzato al server di gioco indicato (verosimilmente si tratterà di un’applicazione su di un classico PC desktop domestico) a cui quindi si collegherà e si procederà con l’avvio del gioco multiplayer, salvo il raggiungimento di un numero minimo di giocatori, altrimenti si rimarrà in attesa.<br>

<img src="https://user-images.githubusercontent.com/7826178/213733593-d55177df-acf5-4c51-a6a3-07cdab870711.png" alt="fediverse" width="150" align="left"/>
Tutto quanto descritto nei punti precedenti di confronto, in Chimèra non accade, ogni cosa avviene in maniera più logica, l’esperienza di gioco se vogliamo è più naturale, anche se diversa da ciò a cui siamo abituati.<br>
Riprendiamo l’esempio del precedente confronto con World of Warcraft ed immaginiamo di avere il nostro personaggio nano creato sul server A del “fediverso” di Chimèra, sempre seduto sulla sponda del fiume.<br>
Dal momento che ogni server è connesso a tutti gli altri (come nella figura di lato; ogni punto colorato corrisponde ad un server) Chimèra identifica ed indicizza univocamente i characters creati all’interno del suo universo, indipendentemente dal luogo; questo significa che ogni pianeta e quindi più tecnicamente ogni server inteso come ogni eseguibile dell’applicazione chiamata server una volta avviata, conosce perfettamente la posizione di ogni characters in qualsiasi momento di gioco e dove questo si trovava nell’istante prima di scomparire (cioè prima che il suo giocatore si disconnettesse).<br>
Questo fa sì che qualsiasi giocatore, indipendentemente dal server a cui decida di connettersi, inserendo le sue credenziali ritroverà sempre il suo personaggio nano di nome Melgrim nel medesimo luogo.<br> 
Riassumendo brevemente, in un qualsiasi gioco “MMORPG” i server, intesi come server di gioco, sono indipendenti e non interagiscono tra loro; ciascuno è la copia dell’altro e solitamente hanno il banale quanto fondamentale scopo di “diluire” una grossa mole di giocatori che altrimenti porterebbe ad un collasso tecnico fino anche ad un black-out del servizio.

<img src="https://user-images.githubusercontent.com/7826178/213740810-248a3820-dff2-46fd-925f-d8149f5a493f.jpeg" alt="serverfarm">
Il problema dell’eccessivo carico di utenti su di un unico server di gioco in Chimèra viene superato naturalmente senza artifici poiché più server di gioco compongono l’universo, minore sarà il carico di ciascuno di essi perchè evidentemente la popolazione si distribuirà su di essi, esplorerà, viaggerà; più tecnicamente, quando Melgrim navigherà per i mari presenti sul server Poseidon peserà, in termini di risorse hardware, esclusivamente sul server fisico sul quale gira l’applicativo server predisposto per Poseidon, nel momento in cui invece Melgrim correrà lungo le verdi praterie sul server Zeus, libererà risorse hardware dal server di provenienza occupandone in quello di arrivo.


## Tutti sono utili, nessuno indispensabile…
E’ quindi facile capire che in Chimèra un nuovo server, inteso come un server di gioco, espande l’universo federato ed è altrettanto semplice comprendere che il venir meno di uno di loro non ne determina un enorme pregiudizio, se non quello di non poter accedere a quel pianeta specifico.
Affinché Chimèra possa esistere occorre la presenza di almeno un pianeta; in quel caso l’universo, parlando tecnicamente, consisterà nell’unico server di gioco.


## A ciascuno il suo…
Come già accennato, chiunque abbia le capacità tecniche e volontà, può prendere il codice sorgente di Chimèra e personalizzarlo, modificarlo, migliorarlo come crede per poi  eventualmente chiedere l’accreditamento del suo nuovo pianeta , rendendolo di fatto disponibile per tutti i characters.
Ora stiamo capendo che ogni server di gioco nell’universo di Chimèra corrisponde quindi ad un pianeta che potremmo anche chiamare istanza, termine molto spesso usato congiuntamente a “fediverso” per definirne una sua parte.
Terminata la procedura burocratico-tecnica di accreditamento da risolvere in parte automaticamente ed in parte materialmente con gli amministratori del progetto Chimèra (che verrà trattata nella documentazione specifica), l’universo si espanderà includendo il nuovo pianeta.
Dal punto di vista narrativo tutti i pianeti già esistono all’interno dell’universo di Chimèra, nulla si crea e nulla si distrugge da questo punto di vista; noi parliamo di universo in espansione forse impropriamente anche se ci piace l’immagine che suggerisce.
Potremmo vedere come controparte “in game” della procedura di accreditamento di un’istanza di gioco, come la sottoscrizione dei patti universali da parte del direttivo/governo del pianeta con cui si chiede di poter entrare a far parte della Federazione dei pianeti uniti, Chimèra appunto.
Il “proprietario” del pianeta in questione, nell’ambito dei criteri necessari per l’accreditamento e per la permanenza nella Federazione, ha le più ampie libertà; compresa quella, ad esempio, di non permettere l’accesso a nessun giocatore proveniente dall’esterno ma soltanto di merci e più in generale di oggetti, poiché contrario ai principi religiosi locali che non permettono contatti con civiltà aliene.
Sarebbe altresì possibile che in un pianeta piuttosto che in altri, sia permesso il PVP per cui nella Federazione “si saprebbe” che quel pianeta è abitato da tribù particolarmente ostili e magari cannibali.
Ciascun pianeta avrà il proprio bestiario, la propria geografia, il proprio clima e si potrà chiedere ad ogni visitatore di rispettare le proprie leggi e religioni.
Nell'ambito di quanto esposto, non sarebbe assurdo pensare che su alcuni pianeti le forme normalmente 2D (Pixel Art) di Chimèra possano guadagnare la terza dimensione; come detto il codice sorgente può essere modificato a piacimento, questo permette scenari inimmaginabili a priori.

## La narrazione è importante, oppure no…
Dal punto di vista narrativo la scelta tecnica della Federazione dimostra la sua estrema flessibilità e libertà che lasciata al proprietario dell’istanza di gioco che potrebbe ad esempio riempire il proprio pianeta di quests, alcune avvincenti, altre banali piuttosto che no, in favore di attività ordinarie come estrazioni di minerali, coltivazione, allevamento etc.
Talune istanze di gioco potrebbero essere costituite da un’unica main quest epica e coinvolgente, che trasporta i giocatori in scenari suggestivi e fantastici, ricchi di contenuti artistici; altre invece potrebbero risultare molto semplici, forse troppo con ambientazioni anguste e poco convincenti; anche questo è Chimèra.
 
## La mappa dell’universo, una questione personale…
<img src="https://user-images.githubusercontent.com/7826178/213739635-310b7846-fa09-4242-9bc2-f877b492d7bb.jpg" alt="universe_map">

Come abbiamo imparato sino ad ora, la Federazione è in continua espansione per cui non è facile orientarsi al suo interno, sarebbe utile una mappa.
Nell’universo virtuale di Chimèra come nella realtà, ogni pianeta risponde a specifiche coordinate stellari e può quindi essere raggiunto; alcuni sono più visibili, altri meno, questo però, a differenza di quanto accade nella realtà, è una questione di gusto.
Essere inseriti nella mappa stellare conosciuta è il comportamento standard della procedura di accreditamento ma il proprietario dell’istanza di gioco potrebbe anche decidere che il suo pianeta rimanga sconosciuto e che quindi possa essere raggiunto soltanto da chi già conosce perfettamente le sue coordinate, ma ad un prezzo (non in denaro) di cui parleremo nel regolamento di gioco.

## Andare avanti (di molto) per poter tornare indietro…
Per quanto riguarda il background e l’ambientazione di Chimèra si è scelto lo spazio, i pianeti ed il viaggio interstellare, quindi tecnologie molto avanti rispetto alla nostra epoca per dare maggiore libertà di ambientazione ai proprietari delle istanze di gioco, che sono i contents creators del progetto Chimèra.
Sappiamo che la maggior parte dei videogiochi RPG è ambientata in ere più o meno medievaleggianti, con l’aggiunta di elementi ed esseri fantastici; mondi popolati ad esempio da Elfi, da goblin, da draghi, in cui infuria la trama della magia.
Altri però amano lo Sci-fi per cui ambientano i loro videogiochi RPG in stazioni spaziali orbitanti e popolano le loro città di robot antropomorfi e di intelligenze artificiali in lotta con l’umanità; impazzano armi atomiche, fruste psichiche e tanto altro ancora proveniente dai romanzi di Gibson ed Asimov.
C’è anche chi ama realizzare videogiochi RPG in ambientazioni pseudo contemporanee e distopiche alla Stranger Things…
Ce n’è davvero per ogni gusto ma dovevamo fare una scelta, e cercare di riunire tutto, ma come creare l’unico anello? (Cit.)
Qualsiasi appassionato di StarTrek a questo punto saprebbe rispondere:
Abbiamo pensato all’ambientazione di Chimèra partendo dal presupposto che nel suo universo ciascuna civiltà può raggiungere livelli di sviluppo ed evoluzione differenti ed anche quelle i cui anni di esistenza coincidono tra loro presenteranno necessariamente enormi differenze in termini biologici, politici e religiosi.
Questo assunto garantisce un’enorme libertà ai proprietari delle istanze di gioco che quindi potranno creare i loro pianeti dagli usi e costumi più svariati rimanendo sempre credibili.
A titolo esemplificativo ed ovviamente non esaustivo, si potrebbe avere un pianeta Cyberpunk, piuttosto che uno Steampunk ed ovviamente anche il classico Fantasy medievale.

## Un pizzico di tecnologia, quanto basta…
Ora più o meno è tutto chiaro, l’intero universo di Chimèra dovrebbe essersi dipanato dinanzi ai vostri occhi ed avreste già dovuto individuare le navi da combattimento in fiamme al largo dei bastioni di Orione e vedere i raggi B balenare nel buio vicino alle porte di Tannhäuser… (Cit.)
In realtà un altro nodo da sciogliere c’è: come possono le civiltà pre-curvatura, cioè quelle civiltà ad esempio ambientate al tempo del medioevo viaggiare tra i pianeti?
Conseguentemente la sottoscrizione dei patti universali e l’ingresso nella Federazione, quest’ultima fornirà i membri che ne sono sforniti, della necessaria tecnologia.

V. 1.0 20/01/2023 