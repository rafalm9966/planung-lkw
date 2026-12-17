PLANUNG LKW – poprawka instalacji PWA

Wgraj zawartość tego folderu do głównego katalogu repozytorium GitHub:
- zastąp manifest.webmanifest
- zastąp sw.js
- dodaj folder icons z dwoma plikami PNG

Nie usuwaj ani nie zastępuj index.html.

Po wgraniu:
1. GitHub → Settings → Pages: sprawdź, czy źródłem jest main / (root).
2. Otwórz w Chrome: https://rafalm9966.github.io/planung-lkw/
3. Odśwież stronę, najlepiej dwa razy.
4. Chrome → Ustawienia → Ustawienia witryn → Wszystkie witryny → github.io → Wyczyść i zresetuj (jeśli stara wersja nadal się pokazuje).
5. Zamknij kartę, otwórz stronę ponownie i sprawdź menu ⋮.

Uwaga:
- Ta paczka poprawia manifest, ikony i cache PWA.
- Nie zmienia funkcji OCR ani tabeli w istniejącym index.html.
- Jeśli index.html nie zawiera linku do manifestu i rejestracji sw.js, instalacja nadal może nie być dostępna. W takim przypadku trzeba będzie poprawić także index.html.
