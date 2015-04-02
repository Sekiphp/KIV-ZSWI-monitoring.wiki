### Kontext systému       
***
Jedná se o novou část již fungujícího stávajícího produktu, jejíž úlohou bude čtení dat vytvářených jinými částmi systému a unmarshalling z formátu JSON do snadno čitelné podoby.

### Funkce produktu
***
Tato aplikace bude používána ke zjišťování aktuálního stavu daných komponent a ukládání výstupu do rotujících souborů. Bude poskytovat jednoduché grafické uživatelské rozhraní pro pohodlné ovládání programu.

### Třídy uživatelů
***
Aplikace je navzdory předpokládané jednoduchosti ovládání určená pro technicky zdatné uživatele, neboť se jedná o podpůrnou monitorovací službu. Všichni uživatelé aplikace budou využívat stejného rozhraní – žádné administrátorské účty s vyššími oprávněními nejsou vyžadovány.

### Provozní prostředí
***
Jelikož se jedná o klientskou aplikaci, hardware, typ či verzi OS ani zeměpisné umístění uživatelů nelze určit a není směrodatné.

* zeměpisné umístění serverů a databází: ČR
* spolupracuje pouze s vystavenou REST WS

<BR/>
Službu mohou využívat lidé nezávisle na zeměpisné poloze, užitému anglickému jazyku porozumí všichni oprávnění uživatelé aplikace.

### Omezení návrhu a implementace
***
Aplikace musí být naprogramována v jazyce Java, k vytvoření GUI musí být použita grafická knihovna JavaFX, pro logování knihovna Log4J 2 a pro výměnu dat framework Spring WS. Data ke zpracování jsou přijata ve formátu JSON. Pro verzování aplikace a synchronizaci vývoje mezi členy týmu je použita služba GitHub a pro buildování projektu a správu závislostí nástroj Maven. Na použitá IDE a další software nejsou kladeny žádné zvláštní požadavky.

### Uživatelská dokumentace
***
Uživatelská dokumentace bude realizována pomocí wiki stránek v repozitáři projektu na GitHubu (viz kapitola 1.5) a dále pomocí dokumentace ve formátu PDF.

### Předpoklady a závislosti
***
Tato aplikace bude napojena na stávající komponenty většího systému. Funkce programu je tedy závislá na funkci těchto komponent (zejména Peerfile backend (dále PF)). Pokud dojde k výpadku služby PF, tento program nebude moci fungovat – pak se zaznamená výpadek systému.