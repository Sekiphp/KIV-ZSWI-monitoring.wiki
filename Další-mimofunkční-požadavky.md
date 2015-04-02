### 5.1	Výkonnostní požadavky
***

Nejedná se o paměťově ani časově náročný program. Rychlost aplikace je závislá především na rychlosti komunikace se serverem, tedy přenosu dat. Nejsou kladeny požadavky na časovou ani paměťovou náročnost. 

### 5.2	Bezpečnostní požadavky
***

Nejedná se o business critical aplikaci, nicméně tato aplikace monitoruje business critical procesy, proto je vyžadována její 100% spolehlivost a v přípravě havárie by měla být provedena brzká oprava, ideálně proveditelná do jedné hodiny od zaznamenaného výpadku.

### 5.3	Kvalitativní požadavky
***

* požadavky na snadnost používání – nejsou
* požadavky na spolehlivost – je vyžadována na 100 %
* požadavky na robustnost – oprava po havárii musí proběhnout do 1 hodiny
* požadavky na udržitelnost – zdrojový kód a programátorská dokumentace (Javadoc) budou psány v anglickém jazyce; budou dodržovány konvence běžné v programovacím jazyce Java (například camel case)

### 5.4	Ostatní požadavky
***

Na aplikaci nejsou kladeny žádné další zvláštní požadavky.
