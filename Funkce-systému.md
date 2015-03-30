### 3.1	Webservice klient
***
**3.1.1	Popis a priorita**<br/>
_Priorita:     vysoká_<br/>
**3.1.2	Události a odpovědi**<br/>
_Událost:    uživatel označí instanci komponenty ve stromě_<br/>
_Odpověď:  program odešle příslušný požadavek pro získání dat_<br/>
**3.1.3	Funkční požadavky**<br/>
_Pokud se nepodaří odeslat požadavek, program zobrazí chybovou zprávu, zaloguje událost do souboru a vypíše na terminál._<br/>

<br/>

### 3.2	Parsování JSON response
***

**3.2.1	Popis a priorita**<br/>
_Priorita:      vysoká_<br/>
**3.2.2	Události a odpovědi**<br/>
_Událost:     je přijata odpověď ve formátu JSON_<br/>
_Odpověď:  program provede parsování přijatých dat_<br/>
**3.2.3	Funkční požadavky**<br/>
_V případě neúspěšné operace program zareaguje obdobně jako v předchozím případě (viz 3.1.3)._<br/>

<br/>

### 3.3	Ukládání do rotujících souborů
***

**3.1.1	Popis a priorita**<br/>
_Priorita:      střední_<br/>
**3.1.2	Události a odpovědi**<br/>
_Událost:     přijatá data ve formátu JSON byla naparsována a uložena do paměti_<br/>
_Odpověď:  program zaloguje data v textové podobě do rotujícího souboru_<br/>
**3.1.3	Funkční požadavky**<br/>
_V případě neúspěchu při zápisu do souboru program zobrazí příslušnou chybovou hlášku._<br/>
 
<br/>
### 3.4	Prezentace dat v GUI
***

**3.1.1	Popis a priorita**<br/>
_Priorita:     nízká_<br/>
**3.1.2	Události a odpovědi**<br/>
_Událost:     přijatá data ve formátu JSON byla naparsována a uložena do paměti_<br/>
_Odpověď:  program zobrazí přijatá data v čitelné podobě do textového pole_<br/>
**3.1.3	Funkční požadavky**<br/>
_U této části aplikace se neočekávají žádné chybové stavy._<br/>