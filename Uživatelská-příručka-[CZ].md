# O aplikaci
Tato aplikace umožňuje monitorování instancí PeerFile, tedy sledování aktuálního stavu a uchovávání jejich historie prostřednictvím logovacích souborů.

# Spuštění programu
Program se spouští prostřednictvím spustitelného souboru s příponou .jar _(executable jar)_, tedy souboru _ZSWI_monitoring.jar_. Aplikace se spouští buď v grafickém rozhraní Win OS dvojklikem na spustitelný soubor nebo příkazem v příkazové řádce: <br>**_java -jar ZSWI_monitoring.jar_**. <br><br>Alternativním způsobem spuštění je pomocí přeložených souborů (či zdrojových s předcházejícím překladem) příkazem: <br>**_java MainWindow.class_**.<br><br>Z důvodu načítání množství dat a knihoven může start programu trvat až několik vteřin v závislosti na výkonu stroje.

![Lauch](https://raw.githubusercontent.com/Sekiphp/ZSWI_monitoring/master/screenshots/start.PNG)
<br>_**[IMG 1]:** Ukázka programu po jeho spuštění_

## Zapnutí / vypnutí monitoringu
Po spuštění programu není činnost monitorování aktivní, dokud nedojde k jejímu zapnutí pomocí menu **Monitoring** a kliknutím na položku **Start**. Alternativní možností pro spuštění je použít **klávesovou zkratku F1**. Poté v závislosti na konfiguraci programu dojde k postupnému načítání informací o monitorovaných instancích.

## Uživatelské rozhraní
Aplikace disponuje přehledným uživatelským rozhraním, které umožňuje intuitivní ovládání aplikace. Horní menu obsahuje dvě položky, pod první _File_ se skrývají funkce řídící aplikaci, pod druhou _Monitoring_ zase funkce, jež se týkají činnosti monitorování. V pravé části okna je nejdůležitější část GUI, kde jsou zobrazovány informace o stavu aplikace v průběhu času po dobu činnosti monitorování. Úzký panel orientovaný v levé části okna jsou filtry _(viz dále)_. Poslední částí okna je spodní panel (tzv. status bar) informující o stavu činnosti aplikace.


# Features
## Filtry
Filtry slouží k definování, jaké komponenty mají být monitorovány. Zaškrtnutím checkboxu u dané instance dochází k její aktivaci a indikaci, že má být monitorována. Dvojklikem na instanci se zobrazí dialogové okno vyzývající k určení času (v sekundách), po níž bude komponenta pravidelně aktualizována (viz níže). Aktivní instance včetně jejich časů aktualizace je možné upravovat i za chodu aplikace.

Pro pohodlnou práci s programem na více počítačích, je možné zejména v případě, že program monitoruje velké množství instancí, využít možnosti importovat / exportovat filtry včetně nastavení času, po němž se má stav dané instance aktualizovat.

Při použití tlačítka **Save** nebo **Save as** dojde k exportování zaškrtnutých filtrů na vybrané umístění.

## Úprava času obnovení výstupu
Program umožňuje u každé instance upravit dobu, po které program znovu pošle request na danou instanci a získá response, zažádá o aktuální stav instance a přijme odpověď, kterou následně zobrazí. Tato volba umožňuje některé komponenty monitorovat častěji než ostatní.

Na obrázku vidíte dialogové okno, kde lze nastavit čas, po kterém se bude obnovovat stav zvolené instance. Okno lze vyvolat dvojklikem na danou instanci v levém menu.

![Custom time period](https://raw.githubusercontent.com/Sekiphp/ZSWI_monitoring/master/screenshots/customtime.PNG)
<br>_**[IMG 2]:** Nastavení času obnovení pro danou instanci_

# Přidání nové instance
Přidání nové instance je při použitých technologiích poměrně složité, vyžaduje programátorský zásah z důvodu rozdílných struktur výstupních dat a potřeby customizace výstupu pro každou instanci. Minimálně je nutné upravit soubory:
* application_context.xml
* MainWindow.java
* Monitoring.java
* TypeMonitoring.java
* UrlFactory.java
* vytvořit příslušný soubor pro výstupní formátování v balíčku library

# Výstup z programu
Výstup z programu je dvojí. Prvním je neustále se obnovující výpis do okna programu informující uživatele o aktuálním stavu. Dalším způsobem je logování do rotujících souborů, kde se po vypršení nastavené kvóty začnou odmazávat nejstarší data. Ve výchozím nastavení jsou soubory vytvořeny ve složce _logs_, která se nachází v kořenovém adresáři spustitelného souboru aplikace. Soubory _application-log&#95;#.txt_ (kde "#" značí číslo v rozsahu 1-5, určující pořadí souboru) obsahují záznamy o činnosti nosné části aplikace. Ostatní soubory (analogicky očíslované) obsahují logy činnosti jednotlivých instancí PeerFile.

![Run](https://raw.githubusercontent.com/Sekiphp/ZSWI_monitoring/master/screenshots/run.PNG)
<br>_**[IMG 3]:** Ukázka běžícího programu (- instance nejsou dostupné)_<br><br>

![File output](https://raw.githubusercontent.com/Sekiphp/ZSWI_monitoring/master/screenshots/log4j_output.PNG)
_**[IMG 4]:** Ukázka výstupu do souboru_

## Ukončení programu
Program se ukončuje klasicky křížkem v pravém horním rohu okna nebo zkratkou ALT+F4, poté Vám dialog nabídne uložení filtrů a ukončení nebo ukončení bez ukládání.