## 4.1 	Přehled tříd
***

### 4.1.1	library.Monitoring
Hlavní třída aplikace, spouští sekvenci příkazů, řídí aplikaci.<br/>

**4.1.1.1 Konstruktory**<br/>
_public Monitoring(TextArea console)_<br/>

**4.1.1.2 Metody**<br/>
_public FilterManager getFilter()_<br/>
Getr aktuálního filtru logovaneho vystupu.<br/>

_public void start()_<br/>
Spouští monitorování.<br/>

*public void close()<br/>
Ukončuje aplikaci.<br/>

### 4.1.2 	window.MainWindow
Třída poskytující grafické uživatelské rozhraní, které je zde sestavováno
z jednotlivých komponent.<br/>

**4.1.2.1 Metody**<br/>
_public void start(Stage stage)_<br/>
Inicializační metoda hlavního okna grafického uživatelského rozhraní.<br/>

_public Stage getStage()_<br/>
Getr top-level kontejneru — javafx.stage.Stage.<br/>

_public Monitoring getMonitoring()_<br/>
Getr monitorujícího objektu.<br/>

### 4.1.3 	event.ExitApp
EventHandler, zajištuje obsluhuje událost ukončení aplikace.<br/>

**4.1.3.1 Metody**<br/>
_public void handle(Event event)_<br/>
Metoda odchytávající událost, na níž je třeba zareagovat a ukončit aplikaci.<br/>

### 4.1.4 	event.ChangeFilter
EventHandler zajišťující změnu aktivní sledované instance. <br/>

**4.1.4.1 Metody**<br/>
_public void handle(Event event)_<br/>
Metoda odchytávající událost změny aktivní instance ve stromě dostupných instancí.<br/>

### 4.1.5 	event.LoadFilter
EventHandler zajišťující načtení filtru, který omezuje výstup na obrazovku — jinými slovy filtruje všechny logovací hlášky na ty, které nás zajímají.<br/>
		
**4.1.5.1 Konstruktory**<br/>
_public LoadFilter(MainWindow mainWindow)_<br/>

**4.1.5.2 Metody**<br/>
_public void handle(Event event)_<br/>
Metoda odchytávající událost, obsluhuje načtení filtru.<br/>

### 4.1.6 	event.RestoreApp
EventHandler obsluhující událost, zprostředkovává začátek monitorování.<br/>

**4.1.6.1 Konstruktory	**<br/>
_public RestoreApp(Monitoring monitorig)_<br/>
			
**4.1.6.2 Metody**<br/>
_public void handle(Event event)_<br/>
Metoda odchytávající událost, spouští monitorování.<br/>

### 4.1.7 	event.SaveAsFilter
EventHandler obsluhující událost uložení nastavení filtru do nového souboru.<br/>

**4.1.7.1 Konstruktory	**<br/>
_public SaveAsFilter(MainWindow mainWindow)_<br/>
			
**4.1.7.2 Metody**<br/>
_public void handle(Event event)_
Metoda odchytávající událost, zajišťuje uložení nastavení filtru do nového souboru.<br/>
 
### 4.1.8 	event.saveFilter
EventHandler obsluhující událost, přepisuje již existující filtr.<br/>
		
**4.1.8.1 Konstruktory**<br/>	
_public LoadFilter(MainWindow mainWindow)_<br/>

**4.1.8.2 Metody**<br/>
_public void handle(Event event)_<br/>
Metoda odchytávající událost, ukládá filtr do již existujícího souboru.<br/>

### 4.1.9 	library.FilterManager
Souborový manažer, zajišťuje práci s filtry — načítání, ukládání. <br/>
		
**4.1.9.1 Konstruktory**<br/>	
_public FilterManager()_<br/>

**4.1.9.2 Metody**<br/>
_public void loadFile()_<br/>
Načítá filter z defaultního adresáře.<br/>

_public void loadFile(String filePath)_<br/>
Načítá filter z explicitně definovaného adresáře, jehož cesta je určena argumentem metody.<br/>

_public void saveFile()_<br/>
Ukládá filter do defaultního adresáře. <br/>

_public void saveFile(String filePath)_<br/>
Ukládá filter do explicitně definovaného adresáře, jehož cesta je určena argumentem metody.<br/>

_public String getPath()_<br/>
Getr uchovávané cesty adresáře.<br/>

