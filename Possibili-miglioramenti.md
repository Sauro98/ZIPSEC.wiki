# Possibili miglioramenti

* Parte di cifratura:
    * Comprimere i vari blocchi in parallelo per risparmiare tempo, dato che la cifratura di un blocco è una operazione indipendente da quella degli altri blocchi
    * Creare un 'forzatore' di pacchetti DES per recuperare file cifrati in modo 'leggero' se si è dimenticata la password
* Parte di compressione
    * Trovare una struttura dati più veloce di una `Linked_list`per contenere le occorrenze di una sottostringa. Al momento le swtrutture della STL come `std::vector` risultano essere più lente.