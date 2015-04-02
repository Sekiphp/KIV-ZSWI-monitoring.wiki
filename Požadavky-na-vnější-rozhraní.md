### 4.1	Uživatelská rozhraní
***

GUI aplikace bude sestávat z jediného hlavního okna a případně jednoduchých dialogových oken. Na vizuální podobu písma či ovládacích prvků nejsou kladeny žádné zvláštní požadavky, pravděpodobně tak budou použita výchozí nastavení komponent knihovny Java FX. Není vyžadována lokalizace uživatelského rozhraní ani možnosti usnadnění ovládání pro handicapované.<br/>

 ![Návrh grafického uživatelského rozhraní (GUI)](https://github.com/Sekiphp/ZSWI_monitoring/blob/master/iterace/gui_wiki.png)<br/>
4.1 Obrázek — návrh grafického uživatelského rozhraní (GUI)


### 4.2	Hardwarová rozhraní
***

V této aplikaci není třeba se HW rozhraním zabývat.

### 4.3	Softwarová rozhraní
***

Pro přijímání dat bude využito rozhraní instancí PF (viz PF v sekci odkazy – dokumentace v daném dokumentu). O výměnu dat se v tomto případě postará protokol JSON za pomoci HTTP hlaviček. Toto je jediný způsob, jak bude program přijímat data.<br/>
API pro tento program, které by usnadnilo komunikaci s případnými dalšími programy, není vyžadováno.
 
### 4.4	Komunikační rozhraní
***

Jsou kladeny požadavky na funkčnost serveru (viz Dodatek A — PF), jehož komponenty jsou monitorovány. Server mimo provoz znemožní komunikaci s jeho komponentami a nebude možné jejich stav logovat.<br/>
	
Zprávy jsou přenášené ve formátu JSON (viz Dodatek A — JSON). Jedná se o způsob zápisu dat, jehož vstupem je libovolná datová struktura (číslo, řetězec, boolean, pole, objekty, …) a výstupem vždy řetězec. K přenosu využívaný JSON je čitelný člověkem. Nevýhodou bývá větší objem dat.<br/>

Aplikace není závislá na jiných faktorech.
