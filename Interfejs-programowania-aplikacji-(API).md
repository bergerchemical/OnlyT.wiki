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