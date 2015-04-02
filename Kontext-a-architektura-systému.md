### 2.1 	Kontext systému
***

![Kontext systemu](https://github.com/Sekiphp/ZSWI_monitoring/blob/master/iterace/2.%20iterace/kontext_systemu.jpg)<br/>
![Diagram](https://github.com/Sekiphp/ZSWI_monitoring/blob/master/iterace/2.%20iterace/diagram.jpg)<br/>

 
### 2.2 	Architektura systému, přehled podsystémů
***
![UML](https://github.com/Sekiphp/ZSWI_monitoring/blob/master/iterace/2.%20iterace/UML_diagram.jpg)<br/>


### 2.3 	Zvolená technologie, programovací jazyk ad., důvody
***

Celý systém bude implementován ve vysokoúrovňovém programovacím jazyce Java. Důvodem je nejen požadavek zadavatele, ale i vhodnost použití právě tohoto jazyka. Pro implementaci nosné části aplikace je použit framework Spring WS, s naimplementovanými metodami pro snadnou práci s webovými službami — tato práce spočívá především v získávání dat z webové služby přes služby REST a přehledného logování pomocí knihovny Log4J, která umožňuje mj. kvalitní a pohodlnou práci s ukládáním logů do rotujících souborů. Pro realizaci grafického uživatelského rozhraní jsme se po dohodě se zadavatelem rozhodli použít knihovnu JavaFX, neboť knihovna Swing je zastaralá, její vývoj byl ukončen a nebude do budoucna podporována.