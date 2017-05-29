# Lesson learned #

Qui sono riportati i principali problem riscontrati e le soluzioni applicate, insieme alle principali nozioni che questo progetto mi ha permesso di apprendere.

Problemi e nozioni riguardanti la codifica c++:
* Utilizzare le stringhe della STL c++ (`std::string`) non risulta essere sempre vantaggiosa rispetto all'utilizzo delle stringhe in stile C (`const char*`). La classe string permette di gestire stringhe di lunghezza variabile in modo semplice, mentre, usando un array di caratteri, al momento di aumentare la lunghezza della stringa occorrerebbe creare un nuovo array e copiarci dentro le informazioni del vecchio array più quelle da aggiungere manualmente. La classe string però ha notevoli svantaggi in termini di velocità. Per ottenere un singolo carattere da una stringa c++ si utilizza il metodo `std::string.at(int position)` mentre per una stringa C si usa `stringa[position]`. La differenza di velocità tra queste due funzioni è colossale. Basti pensare che la mia implementazione dell'algoritmo DES utilizzando `std::string` impiega più di otto giorni a crittografare un file di testo di 40 MB, mentre utilizzando `const char*` ci impiega poco meno di trenta secondi.
* è possibile definire semplici funzioni in c++ come "macro". Le macro sono funzioni che vengono lette dal precompilatore e non sono altro che dare un' "etichetta" ad una porzione di codice. Al momento della compilazione ogni volta che nel codice compare una etichetta questa viene sostituita dal codice collegato. Questo permette di rendere più leggibile e facilmente scrivibile il codice. In questo progetto ho utilizzato le macro per semplificare il debugging. Per stampare un dato infatti occorrerebbe digitare il comando    
`std::cout<<"Descrizione dato: "<<dato<<std::endl;`    
Invece utilizzando le macro diventa molto meno complicato:   
Prima si definisce la macro:    
`#define println(x) std::cout<<x<<std::endl`    
Poi la si può utilizzare in questo modo:    
`println("Descrizione dato: "<<dato);`

