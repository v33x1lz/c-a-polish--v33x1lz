# c-a-polish--v33x1lz
polish translation of c:a
Polskie tłumaczenie (Open Source) – v1.0

Fanowskie tłumaczenie udostępnione na zasadach open source. Możesz z niego swobodnie korzystać, zgłaszać błędy, proponować poprawki oraz rozwijać je dalej (zgodnie z licencją projektu, np. MIT).

Uwaga: Ponieważ oficjalna struktura folderów i nazwa pliku językowego zależą od konkretnej gry/aplikacji, w miejscach oznaczonych jako [...] uzupełnij właściwe nazwy przed wrzuceniem pliku na GitHuba.

Jak pobrać tłumaczenie z GitHuba?

Przejdź do zakładki Releases (po prawej stronie strony repozytorium) i pobierz najnowszą paczkę v1.0 (np. tlumaczenie-pl-v1.0.zip), albo wejdź bezpośrednio w plik tłumaczenia (np. [PL.json]) i kliknij Download raw file (lub Raw, a następnie zapisz stronę jako plik).

Jeśli pobrałeś archiwum .zip, wypakuj je w wygodnym miejscu (np. na Pulpicie).

Instalacja na Windows

Otwórz folder instalacyjny gry/programu:

Typowe ścieżki (np. poza Steam):

C:\[Nazwa_Folderu_Gry]\

C:\Program Files\[Nazwa_Folderu_Gry]\

C:\Program Files (x86)\[Nazwa_Folderu_Gry]\

Przejdź do podfolderu odpowiedzialnego za języki lub dane gry (jeśli taki istnieje), np.:

[Folder_Gry]\[Folder_Jezykow_Lub_Danych]\ (np. Data\Lang\, Localization\, mods\ itp.).

Skopiuj pobrany plik tłumaczenia (np. [PL.json]) do wskazanego folderu.

Jeśli w folderze znajduje się już plik o tej samej nazwie, zrób jego kopię zapasową (np. kopia_[PL.json]) i nadpisz go nowym plikiem.

Uruchom grę/program i w ustawieniach wybierz Polski (lub włącz tłumaczenie zgodnie z mechaniką projektu).

Instalacja na Linux

Na Linuksie lokalizacja plików zależy od tego, czy uruchamiasz aplikację natywnie, czy przez warstwę zgodności (np. Wine / Proton).

Wariant A: Wersja natywna na Linuksie

Znajdź folder, w którym wypakowałeś lub zainstalowałeś aplikację (często w katalogu domowym ~/ lub w wybranym przez Ciebie folderze).

Wejdź do folderu z językami/danymi:

~/[Sciezka_Do_Gry]/[Folder_Jezykow_Lub_Danych]/

Skopiuj plik [PL.json] do tego katalogu (możesz to zrobić w menedżerze plików lub w terminalu):

cp ~/Pobrane/[PL.json] ~/[Sciezka_Do_Gry]/[Folder_Jezykow_Lub_Danych]/


Wariant B: Wersja uruchamiana przez Wine / Proton (poza Steam)

Otwórz swój prefiks Wine/Proton (domyślnie często w ~/.wine/drive_c/...).

Przejdź do folderu gry wewnątrz dysku C: (np. ~/.wine/drive_c/[Nazwa_Folderu_Gry]/[Folder_Jezykow_Lub_Danych]/) i wrzuć tam plik [PL.json].

Pełna wersja na Steam (Windows oraz Steam Deck / Linux)

1. Szybkie otwarcie folderu gry przez klienta Steam

Otwórz Steam i wejdź w Bibliotekę.

Kliknij prawym przyciskiem myszy na grę.

Wybierz Zarządzaj -> Przeglądaj pliki lokalne.

Otworzy się bezpośrednio główny folder gry na Twoim dysku.

Wejdź w odpowiedni podfolder (np. [Folder_Jezykow_Lub_Danych]) i wklej tam plik [PL.json].

2. Typowe ścieżki Steam na dysku (jeśli szukasz ręcznie)

Windows:
C:\Program Files (x86)\Steam\steamapps\common\[Nazwa_Folderu_Gry_Na_Steam]\[Folder_Jezykow_Lub_Danych]
(lub na innym dysku, np. D:\SteamLibrary\steamapps\common\[Nazwa_Folderu_Gry_Na_Steam]\...)

Linux / Steam Deck:
~/.local/share/Steam/steamapps/common/[Nazwa_Folderu_Gry_Na_Steam]/[Folder_Jezykow_Lub_Danych]

Ważne po aktualizacjach na Steam: Aktualizacje gry mogą nadpisać zmodyfikowane lub dodane pliki w folderze gry. Jeśli po aktualizacji tłumaczenie zniknie lub przestanie działać, powtórz kopiowanie pliku [PL.json].

Jak zgłosić błąd lub pomóc w tłumaczeniu?

Znalazłeś literówkę, zły kontekst albo ucięty tekst? Otwórz nowe zgłoszenie w zakładce Issues na GitHubie (dołącz screena z gry oraz informację, jakiego tekstu dotyczy błąd).

Chcesz poprawić coś samodzielnie? Zrób Fork repozytorium, wprowadź zmiany i wyślij Pull Request.
