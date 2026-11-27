<!-- converted from E1_Piotr-Piotrowski_Jakub-Bogacz_Karol-Kosmala.docx -->












Wyniki etapu I: wizja, słownik, model domenowy i reguły biznesowe

System wypożyczalni gier



Projektowanie oprogramowania







Skład zespołu:								Prowadzący:
Piotr Piotrowski								dr inż. Piotr Zabawa
Jakub Bogacz
Karol Kosmala

Wizja i słownik

# Wprowadzenie
Projekt obejmuje stacjonarną wypożyczalnię gier planszowych z katalogiem i rezerwacją online. Klient sprawdza, czy może odebrać wybraną grę, a pracownik prowadzi ewidencję jej fizycznych egzemplarzy, wypożyczeń i rozliczeń. Przy zwrocie system porównuje zawartość pudełka ze spisem z chwili wydania. Na podstawie historii wydań pracownik może również ustalić, które tytuły są najczęściej wypożyczane i jak zmienia się ich popularność.
# Pozycjonowanie

## Sformułowanie problemu
| Problem | Sam opis gry w katalogu nie wskazuje, czy można ją wydać. Przy rozproszonej ewidencji trudno ustalić status egzemplarzy, uniknąć sprzecznych rezerwacji i kontrolować terminy zwrotu. |
| --- | --- |
| Dotyczy | Klientów, pracowników i właściciela wypożyczalni. |
| Wpływ problemu | Klient może przyjść po grę, której żaden egzemplarz nie jest wolny. Pracownik poświęca czas na ręczne sprawdzanie rezerwacji, wydań i zaległości. Właściciel nie ma jednolitej ewidencji zasobów i należności. |
| Pomyślne rozwiązanie | Aktualna dostępność wynika ze statusu egzemplarzy. Rezerwacja blokuje konkretny wolny egzemplarz, a zapis wydań i zwrotów pozwala ustalić terminy oraz należności. |
## Opis pozycji produktu
| Dla | stacjonarnej wypożyczalni gier |
| --- | --- |
| Która | potrzebuje aktualnej ewidencji egzemplarzy i obsługi rezerwacji oraz wypożyczeń |
| System wypożyczalni gier | jest aplikacją do obsługi katalogu, klientów i obiegu egzemplarzy |
| Który | udostępnia klientom katalog i rezerwacje, a pracownikom ewidencję wydań, zwrotów, terminów i należności |
| Inaczej niż | ewidencja w arkuszu lub kartotece, aktualizowana oddzielnie od zgłoszeń klientów |
| Nasz produkt | wiąże rezerwację i wypożyczenie z konkretnym egzemplarzem, wykrywa różnice w zawartości zwracanego pudełka i porównuje liczbę wydań poszczególnych tytułów. |
# Opis udziałowców i użytkowników
## Podsumowanie udziałowców
| Nazwa | Opis | Zakres odpowiedzialności |
| --- | --- | --- |
| Właściciel wypożyczalni | Osoba ustalająca zasady działalności i finansująca system. | Określa okresy wypożyczenia, cennik i zasady rezerwacji; zatwierdza zakres produktu. |
| Klient wypożyczalni | Osoba korzystająca z oferty i wypożyczająca gry. | Wskazuje potrzeby dotyczące katalogu, rezerwacji i informacji o własnych wypożyczeniach. |
| Pracownik wypożyczalni | Osoba obsługująca punkt stacjonarny. | Wskazuje potrzeby operacyjne; odpowiada za zgodność ewidencji z wydaniami, zwrotami i stanem egzemplarzy. |

## Podsumowanie użytkowników
| Nazwa | Opis | Zakres odpowiedzialności |
| --- | --- | --- |
| Gość | Osoba korzystająca z katalogu bez logowania. | Przegląda gry i ich dostępność; może założyć konto. |
| Klient | Osoba z aktywnym kontem klienta. | Rezerwuje gry oraz sprawdza własne rezerwacje, wypożyczenia, terminy i należności. |
| Pracownik | Osoba uprawniona do obsługi wypożyczalni w systemie. | Prowadzi katalog i ewidencję egzemplarzy, rejestruje wydania, zwroty i płatności. Sprawdza kompletność pudełek, przegląda protokoły i analizuje wypożyczenia tytułów. |

