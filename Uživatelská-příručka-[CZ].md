# Spuštění programu
Ke spuštění programu dojde po zapnutí souboru s příponou .jar nebo alternativně pomocí .class souborů spuštěním soouboru MainWindow.class. Z důvodu loadingu množství dat a knihoven může start programu trvat až několik vteřin v závislosti na výkonu stroje.

![Lauch](https://raw.githubusercontent.com/Sekiphp/ZSWI_monitoring/master/screenshots/start.PNG)
_**[IMG 1]:** Ukázka programu po jeho spuštění_

## Zapnutí / vypnutí monitoringu
Po spuštění programu je jeho činnost pozastavena, dokud nedojde k jejímu zapnutí pomocí menu **Monitoring** a kliknutím na položku **Start**. Alternativní možností pro spuštění je použít **klávesovou zkratku F1**. Poté v závislosti na nastavení programu dojde k postupnému načítání informací o přidaných instancích.

# Výstup z programu
Výstup z programu je dvojího typu. Prvním typem je neustále se obnovující výpis do okna programu. Další způsob je logování do rotujících souborů, kde se po vypršení nastavené kapacity začnou odmazávat nejstarší data. Ve výchozím nastavení jsou soubory vytvořeny ve složce logs, která se nachází v kořenovém adresáři spustitelného souboru aplikace. Soubory "application-log_#.txt" (kde "#" značí číslo v rozsahu 1-5, určující pořadí souboru) obsahují logy činnosti nosné části aplikace. Ostatní soubory (analogicky očíslované) obsahují logy činnosti jednotlivých instancí PeerFile.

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
## Filtry
Pro pohodlnou práci s programem na více počítačích, je možné zejména v případě, že program monitoruje velké množství instancí využít možnosti importovat / exportovat filtry včetně nastavení času, po kterém se má daná instance obnovovat.

Při použití tlačítka **Save** nebo **Save as** dojde k exportu zaškrtnutých filtrů na vybrané umístění.

## Úprava času obnovení výstupu
Program umožňuje u každé instance upravit dobu, po které program znovu pošle request na danou instanci a získá response. Tato volba je vytvořena z důvodu, šetření prostředků programu, protože lze nastavit, aby se data pro různé instance nenačítala najednou ale postupně, čímž lze při obrovském počtu instancí zamezit zamrznutí programu.

Na obrázku vidíte dialogové okno, kde lze nastavit čas, po kterém se bude obnovovat zvolená instance. Okno lze vyvolat dvojklikem na danou instanci v levém menu.
![Custom time period](https://raw.githubusercontent.com/Sekiphp/ZSWI_monitoring/master/screenshots/customtime.PNG)
_**[IMG 4]:** Nastavení času obnovení pro danou instanci_

## Ukončení programu
Program se ukončuje klasicky křížkem v okně nebo zkratkou ALT+F4, poté Vám dialog nabídne uložení filtrů a ukončení nebo ukončit bez ukládání.