Na tej stronie znajdują się krótkie informacje dotyczące korzystania z oprogramowania OnlyT jako licznika czasu trwania zebrań (w tym poszczególnych punktów). Oprogramowanie działa na Windows 10 i wymaga platformy .NET 4.7

# Instalacja
Pobierz i uruchom plik [OnlyTSetup.exe](https://github.com/AntonyCorbett/OnlyT/releases/latest). OnlyT nie instaluje systemowych bibliotek DLL, nie rejestruje plików ani nie komunikuje się z systemem. Po zakończeniu instalacji uruchom OnlyT ze skrótu na pulpicie lub menu Start systemu Windows.

# Konfiguracja
## W skrócie
Wybierz opcję Monitor w oknie Główne - służy do wyświetlania licznika na wyświetlaczu skierowanym w stronę mówcy.

## Szczegóły
W tej sekcji szczegółowo opisano każde ustawienie. Zauważ, że staram się aktualizować dokumentację i czasami mogę odnosić się do funkcji lub ustawień, które są dostępne tylko w przedpremierowej wersji oprogramowania.

**Główne** => **Monitor** - pokazuje listę wszystkich urządzeń wyświetlających podłączonych do komputera. Wybierz jedno z nich, tak aby okno czasomierza było widoczne dla mówcy. Ustaw "Brak", jeśli licznik nie jest wymagany.

**Główne** => **Tryb** - wybierz tryb pracy (ręczny, oparty na plikach lub automatyczny). Tryb działania określa sposób pozyskiwania elementów spotkania. W trybie ręcznym nie ma elementów do spotkań i trzeba ręcznie określić czas każdego elementu (za pomocą przycisków "dodaj minutę" i "odejmij minutę w oknie głównym). W trybie automatycznym (ustawienie domyślne) program OnlyT wybiera elementy spotkań na podstawie bieżącej daty. Uwaga: tryb automatyczny powoduje  niefiltrowane połączenie internetowe, dzięki czemu OnlyT może okresowo pobierać harmonogramy spotkań. W trybie opartym na plikach możesz wybrać utworzony wcześniej plik xml o nazwie "talk_schedule.xml" zawierający elementy spotkań i zapisać go w folderze "Documenty\OnlyT". Przykładowy plik xml znajduje się w katalogu głównym folderu instalacyjnego OnlyT; powinieneś zmodyfikować go do swoich potrzeb i skopiować go do folderu "Documenty\OnlyT". Tryb oparty na plikach jest przeznaczony dla zaawansowanych użytkowników.

**Główne** => **Format zegara cyfrowego** - określa format wyświetlanego cyfrowego zegara (12/24h). OnlyT automatycznie wykrywa ustawienia regionalne podczas uruchamiania, ale możesz go tutaj zmienić. Jeśli wybierzesz wyświetlanie "am/pm", sekundy nie zostaną pokazane (aby poprawić czytelność).

**Główne** => **Pokaż sekundy** - zaznaczenie spowoduje pokazanie sekund na zegarze cyfrowym (przy wyświetlaniu pory dnia). Jeśli wybierzesz wyświetlanie "am/pm", ta opcja zostanie wyłączona (patrz powyżej w punkcie Format zegara cyfrowego).

**Tryb automatyczny** => **Zebranie** - w trybie automatycznym OnlyT automatycznie wybiera zebranie w tygodniu lub w weekend na podstawie bieżącej daty. Możesz jednak ręcznie wybrać spotkanie z tej listy rozwijanej. Jeśli ręcznie zmienisz ustawienie, wybrane spotkanie ("w tygodniu" lub "weekend") pozostaje wybrane do momentu zamknięcia OnlyT.

**Tryb automatyczny** => **Tryb adaptacyjny w tygodniu** oraz **Tryb adaptacyjny w weekend** - jest to sposób automatycznego dostosowywania czasu rozmów w miarę postępu spotkania. Poprzez analizę planowanych i rzeczywistych czasów rozpoczęcia rozmów OnlyT określia, czy kolejne punkty powinny zostać skrócone (tryb jednokierunkowy i dwukierunkowy) czy mogą być przedłużone (tylko tryb dwukierunkowy). W ramach heurystyki, OnlyT odlicza czas rozpoczęcia spotkania w oparciu o początek pierwszego zegara ("przyciąganie" do najbliższego kwadransa godziny). Niektóre punkty nigdy nie są zaadaptowane - zależy to od formatu zebrania. Dostosowanie timerów (niezależnie od tego, czy chodzi o odliczanie czy doliczanie czasu) jest proporcjonalne do planowanego czasu trwania każdej pozycji.

**Tryb automatyczny** => **Wizyta nadzorcy obwodu** - zaznacz to pole, jeśli jest to tydzień wizyty w obwodzie. OnlyT automatycznie dostosowuje harmonogram zebrania. Pamiętaj, że te ustawienia nie są automatycznie zapisywane między sesjami.

**Tryb automatyczny** => **Tydzień wizyty** - zaznacz to pole, aby wyświetlić przycisk przełączania "Wizyta nadzorcy obwodu" na stronie operatora.

**Tryb automatyczny** => **Czas po zakończeniu punktu** - zaznacz to pole, jeśli chcesz wyświetlić czas trwania konwersacji po zakończeniu rozmowy. Może to być przydatne dla przewodniczącego.

**Tryb automatyczny** => **Tryb zgodności z JW Library** - jeśli to pole jest zaznaczone, OnlyT podejmie próbę współpracy z aplikacją JW Library (i aplikacją JW Library Sign Language) w zakresie korzystania z wyświetlaczy. Zwykle jest to używane, jeśli chcesz pokazać licznik czasu spotkania na ekranie głównym mediów. W przypadku korzystania z tego trybu zaleca się, aby na monitorach multimedialnych był zwykły czarny pulpit systemu Windows. Zobacz także [Kompatybilność z bibliotekami JW Library](https://github.com/AntonyCorbett/OnlyT/wiki/JW-Library-Compatibility).

**Tryb automatyczny** => **Generuj raport pomiaru czasu** - zaznaczenie tej opcji spowoduje utworzenie raportu czasowego z przebiegu zebrania w formacie PDF. Raporty są przechowywane w folderze Documenty\OnlyT\TimingReports. Kliknij ikonę folderu, aby otworzyć folder w Eksploratorze plików systemu Windows. Raporty są generowane tylko w trybie "automatycznym" (obejmującym standardowe zebrania w tygodniu i w weekendy). OnlyT używa heurystyki do określenia, czy wartości czasowe odpowiadają wartościom rzeczywistego programowi zebrań, więc nie zdziw się, jeśli nie wygenerujesz raportu z testu! (Musi minąć co najmniej 105 min. czasu rzeczywistego aby raport został wygenerowany). [Dodatkowe informacje o tworzeniu raportów są tutaj](https://github.com/AntonyCorbett/OnlyT/wiki/Timing-Reports).

**Dzwonek** => **Włączony** - zaznaczenie tej opcji włącza automatyczny dzwonek czasowy.

**Bell** => **Głośność** - dostosuj głośność dzwonka timera. Źródłem dźwięku dzwonka jest plik o nazwie "bell.mp3", umieszczony w folderze programu (\Program Files (x86)\OnlyT). Możesz użyć innego pliku dzwonka zapisanego pod tą nazwą. Dźwięk jest wysyłany do domyślnego urządzenia odtwarzającego dźwięk Windows.

**Okno stopera** => **Tryb pełnoekranowy** - wybierz elementy, które chcesz wyświetlić w oknie timera, podczas wyświetlania pełnoekranowego.

**Okno stopera** => **Dzielenie ekranu** - użyj suwaka, aby dostosować szerokość panelu zegara w trybie timera. Jeśli ustawisz panel zegara na 100% szerokość, to stoper nigdy nie zostanie wyświetlony (możesz użyć tej funkcji do wyświetlenia standardowego zegara ściennego).

**Okno stopera** => **Pokaż ramkę** - zaznacz to pole, aby obramować zegar (z ramką i stopniowanym tłem - wg upodobań)

**Okno stopera** => **Pokaż godzinę pod stoperem** - zaznacz to pole, aby aktualną godzinę pod stoperem (zazwyczaj jest to używane tylko wtedy, gdy chcesz ukryć lewy panel zegara za pomocą suwaka podzielonego ekranu).

**Okno stopera** => **Stoper/odliczanie czasu** - zaznacz to pole jeśli chcesz uruchomić stoper a nie odliczanie czasu. Ogólnie uważa się, że użycie stopera jest to trudniejsze, ponieważ nie ma wskazania czasu docelowego (co nie jest możliwe do zastosowania, jeśli stosowany jest czas adaptacyjny). Licznik czasu na zegarze sieciowym zawsze odlicza niezależnie od tego ustawienia.

**Okno stopera** => **Pokaż sektor na zegarze analogowym** - zaznacz aby wyświetlić zielony sektor czasowy na zegarze analogowym. W przypadku przekroczenia czasu trwania punktu zostanie wyświetlony sektor czerwony.

**Okno stopera** => **Pokaż wskaźnik myszy** - zaznacz aby pokazać wskaźnik myszy, gdy mysz znajduje się nad oknem czasomierza. Domyślnie jest wyłączona.

**Okno stopera** => **Czas trwania porad** - określa jak długo ma trwać udzielanie porad po zakończonym punkcie (może to być przydatne dla przewodniczącego). Musi być włączona opcja "Czas po zakończeniu punktu" w trybie automatycznym.

## Dostęp zdalny
OnlyT ma wbudowany serwer internetowy, który synchronizuje zegar w przeglądarce internetowej (zazwyczaj na urządzeniu zdalnym), a także pozwala aplikacjom mobilnym kontrolować funkcje timera. Informacje na temat aplikacji do zdalnego sterowania Androidem i iOS są dostępne tutaj: [https://www.facebook.com/RemoteForOnlyT/](https://www.facebook.com/RemoteForOnlyT/) (jęz. angielski)

**Dostęp zdalny** => **Port** - wybierz port nasłuchu dla OnlyT

**Dostęp zdalny** => **Rezerwuj port** - kliknij ten przycisk, aby zarezerwować port po jego wybraniu. Wymagane uprawnienia administratora systemu.

**Zegar internetowy** => **Włączony** - zaznacz to pole aby włączyć zegar internetowy. Licznik czasu można wyświetlić (np. na telefonie lub tablecie podłączonym do tej samej sieci, co komputer), przechodząc do http://[adres_ip]/index (gdzie "adres_ip" jest adresem IP komputera). Aby korzystać z tej funkcji, należy upewnić się, że komputer ma statyczny adres IP.

Adres URL zegara internetowego jest wyświetlany wraz z odpowiednim kodem QR.

**Aplikacje zdalne** => **Włączone** - zaznacz to pole aby umożliwić korzystanie z interfejsu API do sterowania funkcjami OnlyT (np. Uruchamianie i zatrzymywanie licznika czasu). Informacje na temat aplikacji do zdalnego sterowania Androidem i iOS są dostępne tutaj: [https://www.facebook.com/RemoteForOnlyT/](https://www.facebook.com/RemoteForOnlyT/) (jęz. angielski)

**Aplikacje zdalne** => **Limitowane** - nakłada limit jednoczesnych połączeń API. Domyślnie włączone.

**Aplikacje zdalne** => **Adres IP** - tylko do odczytu (tylko w celach informacyjnych).

**Aplikacje zdalne** => **Port** - tylko do odczytu (tylko w celach informacyjnych). Jeśli chcesz zmienić port, zobacz sekcję **Dostęp zdalny**.

**Aplikacje zdalne** => **Kod dostępu** - wprowadź kod dostarczony przez klientów API (opcjonalnie).

**Czas do rozpoczęcia** => **Monitor** - wybierz monitor, na którym chcesz odliczać 5 minut do rozpoczęcia spotkania. Jeśli korzystasz z aplikacji JW Library do odtwarzania multimediów, zaleca się, aby nie wyświetlać odliczania na głównych monitorach mediów. Jeśli jednak zdecydujesz się to zrobić, włącz "Tryb zgodności z JW Library". Przeczytaj sekcję Kompatybilność bibliotek JW Library.

**Czas do rozpoczęcia** => **Położenie** - określ położenie na ekranie panelu odliczania czasu do rozpoczęcia zebrania (ma zastosowanie tylko wtedy, gdy poziom powiększenia jest mniejszy niż maks.).

**Czas do rozpoczęcia** => **Powiększenie** - określ wielkość panelu odliczania czasu do rozpoczęcia zebrania.

**Czas do rozpoczęcia** => **Pokaż ramkę** - zaznacz to pole, aby ustawić ramkę panelu odliczania czasu do rozpoczęcia zebrania (z ramką i stopniowanym tłem).

**Czas do rozpoczęcia** => **Wprowadź czas rozpoczęcia** - określ godziny rozpoczęcia spotkań (1 wpis w linii). Odliczanie rozpoczyna się automatycznie.

**Różne ustawienia => **Zezwalaj na stoper** - zaznaczenie tego pola umożliwić użytkownikowi przełączanie się między odliczaniem automatycznym a odliczaniem w głównym oknie (klikając małą strzałkę w prawym dolnym rogu panelu timera).

**Różne ustawienia => **Zawsze na wierzchu** - zaznaczenie tego pola zezwala oknu OnlyT na pozostawanie ponad innymi otwartymi oknami różnych aplikacji. Jeśli wyświetlane jest okno multimediów OnlyT automatycznie przyjmuje tryb "zawsze na wierzchu", aby zapobiec zablokowaniu okna multimediów.

**Różne ustawienia** => **Poziom logowania** - umożliwia odpowiedni poziom rejestrowania (domyślnie jest to "Informacje"). OnlyT zapisuje niektóre informacje diagnostyczne do pliku w folderze Documenty\OnlyT\Logs. Może to być przydatne, jeśli napotkasz problemy. Podczas diagnozowania problemów należy używać tylko opcji "Szczegóły" i "Informacje diagnostyczne".

**Różne ustawienia** => **Język** - pozwala na wybór języka interfejsu użytkownika. Po zmianie języka należy  zamknąć i ponownie uruchomić OnlyT.

# Obsługa
Uruchomienie i zatrzymanie zegara następuje za pomocą przycisku w oknie głównym. Po uruchomieniu zegara nie można zmienić czasu trwania pozycji, przejść do strony ustawień itp. Czas odlicza w sekundach od początkowego czasu trwania. Jeśli dzwonek jest włączony, ikona dzwonka jest wyświetlana na górze po lewej stronie zegara, a dzwonek włącza się automatycznie po upływie określonego czasu (ustawionego automatycznie na podstawie długości punktu). Możesz kliknąć ikonę dzwonka, aby ją włączyć lub wyłączyć.

Kliknij przycisk Ustawienia na stronie głównej, aby wyświetlić stronę Ustawienia. Na stronie Ustawienia kliknij przycisk Wstecz, aby powrócić do strony głównej. Ustawienia są zapisywane automatycznie.

Jeśli ustawiony jest ręczny tryb pracy użyj przycisków Zwiększ i Zmniejsz, aby zmodyfikować czas trwania z krokiem co 1 minutę. Użyj Ctrl-klik, aby modyfikować czas w 15-sekundowych przyrostach lub naciskając klawisz Shift z przyrostem 5-minutowym.

Po zatrzymaniu stopera OnlyT automatycznie przygotowuje czas następnego punktu.

Pamiętaj, że nie można zamknąć aplikacji, gdy zegar jest aktywny; musisz najpierw zatrzymać stoper.

Zielony sektor wyświetlany na zegarze analogowym reprezentuje czas trwania bieżącego punktu. Gdy punkt trwa ponad 60 minut, zegar wyświetla tylko sektor dla ostatnich 60 minut rozmowy.

#Opcje linii poleceń
Możesz określić opcję wiersza poleceń "/id =", aby dołączyć unikalny identyfikator podczas zapisywania ustawień. Na przykład, jeśli dodasz "/id = Warwick" (bez cudzysłowów) do skrótu komputerowego OnlyT, (czyli uruchomisz aplikację poleceniem "OnlyT /id=Warwick") wszelkie utworzone ustawienia będą specyficzne dla skrótu "Warwick".

Przełącznik "--nogpu" można zastosować wtedy, jeśli chcesz wyłączyć wszystkie akceleracje sprzętowe dla aplikacji OnlyT. Powinien być używany tylko wtedy, gdy główne okno nie wyświetla się poprawnie (bardzo rzadko sterownik karty graficznej jest niekompatybilny z aplikacjami Microsoft WPF).

Jeśli chcesz wyłączyć przycisk "Ustawienia" zastosuj przełącznik "--nosettings". 

Przełącznik "--nomutex" umożliwia uruchamianie wielu okien aplikacji, np. jeśli chcesz go używać jako zwykłego zegara na jednym monitorze i jako zegar na innym. Zazwyczaj należy upewnić się, że instancje mają różne wartości "/id" (patrz wyżej), aby ustawienia mogły być konfigurowane niezależnie dla każdej instancji.

# Dziennik zdarzeń
OnlyT przechowuje dziennik zdarzeń (prosty plik tekstowy), który może być użyteczny, jeśli napotkasz problemy. Dziennik jest przechowywany w folderze Documenty\OnlyT\ Logs.