# Sgzip

Questo è un formato di file ideato da me per integrare la possibilità di cifrare i dati all'interno di un compressore gzip.

Il file si compone di:
* Header
* Blocco di dati cifrato

L'header è di un byte ed è così composto:
* 1 bit che indica l'algoritmo di crittografia (0 DES, 1 3DES)
* 1 bit che indica se il file è compresso oppure no (0 non compresso, 1 compresso)
* gli altri bit devono valere 0 perch&egrave; il pacchetto sia valido

Se il secondo bit è settato a 1, cioè il file è compresso, il nome del file originale ed il controllo di integrità si trovano all'interno del pacchetto compresso, quindi mi basta cifrarlo e posizionarlo dopo il bit di header.

Se il secondo bit non è settato, quindi il file non è compresso, necessito di memorizzare il nome del file ed un controllo di integrità per verificare che la decifratura sia andata a buon termine, quindi il pacchetto sarà composto da:
* 1 byte di header descritto precedentemente
* 4 bytes di crc32 del pacchetto originale non cifrato
* N bytes di nome del file originale, terminati dal carattere `\0` 
* file cifrato
