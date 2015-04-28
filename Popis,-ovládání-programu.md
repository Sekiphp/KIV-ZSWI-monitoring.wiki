#Spuštění programu
Program je možné spustit dvěma způsoby. Prvním způsobem je použití souboru Run.cmd, který program spustí na základě zkompilovaných souborů s příponou .class. Druhým způsobem je spuštění programu ve formátu .jar poklepáním na jeho ikonu.

#Prostředí programu
Program je vizuálně rozdělen na tři části. Nahoře se nachází menu pro ovládání programu. V levé části je seznam všech instancí a u každé z nich je zaškrtávací políčko pro výběr, zda chceme logovat a zobrazovat ve výstupu na obrazovku stav dané instance. Po dvojkliku na položku se zobrazí dialogové okno, které slouží pro změnu periody opětovného načítání dat pro danou instanci. Znamená to tedy, že pokud někde nastavíme menší počet sekund než je výchozí (7 sekund), bude se tato instance obnovovat rychleji a naopak. Pro větší pohodlí při velkém počtu instancí a možném provozu nebo migraci aplikace na více počítačích je v programu implementována možnost exportovat dané nastavení instancí (volbu v checkboxu a čas aktualizace vybraných instancí) do textového souboru a následně jej importovat.

#Spuštění programu
Ke spuštění činnosti programu slouží tlačítko Start, které se nachází v menu Monitoring. K pozastavení činnosti programu pak slouží tlačítko Pause, které je v tomtéž menu.

#Výstup z programu
Činnost programu je vypisována současně na obrazovku (výpis do textového pole v okně programu) a do rotujících logovacích souborů (podrobněji). Jeden logovací soubor je určený pro ladící informace o činnosti hlavních částí programu. Dále pak má každá jednotlivá instance PeerFile vyhrazen vlastní soubor pro výpis své činnosti. Soubory jsou ukládány do adresáře logs, který je vytvořen v kořenovém adresáři spustitelného souboru aplikace.