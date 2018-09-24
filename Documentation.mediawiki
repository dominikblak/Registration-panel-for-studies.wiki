## I Wymagania
1.Stworzenie serwisu internetowego umożliwiającego  rejestrację kandydatom  na studia.
2.Stworzenie serwisu opartego na języku PHP.
3.Serwis internetowy będzie zawierał bazę informacji o możliwych kierunkach studiów.
4.Serwis będzie zawierał galerię zdjęć uczelni.
5.Serwis będzie zawierał informacje kontaktowe uczelni.
6.Serwis będzie zawierał informacje na temat historii i funkcjonowania uczelni.
7.W serwisie będzie możliwa będzie rejestracja na studia I, II stopnia oraz studia podyplomowe wraz z wyborem poszczególnych kierunków.
8. Kandydat będzie miał możliwość utworzenia konta studenckiego z informacją o kierunku wybranym podczas rejestracji.
9.Serwis będzie zawierał Panel Back Office dla administratora serwisu.
10. Serwis będzie zawierał formularz rejestracyjny na którym kandydat aby móc się poprawnie zarejestrować, będzie musiał podać dane adresowe oraz osobwe, informacje o przebytej edukacji.
11.Poprawna rejestracja dokona się tylko w przypadku poprawnie wszystkich wpisanych danych  poprzez walidację.
12.Formularz rejestracyjny będzie zabezpieczony filtrem antyspamowym.
13. Formularz rejestracyjny będzie zabezpieczony przed  "SQL injection".
14.Podczas trwania aktywnej sesji konta studenta nie będzie możliwa rejestracja na studia.
15. Użytkownik nie będzie mógł dokonać dokonać  ponownej rejestracji na utworzone wcześniej konto.
16.Administrator systemu będzie miał możliwość  przeglądania  osób zarejestrowanych z wszelkimi informacjami podanymi podczas rejestracji na studia z podziałem na  stopień studiów.
17.Administrator systemu będzie miał możliwość usuwania osób z listy kandydatów.
18. Podczas aktywnej sesji konta  administratora nie będzie możliwa rejestracja na studia.
19. Serwis będzie responsywny na urządzenia mobilne, oraz mniejsze monitory.
20. Serwis będzie posiadał przejrzysty i nie rozpraszający layout.

## II. Założenia
1.Serwis zostanie stworzony w języku PHP w wersji nie niższej niż 5.5.
2. Z serwis będzie łączył się z bazą MySQL.
3. Serwis będzie korzystał z frameworku Bootstrap w celu zapewnienia responsywności
4. Do zabezpieczenia przed spamem zostanie wykorzystane narzędzie ReCaptcha.
5. W sekcji kontaktowej zostanie wykorzystane API od Google Maps.
6.Formularz rejestracji będzie zawierał mechanizm walidacji w języku PHP.
7. W formularzu  zostanie użyta sanityzacja kodu w celu zabezpieczenia przed "SQL injection".
8. W formularzu rejestracyjnym zostanie wykorzystany mechanizm warunkowy PHP  umożliwiający rejestrację podczas aktywnej sesji konta studenta lub konta administratora.
 9. Serwis będzie wysyłał oraz pobierał  dane z bazy MySQL do konta studenta  za pomocą konstruktora "MySQLi" 
10. Serwis będzie wysyłał oraz pobierał  dane z bazy MySQL do konta administratora.  za pomocą konstruktora “ PDO_MySQL.”
11. W celu zapewnienia optymalnego interfejsu graficznego wykorzystane zostaną arkusze CSS.
12.Dane z formularza będą wysłane do bazy metodą POST.
13. Za pomocą mechanizmu try&cach w przypadku błędnego połączenia z bazą wyświetlony zostanie komunikat o błędzie oraz z możliwością w kodzie dla developera wyświetlenia informacji deweloperskiej.

## III. Architektura
1.Serwis został stworzony w technologii PHP Wersja: 5.6.30
2.Serwis opiera się na frameworku Boostrap wersja 3.3.7.
3.Baza danych serwisu to MySQL Ver 15.1 Distrib 10.1.21-MariaDB, for Win32 (AMD64).
4. Graficzny opis systemu logowania:
![img]https://i.imgur.com/USTw2TX.jpg[/img]!

## IV. Implementacja
1.Posiadając konto hostingowe  lub lokalne wraz z dostęp do bazy danych importujemy plik do  bazy studies.sql z katalogu sql.
2.Dane z katalogu src przenosimy do na serwer hostingowy lub  lokalny.
3.Zmodyfikować dostęp do bazy w pliku connect php w przypadku serwera na koncie hostingowym. Połączenie w pliku skonfigurowane jest  dla lokalnego serwera XAMPP
$host="localhost";
$db_user="root";
$db_password="";
$db_name="studies";
4.Przykładowe gotowe konto studenta:(panel studenta)
login: adam@wp.pl
hasło: qwerty123

5.Konto admina (panel backoffice)
login: admin
hasło: qwerty123