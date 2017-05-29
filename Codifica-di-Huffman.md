# Codifica di Huffman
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

La fase di decodifica consiste nel creare l'albero utilizzato nella compressione e in seguito leggere bit per bit l'input e ad ogni bit andare al nodo corrispondente dell'albero finch&egrave; si incontra un nodo foglia contenente un carattere, il quale verr&agrave; aggiunto all'output e si riparte dalla radice dell'albero con il bit sucessivo.

***
Ad esempio la stringa "TRENTATRE TRENTINI" porter&agrave; alla generazione del seguente albero:
![Albero di Huffman](http://chart.apis.google.com/chart?cht=gv:dot&chl=digraph%20G{edge[label=0];graph[ranksep=0];R[shape=record,label=%22{{R|3}|00}%22];A[shape=record,label=%22{{A|1}|0100}%22];SPACE[shape=record,label=%22{{SPACE|1}|0101}%22];I[shape=record,label=%22{{I|2}|011}%22];T[shape=record,label=%22{{T|5}|10}%22];E[shape=record,label=%22{{E|3}|110}%22];N[shape=record,label=%22{{N|3}|111}%22];18-%3E7-%3ER;4-%3E2-%3EA;11-%3ET;6-%3EE;2-%3ESPACE[label=1];7-%3E4-%3EI[label=1];18-%3E11-%3E6-%3EN[label=1];})

(Grafico creato grazie al sito [generatore di alberi Huffman](http://huffman.ooz.ie))

Si può notare come i caratteri "R" e "T" si siano ridotti da 8 bits a 2 bits, risparmiando 6 bits per ogni volta che occorrono nella stringa.



***
Fonti:
[Wikipedia](https://it.wikipedia.org/wiki/Codifica_di_Huffman)