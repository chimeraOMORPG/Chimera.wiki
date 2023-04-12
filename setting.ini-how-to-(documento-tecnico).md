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