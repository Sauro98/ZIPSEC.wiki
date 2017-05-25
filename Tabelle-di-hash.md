# Tabelle di hash #

Le tabelle di hash sono delle strutture dati che permettono la ricerca veloce di un elemento in un vettore tramite una chiave. Ogni elemento del vettore è composto da una coppia chiave-valore.

Al momento dell'inserimento di un nuovo elemento viene calcolato l'hash della chiave e l'elemento verrà posizionato nel vettore all'indice uguale all'hash della chiave
```
function insert_item(key,value){
    hash = hash(key);
    array[hash] = item(key,value);
}
```

In questo modo la ricerca di un elemento risulterà estremamente velocizzata, in quanto basterà ritornare l'elemento del vettore all'indice pari all'hash della chiave

```
function search_item(key){
    hash = hash(key);
    return array[hash];
}
```

La ggestione delle tabelle di hash è in realtà leggermente più complessa per due motivi:
* Le funzioni di hash solitamente danno come risultato un numero molto più grande della dimensione del vettore e quindi l'hash non può essere preso direttamente come indice del vettore
* Le funzioni di hash possono, raramente, produrre lo stesso risultato da valori diversi

Per risolvere il primo problema semplicemente si aggiusta l'hash alla dimensione del vettore, il che significa dividere l'hash per la dimensione del vettore e prendere il resto della divisione come risultato. Questa soluzione però accentua il secondo problema, quello del caso in cui la funzione di hash torni lo stesso risultato partendo da valori diversi. Per risolvere questo problema si applica quello che viene chiamato Linear Probing: se il vettore alla posizione dell'hash calcolato è già occupato si procede cercando la prima posizione libera più vicina. Una seconda soluzione prevede che in ogni posizione del vettore ci sia una lista di elementi, in questo modo se due chiavi hanno lo stesso valore di hash entrambi gli elementi saranno nella stessa posizione del vettore. 

 