_public String setPath(String path)_<br/>
Setr uchovávané cesty adresáře.<br/>

 
### 4.1.10 library.InstanceId
Třída reprezentující instanci PF, tato třída je instancována pomocí beans definovaných v application-context.xml. Uchovává se v ní response ze strany serveru.<br/>

**4.1.10.1  Metody**<br/>
_public String getInstance_id()_<br/>
Getr ID instance, získání response.<br/>

_public void setInstance_id(String instance_id)_<br/>
Setr ID instance, využívá Spring WS.<br/>

### 4.1.11 	library.MemoryInfo
Třída reprezentující instanci PF, tato třída je instancována pomocí beans definovaných v application-context.xml. Uchovává se v ní response ze strany serveru.<br/>

**4.1.11.1  Metody**<br/>
_public String getMemory_info()_<br/>
Getr response.<br/>

_public void setMemory_info(String memory_info)_<br/>
Setr response, využívá Spring WS.<br/>

_public long getMem_total()_<br/>
Getr response.<br/>

_public void setMem_total(long mem_total)_<br/>
Setr response, využívá Spring WS.<br/>

_public long getMem_free()_<br/>
Getr response.<br/>

_public void setMem_free(long mem_free)_<br/>
Setr response, využívá Spring WS.<br/>

### 4.1.12 	library.SessionsCount
Třída reprezentující instanci PF, tato třída je instancována pomocí beans definovaných v application-context.xml. Uchovává se v ní response ze strany serveru.<br/>

**4.1.12.1 Metody**<br/>
_public String getSessions_count()_<br/>
Getr response.<br/>

_public void setInstance_id(String instance_id)_<br/>
Setr response, využívá Spring WS.<br/>
 
### 4.1.13 	library.SessionInfo
Třída reprezentující instanci PF, tato třída je instancována pomocí beans definovaných v application-context.xml. Uchovává se v ní response ze strany serveru.<br/>

**4.1.13.1 Metody**<br/>
_public public String getSessions_info()_<br/>
Getr response.<br/>

_public String getSession_code()_<br/>
Getr response.<br/>

_public void setSession_code(String session_code)_<br/>
Setr response, využívá Spring WS.<br/>

_public String getSession_name()_<br/>
Getr response.<br/>

_public void setSession_name(String session_name)_<br/>
Setr response, využívá Spring WS.<br/>

_String getSession_start()_<br/>
Getr response.<br/>

_public void setSession_start(String session_start)_<br/>
Setr response, využívá Spring WS.<br/>

_public String getLast_request()_<br/>
Getr response.<br/>

_public void setLast_request(String last_request)_<br/>
Setr response, využívá Spring WS.<br/>

_public String getUser_name()_<br/>
Getr response.<br/>

_public void setUser_name(String user_name)_<br/>
Setr response, využívá Spring WS.<br/>

### 4.1.14 	library.SystemLoad
Třída reprezentující instanci PF, tato třída je instancována pomocí beans definovaných v application-context.xml. Uchovává se v ní response ze strany serveru.<br/>

**4.1.14.1 Metody**<br/>
_public double getSystem_load()_<br/>
Getr response.<br/>

_public void setSystem_load(double systemLoad)_<br/>
Setr response, využívá Spring WS.<br/>

### 4.1.15 	library.UrlFactory
Třída uchovávající množinu url instancí PF. Tato třída je instancována pomocí beans definovaných v application-context.xml.<br/>

**4.1.15.1 Metody**<br/>
_public void setUrls(Map<String, String> urls)_<br/>
Setr url instancí.<br/>

_public String getSystemLoad()_<br/>
Getr url instance SystemLoad.<br/>

_public String getInstanceId()_<br/>
Getr url instance InstanceId.<br/>

_public String getSessionsCount()_<br/>
Getr url instance SessionsCount.<br/>

_public String getSessionsInfo()_<br/>
Getr url instance SessionsInfo.<br/>

_public String getMemoryInfo()_<br/>
Getr url instance MemoryInfo.<br/>

### 4.1.16 	library.PeerFileMonitor
Třída uchovávající odkaz na UrlFactory a REST službu, RestTemplate, která zprostředkovává komunikaci se serverem a získání response ze strany serveru.<br/>

**4.1.16.1 Konstruktory**<br/>	
_public PeerFileMonitor(UrlFactory urlFactory, RestTemplate restTemplate)_<br/>

**4.1.16.1 Metody**<br/>
_public UrlFactory getUrlFactory()_
Getr UrlFactory.<br/>

_public RestTemplate getRestTemplate()_
Getr RestTemplate (REST služba).<br/>
	
 