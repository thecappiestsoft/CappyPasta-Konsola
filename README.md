# CappyPasta – Konsola

🌐 **Opis, zrzuty ekranu i wskazówki dla nauczycieli:** [CappyPasta – Konsola na CappySoft.pl](https://cappysoft.pl/2026/12/28/cappypasta-konsola/)

Kurs wiersza poleceń w 30 zgłoszeniach. Kapi od wczoraj zarządza serwerownią i potrzebuje pomocy: zgubiła raport, dysk jest pełny, a drukarka coś knuje. Każda lekcja ma wersję dla **Linuxa (bash)** i **Windows (cmd)**. Ukończona zapala światło w kolejnym pokoju jednego z dwóch budynków: **Podstawy** (lekcje 1–15) i **Administracja** (16–30).

**Aplikacja:** https://app.cappysoft.pl/CappyPasta-Konsola/

Otwórz `index.html` albo jeden plik `dist/CappyPasta-Konsola.html`. Nie trzeba niczego instalować ani zakładać konta. Kurs działa bez internetu, po polsku i po angielsku, na komputerze i na telefonie. Prawdziwych plików nie dotyka.

## Lekcje

| Nr | Zgłoszenie | Linux | Windows |
| --- | --- | --- | --- |
| 1 | Gdzie ja jestem? | `pwd`, `ls`, `cd` | `cd`, `dir` |
| 2 | Zgubiłam raport | ścieżki, `..`, `~` | ścieżki, `..`, `C:\` |
| 3 | Zrób mi porządek | `mkdir`, `mv`, `cp`, `touch` | `mkdir`, `move`, `copy`, `type nul >` |
| 4 | Co jest w środku? | `cat`, `less`, `head`, `tail` | `type`, `more` |
| 5 | Usunęłam nie to | `rm`, `rmdir` | `del`, `rmdir` |
| 6 | Wszystkie zdjęcia z wakacji | `*`, `?`, `find` | `*`, `?`, `dir /s` |
| 7 | Szukam słowa w logach | `grep` | `find`, `findstr` |
| 8 | Zapisz to do pliku | `>`, `>>`, potok, `sort`, `wc` | `>`, `>>`, potok, `sort` |
| 9 | Dysk pełny! | `df`, `du` | `dir /s`, `fsutil` |
| 10 | Czy serwer żyje? | `ping`, `ip a`, `hostname` | `ping`, `ipconfig`, `hostname` |
| 11 | Kto tu wszedł? | `whoami`, `chmod`, `chown` | `whoami`, `attrib` |
| 12 | Co tak spowalnia? | `ps`, `top`, `kill` | `tasklist`, `taskkill` |
| 13 | Robię to samo 100 razy | skrypt bash | plik `.bat` |
| 14 | Zmienne środowiskowe | `export`, `$PATH` | `set`, `%PATH%` |
| 15 | Egzamin Kapi | losowo zepsuty serwer | losowo zepsuty serwer |
| 16 | Skąd wziąć pomoc | `man`, `--help`, `history` | `/?`, `help`, `doskey /history` |
| 17 | Edytor w terminalu | `nano` | `notepad` |
| 18 | Sortowanie i liczenie | `sort`, `uniq`, `cut` | `sort`, `find /c` |
| 19 | Zamiana tekstu w plikach / Tekst na kawałki | `sed`, `tee` | `for /f` |
| 20 | Kto tu rządzi | `sudo`, `id`, `groups` | `whoami`, `net user`, `net localgroup` |
| 21 | Usługa nie wstaje | `systemctl`, `journalctl` | `sc`, `net start` |
| 22 | Otwarte porty | `ss`, `kill`, `curl` | `netstat -ano`, `taskkill`, `curl` |
| 23 | Nazwy i droga w sieci | `nslookup`, `traceroute` | `nslookup`, `tracert` |
| 24 | Skrypt, który decyduje | `read`, `if` | `set /p`, `if`, `goto` |
| 25 | Pakowanie i kopia zapasowa | `tar`, `gzip` | `robocopy`, `tar` |
| 26 | Co się zmieniło? | `diff` | `fc`, `robocopy /l` |
| 27 | Skróty i dowiązania | `ln -s`, `alias` | `mklink`, `doskey` |
| 28 | Nowa osoba w zespole | `useradd`, `passwd`, `usermod` | `net user`, `net localgroup`, `icacls` |
| 29 | Zadanie na trzecią w nocy | `crontab` | `schtasks` |
| 30 | Wielki egzamin | sześć losowych usterek naraz | sześć losowych usterek naraz |

## Na lekcji

- **Stałe adresy:** `#linux/7` otwiera od razu lekcję 7 w Linuxie, `#windows/7` w Windows, a `#linux/0` piaskownicę. Adres można wkleić do dziennika.
- **Sprawdzanie:** liczy się stan plików, a nie konkretne polecenie, więc każde działające rozwiązanie jest dobre.
- **Podpowiedzi** mają trzy stopnie: pytanie, nazwa komendy, gotowe polecenie.
- **Cofnij czas** wraca do 50 kroków wstecz, także po katastrofie.
- Wybór w lekcji 5 zmienia lekcję 7, a w Linuxie wybór w lekcji 11 zmienia lekcję 13.
- **Ściąga** zestawia komendy obu systemów, a **Notatki** zbierają to, co już było. Obie strony można wydrukować albo zapisać jako PDF.

Postęp zostaje w tej przeglądarce i nigdzie nie jest wysyłany. Na wspólnym komputerze kolejna osoba zobaczy wynik poprzedniej.

## Testy

```
node tools/lekcje.js          każda lekcja, oba systemy, oba języki, wszystkie rozwiązania wzorcowe
node tools/test.js            komendy, flagi i cofanie
node tools/bundle.js          jeden plik w dist/
node tools/przegladarka.js    30 lekcji w obu ścieżkach wpisanych w Chrome, telefon, kontrast, powiększenie do 400%, fokus, druk
```

Każda lekcja ma co najmniej dwa różne rozwiązania w teście. Nie sprawdzono kursu na prawdziwych telefonach, w Firefoksie, Safari ani z czytnikiem ekranu. Zgodność komend z prawdziwymi systemami i jej granice opisuje README projektu CappyTerminal.

## Budowa

Zwykłe pliki HTML, CSS i JavaScript, bez zależności. Własne pliki kursu to `index.html`, `src/js/app.js` i `src/css/app.css`. Reszta `src/js` i `src/css` to kopia silnika z [CappyTerminal](https://github.com/thecappiestsoft/CappyTerminal): zmieniaj ją tam i przenoś skryptem `tools/synchronizuj.js`.

## Program na Windows, macOS i Linux

Gotowe wersje, które działają bez internetu i przeglądarki, są w [wydaniach](https://github.com/thecappiestsoft/CappyPasta-Konsola/releases/latest). Nie mają płatnego podpisu, więc przy pierwszym uruchomieniu system pokaże ostrzeżenie.

Buduje je GitHub Actions z folderu [`desktop/`](desktop): podnieś wersję w `desktop/package.json`, scal zmianę i dodaj tag z tym samym numerem, np. `v1.0.1`. Paczki trafią do szkicu wydania.

## Licencja

MIT, © 2026 [CappySoft.pl](https://cappysoft.pl). Czcionka Roboto ma własną licencję w folderze `fonts`.

Windows jest znakiem towarowym firmy Microsoft, a Linux Linusa Torvaldsa. Projekt nie jest z nimi związany i nie zawiera ich kodu.