# Opis produktu
## Potrzeby i cechy
Wydanie 1.0 obejmuje obsługę wypożyczeń w jednej placówce. W wydaniu 1.1 zaplanowano kontrolę kompletności i statystyki wypożyczeń. Wysoki priorytet oznacza funkcję konieczną do obsługi wypożyczenia, a średni oznacza funkcję uzupełniającą.
| Potrzeba | Priorytet | Cechy | Planowane wydanie |
| --- | --- | --- | --- |
| Klient potrzebuje znaleźć grę i sprawdzić jej dostępność przed wizytą. | Wysoki | System wyszukuje gry według tytułu i pokazuje liczbę dostępnych egzemplarzy każdej gry. | 1.0 |
| Pracownik potrzebuje odróżnić opis gry od stanu jej fizycznych egzemplarzy. | Wysoki | System przypisuje każdy egzemplarz do gry i pokazuje jego numer, status oraz stan fizyczny. Pozwala pracownikowi aktualizować katalog, egzemplarze i stawki. | 1.0 |
| Klient chce rezerwować gry oraz sprawdzać własne terminy i należności. | Wysoki | System umożliwia założenie konta i logowanie. Po zalogowaniu pokazuje klientowi jego rezerwacje, wypożyczenia, terminy zwrotu i należności. | 1.0 |
| Klient potrzebuje odłożyć wolny egzemplarz do czasu odbioru. | Wysoki | System przypisuje klientowi wolny egzemplarz i podaje termin odbioru. Zwalnia egzemplarz po wygaśnięciu rezerwacji. | 1.0 |
| Pracownik potrzebuje zapisać wydanie i zwrot konkretnego egzemplarza. | Wysoki | System rejestruje wydanie egzemplarza klientowi, zapisuje termin zwrotu i oblicza opłatę za wypożyczenie. Przy zwrocie zapisuje datę oddania i aktualizuje status zgodnie z oceną pracownika. | 1.0 |
| Pracownik potrzebuje wykryć opóźnienie i rozliczyć należność. | Średni | System wskazuje niezwrócone egzemplarze po terminie. Przy zwrocie oblicza opłatę za opóźnienie i umożliwia pracownikowi potwierdzenie przyjętej płatności. | 1.0 |
| Pracownik chce ustalić, co zmieniło się w zawartości pudełka podczas wypożyczenia. | Średni | System porównuje liczby elementów podane przy wydaniu i zwrocie tego samego egzemplarza. W razie różnicy sporządza protokół i wskazuje, których elementów ubyło lub przybyło. | 1.1 |
| Pracownik chce wskazać najczęściej wypożyczane tytuły i ocenić, jak zmienia się zainteresowanie nimi. | Średni | System zlicza wydania każdego tytułu w wybranym okresie, szereguje gry według liczby wydań i oblicza zmianę względem poprzedniego okresu tej samej długości. | 1.1 |

# Inne wymagania produktowe
| Wymaganie | Priorytet | Planowane wydanie |
| --- | --- | --- |
| Dostępność interfejsu. System działa w aktualnej przeglądarce na komputerze i telefonie; interfejs jest w języku polskim. | Wysoki | 1.0 |
| Bezpieczeństwo dostępu. Klient i pracownik korzystają z odrębnych kont. Tylko pracownik zmienia katalog i rejestruje transakcje; hasła są przechowywane jako bezpieczne skróty. | Wysoki | 1.0 |
| Spójność operacji. Rezerwacja, wydanie i zwrot aktualizują status egzemplarza w sposób wykluczający jego jednoczesne przypisanie do dwóch aktywnych operacji. | Wysoki | 1.0 |
| Wydajność. Wyszukiwanie gier i odczyt dostępności powinny działać sprawnie dla katalogu jednej placówki. Docelowy czas odpowiedzi zostanie ustalony podczas specyfikacji i pomiarów prototypu. | Średni | 1.0 |
| Dane klienta. Konto obejmuje imię, nazwisko i adres e-mail. Klient widzi tylko własne rezerwacje i wypożyczenia. | Wysoki | 1.0 |
| Ograniczenia organizacyjne. System obsługuje jedną placówkę. Wydanie, zwrot i przyjęcie płatności odbywają się na miejscu; system zapisuje kwotę i fakt uregulowania bez płatności internetowych. | Wysoki | 1.0 |
| Dokumentacja. Produktowi towarzyszy krótka instrukcja obsługi konta klienta, pracy z panelem pracownika i uruchomienia systemu. | Średni | 1.0 |

