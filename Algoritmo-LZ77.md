L'algoritmo LZ77 permette di ridurre le dimensioni di un file sostituendo ad una "sotto-stringa" presente nella "stringa" principale un puntatore ad una occorrenza precedente della stessa "sotto-stringa" nella "stringa" principale.

Lalgoritmo di compressione utilizza due buffer e 2 puntatori:
* Un buffer chiamato "Look ahead buffer" che contiene la parte di stringa da ricercare
* Un buffer chiamato "Search buffer" in cui cercare la più lunga occorrenza, se esiste, della stringa contenuta nel look ahead buffer
* Un puntatore al primo carattere del look ahead buffer (i)
* Un puntatore al primo carattere della occorrenza più lunga, se esiste, della stringa contenuta nel look ahead buffer all'interno del search buffer (j)

La lunghezza dei due buffer &egrave; arbitraria per l'algoritmo LZ77 ma l'algoritmo DEFLATE specifica le dimensioni massime che sono state scelte.    

### Compressione

Si parte con i = 0, posizionando l'inizio del look ahead buffer al primo carattere della stringa. Poi per ogni passaggio si effettuano le seguenti operazioni:
* Si ricerca l'occorrenza pi&ugrave; lunga della stringa contenuta nel look ahead buffer nel search buffer, dalla fine verso l'inizio, cioè con l'indice dell'elemento di ricerca (j) uguale a i - 1:
    * Si controlla se il carattere all'indice j &egrave; uguale al carattere all'indice i
        * se &egrave; vero allora si parte da j andando avanti per n passi, finc&egrave; &egrave; rimane vera la condizione stringa[j+n] = stringa [i+n]. Quando questa condizione non &egrave; pi&ugrave; verificata se il numero di passi n &egrave; superiore al numero massimo di passi trovati eventualmente in precedenza si salvano il punto di origine j e la lunghezza n
        * se non &egrave; vero o comunque dopo aver trovato l'occorrenza, si diminuisce j finch&egrave; questo indice non si trova al di fuori del search buffer
* Una volta trovate le eventuali occorrenze si inserisce nell'output al posto dei caratteri che formano la stringa ricercata i valori dell'origine dell'occorrenza (j) e la lunghezza di tale occorrenza (n) e si aumenta i del valore n per andare alla stringa sucessiva. Se non sono state trovate occorrenze si inserisce nell'output il carattere all'indice i e i viene incrementato di uno. 

### Esempio
` string input = "Inflate deflate";`
Dando in pasto questa stringa ad un compressore LZ77 si avr ì&agrave; il seguente risultato:
` Step 1:
  i = 0;
  j = -1;
  Il search buffer &egrave; vuoto perch&egrave; j si trova al di fuori della stringa quindi
  output = output + input[i];
  i++;
`
` Step 2:
  i = 1;
  j = 0;
  input[i] = 'n'
  finch&egrave; j > -1 e j rientra nel search buffer
      Passo 0:
      input[j] = 'I'
      input[j] != input[i]
  fine
  non sono stati trovati riscontri perci&ograve;
  output = output + input[i];
  i++;
`
` Step 3:
`