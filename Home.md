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

**Główne** => **Format zegara cyfrowego** - określ format cyfrowego zegara (12/24h). OnlyT automatycznie wykrywa ustawienia regionalne podczas uruchamiania, ale możesz go tutaj zmienić. Jeśli wybierzesz wyświetlanie "am/pm", sekundy nie zostaną pokazane (aby poprawić czytelność).