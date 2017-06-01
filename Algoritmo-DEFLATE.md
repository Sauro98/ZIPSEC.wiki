# Deflate

L'algoritmo DEFLATE permette di comprimere i dati senza perdite combinando le azioni degli algoritmi LZ77 e Huffman ed è descritto nell'[RFC 1951](https://www.ietf.org/rfc/rfc1951.txt).    
I due algoritmi sono descritti nelle pagine loro dedicate.    
Lo standard DEFLATE definisce la misura del SEARCH BUFFER dell'algortimo di Huffman di 128 bytes e la misura del SEARCH BUFFER di 32 kilobytes.    
Inoltre lo standard DEFLATE usa due alfabeti per gestire i risultati dell'algoritmo LZ77:
* Un alfabeto per i valori letterari (caratteri) e le lunghezze
* Un alfabeto per le distanze

Il primo alfabeto ha valori da 0 a 255 per indicare i vari caratteri e da 257 a 286 per indicare le varie lunghezze. Ovviamente non bastano 29 valori per poter contenere tutte e 128 le possibili lunghezze ma si introducono dei bit extra per risparmiare spazio. Il valore 256 serve per dividere fra loro i vari blocchi spiegati nelle righe successive.

Il secondo alfabeto ha valori da 0  a 32 per le distanze, sempre con il metodo degli extra bits. 

L'algoritmo DEFLATE funziona a blocchi di dati di dimesione arbitraria decisa dall'implementatore dell'algoritmo. I blocchi sono preceduti da 3 bits di header così composti:

* 1 bit (BFINAL) che indica se il blocco analizzato è l'ultimo. Se vale 1 non ci sono altri blocchi dopo di questo, se vale 0 ce ne sono ancora.
* 2 bit (BTYPE) che indica il tipo di blocco.

I tipi di blocco indicati su BTYPE sono 3:
* (01) Blocchi statici
* (10) Blocchi dinamici
* (00) Blocchi non compressi
* (11) Non valido

***
## Blocchi non compressi:

Sono composti da 4 bytes di header: 
* 2 bytes (LEN) che indicano la lunghezza del blocco
* 2 che  (NLEN)contengono il complemento a 1 della lunghezza per un controllo di integrità

Dopo l'header vengono inseriti LEN bytes di dati così come sono.

***
## Blocchi statici

I blocchi statici si chiamano così perchè usano un albero di Huffman statico che perciò non deve essere trasmesso insieme al blocco, il decompressore lo conosce già. Basta solo dare in pasto il contenuto da comprimere all'algoritmo LZ77 e poi scrivere i risultati utilizzando i due alfabeti statici per valori letterali e distanze e lunghezze. Alla fine del blocco metto il valore 256 così il decompressore sa che deve finire di leggere il blocco corrente

***
## Blocchi dinamici

Per questi blocchi occorre creare un proprio albero di Huffman che il decompressore non conosce, quindi occorre includere l'albero nel pacchetto. Per risparmiare spazio nel blocco lo standard Deflate usa la seguente strategia:
* Calcolo l'albero per i due alfabeti e mi salvo le lunghezze dei codici
* Riscrivo la sequenza delle lunghezze dei codici per i due alberi con un alfabeto particolare che descriverò in seguito
* Calcolo l'albero della sequenza delle lunghezze
* Inserisco nel blocco l'albero della sequenza delle lunghezze
* Inserisco nel blocco la sequenza delle lunghezze compresse per i due alberi con l'albero precedentemente inserito
* Inserisco i dati compressi con gli alberi ricavati all'inizio

Quando devo decodificare:
* Leggo l'albero della sequenza delle lunghezze e lo ricreo
* Con l'albero ottenuto leggo la sequenza delle lunghezze e ricreo i due alberi originali
* Decodifico il contenuto

L'alfabeto per memorizzare la lunghezza dei codici è il seguente:

* 0 - 15: Codici di lunghezza da 0 a 15
* 16: Ripete una lunghezza di codice precedente da 3 a 6 volte, con 2 extra bits per definire quante.
* 17: Ripete un codice di lunghezza 0 da 3 a 10 volte con 3 extra bits.
* 18: Ripete un codice di lunghezza 0 da 11 a 138 volte con 7 extra bits.

Questo implica che gli alberi iniziali devono avere una profondità massima di 15 bits, da qui la necessità di usare alberi a profondità limitata
