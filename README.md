# Doplňování nádrže Stanovice

Webová aplikace, která počítá, za jak dlouho se vodní nádrž Stanovice na Lomnickém potoce doplní na zásobní hladinu. Model vychází z údajů manipulačního řádu a ze skutečných přítoků a odběrů za roky 2015–2025.

**Živá verze:** https://choooseone.github.io/VNStanovice/

## Co aplikace umí

- Spočítá dobu doplnění z ročního přítoku, odběru pro úpravnu Březová a minimálního zůstatkového průtoku.
- Nabídne jako přednastavení kterýkoli skutečný hydrologický rok 2015–2025, jejich průměr nebo dlouhodobé Qa.
- Vykreslí vývoj objemu nádrže v čase a převede výsledný objem na kótu hladiny podle charakteristické křivky.
- Ukáže řídící křivky dispečerského grafu a současný stav nádrže vůči nim.
- Funguje offline a jde nainstalovat na plochu telefonu (PWA).

## Výchozí zjištění

Ke 13. 10. 2026 byl objem nádrže 13,15 mil. m³ při kótě 504,61 m n. m. Do letní zásobní hladiny 513,35 m n. m. (21,81 mil. m³) chybělo 8,67 mil. m³.

| Veličina | Hodnota |
| --- | --- |
| Plocha povodí | 92,1 km² |
| Dlouhodobý průměrný průtok Qa | 0,560 m³/s |
| Průměrný přítok 2015–2025 | 14,8 mil. m³/rok |
| Skutečný odběr 2015–2025 | 6,6 mil. m³/rok (~210 l/s) |
| Povolený odběr | 12,6 mil. m³/rok (400 l/s) |
| Minimální zůstatkový průtok | 58 l/s |
| Čistá bilance | +6,3 mil. m³/rok |
| **Doba doplnění při průměrném roce** | **~1,5 roku** |

Průměr ale zakrývá velký rozptyl. Bilance jednotlivých let kolísala mezi +0,81 mil. m³ (2025) a +14,5 mil. m³ (2024). Jedna nadprůměrná zima nádrž doplní; dva suché roky za sebou ji zase vyprázdní.

## Výhrady modelu

- Model je roční a rovnoměrný. Ve skutečnosti se nádrž plní od listopadu do dubna a přes léto klesá.
- Bilance nezahrnuje přepady. Nad hranou zásobního prostoru voda odteče, takže vypočtený přebytek mokrého roku se do nádrže nevejde celý.
- Odběr je počítán jako konstanta. Dispečerský graf reálně odběr při poklesu hladiny krátí.
- Jde o orientační výpočet, který nenahrazuje manipulační řád.

## Zdroj dat

Povodí Ohře, s. p., č. j. **POH/42300/2026-2** ze dne 13. 10. 2026 — odpověď na žádost podle zákona č. 106/1999 Sb., o svobodném přístupu k informacím. Přílohou byly charakteristické křivky nádrže a řídící křivky pro hospodaření s vodou z manipulačního řádu VD Stanovice.

Strojově čitelná podoba všech vstupů je v [`stanovice.json`](stanovice.json).

## Struktura

```
index.html              aplikace (HTML, CSS i JS v jednom souboru)
manifest.webmanifest    PWA manifest
sw.js                   service worker pro offline režim
icon.svg                ikona
stanovice.json          vstupní data z manipulačního řádu
```

Aplikace nemá žádné závislosti ani build. Stačí otevřít `index.html`, nebo spustit lokální server:

```sh
python3 -m http.server 8000
```

## Licence

MIT pro kód. Data pocházejí z veřejně poskytnuté informace Povodí Ohře, s. p.
