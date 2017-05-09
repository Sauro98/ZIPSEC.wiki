La codifica di huffman è un algoritmo di compressione che permette di ridurre la lunghezza dei dati senza perdite sostituendo ai "caratteri" di una stringa un codice detto "prefisso" che sarà di lunghezza inversamente proporzionale alla frequenza di apparizione del carattere stesso nella stringa.

La compressione si compone di 4 fasi:
* Analizzare l'input per raccogliere le informazioni sui caratteri presenti e la loro frequenza
* Creare un albero binario di caratteri per la generazione dei prefissi
* Lettura dei prefissi dall'albero per generare un "alfabeto" di prefissi, che associa ad ogni carattere il suo prefisso corrispondente
* Sostituzione dei caratteri in input col corrispettivo prefisso per generare l'output compresso

Nella fase di decodifica sorge il problema della trasmissione dell'alfabeto, che qui non viene trattata perch&egrave; l'algoritmo DEFLATE specifica i suoi metodi di trasmissione dell'alfabeto.

### Fase 1:
Si analizza la stringa in input byte per byte e si conta quante volte il byte viene ripetuto all'interno della stessa

### Fase 2:
Per generare l'albero si utilizzano due vettori:
* Vettore dei caratteri con la loro frequenza (ordinato in ordine crescente di frequenza)
* Vettore che contiene i nodi gi&agrave; inseriti nell'albero (ordinato allo stesso modo)

Si procede alla creazione dell'albero con questi passaggi:
* Si estraggono i due nodi con frequenza minore da i due vettori (ci saranno solo 2 nodi come risultato, non 4)
* Si crea un nodo "parent" che avr&agrave; i due nodi come figli e come frequenza la somma delle frequenze dei due nodi
* Si procede cos&igrave; fino a quando rimane un solo nodo nel secondo vettore, che sar&agrave; la "radice" dell'albero

### Fase 3:
In questa fase per ogni carattere presente nella stringa, preso una volta sola, si ricerca il prefisso nell'albero. Questo significa che si scorre l'albero dalla radice fino ad arrivare al nodo che contiene il carattere di cui occorre calcolare il prefisso e si aggiunge un "1" ogni volta che si sceglie il figlio "destro" di un nodo e uno "0" ogni volta che si sceglie il figlio sinistro. Dal modo in cui l'albero viene generato si avr&agrave; prefisso di lunghezza minore per un carattere tanto più questo appare frequentemente nella stringa di input. Ad esempio si potrebbe ridurre la lunghezza di un carattere (8 bit) a 2 bit solamente se questo appare abbastanza frequentemente

### Fase 4:
Si sostituisce ogni carattere in input col suo prefisso, generando la stringa compressa

***
Ad esempio la stringa "Test di compressione" porter&agrave; alla generazione del seguente albero:
![Albero di Huffman](http://chart.apis.google.com/chart?cht=gv:dot&chl=digraph%20G{edge[label=0];graph[ranksep=0];C[shape=record,label=%22{{C|1}|0000}%22];D[shape=record,label=%22{{D|1}|0001}%22];SPACE[shape=record,label=%22{{SPACE|2}|001}%22];P[shape=record,label=%22{{P|1}|0100}%22];R[shape=record,label=%22{{R|1}|0101}%22];PR[label=2];M[shape=record,label=%22{{M|1}|0110}%22];N[shape=record,label=%22{{N|1}|0111}%22];MN[label=2];PRMN[label=4];T[shape=record,label=%22{{T|2}|100}%22];E[shape=record,label=%22{{E|3}|101}%22];S[shape=record,label=%22{{S|3}|110}%22];I[shape=record,label=%22{{I|2}|1110}%22];O[shape=record,label=%22{{O|2}|1111}%22];IO[label=4];20-%3E8-%3E4-%3E2-%3EC;PRMN-%3EPR-%3EP;MN-%3EM;12-%3E5-%3ET;7-%3ES;IO-%3EI;2-%3ED[label=1];4-%3ESPACE[label=1];PR-%3ER[label=1];8-%3EPRMN-%3EMN-%3EN[label=1];5-%3EE[label=1];20-%3E12-%3E7-%3EIO-%3EO[label=1];})


***
Fonti:
[Wikipedia](https://it.wikipedia.org/wiki/Codifica_di_Huffman)