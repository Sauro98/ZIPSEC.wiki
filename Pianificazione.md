# Dettagli sulla pianificazione

## Idea di progetto
Il progetto si compone di due parti:
* La parte di cifratura
* La parte di compressione

La cifratura è realizzata secondo due diversi livelli di sicurezza:
* Cifratura "leggera" tramite algoritmo DES (&egrave; possibile forzare la cifratura in tempi ragionevoli). Utile per documenti che rimarranno sulla macchina locale o con un livello di riservatezza moderato
* Cifratura "pesante" tramite algoritmo 3DES (&egrave; molto sicuro e la forzatura richiederebbe tempi spropositati). Utile per file che devono viaggiare attraverso la rete o con un livello di riservatezza elevato

La compressione è realizzata secondo l'algoritmo DEFLATE. Questo è un algoritmo di compressione lossless (senza perdita di informazioni) che garantisce buoni livelli di compressione soprattutto in file con molte sequenze ripetute come ad esempio codici sorgente di programmi. DEFLATE si compone di due sotto-protocolli: 
* La codifica di Huffman
* Algoritmo LZ77

Questi tre protocolli sono completamente liberi per uso non commerciale e quindi adatti allo svolgimento di questo progetto.
 
***

Il progetto è stato quindi diviso in diverse fasi per ognuna delle due parti:
* Cifratura
    * Analisi della documentazione relativa al protocollo DES
    * Implementazione dell'algoritmo nel linguaggio c++
* Compressione
    * Raccolta di informazioni sulla codifica di Huffman e studio delle stesse
    * Implementazione di prova di un programma che realizza la codifica di Huffman per verificare il risultato dello studio
    * Raccolta di informazioni sull'algoritmo LZ77 e studio delle stesse
    * Implementazione di prova di un programma che realizza la compressione con LZ77 per verificare il risultato dello studio
    * Analisi della documentazione relativa al protocollo DEFLATE e realizzazione dell'algoritmo
        * Studio della documentazione relativa al formato di compressione statico
        * Implementazione della codifica di blocchi secondo il formato di compressione statico
        * Verifica del corretto funzionamento del formato statico attraverso il decompressore di test infgen
        * Studio della documentazione relativa al formato non compresso
        * Implementazione della codifica dei blocchi secondo il formato non compresso
        * Verifica del corretto funzionamento del formato non compresso attraverso il decompressore di test infgen
        * Studio della documentazione relativa al formato di compressione dinamico
        * Implementazione della codifica dei blocchi secondo il formato di compressione dinamico
        * Verifica del corretto funzionamento del formato dinamico attraverso il decompressore di test infgen
        * Implementazione dell'algoritmo di decompressione
    * Studio dei metodi di ottimizzazione dell'algoritmo DEFLATE
        * Raccolta di informazioni relative alle tabelle di hash e delle tabelle di hash "a catena"
        * Realizzazione di un progetto di prova che utilizza le tabelle di hash "a catena"
        * Inserimento delle tabelle di hash "a catena" nel progetto principale
        * Raccolta di informazioni relative alla creazione di alberi di Huffman a profondità limitata
        * Realizzazione di un progetto di prova che utilizza gli alberi di Huffman a profondità limitata
        * Inserimento delle tabelle degli alberi di Huffman a profondità limitata nel progetto principale
* Realizzazione dell'interfaccia utente che permette di combinare le due funzionalit&agrave;
       
***

## Grafico delle attività (Gantt)  

Dato che lo staff è abbastanza limitato (io) e che tutte le attività richiedono una fase precedente di studio non è possibile effettuare una parallelizzazione delle diverse fasi. 



[![Gantt](https://github.com/Sauro98/TesinaIvano/blob/master/diagramma%20gantt/pianificazione_progetto.png)](https://github.com/Sauro98/TesinaIvano/blob/master/diagramma%20gantt/pianificazione_progetto.png)  

[[https://github.com/Sauro98/TesinaIvano/blob/master/diagramma%20gantt/pianificazione_progetto.png]]

[Gantt](https://github.com/Sauro98/TesinaIvano/blob/master/diagramma%20gantt/pianificazione_progetto-chart.html)  