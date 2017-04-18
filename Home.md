# FamilyTree - drzewo rodzinne

## Opis programu

Program służy do budowania drzew rodzinnych i pozwala na tworzenie dowolnych struktur relacji pomiędzy członkami. Naszym wyzwaniem jest zbudowanie programu pozwalającego na obsłużenie nawet najbardziej skomplikowanych przypadków np. wielokrotne związki. Staramy się odejść tutaj od tradycyjnego rysowania drzewa rodzinnego w postaci odwróconego drzewa i skupiamy się na powiązaniach rodzinnych konkretnie wybranych osób, ograniczając się do pokazania najbliższych, czyli dziadków, dzieci oraz partnerów danej osoby. Umożliwiamy jednak swobodne wędrowanie pomiędzy osobami i eksplorowanie całego drzewa poprzez kliknięcie członka z najbliższego otoczenia aktualnie pokazywanej osoby i ustawienie go w centralnym punkcie przeglądania.

Użytkownicy budujący drzewa rodzinne zachowują pełną prywatność swojego profilu oraz zbudowanych drzew. Podejmujemy również wyzwanie zbudowania silnika umożliwiającego znajdywanie brakujących części drzew. Dzięki temu drzewa mogą być łączone w sieci z drzewami innych użytkowników, którzy wyrażą taką chęć. Najciekawsze części drzew można upubliczniać lecz z zachowaniem racjonalnego poziomu ochrony danych osobowych osób ujętych w strukturze.

Odnalezienie członków rodzin, z którymi kontakt dawno się urwał jest teraz o wiele łatwiejsze.

## Narzędzia i języki programowania

Do zbudowania części wizualnej użyty jest framework Angular2. Część serwerowa budowana jest w oparciu o PHP oraz mysql

## Implementacja

Aplikacja jest tworzona w taki sposób, żeby możliwe było jak najszybsze stworzenie podstawowej jej części, bez przedwczesnego zagłębiania się w szczegóły, czyli przykładowo:
* założenie bazy danych (tylko podstawowe tabele i zależności)
* zaprojektowanie struktur do przekazywania danych do podstawowego widoku
* stworzenie aplikacji PHP tworzącej podstawowe zapytania SQL służące do wyciągania z bazy informacji służących do wypełnienia danymi struktury dotyczącej podstawowego widoku
* stworzenie formularza do wprowadzania informacji o osobach (różne tryby relacji z inną osobą: dodanie osoby jako partnera, dziecko innej osoby, rodzic lub bez żadnych powiązań)
    * stworzenie w PHP obsługi formularzy opisanych powyżej
* stworzenie podstawowego widoku z podziałem na sekcje
    * dane wybranej osoby, którą jesteśmy zainteresowani i chcemy poznać jej relacje z innymi osobami
    * rodzice
    * partnerzy
    * dzieci z powiązaniem do konkretnego związku z określonym partnerem
    * możliwość edycji
        * z jednoczesnym zaprojektowaniem obsługi po stronie PHP

Po osiągnięciu celu jakim jest podstawowe działanie zajmiemy się:
* dodawaniem dodatkowych możliwości oraz definiowaniem szczegółów
* projektowaniem oraz poprawianiem wyglądu oraz ogólnego układu aplikacji
* optymalizacją działania

### Baza danych

![database model](https://github.com/photosd/FamilyTree/blob/master/database/databaseModel.png)

