# JARVIS Android — lokalny prototyp

To jest projekt źródłowy natywnej aplikacji Android (Kotlin + Jetpack Compose). Nie zawiera płatnego API ani własnego serwera. Rozmowa odbywa się na urządzeniu przez Google LiteRT-LM.

## Ważne ograniczenia tej wersji

- To prototyp MVP: czat lokalny, zapis historii na urządzeniu, wejście głosowe przez mechanizm rozpoznawania mowy Androida i odczytywanie odpowiedzi przez Android TTS.
- Rozpoznawanie mowy może zależeć od usług Google/ustawień Androida i nie gwarantuje pracy offline na każdym telefonie.
- W tej wersji nie ma jeszcze zintegrowanego lokalnego generatora obrazów ani wyszukiwarki internetowej. Nie udajemy, że te funkcje już działają.
- Model `.litertlm` trzeba pobrać osobno i wskazać w aplikacji. Model może zajmować od setek MB do kilku GB. Upewnij się, że jego format jest zgodny z LiteRT-LM.
- Aplikacja używa GPU backendu. Jeśli telefon/sterownik nie obsłuży go, trzeba zmienić `Backend.GPU()` na `Backend.CPU()` w `MainActivity.kt`.

## Budowanie APK bez komputera

1. Na telefonie otwórz https://github.com i utwórz darmowe konto oraz nowe repozytorium o nazwie `JARVIS-Android`.
2. Rozpakuj ZIP na telefonie (np. aplikacją Files). Wgraj zawartość folderu `JARVIS-Android` do repozytorium przez stronę GitHub — najlepiej użyć opcji Add file / Upload files.
3. Po zapisaniu plików otwórz zakładkę **Actions** w repozytorium.
4. Wybierz workflow **Build JARVIS APK**, kliknij **Run workflow**.
5. Po zakończeniu zadania otwórz jego wynik i pobierz artefakt `JARVIS-debug-apk`.
6. Rozpakuj pobrany artefakt i zainstaluj `app-debug.apk`. Android może poprosić o zezwolenie na instalację z tej przeglądarki/menedżera plików.

GitHub Actions służy wyłącznie do kompilacji APK. Aplikacja nie jest tam hostowana i po instalacji nie potrzebuje GitHuba.

## Model

Aplikacja otwiera selektor plików i kopiuje wskazany plik `.litertlm` do prywatnego katalogu aplikacji. Modele i przykłady można znaleźć w kolekcji LiteRT Community: https://huggingface.co/litert-community

## Prywatność

Historia rozmów jest przechowywana w SharedPreferences aplikacji na urządzeniu. Usunięcie danych aplikacji usuwa tę historię i skopiowany model.
