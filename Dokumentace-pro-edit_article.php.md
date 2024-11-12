## Dokumentace pro `edit_article.php`

### Přehled
Tento PHP skript je navržen tak, aby uživatelům umožnil upravovat existující článek v databázi. Načítá aktuální detaily článku, zobrazuje je ve formuláři a umožňuje uživateli aktualizovat název článku, popis a přidružený soubor.

### Komponenty

1. **HTML Struktura**
    - Dokument je strukturován pomocí standardních HTML5 prvků včetně `<!DOCTYPE html>`, `<html>`, `<head>` a `<body>`.
    - Sekce `<head>` obsahuje meta tagy pro nastavení znakové sady a viewportu, název a odkaz na externí CSS stylový soubor (`style.css`).

2. **PHP Includes**
    - Skript zahrnuje soubor záhlaví (`./modules/header.php`) a soubor zápatí (`./modules/footer.php`) pomocí příkazu `include`.

3. **Dotaz do databáze**
    - Skript načítá detaily článku z databáze pomocí SQL dotazu `SELECT`.
    - ID článku je získáno z parametru URL `id` (`$_GET["id"]`).
    - Dotaz je připraven a vykonán pomocí metod `prepare` a `execute` objektu připojení k databázi (`$connect`).
    - Výsledek je načten jako asociativní pole (`$article`).

4. **Ošetření chyb**
    - Pokud není nalezen žádný článek s daným ID, zobrazí se chybová zpráva ("Article not found!") a skript se ukončí.

5. **Formulář pro úpravu článku**
    - Hlavní obsah stránky tvoří formulář, který umožňuje uživateli upravit článek.
    - Formulář používá metodu `POST` a kódování `multipart/form-data` pro zpracování nahrávání souborů.
    - Pole formuláře zahrnují:
        - **ID**: Skryté vstupní pole obsahující ID článku.
        - **Název**: Textové vstupní pole pro název článku.
        - **Popis**: Textarea pro popis článku.
        - **Aktuální soubor**: Odkaz ke stažení aktuálního souboru přidruženého k článku, pokud existuje.
        - **Nahradit soubor**: Vstupní pole pro nahrání nového souboru, který nahradí aktuální.
    - Formulář také obsahuje tlačítko pro odeslání formuláře a aktualizaci článku.

6. **Zobrazení chyb**
    - Pokud dojde k chybě (předaná přes parametr URL `error`), zobrazí se pod formulářem.

### Příklad použití

Pro použití tohoto skriptu přejděte na URL s příslušným ID článku, například:
```
http://yourdomain.com/edit_article.php?id=123
```
Nahraďte `123` skutečným ID článku, který chcete upravit.

### Poznámky

- Ujistěte se, že připojení k databázi (`$connect`) je správně navázáno před spuštěním tohoto skriptu.
- Skript předpokládá, že soubory článků jsou uloženy v adresáři `article/` s názvy odpovídajícími ID článku a příponou `.pdf`.
- Je třeba implementovat správné ověření a bezpečnostní opatření, aby se předešlo SQL injekcím a dalším zranitelnostem.