# Słownik pojęć

| Termin | Synonimy | Definicja terminu |
| --- | --- | --- |
| Cennik | — | Zestaw stawek za wypożyczenie gier i za opóźniony zwrot, ustalany przez właściciela wypożyczalni. |
| Dostępność gry | Dostępność | Liczba egzemplarzy danej gry o statusie „dostępny”. Gra może być zarezerwowana, gdy liczba ta jest większa od zera. |
| Egzemplarz gry | Egzemplarz | Konkretny fizyczny przedmiot przypisany do jednej gry, oznaczony unikalnym numerem. Tylko egzemplarz podlega rezerwacji, wydaniu i zwrotowi. |
| Gra | Pozycja katalogowa | Opis tytułu oferowanego przez wypożyczalnię. Jedna gra może mieć wiele egzemplarzy; sam opis nie jest przedmiotem wypożyczenia. |
| Katalog gier | Katalog | Zbiór opisów gier udostępniany do przeglądania klientom i gościom. |
| Klient | — | Osoba z aktywnym kontem klienta, uprawniona do rezerwowania i wypożyczania gier. |
| Konto klienta | Profil klienta | Zapis danych klienta i danych dostępu, powiązany z jego rezerwacjami i wypożyczeniami. |
| Opłata za opóźnienie | Opłata dodatkowa | Należność za zwrot po terminie zwrotu, obliczana według stawki i zasad określonych w cenniku. |
| Opłata za wypożyczenie | Opłata podstawowa | Należność za uzgodniony okres wypożyczenia, obliczana według stawki danej gry w cenniku. |
| Pozycja kontroli | — | Zapis liczby sztuk jednego rodzaju elementu przy wydaniu egzemplarza i przy jego zwrocie w ramach tego samego wypożyczenia. |
| Pracownik | Pracownik wypożyczalni | Użytkownik obsługujący katalog, egzemplarze, wypożyczenia, zwroty i rozliczenia w punkcie stacjonarnym. |
| Protokół rozbieżności | — | Dokument powiązany z wypożyczeniem, który wskazuje różnice między zawartością egzemplarza przy wydaniu i przy zwrocie. |
| Rezerwacja | — | Przypisanie klientowi wolnego egzemplarza wybranej gry do terminu odbioru. Kończy się wydaniem egzemplarza albo wygaśnięciem. |
| Rodzaj elementu gry | — | Pozycja w wykazie zawartości pudełka danego tytułu. Określa nazwę elementu, np. „czerwony pionek”, i liczbę sztuk w kompletnym zestawie. |
| Stan fizyczny egzemplarza | Stan egzemplarza | Ocena kompletności i uszkodzeń egzemplarza, zapisywana przez pracownika przy wydaniu i zwrocie. |
| Status egzemplarza | — | Bieżący stan operacyjny egzemplarza: dostępny, zarezerwowany, wypożyczony albo niedostępny. W danej chwili obowiązuje jedna wartość. |
| Termin odbioru rezerwacji | Termin ważności rezerwacji | Data i godzina, do której klient może odebrać zarezerwowany egzemplarz. Po jej przekroczeniu rezerwacja wygasa. |
| Termin zwrotu | Planowana data zwrotu | Data, do której klient ma oddać wypożyczony egzemplarz bez opłaty za opóźnienie. |
| Wypożyczenie | — | Zapis wydania konkretnego egzemplarza klientowi, obejmujący datę wydania, termin zwrotu i opłatę za wypożyczenie; po zwrocie także datę oddania. |
| Zestawienie wypożyczeń | — | Ranking tytułów według liczby wydań w wybranym okresie. Dla każdego tytułu podaje także liczbę wydań w poprzednim okresie oraz różnicę obu wartości. |
| Zwrot | Oddanie egzemplarza | Przyjęcie przez pracownika wypożyczonego egzemplarza, zapisanie daty i stanu fizycznego oraz ustalenie ewentualnej opłaty za opóźnienie. |


