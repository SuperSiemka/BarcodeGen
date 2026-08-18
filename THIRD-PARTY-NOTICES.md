# Ewidencja bibliotek zewnętrznych (Third-Party Notices)

BarcodeGen korzysta z wymienionych niżej bibliotek open source. Każda z nich pozostaje
własnością swoich autorów i jest rozpowszechniana na własnej licencji. Poniższe noty
spełniają wymóg zachowania informacji o prawach autorskich i treści licencji, który
nakładają licencje MIT, BSD i HPND/MIT-CMU.

Wersje odpowiadają środowisku, w którym zbudowano `dist/BarcodeGen.exe`
(stan na 2026-07-16). Pełne teksty licencji są dołączone do każdego pakietu
w katalogu `*.dist-info/licenses/` w środowisku Pythona.

## 1. Biblioteki wbudowane w aplikację (dystrybuowane razem z `BarcodeGen.exe`)

| Biblioteka | Wersja | Licencja | Copyright | Projekt |
|---|---|---|---|---|
| CustomTkinter | 6.0.0 | MIT | © 2023 Tom Schimansky | https://github.com/TomSchimansky/CustomTkinter |
| python-barcode | 0.16.1 | MIT | © 2010–2013 Thorsten Weimann i in. | https://github.com/WhyNotHugo/python-barcode |
| Pillow | 12.2.0 | MIT-CMU (HPND) | © 1997–2011 Secret Labs AB, © 1995–2011 Fredrik Lundh, © 2010– Jeffrey A. Clark i współautorzy | https://github.com/python-pillow/Pillow |
| openpyxl | 3.1.5 | MIT | © 2010 openpyxl (Eric Gazoni, Charlie Clark) | https://foss.heptapod.net/openpyxl/openpyxl |
| et-xmlfile | 2.0.0 | MIT | © 2010 openpyxl | https://foss.heptapod.net/openpyxl/et_xmlfile |
| darkdetect | 0.8.0 | BSD-3-Clause | © 2019 Alberto Sottile | https://github.com/albertosottile/darkdetect |
| packaging | 26.2 | Apache-2.0 LUB BSD-2-Clause | © Donald Stufft i współautorzy | https://github.com/pypa/packaging |

`et-xmlfile` jest zależnością `openpyxl`; `darkdetect` i `packaging` są zależnościami
`CustomTkinter`. Trafiają do pliku `.exe`, dlatego są objęte ewidencją.

Aplikacja korzysta też z **Tcl/Tk** (przez moduł `tkinter`) — jest to część standardowej
dystrybucji CPythona, na licencji Tcl/Tk (styl BSD), © Regents of the University of
California, Sun Microsystems Inc. i in. Sam **CPython** jest na licencji PSF-2.0,
© 2001– Python Software Foundation.

## 2. Narzędzia budowania (NIE są dystrybuowane w produkcie)

| Narzędzie | Wersja | Licencja | Projekt |
|---|---|---|---|
| PyInstaller | 6.21.0 | GPL-2.0-or-later **z wyjątkiem** | https://github.com/pyinstaller/pyinstaller |

**Uwaga do PyInstallera.** Licencja GPL-2.0 zawiera wyjątek, który wprost zezwala
na dystrybucję programów spakowanych PyInstallerem na dowolnych warunkach, w tym
zamkniętoźródłowych. GPL **nie przenosi się** na BarcodeGen. Warunkiem wyjątku jest
niemodyfikowanie samego PyInstallera — my go nie modyfikujemy, używamy pakietu z PyPI
bez zmian. Do `.exe` trafia jedynie bootloader objęty tym wyjątkiem.

## 3. Zależności wyłącznie testowe (NIE są dystrybuowane w produkcie)

Używane przez testy w `tests/`, nieobecne w `BarcodeGen.exe`:

| Biblioteka | Wersja | Licencja | Projekt |
|---|---|---|---|
| pytest | 9.1.1 | MIT | https://github.com/pytest-dev/pytest |
| NumPy | 2.4.4 | BSD-3-Clause (z 0BSD, MIT, Zlib, CC0-1.0 w komponentach) | https://github.com/numpy/numpy |
| zxing-cpp | 3.1.0 | Apache-2.0 | https://github.com/zxing-cpp/zxing-cpp |

## Podsumowanie zgodności

Wszystkie biblioteki wbudowane w produkt są na licencjach permisywnych (MIT, BSD,
HPND, Apache-2.0). Żadna nie jest copyleft i żadna nie wymusza otwarcia kodu
BarcodeGen. Jedyny obowiązek to **zachowanie not o prawach autorskich i treści
licencji** przy dystrybucji — realizuje go ten plik oraz odnośnik do niego w oknie
„Instrukcja” aplikacji.

## Jak zaktualizować tę ewidencję

Po każdej zmianie w `requirements.txt` lub podbiciu wersji zależności:

```bash
pip install pip-licenses
pip-licenses --format=markdown --with-urls --with-authors
```

i przenieś różnice do tabel powyżej.
