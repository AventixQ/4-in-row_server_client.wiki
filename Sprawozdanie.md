# Jagoda Janowska 151798
## Sprawozdanie SK2

### Gra 4 w rzędzie

#### 1. Opis projektu (0.5 strony)

Projekt opiera się na tworzeniu klienta i serwera do gry 4 w rzędzie. Gra odbywa się na pionowej planszy 6x7. Gracze za pomocą odpowiednio przydzielanych pionków rozgrywają między sobą rozgrywkę wkładając w odpowiednie kolumny pionki. Te lądują na samym dole planszy. Jeżeli któryś z graczy ułoży cztery pionki w rzędzie, kolumnie lub diagonalnie to wygrywa rozgrywkę i rozłącza się. W przypadku gry plansza zostanie zapełniona, a żaden gracz nie wygra, następuje remis.

W skład projektu wchodzi architektura klient – server stworzona przy użycia języka C++. Serwer jak i client składają się z dwóch plików: server_game.cpp oraz server_game.h, a także client_game.cpp oraz client_game.h. Serwer wykorzystuje wielowątkowość aby tworzyć wiele równoległych rozgrywek między parami graczy. Serwer przesyła między graczami ich ruchy sprawdzając przy tym ich poprawność. Między serwerem, a klientem przechodzą takie komunikaty jak: `BOARD[kolumna]` dla ruchu gracza, przy tym pierwszy ruch dla pustej planszy brzmi `BOARD9`. Komunikat `WAIT` przesłany do klienta informuję o tym, że gracz w tej turze oczekuje na ruch przeciwnika. Komunikat `END` świadczy o tym, że jeden z graczy wygrał bądź zremisował z przeciwnikiem i nie zostanie już wykonany przez nikogo żaden ruch, a server ma zakończyć wątek. Klient po podaniu kolumny może otrzymać od serwera komunikat `ERROR`. W takiej sytuacji klient wchodzi w pętle z której wyjdzie jedynie poprzez podanie odpowiedniego ruchu. Jak tylko gracz zrealizuje ruch i serwer na niego zezwoli, zostaje wysłany do niego komunikat `PLAYED`, który informuje gracza, że jego ruch został poprawnie wykonany.

#### 2. Opis komunikacji pomiędzy serwerem i klientem

Poniżej przedstawiona została komunikacja klientów i serwera dla jednej rozgrywki. Możliwych jest wiele równoległych rozgrywek, takich jak przedstawione poniżej:

| Np | KLIENT | SERVER |
|----|--------|--------|
| 1  |        | Serwer zostaje uruchomiony i nasłuchuje graczy |
| 2  | Gracz 1 łączy się z serwerem. |        |
| 3  |        | Serwer wysyła komunikat do pierwszego gracza informujący o poprawnym połączeniu i oczekiwaniu na drugiego gracza. Przekazuje graczowi jego pionek. |
| 4  | Gracz 2 łączy się z serwerem. |        |
| 5  |        | Serwer paruje dwóch wolnych graczy i wita gracza 2, przekazując mu pionek oraz rozpoczyna rozgrywkę dla gracza 2 za pomocą komunikatu BOARD9, równocześnie wysyłając komunikat `WAIT` dla gracza 1. |
| 6  | Gracz 2 wybiera numer kolumny N, w której planuje wykonać ruch. Następnie wysyła go do serwera w formacie `BOARD[N-1]`. Gracz 1 czeka na ruch gracza 2. |        |
| 7  |        | Serwer weryfikuje kolumnę wprowadzoną przez gracza 2. |
| 7a |        | Jeżeli kolumna jest poprawna, wykonuje ruch i przesyła ten ruch do przeciwnika (gracz 1), a także komunikat `PLAYED` do gracza 2. Następuje przejście do punktu 9. |
| 7b |        | Jeżeli kolumna jest niepoprawna, serwer przesyła do gracza 2 komunikat `ERROR`. Następuje przejście do punktu 8. |
| 8  | `ERROR`: Gracz wykonał niepoprawny ruch. Otrzymuje komunikat `ERROR`. Tak długo jak serwer wysyła ten komunikat, gracz podaje w nieskończonej pętli nowe wartości kolumny N i wysyła komunikat `BOARD[N-1]`. |        |
| 9  | Poprawna kolumna N: gracz otrzymuje komunikat `PLAYED` informujący o wykonaniu ruchu i wychodzący z pętli `ERROR` (o ile do niej wszedł). Następnie otrzymuje komunikat `WAIT`, który świadczy o tym, że gracz oczekuje na ruch przeciwnika. |        |
| 10 | Sprawdza, czy ruch przeciwnika zakończył w jakiś sposób grę. JEŻELI ZAKOŃCZYŁ: wypisuje zwycięstwo. Następuje przejście do punktu 12. |        |
| 11 |        | Serwer otrzymuje od gracza 2 komunikat: |
| 11a|        | Jeżeli rozgrywka się NIE skończyła, serwer zamienia graczy miejscami. Graczem grającym w grę jest teraz gracz 1, a graczem oczekującym zostaje gracz 2. Gra ponownie przechodzi do punktu 6., wysyłając do gracza 1 ruch gracza 2, a do gracza 2 komunikat `WAIT`. |
| 11b|        | Jeżeli serwer otrzyma komunikat `END`, zamyka działanie wątku. |
| 12 | Przy zwycięstwie/remisie/przegranej zamykane jest gniazdo klienta. Klient kończy swoje działanie. |        |


