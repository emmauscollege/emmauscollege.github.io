+++
title = "O3. Webshop"
weight = 3
+++

Je gaat je eigen webshop maken!
<!--more-->

## Opdrachtbeschrijving
De opdracht in het kort: maak in een team van twee je eigen webshop. Je ontwerpt eerst de database, daarna bouw je hem met de startcode. De API en de website pas je aan zodat alle gegevens uit je database netjes in de webshop te zien zijn.

{{% expand "Inschrijven" %}}
Je schrijft je in via [Classroom50](https://classroom50.org/) (log in met je GitHub-account).


**De teamnaam die je invult is de voornamen van de leerlingen in je team, gescheiden door een streepje.** <br/>
Bijvoorbeeld lynn-frank.

Je team krijgt één repository op GitHub met de startcode. Elk teamlid opent die repository in zijn eigen Codespace: klik op de groene knop Code → Codespaces → Create codespace. Hoe je de webshop start, staat in de README van de startcode.
{{% /expand %}}

{{% expand "Kies wat je gaat verkopen" %}}
Je kiest zelf wat je verkoopt, bijvoorbeeld kleding, merchandise van je idool, zelfgemaakte sieraden of tweedehandsspullen. Het hoeven geen bestaande producten te zijn. Je docent keurt je keuze goed.

Kies iets waarbij je producten genoeg eigenschappen hebben om er meerdere tabellen van te maken, zoals merken, categorieën, maten of kleuren.

**Tip: maak tabellen over je producten, niet over klanten en bestellingen**

Maak liever geen tabellen voor klanten, accounts of bestellingen. Dan moeten klanten ook kunnen inloggen, wachtwoorden moeten veilig opgeslagen worden en iedereen mag alleen zijn eigen bestellingen zien. Dat wordt heel snel ingewikkeld. Op het VWO mag het, maar we raden het af. De startcode laat een bestelling alleen in de terminal zien, en dat is genoeg.

Je komt makkelijk aan vijf tabellen door je producten zelf goed uit te werken. Een voorbeeld voor een sneakershop:

| Tabel | Kolommen | Relatie |
|---|---|---|
| `merken` | id, naam, land | |
| `categorieen` | id, naam | |
| `producten` | id, naam, beschrijving, prijs, merk_id, categorie_id | elk product heeft één merk en één categorie (1:n) |
| `maten` | id, maat | |
| `product_maten` | product_id, maat_id, voorraad | koppeltabel: een product heeft meerdere maten en een maat hoort bij meerdere producten (n:m) |

Andere ideeën voor tabellen: kleuren, materialen, leveranciers, artiesten, genres, reviews of tags.
{{% /expand %}}

{{% expand "Werkwijze" %}}
- Je werkt in een team van twee. De docent bepaalt hoe de teams gemaakt worden. Jullie verdelen het werk zelf, zolang iedereen een gelijkwaardige bijdrage levert. Je krijgt één cijfer per team, maar de docent kan daarvan afwijken als de bijdrage niet gelijkwaardig is.
- Je krijgt startcode in een repository op GitHub. Er is één repository per team.
- Je programmeert in GitHub Codespaces. Elk teamlid heeft zijn eigen Codespace.
- Sla je werk elke les op in GitHub (commit). Zo staat de laatste werkende versie altijd online en is te zien wie wat gedaan heeft.
- Je werkt als in een echt project: je maakt eerst een planning, kijkt elke week of je nog op schema ligt en stuurt bij als dat nodig is. In de les word je hierbij geholpen, maar uiteindelijk zorg je zelf dat je op tijd klaar bent.
{{% /expand %}}

{{% expand "Beoordeling" %}}
| Onderdeel | havo | vwo |
|---|---|---|
| Database (ontwerp en SQL) | 60% | 40% |
| API en website | 10% | 20% |
| Uitbreidingen | 10% | 20% |
| Inzet, planning en samenwerking | 20% | 20% |

**Minimale eisen**

Werk dat niet aan alle minimale eisen voldoet, krijgt het cijfer 1,0.
- De inhoud van je webshop is fatsoenlijk: niet beledigend, niet gewelddadig en niet op een andere manier ongepast.
- Je gebruikt de startcode en het stappenplan van deze opdracht.
- Je levert een strokendiagram en een multipliciteitsdiagram in.
- Je pleegt geen plagiaat. Overleggen met klasgenoten en opzoeken hoe iets werkt mag. Je neemt maximaal 5 regels code over van anderen of van internet, en je zet in het commentaar waar die code vandaan komt. Dat geldt ook voor code die je zelf naar het Nederlands vertaalt. Een tutorial of video nadoen en dat resultaat inleveren is niet toegestaan.
- Een zip-download van je repository is maximaal 50 MB.

**Database**
- Je strokendiagram staat in de derde normaalvorm: er zijn geen herhalende groepen, geen gedeeltelijke afhankelijkheden en geen transitieve afhankelijkheden.
- Je multipliciteitsdiagram klopt met je strokendiagram en met je SQL-code.
- Je database bevat minimaal vijf tabellen.
- Je database bevat minimaal één 1:n-relatie en minimaal één n:m-relatie.
- Je database bevat minimaal tien producten met minimaal vijf eigenschappen.
- Je gebruikt primaire en vreemde sleutels op de juiste manier.
- Je SQL-code is overzichtelijk: niet ingewikkelder dan nodig, logisch geordend en waar nodig voorzien van commentaar.

**API en website**
- De API geeft alle gegevens uit de database door aan de website.
- De website laat alle gegevens uit de API netjes zien.

**Uitbreidingen**
- Je hebt functies toegevoegd waaruit blijkt dat je goed begrijpt hoe database, API en website samenwerken, bijvoorbeeld filters, een zoekfunctie of sorteren.
- Je hebt de website flink uitgebreid, zowel in opmaak als in functionaliteit, bijvoorbeeld met extra pagina's met nuttige informatie voor kopers.

**Inzet, planning en samenwerking**
- Je toont inzet tijdens de lessen.
- De planning is vooraf gemaakt, gevolgd en waar nodig bijgesteld.
- De taakverdeling is duidelijk en beide teamleden dragen evenveel bij.
- Het werk is verspreid over de weken van de opdracht. Dat is onder andere te zien aan de commits in GitHub.
{{% /expand %}}

{{% expand "Inleveren" %}}
- De deadline staat in de lesplanner. Je kunt vragen stellen tot de laatste les voor de deadline.
- Zet je strokendiagram en multipliciteitsdiagram als afbeelding of pdf in je repository.
- Zorg dat alle bestanden die nodig zijn om je webshop te laten werken in GitHub staan, ook je plaatjes.
- De laatste versie in GitHub op het moment van de deadline wordt beoordeeld.
{{% /expand %}}

## Hulpmiddelen
We gebruiken in deze opdracht de volgende tools:
1. [GitHub Codespaces](https://docs.github.com/nl/codespaces)
2. [Uitleg: Template](Webshop-uitleg.pptx)

## Startcode
{{<image src="../webshop/webshop_github.png" link="https://github.com/emmauscollege/5HV-webshop-template">}}

## Stappenplan
Werk de stappen van boven naar beneden af. Vul je planning aan en stel hem bij terwijl je aan de opdracht werkt.

{{% expand "Stap 1: Database ontwerpen" %}}
1. Schrijf op welke gegevens je over je producten wilt bewaren.
2. Maak een strokendiagram van je database in de derde normaalvorm (3NF).
3. Maak een multipliciteitsdiagram waarin je laat zien hoe de tabellen met elkaar samenhangen (1:n en n:m).
4. Laat beide diagrammen controleren door je docent voordat je verdergaat.
{{% /expand %}}

{{% expand "Stap 2: Kennismaken met de startcode" %}}
1. Bekijk de uitlegvideo's onderaan deze pagina.
2. Start de webshop in je Codespace en bekijk hem in de browser.
3. Pas de achtergrondkleur van de shop aan (map `web`, bestand `css/style.css`).
4. Pas de naam van het eerste product aan (map `db`, bestand `create.sql`).
5. Pas de query aan zodat de producten op naam gesorteerd worden (map `api`, bestand `index.js`).
6. Maak een planning voor de rest van de opdracht.
{{% /expand %}}

{{% expand "Stap 3: Database bouwen" %}}
1. Maak de tabellen uit je ontwerp met `CREATE TABLE` in `db/create.sql`.
2. Vul de tabellen met `INSERT INTO`.
3. Voeg plaatjes van je producten toe in `web/images`.
4. Controleer met `sqlite3 db/my.db` of alles goed in de database staat.
{{% /expand %}}

{{% expand "Stap 4: API aanpassen" %}}
1. Pas de queries in `api/index.js` aan, zodat de API alle gegevens van je producten doorgeeft. Gebruik `JOIN` om tabellen te combineren.
2. Controleer het antwoord door `/api/products` achter het adres van je webshop te zetten.
{{% /expand %}}

{{% expand "Stap 5: Website aanpassen" %}}
1. Pas de pagina's in `web` aan, zodat alle gegevens uit de API netjes te zien zijn.
{{% /expand %}}

{{% expand "Stap 6: Webshop uitbreiden" %}}
1. Herhaal stap 3 tot en met 5 om je webshop verder te verbeteren. Denk aan filters (bijvoorbeeld op merk of maat), een zoekfunctie, sorteren of extra pagina's.
2. Voor een goed cijfer laat je zien dat je goed begrijpt hoe database, API en website samenwerken.
{{% /expand %}}

## Uitlegvideo's (havo en vwo)
{{<video id="PLpTljPS--R5CiJtenJC9FZT7vZcOklU4X">}}
