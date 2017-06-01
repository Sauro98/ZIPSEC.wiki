# Deflate

L'algoritmo DEFLATE permette di comprimere i dati senza perdite combinando le azioni degli algoritmi LZ77 e Huffman ed è descritto nell'[RFC 1951](https://www.ietf.org/rfc/rfc1951.txt).

I due algoritmi sono descritti nelle pagine loro dedicate.

L'algoritmo DEFLATE funziona a blocchi di dimesione arbitraria decisa dall'implementatore dell'algoritmo. I blocchi sono preceduti da 3 bits di header così composti:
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



