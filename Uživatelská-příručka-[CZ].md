# Spuštění programu
Ke spuštění programu dojde po zapnutí souboru s příponou .jar nebo alternativně pomocí .class souborů spuštěním soouboru MainWindow.class. Z důvodu loadingu množství dat a knihoven může start programu trvat až několik vteřin v závislosti na výkonu stroje.

![Lauch](https://raw.githubusercontent.com/Sekiphp/ZSWI_monitoring/master/screenshots/start.PNG)
_**[IMG 1]:** Ukázka programu po jeho spuštění_

## Zapnutí / vypnutí monitoringu
Po spuštění programu je jeho činnost pozastavena, dokud nedojde k jejímu zapnutí pomocí menu **Monitoring** a kliknutím na položku **Start**. Alternativní možností pro spuštění je použít **klávesovou zkratku F1**. Poté v závislosti na nastavení programu dojde k postupnému načítání informací o přidaných instancích.

# Výstup z programu
Výstup z programu je dvojího typu. Prvním typem je neustále se obnovující výpis do okna programu. Další způsob je logování do rotujících souborů, kde se po vypršení nastavené kapacity začnou odmazávat nejstarší data. Ve výchozím nastavení je **XXXXX doplnit něco o souborech XXXXX**.

![Run](https://raw.githubusercontent.com/Sekiphp/ZSWI_monitoring/master/screenshots/run.PNG)
_**[IMG 2]:** Ukázka běžícího programu (- instance nejsou dostupné)_

![File output](https://raw.githubusercontent.com/Sekiphp/ZSWI_monitoring/master/screenshots/log4j_output.PNG)
_**[IMG 3]:** Ukázka výstupu do souboru_

# Přidání nové instance
Přidání nové instance je poměrně složitá věc vyžadující programátorský zásah z důvodu rozdílných struktur výstupních dat a potřeby customizace výstupu pro každou instanci. Minimálně je nutné upravit soubory:
* application_context.xml
* MainWindow.java
* Monitoring.java
* TypeMonitoring.java
* UrlFactory.java
* vytvořit příslušný soubor pro výstupní formátování v balíčku library

# Další možnosti programu

![Custom time period](https://raw.githubusercontent.com/Sekiphp/ZSWI_monitoring/master/screenshots/customtime.PNG)
_**[IMG 4]:** Nastavení času obnovení pro danou instanci_