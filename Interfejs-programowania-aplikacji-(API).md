OnlyT zawiera wbudowany serwer WWW i oferuje prosty webowy interfejs API, który pozwala klientom sprawdzać i sterować zegarem w trakcie jego działania. Informacje na temat aplikacji do zdalnego sterowania Androidem i iOS są dostępne tutaj: [https://www.facebook.com/RemoteForOnlyT/](https://www.facebook.com/RemoteForOnlyT/)

# Opis
## Podstawowy identyfikator URI

Podstawowy identyfikator URI jest następujący:

        http://[IP address]:8096/api/v2

Zastąp "IP adress" nazwą lub adresem IP komputera, na którym działa usługa OnlyT. Musisz mieć możliwość połączenia się z urządzeniem z urządzenia klienckiego, np. przez sieć Wi-Fi. Jeśli korzystasz z adresu IP, upewnij się, że jest to statyczny adres w sieci (tzn. nie podlega zmianie po każdym uruchomieniu routera i komputera).

Weź pod uwagę, że port - który domyślnie jest ustawiony na 8096 - można konfigurować na stronie ustawień OnlyT. Oznaczenie wersji interfejsu API umożliwia modyfikację interfejsu w przyszłych wersjach przy jednoczesnym zachowaniu kompatybilności wstecznej. Chodzi o to, że jeśli napiszesz kod klienta do konkretnej wersji API, będzie on nadal działał, gdy kolejne wersje zostaną wydane. 

**Uzyskiwanie obsługiwanych wersji interfejsu API**

Możesz pobrać najniższą i najwyższą wersję API obsługiwaną przez instalację OnlyT, wysyłając żądanie GET na następujący adres:

     api/

OnlyT odpowiada w formacie JSON o składni:

     {
      "lowVersion":[lowest version],
      "highVersion":[highest version]
     }

Elementy zostały opisane poniżej:
* lowVersion - jest to najniższa obsługiwana wersja interfejsu API. Oczywiście postaramy się zachować kompatybilność wsteczną ze wszystkimi wersjami API.
* highVersion - jest to najwyższa obsługiwana wersja interfejsu API.

Musisz włączyć interfejs WWW OnlyT (na stronie Ustawienia, sekcja Dostęp zdalny).

Sekcja "Zegar internetowy" na stronie Ustawienia służy do kontrolowania strony internetowej obsługiwanej przez OnlyT. Może to być przydatne do testowania łączności między urządzeniem mobilnym a aplikacją OnlyT. Włącz ustawienie, otwórz przeglądarkę internetową na urządzeniu klienckim i przejdź do następującego identyfikatora URI zegara:

     http://[IP address]:8096/index

Przeglądarka powinna wyświetlać aktualny czas. Jeśli uruchomisz timer w trybie OnlyT, przeglądarka powinna wyświetlić wartość odliczania timera.

## Bezpieczeństwo

OnlyT implementuje opcjonalny schemat bezpieczeństwa, który po włączeniu wymaga podania kodu jako nagłówka żądania lub pola ciągu zapytania. Aby włączyć tę funkcję, musisz podać kod na stronie Ustawienia, Aplikacje zdalne, pole Kod.

Wartość może być dowolna i nie jest ograniczona do cyfr. 

Pamiętaj, że jeśli komunikacja między Twoimi klientami a OnlyT nie jest zabezpieczona za pomocą SSL (https), wtedy ruch będzie jawny, a kod zdalnego dostępu będzie dostępny dla programów szpiegowskich.

Jeśli zdecydujesz się użyć kodu bezpieczeństwa, podczas konstruowania żądań po stronie klienta musisz albo dodać nagłówek z kluczem "ApiCode", albo podać pole zapytania o nazwie "ApiCode". Wartość powinna być taka, jak podano powyżej na stronie OnlyT Ustwienia. Poniżej znajduje się przykład nagłówka:

     GET /api HTTP/1.1
     Host: localhost:8096
     ApiCode: 8273
     Content-Type: application/json

Przekazywanie kodu zdalnego dostępu przez ciąg zapytania jest przedstawione poniżej:

     api/v2/timers?ApiCode=8273

Następujące wywołania API nie wymagają kodu:

    api/
    api/v2/system

## System

Systemowy interfejs API zapewnia dostęp do podstawowych informacji OnlyT i ma następujący identyfikator URI:

    api/v2/system

W żądaniu nie ma potrzeby podawania kodu zabezpieczającego. Żądanie GET wysłane na powyższy adres zwraca pojedynczy obiekt w formacie JSON:

    {
     "machineName": "[name of the PC]",
     "accountName": "[name of the windows account]",
     "onlyTVersion": "[OnlyT version number]",
     "apiVersion": {
         "lowVersion": [lowest API version supported],
         "highVersion": [highest API version supported]
    },
     "culture": {
         "name": "[culture name]",
         "isoCode2": "[ISO 2-character language code]",
         "isoCode3": "[ISO 3-character language code]"
    },
     "workingSet": [working set memory in bytes],
     "sessionId": "[OnlyT session Id string]",
     "apiEnabled": [true/false],
     "apiThrottled": [true/false],
     "apiCodeRequired": [true/false]
    }

Elementy zostały opisane poniżej:

* machineName - nazwa NetBIOS komputera, na którym działa program OnlyT
* accountName - nazwa aktualnie zalogowanego użytkownika
* onlyTVersion - nr wersji OnlyT, np. "1.1.0.3"
* apiVersion.lowVersion - najniższa obsługiwana wersja interfejsu API
* apiVersion.highVersion - najwyższa obsługiwana wersja API
* culture.name - nazwa aktualnej lokalizacji, np. "en-GB", "pl-PL"
* culture.isoCode2 - kod języka znaków ISO 2
* culture.isoCode3 - kod języka znaków ISO 3
* workingSet - ilość fizycznej pamięci zarezerwowanej na procesy (w bajtach)
* sessionId - unikalny identyfikator odpowiadający instancji OnlyT. Za jego pomocą można ustalić, czy usługa OnlyT została zamknięta i ponownie otwarta od ostatniego żądania
* apiEnabled - wartość logiczna wskazująca, czy timer może być sterowany za pośrednictwem interfejsu API
* apiThrottled - wartość logiczna wskazująca, czy interfejs API jest dławiony w celu ochrony przed spamem (przypadkowo lub w inny sposób)
* apiCodeRequired - wartość typu Boolean wskazująca, czy użycie interfejsu API wymaga kodu

## Bieżąca data i czas

Bieżącą datę / czas można uzyskać za pomocą tego identyfikatora URI:

    api/v2/datetime

Przykładową odpowiedź JSON pokazano poniżej:

    {
      "year":2018,
      "month":4,
      "day":17,
      "hour":15,
      "min":11,
      "second":51
    }

Pola są oczywiste, nie wymagają objaśnienia. Jeśli chcesz wyświetlać "bieżący czas" w aplikacji klienckiej, najlepiej jest odczytać czas lokalny OnlyT przy starcie aplikacji, a następnie zapisać różnicę między czasem lokalnym a urządzeniem - dzięki temu możesz wyświetlić czas OnlyT w razie potrzeby. Opóźnienie sieci może wpłynąć na dokładność wartości odpowiedzi.

## Zegary

Interfejs API liczników czasu ma następujący podstawowy identyfikator URI:

    api/v2/timers

 Getting the Timer Collection