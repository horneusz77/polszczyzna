# Polszczyzna

Polszczyzna pomaga pisać i redagować polskie teksty w Codexie. Przydaje się, gdy chcesz wygładzić zdanie, zachować głos autora albo sprawdzić, czy po redakcji przekład nadal mówi to samo co oryginał.

## Przykład

> **Polecenie**
>
> $polszczyzna Zredaguj zdanie. Zwróć tylko tekst.
> „Na chwilę obecną możemy dokonać sprawdzenia wyłącznie pierwszych dwóch rozdziałów.”
>
> **Przykładowy wynik**
>
> Na razie możemy sprawdzić tylko pierwsze dwa rozdziały.

Krótsze zdanie zachowuje ograniczenie do dwóch rozdziałów. Słowo „możemy” ma tu znaczenie. „Sprawdzimy” byłoby już obietnicą.

## Instalacja w Codexie

Wpisz w rozmowie z Codexem:

```text
$skill-installer Zainstaluj skill z https://github.com/horneusz77/polszczyzna/tree/main/polszczyzna
```

Możesz też pobrać repozytorium jako ZIP i je rozpakować. Skopiuj wewnętrzny folder `polszczyzna` zawierający `SKILL.md` do katalogu `skills` w `CODEX_HOME` (domyślnie `~/.codex/skills/`). Po skopiowaniu plik powinien być dostępny pod ścieżką `~/.codex/skills/polszczyzna/SKILL.md`, jeśli używasz domyślnej konfiguracji. W nowej rozmowie wywołaj `$polszczyzna`.

## Jak zlecić pracę

| Co chcesz zrobić | Przykładowe polecenie |
|---|---|
| Uzyskać uwagi i samodzielnie wybrać zmiany | `$polszczyzna Oceń ten akapit. Wskaż błędy i osobno zaproponuj poprawki stylistyczne.` |
| Dostać tekst po redakcji | `$polszczyzna Zredaguj ten list. Zachowaj mój swobodny ton i krótko uzasadnij istotne zmiany.` |
| Wkleić wynik bez komentarzy | `$polszczyzna Popraw interpunkcję w poniższym tekście. Zwróć tylko tekst.` |
| Sprawdzić przekład z oryginałem | `$polszczyzna Porównaj polski przekład z załączonym oryginałem. Sprawdź, kto wykonuje czynność i jak pewny jest autor swojego wniosku.` |

Wersja 1.0.15 dba o polszczyznę każdej odpowiedzi po polsku, także w zwykłej rozmowie, oraz prowadzi zlecone pisanie, korektę, redakcję, przegląd językowy i ocenę polszczyzny przekładu. Szczegóły dla przekładu oraz dla napisów, JSON i publikacji leżą w osobnych plikach, wczytywanych tylko przy takim zadaniu. Reguły redakcji obejmują ochronę cytatów, nazw, kodu i znaczników czasu w napisach. Przy spornej kwestii językowej wskazują, jak dobrać źródło i jak sformułować zapytanie bez ujawniania prywatnego tekstu.

## Licencja i autorzy

Polszczyzna jest dostępna na [licencji MIT](LICENSE). Opis wkładu poszczególnych projektów znajdziesz w [nocie o pochodzeniu](polszczyzna/references/pochodzenie.md), a informacje licencyjne o wykorzystanych materiałach w [THIRD_PARTY_NOTICES.txt](polszczyzna/THIRD_PARTY_NOTICES.txt).
