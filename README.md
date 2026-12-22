# Atrapa systemu źródłowego (dane FIKCYJNE)

Dane testowe do sprawdzenia Elements Connect w Jira. Wszystkie nazwy, kody i numery są wymyślone.
Nie wrzucaj tu żadnych danych klienta - repozytorium jest publiczne.

Zasoby:
- kontrahenci (kod 6-cyfrowy)
- towary (indeks 7-cyfrowy, marka, nr producenta, cena zakupu + waluta, cena katalogowa EUR)
- zamowienia (numer, kod kontrahenta, daty, status)
- faktury (numer, numer zamówienia, kod kontrahenta)

Wariant A - My JSON Server (z wyszukiwaniem), podmień LOGIN i REPO:
- https://my-json-server.typicode.com/LOGIN/REPO/kontrahenci
- https://my-json-server.typicode.com/LOGIN/REPO/towary?q=filtr
- https://my-json-server.typicode.com/LOGIN/REPO/zamowienia?kontrahent_kod=900101

Wariant B - statyczne pliki (bez wyszukiwania po stronie serwera):
- https://raw.githubusercontent.com/LOGIN/REPO/main/kontrahenci.json
- https://raw.githubusercontent.com/LOGIN/REPO/main/towary.json
