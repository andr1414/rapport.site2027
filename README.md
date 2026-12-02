# Opgangsrapporter

🇬🇧 [English version](README.en.md)

En simpel app til at oprette og gemme rapporter pr. opgang, med noter og billeder for hver lejlighed.

> **Opdatering:** Den nye version rulles ud snarest muligt.

## Nye funktioner

- **Sikkerhedskopi**
  - Vælg selv, hvad der skal med: alt, kun rapporter (tekst) eller kun billeder
  - Vælg hvilke opgange, der skal med
  - Appen viser, hvor stor filen bliver
  - Del direkte til mail eller Google Drev (hvis enheden understøtter det), eller gem på enheden og del derfra
- **Fast kode (kryptering)**
  - Sikkerhedskopier kan låses med en adgangskode (AES-256)
  - Første gang vælges en kode, derefter bruges den samme hver gang
  - Knappen **Foreslå kode** laver en stærk kode automatisk
  - Man kan også skrive sin egen kode med bogstaver, tal og tegn
  - **Vis kode** viser koden, mens man skriver den
- **Gendan**
  - Hent en sikkerhedskopi tilbage i appen fra Downloads, mail eller Google Drev
  - Ved krypterede filer spørger appen om koden
  - Ældre sikkerhedskopier kan stadig gendannes
- **Sikkerhedsindstillinger**
  - Nyt vindue, som åbnes med knappen **Sikkerhedsindstillinger** på forsiden
  - **Skift kode:** vælg en ny fast kode, og lav derefter en ny sikkerhedskopi af alt
  - **Fjern kode (stop kryptering):** nye sikkerhedskopier laves uden kode (kræver to tryk for at bekræfte)
  - Gamle krypterede filer kan stadig kun åbnes med den kode, de blev lavet med
- **Sprog**
  - Skift mellem **Dansk** og **Engelsk** med knappen på forsiden
  - Valget huskes på enheden
  - I den engelske version hedder "opgang" **Hallway**
- **Påmindelser**
  - Forsiden viser, hvornår sidste sikkerhedskopi blev lavet
  - Beskeden bliver gul, hvis der er gået en uge, eller hvis der aldrig er lavet en
- **Plads**
  - Appen viser, hvor meget plads den fylder
  - Advarsel, hvis der er ved at være for lidt plads, eller hvis en ændring ikke kunne gemmes
- **Tydelig feedback**
  - Grøn tekst: noget gik godt (fx "Gemt" og "Filen er klar")
  - Rød tekst: noget skal rettes (fx forkert kode)

## Ændringer

- Skemaets seks punkter hedder nu: **2 til venstre**, **2 til højre**, **1 til venstre**, **1 til højre**, **Stue til venstre**, **Stue til højre**
- Knappen **Skift / glemt kode** er erstattet af **Sikkerhedsindstillinger**
- Beskeder og knapper i appen siger nu "enheden" i stedet for "tabletten" (fx **Gem på enheden**), så appen passer til alle enheder, ikke kun tablets
- Sikkerhedskopier gemmes nu som en tekstfil (`.txt`), så de er nemmere at dele fra enheden

## Husk

- Rapporter og billeder gemmes kun på enheden, i den browser de er lavet i
- Lav jævnligt en sikkerhedskopi, og send den til mail eller Google Drev
- Skriv den faste kode ned, og opbevar den et sikkert sted. Uden koden kan en krypteret sikkerhedskopi ikke åbnes igen
