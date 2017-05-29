# Alberi di Huffman a profondit&agrave; limitata
Nei blocchi dinamici dell'algoritmo DEFLATE può succedere che la profondità dell'albero di Huffman generato sia maggiore di 15, il limite massimo imposto dall'algoritmo per garantire un buon rapporto di compressione.    
Accorciare la profondità dell'albero non è una cosa difficile da fare, ma accorciare la profondità dell'albero alterando il meno possibile la qualità finale della compressione non è banale. Nel mio progetto ho adottato la soluzione proposta nel programma di compressione gzip, trovata nella pagina <https://groups.google.com/forum/#!topic/comp.compression/aInJys2lFqw>. L'algoritmo si compone di tre passaggi, che chiarirò con lo pseudocodice della soluzione da me adottata, che semplifica il problema, dato che a questo punto della compressione non ho il minimo interesse nel memorizzare l'effettico codice per ogni carattere, ma solo la lunghezza di esso.
* Generare l'albero di Huffman ottimale, se la profondit&agrave; massima non supera 15 non ci sono problemi.
* Se la profondit&agrave; supera 15 si procede a ridistribuire i nodi dell'albero. In questo passaggio non si modificher&agrave; l'effettivo contenuto dell'albero, ma si terr&agrave; conto del numero di nodi presenti ad ogni livello di profondit&agrave; ad ogni passaggio. In questo momento il programmatore dispone di tre oggetti utili alla creazione di codici di lunghezza minore di 15:    
Un vettore che contiene il numero di nodi foglia presenti ad ogni profondit&agrave;: `int leaves_at_depth[depth]`    
Un vettore che contiene il numero di nodi non foglia presenti ad ogni profondit&agrave;: `int non_leaves_at_depth[depth]`    
Una variabile che contiene la profondit&agrave; effettiva del'albero `int depth`.
    * Rimuovere tutti i nodi foglia a profondità maggiore di 15 e salvarli in un set S, scartando i nodi non foglia.    
    ```    
        int setS = 0;
        for (indice = 16 -> indice < depth)
            setS = setS + leaves_at_depth[indice]; // Li aggiungo al set
            leaves_at_depth[indice] = 0; //Li rimuovo
    ```
    * Rimuovere tutti i nodi non foglia di profondità = 15 dall'albero e sostituirli con nodi foglia del set S:    
    ``` 
        leaves_at_depth[15] = leaves_at_depth[15] + non_leaves_at_depth[15];//sostituisco i nodi non foglia con nodi 
        foglia
        setS = setS - non_leaves_at_depth[15]; // li rimuovo dal set S
    ```
   * Per ogni nodo N1 nel set S, scelgo un nodo N2 dell'albero in modo che:
       * La profondit&agrave; di N2 sia minore di 15.
       * La profondit&agrave: di N2 deve essere almeno come quella di un qualsiasi altro nodo figlia la cui profondit&agrave; sia meno di 15.
       * Rimuovere N2 dall'abero e sostituirlo con un nodo non foglia, che ha come figli N1 e N2.  
         ```  
         while(set_S > 0){
                int c_depth = 14;
                while(leaves_at_depth[c_depth] < 1)  // Trovo la foglia con profondit&agrave; massima minore di 14
                    c_depth--;                       //
                leaves_at_depth[c_depth] -= 1;       // Lo tolgo
                leaves_at_depth[c_depth + 1] += 2;   // E aggiungo i due figli alla profondit&agrave; sucessiva
                set_S--;
            }
        ```
*  Conta il numero di nodi foglia presenti ad ogni profondit&agrave; nell'abero prodotto precedentemente. ordina le foglie per la frequenza del carattere e assegna le profondit&agrave; in modo che i caratteri che compaiono pi&ugrave; frequentemente abbiano codici pi&ugrave; corti.
