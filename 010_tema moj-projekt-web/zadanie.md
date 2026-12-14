# CarDetail – mobilné čistenie áut na Orave

## 1. Účel
Jednostránkový web pre mobilné čistenie a tepovanie áut na celej Orave, hlavne v okresoch Tvrdošín a Námestovo. Zákazník si vie na webe pozrieť základné služby a nájde si kontaktné telefónne číslo na rezerváciu (recenzie a funkčný formulár sú plánované do ďalšej verzie).

## 2. Positioning – „Lokálny servis jedným telefonátom“
- **Pre koho:** Majitelia osobných áut, SUV aj pracovných dodávok v okolí Tvrdošína a Námestova, ktorí nechcú strácať čas zložitým objednávaním a hľadajú lokálneho človeka s jasnými cenami bez skrytých príplatkov.
- **Hlavný sľub:** Stačí jeden telefonát a príde k vám lokálny tím s vlastnou technikou kdekoľvek na Orave – s vopred jasnou cenou a výjazdom bez príplatku.
- **Charakter značky (3 slová):** Priamy, férový, lokálny.

## 3. Hlavný návštevník stránky a CTA
**Návštevník:** majiteľ auta z Oravy, ktorý si chce príležitostne alebo pravidelne dať vyčistiť auto a nechce ho voziť do čistiarne, servisu či autoumyvárky.
**Primárne CTA:** Zavolať na telefónne číslo XXX.
**Sekundárne CTA:** Odoslať nezáväzný dopyt cez formulár (rezervácia termínu).

## 4. Používateľské príbehy
1. Ako majiteľ auta chcem vidieť ponúkané balíky služieb.
2. Ako nový potenciálny zákazník chcem vidieť ukážky realizovaných prác.
3. Ako návštevník stránky chcem vidieť, čo všetko firma ponúka a ako sa dá kontaktovať.

## 5. Štruktúra sekcií
- [ ] Hlavička (logo, rýchla navigácia a tlačidlo na zavolanie)
- [ ] Hero sekcia s 1 primárnym CTA (veľká fotka auta na pozadí + tlačidlo Zavolajte na XXX)
- [ ] Krátky blok výhod (prídeme priamo k vám domov/do práce, šetríte čas, všetko si vozíme so sebou – nepotrebujeme vodu ani elektrinu, výjazd bez príplatku, profesionálna chémia)
- [ ] Služby a cenník (3 prehľadné karty balíkov – fotka/ikona, zoznam úkonov, orientačný čas a cena od €, bez duplicitného rozdelenia)
- [ ] Ako to funguje (jednoduché kroky od zavolania po odovzdanie čistého auta; všetko si vozíme so sebou a výjazd v rámci Oravy je bez príplatku)
- [ ] CTA pás (rýchla výzva na zavolanie alebo prechod na formulár)
- [ ] Fotografie pred / po (galéria s interaktívnym posuvníkom – 3 až 4 ukážky)
- [ ] Recenzie *(plánované pre V2 – medzi galériu a formulár)*
- [ ] Formulár – nezáväzný dopyt / rezervácia termínu
  - Polia: meno, telefón (povinné), obec/lokalita, typ vozidla (malé / sedan / SUV / dodávka), výber balíka, preferovaný termín + poznámka, súhlas GDPR.
  - V1: JS validácia polí + ukážková potvrdzovacia správa (s odkazom na telefonát, keďže V1 je statická bez servera).
- [ ] Kontakt + päta

## 6. Postup tvorby webu
1. Pôjdeme postupne, krok po kroku.
2. Najprv vytvoríme logo a dizajn, až potom samotný kód.
3. Jednotlivé sekcie budeme tvoriť postupne, jednu po druhej.
4. Prvá verzia bude statická – bez prihlasovania, online platby kartou a serverového odosielania formulára.

## 7. Inšpirácia
- **Hlavná inšpirácia pre dizajn a rozloženie:** https://eshop.rdmgaraz.sk/
  - Inšpirujeme sa vizuálnym štýlom, rozložením a štruktúrou stránky (e-shopovú časť ignorujeme).
- **Doplnková inšpirácia:** https://bistricdetailing.sk/
  - Minimalistický a prehľadný dojem.

## 8. Technicky
- Web bude vytvorený v HTML + CSS (responzívny dizajn, mobile-first prístup a klikateľné `tel:` tlačidlá pre okamžité zavolanie z mobilu).
- JavaScript použijeme na:
  - interaktívny posuvník fotografií pred / po (ovládanie myšou aj dotykom na mobile),
  - klientsku validáciu a ukážkovú odozvu rezervačného formulára.


