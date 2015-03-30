
***

V našem případě nejde ani tak o vstupní soubory jako o response instancí PF, které jsou dostupné na vzdáleném serveru, a přistupuje se k nim pomocí URL. Předběžný seznam aktuálně známých URL je obsažen v DSP. Odkazy na nové instance se přidávají prostřednictvím souboru
application-context.xml, kde se do Bean UrlFactory připisují URL na instance služby PF. Po vytvoření nového záznamu (bean) reprezentujícího novou instanci PF je třeba vytvořit ještě příslušnou třídu, jež bude pomocí application contextu instancována prostřednictvím beans. Pro korektní chod aplikace je třeba změnu zanést i do třídy UrlFactory.<br/>

Co se týče výstupních souborů, bude jich hned několik. Pro každou instanci bude k dispozici několik archivních tzv. rolling file souborů o konstantní velikosti. Pro snadnější implementaci rotujících souborů využijeme knihovnu Log4J 2.
