#Spuštění programu
Program je možné spustit dvěma způsoby. Prvním způsobem je spuštění pomocí souboru Run.cmd, který program nastartuje na základě zkompilovaných souborů s příponou .class. Druhým způsobem je spuštění programu ve formátu .jar poklepáním na jeho ikonu.

#Prostředí programu
Program je vizuálně rozdělen na tři části. Nahoře se nachází menu pro ovládání programu. V levé části jsou vypsány všechny instance a u každé z nich je zaškrtávací políčko na výběr, zda-li chceme logovat a zobrazovat ve výstupu na obrazovku stav dané instance. Po dvojkliku na položku se zobrazí dialogové okno, které slouží pro změnu periody obnovování načítání dat pro danou instanci. Znamená to tedy, že pokud někde nastavíme menší počet sekund než je výchozí (7 sekund), bude se tato instance obnovovat rychleji a naopak. Pro větší pohodlí při velkém počtu instancí a možném provozu nebo migraci aplikace na více počítačích je v programu implementována možnost exportovat dané nastavení instancí (volbu v checkboxu a čas aktualizace vybraných instancí) do textového souboru a následně jej importovat.

#Spuštění programu
Ke spuštění činnosti programu slouží tlačítko Start, které se nachází v menu File. K pozastavení činnosti programu pak slouží tlačítko Pause, které je taktéž v menu File.

#Výstup z programu
Činnost programu je vypisována současně na monitor (výpis v programu) a do rotujících souborů (podrobněji). Jeden soubor je určený pro ladící informace o činnosti hlavních částí programu. Dále pak má každá jednotlivá instance PeerFile vyhrazen vlastní soubor pro výpis své činnosti. POPSAT - kde se ty soubory vytvářejí atp!!!