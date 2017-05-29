# DES e 3DES
## DES

L'algoritmo DES &egrave; un alogritmo di cifratura simmetrica con chiave di 64 bit che opera su blocchi di dati da 64 bit anch'essi.
L'algoritmo DES &egrave; stato violato nel 1998 quindi non &egrave; sicuro per dati che devono rimanere assolutamente riservati ma, anche con questo difetto può essere usato per una operazione di crittazione più veloce e con possibilit&agrave; di recupero per utenti che per diversi motivi si possono dimenticare la password. In futuro sarà implementato anche un tool di decrittazione forzata per forzare archivi di cui si &egrave; dimenticata la password. 

Come detto prima si usa una chiave di 64 bit di cui per&ograve; 8 sono di controllo e quindi solo 56 sono di chiave effettiva. La crittazione avviene utilizzando due tipi di operazioni sul blocco da crittare: permutazione (sostituzione dell'ordine dei bit) e [funzione di Fiestel](#funzione-di-fiestel).

Per criptare un blocco si effettua una iniziale permutazione a cui seguono 16 fasi identiche e in conclusione avviene una permutazione finale inversa a quella iniziale.

Le 16 fasi sono costituite dai seguenti passaggi:
* Il blocco viene diviso in 2 met&agrave; di 32 bit ciascuna
* Una met&agrave; è mescolata con una sotto-chiave (diversa per ogni ciclo) generata dalla chiave principale con una operazione di XOR effettuata nella funzione di Fiestel e poi mescolata con l'altra met&agrave; in XOR
* Le due met&agrave; vengono invertite e viene effettuato il ciclo sucessivo

Alla fine dell'ultimo passaggio le due met&agrave; non vengono invertite, per rendere criptazione e decriptazione simili fra loro. Infatti il processo di decrittazione consiste nell'applicare lo stesso algoritmo utilizzando le stesse sotto-chiavi della crittazione, ma in ordine inverso.

### Funzione di Fiestel 

Opera su met&agrave; blocco (32 bits) ed &egrave; costituita da 4 passaggi:
* Espansione: I 32 bit sono espansi a 48 duplicando alcuni bit specifici
* Miscelazione con la chiave: il blocco espanso viene mescolato in XOR con una sotto-chiave da 48 bits, calcolata dal gestore delle chiavi
* Sostituzione: Dopo la miscelazione con la sotto-chiave il blocco viene diviso in 8 sotto-blocchi da 6 bit che vengono processati nelle cosiddette "S-BOX". Le S-BOX sostituiscono i 6 bit in input con 4 bit in output tramite una tabella che controlla i valori dei bit esterni (1 e 6) e di quelli interni (2 -> 5). Le S-BOX sono il cuore della sicurezza del DES.
* Permutazione: I 32 bit risultanti sono permutati prima di uscire dalla funzione

### Gestore delle chiavi

Viene creata la chiave effettiva di 56 bit scartando ogni ottavo bit dalla chiave originale di 64 bit. Il 56 bit poi vengono divisi in 2 met&agrave; di 28 bit e, ad ogni ciclo dell'algoritmo, queste met&agrave; subiscono uno "bit-shifting" di uno o due bit verso sinistra a seconda del numero del ciclo e poi, tramite una funzione di permutazione, vengono presi 24 bit da ognuna delle due met&agrave; per formare la sottochiave da 48 bit. 

***

## 3DES

L'algoritmo 3DES è nato per sostituire il "forzabile" DES ed ha mantenuto la compatibilit&agrave; con lo stesso. Consiste nell'utilizzare tre chiavi da 64 bit ed applicare per ognuna di queste chiavi l'algoritmo DES sul blocco da cifrare:
* Si effettua una crittazione con la prima chiave
* Si effettua una decrittazione con la seconda chiave
* Si effettua una crittazione con la terza chiave

Da queste specifiche si può dedurre che ci saranno tre diverse modalit&agrave; di funzionamento in base alle chiavi scelte:
* Tutte e tre le chiavi sono uguali: Il risultato &egrave; quello della semplice crittazione DES, perch&egrave; il secondo passaggio disfa il primo, da qui la compatibilit&agrave; con il DES originale
* Due chiavi sono uguali: Si ha una crittazione più sicura, ovviemente le due chiavi uguali devono essere la prima e la terza, altrimenti col secondo passaggio si disferebbe il primo
* Tre chiavi diverse: con questa modalit&grave; si ha il pi&ugrave; alto livello di sicurezza

***

Fonti:   
[Wikipedia](https://it.wikipedia.org/wiki/Data_Encryption_Standard)   
[Wikipedia - informazioni aggiuntive](https://it.wikipedia.org/wiki/Informazioni_aggiuntive_su_DES)
