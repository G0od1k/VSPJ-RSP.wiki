## Dokumentace pro `add_article.php`

### Přehled
Tento PHP skript je navržen tak, aby uživatelům umožnil přidávat nové články do databáze. Skript zobrazuje formulář, který umožňuje uživateli nahrát soubor, zadat název článku, popis a vybrat vydání, ke kterému bude článek přiřazen.

### Komponenty

1. **HTML Struktura**
    - Dokument je strukturován pomocí standardních HTML5 prvků včetně `<!DOCTYPE html>`, `<html>`, `<head>` a `<body>`.
    - Sekce `<head>` obsahuje meta tagy pro nastavení znakové sady a viewportu, název a odkaz na externí CSS stylový soubor (`style.css`).

2. **PHP Includes**
    - Skript zahrnuje soubor záhlaví (`./modules/header.php`) a soubor zápatí (`./modules/footer.php`) pomocí příkazu `include`.

3. **Kontrola uživatelské role**
    - Skript kontroluje, zda má uživatel správnou roli (`$user["role"] != 1`). Pokud ne, přesměruje uživatele na stránku `account.php` a ukončí skript.

4. **Formulář pro přidání článku**
    - Hlavní obsah stránky tvoří formulář, který umožňuje uživateli přidat nový článek.
    - Formulář používá metodu `POST` a obsahuje následující pole:
        - **Soubor**: Vstupní pole pro nahrání souboru.
        - **Název**: Textové vstupní pole pro název článku.
        - **Popis**: Textarea pro popis článku.
        - **Vyberte vydání**: Rozbalovací seznam pro výběr vydání, ke kterému bude článek přiřazen.
    - Formulář také obsahuje tlačítko pro odeslání formuláře.

5. **Načítání vydání z databáze**
    - Skript načítá dostupná vydání z databáze pomocí SQL dotazu `SELECT * FROM RSP_Release WHERE date > NOW()`.
    - Výsledky jsou zobrazeny jako možnosti v rozbalovacím seznamu. Pokud nejsou nalezeny žádné výsledky, zobrazí se zpráva "0 results".

6. **Zobrazení chyb**
    - Pokud dojde k chybě (předaná přes parametr URL `error`), zobrazí se pod formulářem.

### Příklad použití

Pro použití tohoto skriptu přejděte na URL s příslušným ID článku, například:
```
http://yourdomain.com/add_article.php
```

### Poznámky

- Ujistěte se, že připojení k databázi (`$connect`) je správně navázáno před spuštěním tohoto skriptu.