#### 3. Podsumowanie (0.5-1 strona)

Gra została zaimplementowana w języku C++ zapewniając wielowątkowość serwera. W kliencie oraz serwerze są zastosowana została klasa ConnectFourGame. Każda z klas zawiera strukturę Player oraz zmienne i metody prywatne. Klasa `ConnectFourGame` dla serwera w strukturze Player zawiera dodatkowo socket klienta, nadany mu numer, informację czy posiada obecnie ruch oraz numer serwera.
Każda z gier wykorzystuje przy rozpoczęciu metody: `ConnectFourGame`, tworzącą tablicę do gry oraz `displayBoard()` wyświetlającą obecny stan gry.

Serwer rozpoczyna swoje działanie od utworzenia tablic graczy i gier, a także gniazda serwera. Bindujemy gniazdo, a następnie rozpoczynamy nasłuchiwanie graczy – klientów. W pętli akceptujemy sockety klientów wysyłając im równolegle informacje o ich numerze i pionku. Jak tylko zbierze się dwóch graczy zostaje utworzony nowy wątek dla ich gry wywołując funkcję `handleClient` wraz z socketem `player[playerNumber - 1]`, `socketem player[playerNumber]` oraz grą `game[(playerNumber-1)/2]`. Funkcja `handleClient()` odpowiada za komunikację z gniazdami klientów `player1` i `player2`. Komunikacja odbywa się w sposób przedstawiony w tabeli powyżej, poprzez wymianę komunikatów `BOARD[kolumna]` (przesyła i otrzymuje), `BOARD9` (przesyła), `WAIT` (przesyła), `PLAYED` (przesyła), `ERROR` (przesyła), `END` (otrzymuje), przełączając po każdym poprawnym ruchu użytkowników.

Server do walidacji ruchów wykorzystuje dwie metody: `isValidMove()` sprawdza czy ruch jest możliwy do wykonania  - w przypadku niemożliwości wykonania ruchu lub zapełnienia kolumny wyświetla odpowiedni komunikat - następnie zwraca informację do `makeMove()`, które wysyła fałsz w przypadku błędu lub też wykonuje podany ruch jeżeli `isValidMove()` zwrócił true. 

Kod klienta posiada funcję wyświetlania tablicy, a także weryfikowanie zwycięzcy. Do tego drugiego stosuje metody `checkForRow()` dla sprawdzania wierszy, `checkForColumn()` dla sprawdzania kolumn i `checkForDiagonal()` dla pionków ustawionych po skosie. Wszystkie te metody są wykorzystywane przez `checkForWin()`, które sprawdza czy którykolwiek z tych warunków jest spełniony. Weryfikacja gracza jako zwycięzcy nie jest bezpośrednio przekazywana do serwera. Gracz nie przekazuje komunikatu na zasadzie „WIN”, a jedynie przekazuje wygrywający ruch. To po stronie przegrywającego gracza stoi obowiązek poinformowania serwera o tym, że przegrał i gra się zakończyła. Używa do tego komunikatu `END`.

Działanie klienta rozpoczyna się od stworzenia gniazda i połączenia z serwerem. Całe działanie klienta obsługuje funkcja `connectToServer()`. Otrzymuje on od serwera podstawowe informacje na temat nazwy i pionka gracza i jeżeli gracz połączył się jako pierwszy, to wiadomość oczekiwania na drugiego gracza. Jeżeli gracz połączył się do serwera jako drugi, to otrzymuje on planszę do gry i prośbę o wykonanie ruchu. Wszelkie ruchy klienta, tak jak w przypadku serwera odbywają się za pomocą przesyłki komunikatów `BOARD[kolumna]` (przesyła i otrzymuje), `BOARD9` (otrzymuje), `WAIT` (otrzymuje), `PLAYED` (otrzymuje), `ERROR` (otrzymuje), `END` (przesyła). Dokładne działanie, tak jak w przypadku serwera, zostało przedstawione w tabeli powyżej. Po zakończeniu gry zamykane jest gniazdo gracza.

Podstawowym problemem z jakim się spotkałam w czasie tworzenia gry, były problemy z walidacją. Początkowo stworzyłam walidację po stronie klienta (folder na githubie client_validation), co musiałam przeredagować na walidację po stronie serwera. Stąd ruchy są sprawdzane przez serwer, ale spora część innych rzeczy pozostała po stronie klienta.
Drugim problemem było łączenie w pary klientów i tworzenie ich wątków. Miałam do tego bardzo dużo podejść, przez większość czasu gniazda mieszały mi się ze sobą i powodowały m.in. fakt, że jeden gracz należy do dwóch gier równolegle. Ostatecznie rozwiązałam problem, udało się to wykonać za pomocą dwóch tablic – tablicy `gier[N]` i `graczy[N*2]`. Powinnam w tej sytuacji skorzystać z vektorów, które zapewniłyby mi większą elastyczność w ilości tworzonych gier.

