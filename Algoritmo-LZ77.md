L'algoritmo LZ77 permette di ridurre le dimensioni di un file sostituendo ad una "sotto-stringa" presente nella "stringa" principale un puntatore ad una occorrenza precedente della stessa "sotto-stringa" nella "stringa" principale.

Lalgoritmo di compressione utilizza due buffer e 2 puntatori:
* Un buffer chiamato "Look ahead buffer" che contiene la parte di stringa da ricercare
* Un buffer chiamato "Search buffer" in cui cercare la più lunga occorrenza, se esiste, della stringa contenuta nel look ahead buffer
* Un puntatore al primo carattere del look ahead buffer (i)
* Un puntatore al primo carattere della occorrenza più lunga, se esiste, della stringa contenuta nel look ahead buffer all'interno del search buffer (j)

La lunghezza dei due buffer &egrave; arbitraria per l'algoritmo LZ77 ma l'algoritmo DEFLATE specifica le dimensioni massime che sono state scelte.    

### Compressione

Si parte con i = 0; cioè col search buffer nullo. Poi per ogni passaggio si effettuano le seguenti operazioni:

