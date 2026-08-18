# CoreWeb

### Web bez zbytočného smogu.

Webové stránky dnes často neotvoríš bez toho, aby na teba vyskočil cookie banner, newsletter, popup alebo prekrytie celej obrazovky.

**CoreWeb sa snaží web zobraziť tak, ako by mal vyzerať.**

Bez automatického odsúhlasovania cookies.
Bez zbytočných popupov.
S blokovaním známych reklamných serverov.
S možnosťou čítať článok bez okolitého balastu.

> **Ty rozhoduješ, čo stránka môže uložiť. CoreWeb za teba nič neodsúhlasuje.**

---

## Stiahnuť CoreWeb

### CoreWeb 1.0

**[STIAHNUŤ COREWEB 1.0 — APK](https://github.com/stanochillart/CoreWeb-Releases/raw/refs/heads/main/Releases/CoreWeb-1.0.0-release-signed.apk)**

**Android 9+ · bez účtu · bez analytiky**

CoreWeb je distribuovaný priamo ako APK.

---

## Ako funguje?

CoreWeb používa Android WebView a snaží sa stránky načítať v čo najčistejšej podobe.

Pri načítavaní môže použiť niekoľko krokov:

### Čistejšia verzia stránky

Ak je k dispozícii AMP verzia stránky, CoreWeb ju môže skúsiť načítať ako prvú.

Ak AMP verzia neexistuje alebo nefunguje, vráti sa k pôvodnej stránke.

### Mobilná verzia

CoreWeb štandardne používa mobilný User-Agent, takže web môže načítať svoju mobilnú verziu.

Ak mobilná verzia nefunguje alebo je prázdna, môže skúsiť desktopovú verziu stránky.

### Čistenie

Po načítaní sa CoreWeb pokúsi odstrániť prvky, ktoré zbytočne prekrývajú obsah.

---

# Menej cookie bannerov

Jedna z hlavných myšlienok CoreWebu:

**nemusíš neustále klikať na „Súhlasím".**

Cookies sú predvolene vypnuté.

CoreWeb:

* automaticky nestláča tlačidlo „Accept",
* nesnaží sa za teba odsúhlasiť cookies,
* blokuje cookies tretích strán,
* odstraňuje známe cookie a GDPR bannery,
* môže filtrovať pokusy stránky nastaviť cookies.

Ak však stránka bez cookies nefunguje správne, môžeš ich povoliť **iba pre konkrétnu doménu**.

---

## Povoliť cookies iba tam, kde ich potrebuješ

Ak sa stránka správa nesprávne:

**⋮ → Povoliť cookies pre túto doménu**

CoreWeb stránku obnoví a cookies povolí pre danú doménu.

Neskôr ich môžeš rovnakým spôsobom znova zablokovať.

Whitelist platí pre danú doménu a jej subdomény.

Takže napríklad:

`example.com`

môže povoliť cookies aj pre:

`news.example.com`

ale nie pre:

`notexample.com`

---

# Čistejšie stránky

CoreWeb sa snaží odstrániť najmä prvky, ktoré zakrývajú alebo rušia obsah:

* cookie a GDPR bannery,
* newsletter popupy,
* rôzne overlay okná,
* niektoré klientské paywally,
* rozmazanie alebo prekrytie článku,
* prvky, ktoré blokujú posúvanie stránky.

Ak sa stránka po vyčistení stále nedá normálne používať, môžeš automatické čistenie vypnúť.

---

## Paywally majú svoje hranice

CoreWeb dokáže odstrániť niektoré **klientské prekrytia**.

Ak však server článok používateľovi vôbec nepošle, aplikácia ho nemá odkiaľ zobraziť.

CoreWeb preto:

**neobchádza serverové predplatné.**

V takom prípade môže pomôcť:

* povolenie cookies pre danú doménu,
* Reader Mode,
* vypnutie automatického čistenia.

---

# Menej reklám

Blokovanie reklám je predvolene zapnuté.

CoreWeb blokuje známe reklamné servery a reklamné hosty.

To môže znamenať:

* menej reklamných prvkov,
* menej rušivého obsahu,
* čistejšie stránky,
* menej prvkov načítavaných z reklamných serverov.

Nie je to však dokonalý blokovač reklám.

> **CoreWeb používa základný zoznam reklamných hostov. Nie je to kompletný EasyList ani náhrada za plnohodnotný desktopový adblocker.**

Niektoré reklamy preto môžu zostať.

---

# Reader Mode

Niekedy reklamy zmiznú, ale stránka je stále preplnená.

Vtedy môže pomôcť **Reader Mode**.

Po zapnutí sa CoreWeb pokúsi odstrániť:

* hlavičku,
* menu,
* pätičku,
* ďalšie rušivé časti stránky.

Cieľ je jednoduchý:

**nechať čo najviac priestoru samotnému článku.**

Reader Mode je predvolene vypnutý.

---

# Záložky a posledné stránky

Našla sa stránka, ku ktorej sa chceš vrátiť?

Ťukni na **hviezdičku**.

Stránka sa uloží medzi záložky.

V menu **⋮** nájdeš aj posledných **7 navštívených stránok**.

Duplicity sa spájajú a zostáva posledná návšteva.

História a záložky zostávajú uložené aj po reštarte aplikácie.

---

# Nastavenia

CoreWeb si svoje nastavenia pamätá.

Môžeš zapnúť alebo vypnúť:

| Nastavenie             | Predvolené |
| ---------------------- | ---------- |
| Preferovať AMP         | Zapnuté    |
| Mobilná verzia stránok | Zapnuté    |
| Automatické čistenie   | Zapnuté    |
| Blokovanie reklám      | Zapnuté    |
| Reader Mode            | Vypnutý    |
| Whitelist cookies      | Prázdny    |
| Jazyk                  | Systémový  |

### Jazyk

Rozhranie môžeš používať v:

* slovenčine,
* češtine,
* angličtine,
* poľštine,
* nemčine,
* španielčine,
* taliančine.

---

# Čo CoreWeb nerobí

Je dobré vedieť, kde má svoje hranice.

CoreWeb:

* **nie je Chrome ani Firefox,**
* **nepodporuje rozšírenia,**
* **nemá samostatné karty ako plnohodnotný desktopový prehliadač,**
* **neobchádza serverové predplatné,**
* **nestiahne článok z nejakej archívnej služby,**
* **nemá kompletný zoznam všetkých internetových reklám,**
* **nemá používateľský účet ani synchronizáciu.**

Jeho cieľ je jednoduchší:

**otvoriť web a nechať ťa ho čítať bez zbytočných prekážok.**

---

# Súkromie

CoreWeb potrebuje internet iba preto, aby mohol načítať webové stránky.

Nepotrebuje:

* účet,
* cloudovú synchronizáciu,
* analytiku,
* vlastný server.

Aplikácia neodosiela vlastnú analytiku ani vlastné telemetrické dáta.

Ďalšie dáta, ktoré vznikajú pri samotnom prehliadaní, samozrejme závisia od navštívenej webovej stránky a jej fungovania.

---

# Oprávnenia

CoreWeb potrebuje predovšetkým:

**Internet**

na načítanie webových stránok a potrebných zdrojov.

Iné citlivé oprávnenia, ako kamera, poloha alebo prístup k celému úložisku, aplikácia nepotrebuje.

---

# Pre koho je CoreWeb?

Pre človeka, ktorého už nebaví klikať na:

**Súhlasím.**

**Nie, ďakujem.**

**Zaregistrujte sa.**

**Prihláste sa na newsletter.**

**Povoľte cookies.**

**Zapnite notifikácie.**

Pre človeka, ktorý chce jednoducho:

**otvoriť stránku → nájsť informáciu → prečítať ju → pokračovať ďalej.**

---

# Inštalácia

1. Stiahni APK do telefónu.
2. Otvor stiahnutý súbor.
3. Android môže požiadať o povolenie inštalácie aplikácií z daného zdroja.
4. Povoľ ho pre aplikáciu, ktorá APK otvára.
5. Potvrď inštaláciu.
6. Spusť **CoreWeb**.

Potom už stačí zadať adresu stránky alebo hľadaný výraz.

---

# Technické informácie

|                       |                                  |
| --------------------- | -------------------------------- |
| **Verzia**            | 1.0                              |
| **Android**           | 9.0 / API 28 a novší             |
| **Distribúcia**       | APK                              |
| **Cookies**           | Predvolene vypnuté               |
| **Blokovanie reklám** | Áno                              |
| **Reader Mode**       | Áno                              |
| **Záložky**           | Áno                              |
| **Posledné stránky**  | 7                                |
| **Účet**              | Nie                              |
| **Analytika**         | Nie                              |
| **Jazyky**            | SK · CZ · EN · PL · DE · ES · IT |

---

# 🌌 Prečo vznikol CoreWeb?

Web mal byť miesto, kam prídeš pre informáciu.

Nie miesto, kde najprv bojuješ s desiatimi oknami.

CoreWeb vznikol z jednoduchej predstavy:

> **Čo keby prehliadač jednoducho otvoril web a nechal ťa čítať?**

Bez toho, aby za teba odsúhlasil cookies.

Bez toho, aby ti otvoril ďalšie okno.

Bez toho, aby sa ťa každá stránka snažila niekam zaregistrovať.

Nie je dokonalý.

Nie každý web bude fungovať presne tak, ako jeho autor zamýšľal.

Ale keď funguje, výsledok je príjemne jednoduchý:

**stránka, obsah a ty.**

---

## O autorovi

**StanoChillArt s Grok**

[stanochillart.wordpress.com](https://stanochillart.wordpress.com/?utm_source=chatgpt.com)

CoreWeb je osobný projekt.

---

### CoreWeb 1.0

**Web bez zbytočného smogu.**

*Otvor. Čítaj. Pokračuj.*
