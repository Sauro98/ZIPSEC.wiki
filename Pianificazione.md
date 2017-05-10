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

<html xmlns:ganttproject="http://ganttproject.sf.net/">
<head>
<META http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>GanttProject - pianificazione_progetto</title>
<style>
	    A:link {
		FONT-WEIGHT: bold;  TEXT-DECORATION: none;
		FONT-SIZE: 14px ; COLOR: black;
	    }
	    A:visited {
		FONT-WEIGHT: bold;  TEXT-DECORATION: none;
		FONT-SIZE: 14px ; COLOR: black; BACKGROUND: none
	    }
	    A:hover {
		FONT-WEIGHT: bold;  TEXT-DECORATION: none;
		FONT-SIZE: 14px ; COLOR: white ; BACKGROUND: #6d9ec6;
	    }
	    .notes {
	      padding-left: 10px;
	    }
	    .notes pre {
	      font-family: Arial, Helvetica;
	      font-size: 10px;
	      margin-top: 0px;
	      padding-top: 0px;
	      margin-bottom: 5px;
	    }
	    .attachment {
	      padding-left: 10px;
	    }
	    .attachment a:link {
	      font-weight: normal;
	      font-size: 12px;
	      color: #6d9ec6;
	      background: white;
	    }
	    .attachment a:hover {
	      font-weight: normal;
	      text-decoration: underline;
	      font-size: 12px;
	      color: #6d9ec6;
	      background: white;
	    }
	    .attachment a:visited {
	      font-weight: normal;
	      font-size: 12px;
	      background: white;
	      color: gray;
	    }
	    TD {
		FONT-SIZE: 12px; COLOR: black; FONT-STYLE: normal; FONT-FAMILY: Arial, Helvetica, Geneva, sans-serif
	    }
	    UL {
		FONT-SIZE: 12px; FONT-FAMILY: Arial, Helvetica, Geneva, sans-serif
	    }
	    LI {
		FONT-SIZE: 12px; FONT-FAMILY: Arial, Helvetica, Geneva, sans-serif
	    }
	    H1 {
		FONT-WEIGHT: bold; FONT-SIZE: 16pt; COLOR: #6d9ec6;
	    }
	    H2 {
		FONT-WEIGHT: bold; FONT-SIZE: 16pt; COLOR: #000000;
	    }
	    H3 {
		FONT-WEIGHT: bold; FONT-SIZE: 13pt; COLOR: #6d9ec6;
	    }
	    H4 {
		FONT-WEIGHT: bold; FONT-SIZE: 13px; COLOR: #000000;
	    }
	    H5 {
		FONT-WEIGHT: bold; FONT-SIZE: 10pt; COLOR: #6d9ec6;
	    }
	    H6 {
		FONT-WEIGHT: bold; FONT-SIZE: 10pt; COLOR: #000000
	    }

	    </style>
</head>
<body bgcolor="white">
<center>
<style>
div.project_name {
  font-size: 150%;
  color: black;
  font-weight: bold;
  border-top: solid #6d9ec6 5px;
  padding-top: 3px;
  padding-bottom: 3px;
  padding-left: 5px;
}
div.page_links {
  background: #6d9ec6;
  text-align: center;
}
</style>
<center>
<table width="100%" border="0" cellspacing="0" cellpadding="0">
<tr>
<td bgcolor="#dddddd">
<div class="project_name">ZIPSEC</div>
</td>
</tr>
<tr>
<td>
<div class="page_links">
<a href="pianificazione_progetto.html"></a>  |
          <a href="pianificazione_progetto-chart.html">Gantt</a> |
          <a href="pianificazione_progetto-tasks.html">Attivit&agrave;</a> |
          <a href="pianificazione_progetto-resources.html">Risorse</a>
</div>
</td>
</tr>
</table>
</center>
<br>
<br>
<img src="pianificazione_progetto.png"><br>
</center>
<br>
<table width="100%" border="0" cellpadding="0" cellspacing="0">
<tr>
<td bgcolor="#6d9ec6" width="50%"><font color="#FFFFFF"><b>Ganttproject (2.8.4 Pilsen (build 2134))</b></font></td><td bgcolor="#6d9ec6" width="50%" align="right"><b><a href="http://ganttproject.biz">ganttproject.biz</a></b>
<br>
<b>10/05/17 - 17.12.39</b></td>
</tr>
</table>
</body>
</html>

[grafico di Gantt](diagramma%20gantt/pianificazione_progetto-chart.html)     