Model domenowy


Każda pozycja kontroli dotyczy jednego rodzaju elementu gry i jednego wypożyczenia. Protokół obejmuje te pozycje wypożyczenia, dla których liczby sztuk się różnią. Zestawienie wypożyczeń system wylicza z dat wydań, grupując egzemplarze według gry.

Reguły biznesowe
1. Katalog gier i zarządzanie egzemplarzami
• RB-01 (Rozdzielenie opisu gry od fizycznego egzemplarza): Przedmiotem rezerwacji, wydania oraz zwrotu jest wyłącznie konkretny fizyczny egzemplarz gry oznaczony unikalnym numerem, a nie ogólna pozycja katalogowa (opis gry).
• RB-02 (Powiązanie gry z egzemplarzami): Jedna gra w katalogu może posiadać wiele przypisanych egzemplarzy fizycznych lub nie posiadać żadnego (0..*), natomiast każdy egzemplarz jest przypisany do dokładnie jednej gry (1).
• RB-03 (Wyłączność statusu operacyjnego): Każdy egzemplarz gry w danej chwili posiada dokładnie jeden status operacyjny spośród wartości: dostępny, zarezerwowany, wypożyczony albo niedostępny.
• RB-04 (Wyliczanie dostępności gry): Dostępność gry nie jest ustawiana ręcznie – jest wartością wyliczaną na bieżąco jako liczba przypisanych do tej gry egzemplarzy posiadających status dostępny.
• RB-05 (Spójność operacji na egzemplarzu): Pojedynczy egzemplarz gry nie może być w tym samym czasie przypisany do więcej niż jednej aktywnej operacji (aktywnej rezerwacji albo trwającego wypożyczenia).
2. Użytkownicy, konta i uprawnienia
• RB-06 (Uprawnienia Gościa): Użytkownik niezalogowany (Gość) może jedynie przeglądać katalog gier wraz z ich aktualną dostępnością oraz zarejestrować konto klienta.
• RB-07 (Wymóg aktywnego konta klienta): Składanie rezerwacji oraz wypożyczanie gier wymaga posiadania aktywnego konta klienta zawierającego imię, nazwisko oraz adres e-mail.
• RB-08 (Izolacja danych klientów): Klient ma wgląd wyłącznie we własne rezerwacje, wypożyczenia, terminy zwrotu oraz naliczone opłaty.
• RB-09 (Uprawnienia operacyjne pracownika): Wyłącznie zalogowany pracownik wypożyczalni jest uprawniony do prowadzenia katalogu gier, zarządzania ewidencją egzemplarzy, aktualizacji stawek w cenniku oraz rejestrowania wydań, zwrotów i uregulowania należności.
3. Rezerwacje
• RB-10 (Warunek złożenia rezerwacji): Klient może zarezerwować wybraną grę tylko wtedy, gdy jej dostępność jest większa od zera (istnieje przynajmniej jeden egzemplarz o statusie dostępny).
• RB-11 (Blokada egzemplarza): Złożenie rezerwacji przypisuje klientowi konkretny wolny egzemplarz gry i zmienia status tego egzemplarza na zarezerwowany do wyznaczonego terminu odbioru.
• RB-12 (Sposoby zakończenia rezerwacji): Każda rezerwacja posiada określony termin odbioru (datę i godzinę) i kończy się wydaniem egzemplarza klientowi (przekształceniem w wypożyczenie) albo wygaśnięciem.
• RB-13 (Wygaśnięcie rezerwacji): Jeżeli klient nie odbierze egzemplarza przed upływem terminu odbioru rezerwacji, rezerwacja automatycznie wygasa, a przypisany do niej egzemplarz odzyskuje status dostępny.
4. Wypożyczenia i zwroty
• RB-14 (Stacjonarny charakter obiegu): Fizyczne wydanie egzemplarza klientowi oraz przyjęcie jego zwrotu odbywają się wyłącznie na miejscu w placówce stacjonarnej i są rejestrowane przez pracownika.
• RB-15 (Podstawa wypożyczenia): Wypożyczenie może wynikać z realizacji wcześniejszej rezerwacji (0..1) lub zostać zarejestrowane bezpośrednio w placówce dla wolnego egzemplarza bez uprzedniej rezerwacji.
• RB-16 (Rejestracja wydania egzemplarza): Przy wydaniu egzemplarza pracownik odnotowuje datę wydania, wyznacza termin zwrotu oraz zapisuje stan fizyczny egzemplarza, a system zmienia status egzemplarza na wypożyczony.
• RB-17 (Rejestracja zwrotu i weryfikacja stanu): Przy zwrocie pracownik rejestruje faktyczną datę oddania oraz ponownie ocenia i zapisuje stan fizyczny egzemplarza (kompletność i ewentualne uszkodzenia).
• RB-18 (Zmiana statusu po zwrocie): Po przyjęciu zwrotu egzemplarz otrzymuje status dostępny (gdy jego stan fizyczny pozwala na dalsze wypożyczanie) lub niedostępny (gdy stwierdzono braki lub uszkodzenia wykluczające wydanie kolejnym klientom).
5. Cennik, opłaty i rozliczenia
• RB-19 (Ustalanie cennika): Zasady naliczania należności oraz stawki za wypożyczenie i opóźniony zwrot są określane przez właściciela wypożyczalni i wprowadzane do systemu przez pracownika.
• RB-20 (Obliczanie opłaty za wypożyczenie): Każde wypożyczenie obejmuje obowiązkową opłatę podstawową za uzgodniony okres najmu, obliczaną automatycznie na podstawie stawki przypisanej do danej gry w cenniku.
• RB-21 (Obliczanie opłaty za opóźnienie): Jeżeli faktyczna data zwrotu egzemplarza przekracza wyznaczony termin zwrotu, przy rejestracji zwrotu system nalicza dodatkową opłatę za opóźnienie zgodnie ze stawką określoną w cenniku.
• RB-22 (Rozliczenia bez płatności online): System nie realizuje płatności internetowych – przyjęcie należności odbywa się w punkcie stacjonarnym, a pracownik rejestruje w systemie kwotę oraz fakt uregulowania opłaty.
6. Kontrola kompletności egzemplarza
RB-23  Pracownik ustala dla gry wykaz rodzajów elementów i ich liczebność w kompletnym pudełku. Przy wydaniu system utrwala wykaz obowiązujący dla tego wypożyczenia. Dla każdego rodzaju pracownik wpisuje rzeczywistą liczbę sztuk, także zero.
RB-24  Przy zwrocie pracownik wpisuje liczbę sztuk każdego rodzaju z wykazu wydania. System wymaga liczb całkowitych nieujemnych. Puste pole oznacza brak pomiaru i wymaga uzupełnienia przed zakończeniem kontroli.
RB-25  System odejmuje liczbę sztuk przy wydaniu od liczby przy zwrocie. Jeśli co najmniej jedna różnica jest niezerowa, sporządza jeden protokół dla wypożyczenia. Zapisuje numer egzemplarza, datę zwrotu, nazwy elementów i obie liczby dla każdej rozbieżności. Przy zgodności wszystkich pozycji kończy kontrolę bez protokołu.
RB-26  Pracownik ocenia przydatność egzemplarza na podstawie jego aktualnej kompletności i uszkodzeń zgodnie z RB-18. Sama rozbieżność nie powoduje naliczenia opłaty. Wypożyczenia rozpoczęte przed uruchomieniem kontroli pracownik zamyka zgodnie z RB-17 i RB-18, bez porównania liczebności.
7. Statystyki wypożyczeń
RB-27  Pracownik wybiera zakres zakończonych dni kalendarzowych. System uwzględnia obie daty graniczne i liczy każde zarejestrowane wydanie egzemplarza dokładnie raz, według daty wydania. Rezerwacja wpływa na wynik dopiero po wydaniu egzemplarza.
RB-28  System sumuje wydania wszystkich egzemplarzy danego tytułu, uwzględnia tytuły z zerowym wynikiem i sortuje je malejąco według liczby wydań. Przy remisie stosuje kolejność alfabetyczną.
RB-29  Za okres porównawczy system przyjmuje tyle samo dni kalendarzowych bezpośrednio przed wybranym okresem. Od wyniku bieżącego odejmuje wynik porównawczy. Zestawienie udostępnia zalogowanemu pracownikowi i pokazuje wyłącznie dane zbiorcze dotyczące gier.