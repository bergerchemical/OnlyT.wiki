Na tej stronie znajdują się krótkie instrukcje dotyczące korzystania z oprogramowania OnlyT jako licznika czasu trwania zebrań (w tym poszczególnych punktów). Oprogramowanie działa na Windows 10 i wymaga platformy .NET 4.7

# Instalacja
Pobierz i uruchom plik [OnlyTSetup.exe](https://github.com/AntonyCorbett/OnlyT/releases/tag/1.1.0.58). OnlyT nie instaluje systemowych bibliotek DLL, nie rejestruje plików ani nie komunikuje się z systemem. Po zakończeniu instalacji uruchom OnlyT ze skrótu na pulpicie lub menu Start systemu Windows.

# Konfiguracja
## W skrócie
Wybierz opcję Monitor w oknie Główne - służy do wyświetlania licznika na wyświetlaczu skierowanym w stronę mówcy.

## Szczegóły
W tej sekcji szczegółowo opisano każde ustawienie. Zauważ, że staram się aktualizować dokumentację i czasami mogę odnosić się do funkcji lub ustawień, które są dostępne tylko w przedpremierowej wersji oprogramowania.

**Główne** => **Monitor** - pokazuje listę wszystkich urządzeń wyświetlających podłączonych do komputera. Wybierz jedno z nich, tak aby okno czasomierza było widoczne dla mówcy. Ustaw "Brak", jeśli licznik nie jest wymagany.

**Główne** => **Tryb** - wybór trybu pracy (Ręczny, Z pliku, Automatyczny). Ta opcja określa sposób odmierzania czasu trwania każdego punktu. W trybie ręcznym nie są określone długości czasów trwania punktów i należy ręcznie określić czas trwania każdego punktu (za pomocą przycisków "dodaj" i "odejmij" w oknie głównym). W trybie automatycznym (ustawienie domyślne) OnlyT wybiera elementy spotkania na podstawie bieżącej daty. Tryb automatyczny wymaga połączenia z Internetem. W trybie opartym na plikach możesz określić plik xml o nazwie "talk_schedule.xml" zawierający elementy spotkań i zapisać go w folderze "Documenty\OnlyT". Przykładowy plik xml znajduje się w katalogu głównym folderu instalacyjnego OnlyT. Można go zmodyfikować i dostosować do swoich potrzeb. Pamiętaj żeby skopiować zmodyfikowany plik "talk_schedule.xml do folderu "Documenty\OnlyT". Tryb oparty na plikach jest przeznaczony dla zaawansowanych użytkowników.

**Główne** => **Format zegara cyfrowego** - określa format wyświetlanego cyfrowego zegara (12/24h). OnlyT automatycznie wykrywa ustawienia regionalne podczas uruchamiania, ale możesz go tutaj zmienić. Jeśli wybierzesz wyświetlanie "am/pm", sekundy nie zostaną pokazane (aby poprawić czytelność).

**Główne** => **Pokaż sekundy** - zaznaczenie spowoduje pokazanie sekund na zegarze cyfrowym (przy wyświetlaniu pory dnia). Jeśli wybierzesz wyświetlanie "am/pm", ta opcja zostanie wyłączona (patrz powyżej w punkcie Format zegara cyfrowego).

**Tryb automatyczny** => **Zebranie** - w trybie automatycznym OnlyT automatycznie wybiera zebranie w tygodniu lub w weekend na podstawie bieżącej daty. Możesz jednak ręcznie wybrać spotkanie z tej listy rozwijanej. Jeśli ręcznie zmienisz ustawienie, wybrane spotkanie ("w tygodniu" lub "weekend") pozostaje wybrane do momentu zamknięcia OnlyT.

**Tryb automatyczny** => **Tryb adaptacyjny w tygodniu** oraz **Tryb adaptacyjny w weekend** - jest to sposób automatycznego dostosowywania czasu rozmów w miarę postępu spotkania. Poprzez analizę planowanych i rzeczywistych czasów rozpoczęcia rozmów OnlyT określia, czy kolejne punkty powinny zostać skrócone (tryb jednokierunkowy i dwukierunkowy) czy mogą być przedłużone (tylko tryb dwukierunkowy). W ramach heurystyki, OnlyT odlicza czas rozpoczęcia spotkania w oparciu o początek pierwszego zegara ("przyciąganie" do najbliższego kwadransa godziny). Niektóre punkty nigdy nie są zaadaptowane - zależy to od formatu zebrania. Dostosowanie timerów (niezależnie od tego, czy chodzi o odliczanie czy doliczanie czasu) jest proporcjonalne do planowanego czasu trwania każdej pozycji.

**Tryb automatyczny** => **Wizyta nadzorcy obwodu** - zaznacz to pole, jeśli jest to tydzień wizyty w obwodzie. OnlyT automatycznie dostosowuje harmonogram zebrania. Pamiętaj, że te ustawienia nie są automatycznie zapisywane między sesjami.

**Tryb automatyczny** => **Tydzień wizyty** - zaznacz to pole, aby wyświetlić przycisk przełączania "Wizyta nadzorcy obwodu" na stronie operatora.

**Tryb automatyczny** => **Czas po zakończeniu punktu** - zaznacz to pole, jeśli chcesz wyświetlić czas trwania konwersacji po zakończeniu rozmowy. Może to być przydatne dla przewodniczącego.

**Tryb automatyczny** => **Tryb zgodności z JW Library** - jeśli to pole jest zaznaczone, OnlyT podejmie próbę współpracy z aplikacją JW Library (i aplikacją JW Library Sign Language) w zakresie korzystania z wyświetlaczy. Zwykle jest to używane, jeśli chcesz pokazać licznik czasu spotkania na ekranie głównym mediów. W przypadku korzystania z tego trybu zaleca się, aby na monitorach multimedialnych był zwykły czarny pulpit systemu Windows. Zobacz także [Kompatybilność z bibliotekami JW Library](https://github.com/AntonyCorbett/OnlyT/wiki/JW-Library-Compatibility).

**Tryb automatyczny** => **Generuj raport pomiaru czasu** - zaznaczenie tej opcji spowoduje utworzenie raportu czasowego z przebiegu zebrania w formacie PDF. Raporty są przechowywane w folderze Documenty\OnlyT\TimingReports. Kliknij ikonę folderu, aby otworzyć folder w Eksploratorze plików systemu Windows. Raporty są generowane tylko w trybie "automatycznym" (obejmującym standardowe zebrania w tygodniu i w weekendy). OnlyT używa heurystyki do określenia, czy wartości czasowe odpowiadają wartościom rzeczywistego programowi zebrań, więc nie zdziw się, jeśli nie wygenerujesz raportu z testu! (Musi minąć co najmniej 105 min. czasu rzeczywistego aby raport został wygenerowany).

[Dodatkowe inforamcje o tworzeniu raportów są tutaj](https://github.com/AntonyCorbett/OnlyT/wiki/Timing-Reports)