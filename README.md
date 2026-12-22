# Autoservis Ke Kotlářce

Web autoservisu, pneuservisu a rychloservisu Ke Kotlářce 275/2, Praha 5 – Košíře.
Spravuje [Marik Media](https://marikmedia.cz).

## Poptávkový formulář

Dokud je `W3KEY` v `index.html` prázdný, formulář připraví e-mail v poště návštěvníka a nic neodesílá sám.
S klíčem odesílá přes Web3Forms. Klíč musí být z účtu klienta, ne Marik Media (samostatný limit).

- Vypnout: `FORM=false`, zůstane telefon a e-mail.
- Změnit příjemce: vložit klíč vytvořený pro nový e-mail.
- Při vložení klíče nahradit v `soukromi/` větu „Poptávkový formulář jen připraví e-mail…“ tímto textem:

> Poptávky z formuláře nám na e-mail doručuje služba Web3Forms (Web3Creative, Indie) jako zpracovatel; údaje při tom mohou být zpracovány i mimo EU a služba je uchovává nejdéle 3 roky.
