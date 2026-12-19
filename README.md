# pdfreocr

GUI do naprawiania warstwy tekstowej w skanach PDF — zastępuje uszkodzony OCR
(np. z aplikacji Genius Scan, gdzie polskie znaki diakrytyczne są tracone)
nowym, wygenerowanym przez Tesseract z modelem językowym `pol`.

Oryginalne obrazy stron pozostają nienaruszone. Wynikowy plik jest przeszukiwalnym
PDF-em z poprawną warstwą tekstową — możesz zaznaczać, kopiować i wyszukiwać tekst,
a każdy cytat możesz zweryfikować wzrokiem na obrazie strony.

## Dlaczego polskie znaki są tracone?

Aplikacje mobilne jak Genius Scan zapisują tekst OCR w kodowaniu Latin-1 (ISO-8859-1),
które nie zawiera polskich znaków diakrytycznych (ł, ź, ę, ą, ś, ć, ń, ż).
Znaki te są zastępowane przez `?`. pdfreocr usuwa tę warstwę i tworzy nową
z użyciem Tesseract + polskiego modelu językowego.

## Wymagania

### Python
```
pip install -r requirements.txt
```

### Tesseract OCR
Pobierz instalator dla Windows: https://github.com/UB-Mannheim/tesseract/wiki

### Model języka polskiego
Pobierz `pol.traineddata` z https://github.com/tesseract-ocr/tessdata
i umieść w folderze `tessdata` instalacji Tesseract.

Lub użyj własnego folderu i ustaw zmienną środowiskową:
```
set TESSDATA_PREFIX=C:\Users\<nazwa>\tessdata
```

## Uruchomienie

```
python app.py
```

Można też zbudować samodzielny plik `pdfreocr.exe` — instrukcja w [BUILD.md](BUILD.md).

## Użycie

1. Dodaj pliki do kolejki — na jeden z trzech sposobów:
   - **przeciągnij** pliki PDF lub foldery z Eksploratora do okna programu,
   - kliknij **＋ Dodaj pliki PDF**,
   - kliknij **＋ Dodaj folder** (przeszukuje także podfoldery).
2. Przy dodawaniu folderu z podfolderami pojawi się okno, w którym możesz
   zaznaczyć podfoldery do **pominięcia**.
3. Wybierz język OCR (domyślnie `pol`) i — opcjonalnie — folder wyjściowy.
4. Kliknij **▶ Start**.
5. Wynikowe pliki mają suffix `_ocr.pdf` i domyślnie są zapisywane obok oryginałów.
   Podwójne kliknięcie pozycji w kolejce otwiera plik wynikowy (po przetworzeniu)
   lub oryginał (przed przetworzeniem).

## Funkcje

- Dodawanie plików i folderów przyciskami lub przez przeciąganie (drag & drop)
- Skanowanie folderów razem z podfolderami, z możliwością wykluczenia wybranych podfolderów
- Wykrywanie PDF-ów bez grafiki rastrowej (plików czysto tekstowych) — nie są
  przepuszczane przez OCR, tylko kopiowane ze znacznikiem w nazwie
  (domyślnie `[tekst]`, ustawiany w polu **Znacznik pliku tekstowego**),
  opcjonalnie do osobnego folderu (**Folder dla plików tekstowych**)
- **Folder wyjściowy (drzewo)** — jeśli ustawiony, wszystkie wyniki trafiają do niego
  z zachowaniem struktury podfolderów źródłowych
- Kolejka wielu plików z przewijaniem
- Pasek postępu per plik (strona po stronie) i całościowy pasek postępu
- Szacowany czas do końca operacji
- Przycisk Stop (bezpieczne zatrzymanie po bieżącej stronie)
- Automatyczne wykrywanie instalacji Tesseract i modelu `pol.traineddata`

## Technologie

- [customtkinter](https://github.com/TomSchimansky/CustomTkinter) — nowoczesny GUI
- [ocrmypdf](https://github.com/ocrmypdf/OCRmyPDF) — silnik re-OCR
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) — rozpoznawanie tekstu
- [pikepdf](https://github.com/pikepdf/pikepdf) — odczyt stron PDF i wykrywanie grafiki rastrowej
- [tkinterdnd2](https://github.com/Eliav2/tkinterdnd2) — przeciąganie plików i folderów do okna
