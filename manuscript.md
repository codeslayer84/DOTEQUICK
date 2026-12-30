---
title: Quickguide til DOTE 2.0
keywords:
- DOTE
- transskription
- konversationsanalyse
- Jefferson
- quickguide
lang: da-DK
date-meta: '2026-12-30'
author-meta:
- Jacob Gorm Davidsen
fignos-caption-name: Figur
fignos-plus-name: figur
fignos-star-name: Figur
tablenos-caption-name: Tabel
tablenos-plus-name: tabel
tablenos-star-name: Tabel
header-includes: |
  <!--
  Manubot generated metadata rendered from header-includes-template.html.
  Suggest improvements at https://github.com/manubot/manubot/blob/main/manubot/process/header-includes-template.html
  -->
  <meta name="dc.format" content="text/html" />
  <meta property="og:type" content="article" />
  <meta name="dc.title" content="Quickguide til DOTE 2.0" />
  <meta name="citation_title" content="Quickguide til DOTE 2.0" />
  <meta property="og:title" content="Quickguide til DOTE 2.0" />
  <meta property="twitter:title" content="Quickguide til DOTE 2.0" />
  <meta name="dc.date" content="2026-12-30" />
  <meta name="citation_publication_date" content="2026-12-30" />
  <meta property="article:published_time" content="2026-12-30" />
  <meta name="dc.modified" content="2026-12-30T11:29:08+00:00" />
  <meta property="article:modified_time" content="2026-12-30T11:29:08+00:00" />
  <meta name="dc.language" content="da-DK" />
  <meta name="citation_language" content="da-DK" />
  <meta name="dc.relation.ispartof" content="Manubot" />
  <meta name="dc.publisher" content="Manubot" />
  <meta name="citation_journal_title" content="Manubot" />
  <meta name="citation_technical_report_institution" content="Manubot" />
  <meta name="citation_author" content="Jacob Gorm Davidsen" />
  <meta name="citation_author_institution" content="Institut for Kultur og Kommunikation, Aalborg Universitet" />
  <meta name="citation_author_orcid" content="0000-0002-5240-9452" />
  <link rel="canonical" href="https://codeslayer84.github.io/DOTEQUICK/" />
  <meta property="og:url" content="https://codeslayer84.github.io/DOTEQUICK/" />
  <meta property="twitter:url" content="https://codeslayer84.github.io/DOTEQUICK/" />
  <meta name="citation_fulltext_html_url" content="https://codeslayer84.github.io/DOTEQUICK/" />
  <meta name="citation_pdf_url" content="https://codeslayer84.github.io/DOTEQUICK/manuscript.pdf" />
  <link rel="alternate" type="application/pdf" href="https://codeslayer84.github.io/DOTEQUICK/manuscript.pdf" />
  <link rel="alternate" type="text/html" href="https://codeslayer84.github.io/DOTEQUICK/v/01a0acc9e4aa268b25740d8f0f63f0b2fcdf8bb8/" />
  <meta name="manubot_html_url_versioned" content="https://codeslayer84.github.io/DOTEQUICK/v/01a0acc9e4aa268b25740d8f0f63f0b2fcdf8bb8/" />
  <meta name="manubot_pdf_url_versioned" content="https://codeslayer84.github.io/DOTEQUICK/v/01a0acc9e4aa268b25740d8f0f63f0b2fcdf8bb8/manuscript.pdf" />
  <meta property="og:type" content="article" />
  <meta property="twitter:card" content="summary_large_image" />
  <link rel="icon" type="image/png" sizes="192x192" href="https://manubot.org/favicon-192x192.png" />
  <link rel="mask-icon" href="https://manubot.org/safari-pinned-tab.svg" color="#ad1457" />
  <meta name="theme-color" content="#ad1457" />
  <!-- end Manubot generated metadata -->
bibliography:
- content/manual-references.json
manubot-output-bibliography: output/references.json
manubot-output-citekeys: output/citations.tsv
manubot-requests-cache-path: ci/cache/requests-cache
manubot-clear-requests-cache: false
...




**Version 1.6** · [Hvad er nyt?](#versionshistorik) · [Følg nye versioner (RSS)](https://github.com/codeslayer84/DOTEQUICK/releases.atom)


_Citér guiden: <https://doi.org/10.5281/zenodo.23417099>_

_Hent guiden som PDF: [Quickguide til DOTE 2.0.pdf](https://codeslayer84.github.io/DOTEQUICK/Quickguide%20til%20DOTE%202.0.pdf)_


<small><em>
Denne version
([permalink](https://codeslayer84.github.io/DOTEQUICK/v/01a0acc9e4aa268b25740d8f0f63f0b2fcdf8bb8/))
er automatisk genereret
fra [codeslayer84/DOTEQUICK@01a0acc](https://github.com/codeslayer84/DOTEQUICK/tree/01a0acc9e4aa268b25740d8f0f63f0b2fcdf8bb8)
den 2026-12-30.
</em></small>



## Forfattere



+ **Jacob Gorm Davidsen**
  ^[✉](#correspondence)^<br>
    ![ORCID icon](images/orcid.svg){.inline_icon width=16 height=16}
    [0000-0002-5240-9452](https://orcid.org/0000-0002-5240-9452)
    · ![GitHub icon](images/github.svg){.inline_icon width=16 height=16}
    [codeslayer84](https://github.com/codeslayer84)
    <br>
  <small>
     Institut for Kultur og Kommunikation, Aalborg Universitet
  </small>


::: {#correspondence}
✉ — Kontakt via [GitHub Issues](https://github.com/codeslayer84/DOTEQUICK/issues)
eller mail til
Jacob Gorm Davidsen \<jdavidsen@ikk.aau.dk\>.


:::


![](images/dote-logo.svg){width="45%"}

Featuring @ © Bigsoftvideo

## Forord {.page_break_before}

Velkommen til DOTE 2.0!

Du kan altid finde den nyeste udgave af DOTE på [www.dote.aau.dk](https://www.dote.aau.dk) og som studerende på Aalborg Universitet har du gratis adgang til Pro versionen. DOTE er gratis for dig – så citer DOTE eller giv vores tutorials på [Youtube](https://www.youtube.com/playlist?list=PLQJhL9BD4W1QD1AD1gGCcOXSUbwu_iNT1) et like/subscribe.

Du kan også bruge DOTE (free version), men så får du altså ikke den fulde pakke. I den gratis version må en transskription højst være på 200 linjer, og du kan fx ikke merge transskriptioner eller lave transcript-clips. Tag fat på din it-afdeling og få dem til at købe licenser til jer eller sving dit eget dankort.

Dette er en quickguide som skal hjælpe dig i gang med DOTE – vi kommer ikke omkring alt i denne guide. Men du kan finde de fleste svar i vores [help-guide](https://bigsoftvideo.github.io/DOTE/) eller se vores [tutorials](https://www.youtube.com/channel/UCa630YAfmxMbdra20BIW0xA) på Youtube.

Hvis du har en meget gammel computer fx en Mac fra din konfirmation, så kan DOTE være lidt langsom. Og ja, denne tekst er ikke skrevet som en akademisk videnskabelig artikel, men som en formidlende informativ tekst med det formål at give dig lidt støtte i dit møde med DOTE.

Det er dit eget ansvar at opbevare dine indsamlede data (lyd- og video-filer) et sikkert sted. DOTE er ikke en cloud-tjeneste: dine optagelser og transskriptioner ligger på din egen computer, og DOTE behandler **ikke** dine data.

Har du forslag til forbedringer af denne quickguide – så kan du blive medredaktør ved at sende en mail til <jdavidsen@ikk.aau.dk> – du skal ikke betragte guiden som færdig, da vi hele tiden udvikler på DOTE – guiden er *permanent beta!*

God arbejdslyst.

Jacob Davidsen

Citer DOTE [@raw:dote]:

> McIlvenny, Paul (Producer), Davidsen, Jacob Gorm (Producer), Kovács, Artúr Barnabás (Developer), & Stein, Alexander (Developer). (2022/6). DOTE: Distributed Open Transcription Environment. Computer programme, Github. <https://github.com/BigSoftVideo/DOTE/>

## Har du travlt? {#har-du-travlt .page_break_before}

Her er hele turen fra ingenting til en transskription i din rapport. Hvert trin har sit eget afsnit, hvis du går i stå.

1.  Hent DOTE på [www.dote.aau.dk](https://www.dote.aau.dk) og bestil din gratis AAU-licens. [Installer DOTE](#installer)
2.  Aktiver licensen under Help → License Manager. [Aktiver licens](#aktiver-licens)
3.  Lav et projekt med File → New project, og gem det på din egen computer. [Start nyt projekt](#nyt-projekt)
4.  Hent din optagelse ind med Media Manager. [Importer mediefiler](#mediefiler)
5.  Skriv initialer, kolon, én tab og så det du hører. [Start ny transskription](#start-transskription)
6.  Sæt en sync-code med CTRL+M \[⌘+M\], når en ny linje starter. [Sync-codes](#sync-codes)
7.  Gem med CTRL+S \[⌘+S\]. Tit.
8.  Eksporter til Word som RTF Document. [Eksporter til Word](#eksporter-word)

I guiden står genvejene til Windows først og genvejene til Mac i firkantede parenteser. Tasterne på din Mac ser sådan ud: ⌘ er Command, ⌥ er Option og ⇧ er Shift.


## Installer DOTE og Aktiver DOTE licens {#installer .page_break_before}

### Hent DOTE

Du finder en opdateret version af DOTE på [www.dote.aau.dk](https://www.dote.aau.dk) – download den version som passer til dit operativsystem (Mac/Windows). Du skal trykke på den grønne knap i toppen til højre [”Download”]{.mark}. DOTE kører på Windows 10/11 og på Mac (både Intel og Apple Silicon, altså M1 og nyere).

Er din computer styret af en it-afdeling, så tag fat i din it-support. Der ligger særlige filer til dem længere nede på siden (.msi og .pkg).

### DOTE PRO – gratis licens

Studerende på Aalborg Universitet får en gratis licens til DOTE – du skal bruge dette link og registre dig: <https://www.dote.aau.dk/license-details/3> - det er vigtigt, at du bruger din AAU-student mail (den der slutter på `@student.aau.dk`).

Ansatte på SSH får samme behandling, så de kan også hente en gratis PRO licens.

Licensen hedder ”AAU Edition” og må kun bruges til undervisning og forskning på AAU. Den udløber efter et år. Er du stadig studerende til den tid, så kan du få den forlænget. Det er træls at opdage ugen før aflevering, så skriv datoen i din kalender.

Er du ikke studerende på AAU, så må du i sparegrisen eller få din skole overbevist om at købe en licens til dig og dine studiekammerater.

### Installer DOTE

Når du har hentet installationsfilen – så skal DOTE installeres. Det foregår som du plejer, når du har hentet software på nettet.

**Windows:** klik to gange på filen du har hentet (den hedder noget i retning af DOTE-win-x64-2.0.7.exe) – så starter installationsprocessen. Du støder nok på en advarsel ala nedenstående:

![Windows-advarsel ved installation.](images/windows-advarsel.png){#fig:windows-advarsel width="34%"}

![Klik på More info og vælg ”Run anyway”.](images/windows-run-anyway.png){#fig:windows-run-anyway width="34%"}

Men du klikker hurtigt på ”More info”. Så får du mulighed for at vælge ”Run anyway”. Så bliver DOTE installeret.

**Mac:** klik to gange på filen du har hentet, og træk DOTE over i din Applications mappe (den hedder Programmer på dansk). Din Mac kan også brokke sig lidt, første gang du åbner DOTE. Så gør du sådan her:

1.  Prøv at åbne DOTE, og luk advarslen igen.
2.  Åbn ”Systemindstillinger” og vælg ”Anonymitet & sikkerhed”.
3.  Rul ned til ”Sikkerhed” og klik på ”Åbn alligevel”. Knappen er der kun i cirka en time, efter du har prøvet at åbne DOTE.
4.  Skriv koden til din Mac.

Det skal du kun gøre én gang. Det kan se lidt forskelligt ud fra OS version til OS version. Men det er altså cirka her du finder det.

### Første gang du åbner DOTE

DOTE stiller dig tre spørgsmål, første gang du åbner programmet:

1.  **Terms & Conditions.** Læs betingelserne og klik på ”I agree to these Terms and Conditions”.
2.  **Set up Error Reporting.** Må DOTE sende fejlrapporter til os? ”User Initiated” er valgt på forhånd, og så bliver der kun sendt noget, når du selv gør det.
3.  **FFmpeg add-on not found.** Et lille gratis program, som hjælper DOTE med at læse lyd- og videofiler. Klik på ”Download Now”.

Så lander du på ”Welcome to DOTE”, hvor du kan åbne, oprette eller importere et projekt. [Men bliv lige her og læs den næste sektion]{.underline}, så du kan få aktiveret din licens med det samme.

### Aktiver licens {#aktiver-licens}

Nu har du hentet og installeret DOTE. Som studerende på Aalborg Universitet, så har du også skrevet dig op til en gratis version af DOTE. Så nu åbner du lige din AAU mail. Du har modtaget en mail fra DOTE. Her finder du en vedhæftet fil license.doteLicense – du downloader denne fil (klik på den lille pil ved filen og vælg ”Download”). [Og stop – du kan ikke åbne denne fil ved at klikke på den]{.underline}.

![Mailen fra DOTE med licensfilen vedhæftet.](images/licens-mail.png){#fig:licens-mail width="80%"}

Det er en licensnøgle, som skal aktiveres i DOTE. Så åbner du DOTE, hvis du ikke allerede har gjort det, og sørger for at du er på nettet. Så følger du disse skridt:

1.  Klik på ”Help” og vælg ”License Manager”. Så længe du ikke har en licens, er der også en knap med gul kant i top bjælken, som hedder det samme.
2.  Klik på ”Add License Key from File” og lokaliser license.doteLicense (den er i dine overførsler eller der hvor du normalt gemmer dine downloads).
3.  Klik på ”Activate License”.

Er det gået godt, så står dit navn i toppen af DOTE i stedet for ”Unlicensed”.

Sådan nu er du klar til at transskribere med DOTE Pro.

### Ny computer, ny version eller er mailen væk?

- **Ny computer:** du kan bruge din licens på mere end én computer, men der er en grænse. Så klik på ”Release License” i License Manager på den gamle, før du afleverer eller sletter den.
- **Mailen er væk:** klik på ”Recover License” på [www.dote.aau.dk](https://www.dote.aau.dk).
- **Ny version:** DOTE siger selv til. Hent den på hjemmesiden, og installer den oven i den gamle. Din licens følger med. Tag en backup af dine projekter først.


## DOTE interface – top bjælken {.page_break_before}

Lad os se lidt nærmere på interfacet. DOTE er opbygget af fleksible paneler, som du kan placere, minimere og maksimere som du har lyst til. Denne del af quickguiden fokuserer kun på den øverste del af interfacet. Vi tager knapperne fra venstre mod højre. Holder du musen over en knap, så fortæller DOTE dig, hvad den gør.

![Top bjælken i DOTE.](images/paneler-og-layout.png){#fig:paneler-og-layout}

### 1. Paneler og layout

Under låge nummer 1 gemmer sig ”Panels & Layouts”. Her kan du tilpasse og justere dit layout og åbne flere paneler, hvis du ønsker flere ”Timeline Waveform” eller ”Media Player”.

Under ”Application Layout Modes” vælger du, hvor meget tekst og hvor mange knapper du vil se. Start med ”Complete”, indtil du har lært DOTE godt at kende. Billederne i denne guide er taget med navne på knapperne, så mangler teksten på dine knapper, så er det derfor. Under ”Panel Actions” kan du hurtigt vise det hele (”Full”) eller gemme næsten alt væk (”Zen”).

Når du har tilpasset og justeret DOTEs layout til lige præcis dit behov – så kan du gemme det til senere med ”Save Current Layout”. Det kan være særlig relevant, hvis du har forskellige arbejdssteder. Derudover har vi gemt nogle standard layouts, som du nemt og hurtigt kan skifte imellem.

Så DOTE kan sættes op på den måde du bedst kan lide. Det enkelte panel kan flyttes rundt, gøres større eller mindre. Nogle paneler kan du også have flere af, fx hvis du har flere kameravinkler. Til højre for ”Panels & Layouts” finder du ”Panel Positions”. Her kan du låse panelerne, så du ikke ved et tilfælde kommer til at flytte rundt på dem.

### 2. Projekt manager

Her finder du dine projekter – jo mere du bruger DOTE jo flere projekter vil du have. I midten bladrer du i dine mapper. Projekter er blå, transskriptioner er orange, og lyd- og videofiler er grønne. Til venstre ligger de transskriptioner du har haft åbne for nylig. Du kan også tilføje bogmærker (bookmarks), så dine ting er lettere at finde en anden gang. DOTE er smart, så hvis du har nogle DOTE projekter i en mappe, så finder vi dem til dig. Det er listen nederst til højre. Det er også muligt at oprette en ny transskription direkte fra dette vindue.

![Projekt manager.](images/projekt-manager.png){#fig:projekt-manager}

Pas på den røde knap. ”Delete Project” sletter hele projektet, også de kopier af dine lyd- og videofiler der ligger i det.

### 3. Media manager

Når du har oprettet et projekt er Media Manager et af de første steder du skal hen. I Media Manager tilføjer du lyd- eller videofiler til dit projekt. DOTE kan også afspille 360-graders videoer. Husk at sætte flueben i ”Active”, for at du kan se og afspille videoerne i din transskription. Du kan også regenerere waveformen ved at klikke på tandhjulet.

![Media manager.](images/media-manager.png){#fig:media-manager}

### 4. Undo/redo manager

Ja, det giver lidt sig selv. Du kan fortryde og du kan fortryde igen. Almindelig tekst fortryder du med CTRL+Z \[⌘+Z\], og du fortryder at du fortrød med CTRL+Y \[⌘+⇧+Z\]. Men DOTE 2.0 udvider lige de gængse forståelser af undo/redo ved at tilføje en decideret manager, som kan spole frem og tilbage i dine handlinger.

![Undo/redo manager.](images/undo-redo-manager.png){#fig:undo-redo-manager}

Det nyeste står nederst. Klik på det sted du vil tilbage til og derefter på ”Undo”. Men pas på: når du først har fortrudt og så skriver noget nyt, kan du ikke spole frem igen.

### 5. Checkpoints and autobackups

Kender du det? Du har lige mistet en dags arbejde. Det er træls. DOTE har to funktioner til at passe på dit arbejde – og det bedste er at du altid kan vende tilbage til en tidligere version.

- **Autobackups** tager selvfølgelig en kopi af dit arbejde med et vist interval. Som standard er det hvert 5. minut, og kun hvis du har ændret noget.
- **Checkpoints** er derimod din mulighed for at gemme og kommentere på dit arbejde. Klik på ”Checkpoints”, skriv en kort besked og klik på ”Create New Checkpoint”. Du kan bruge det til at huske dig selv på, hvad du arbejdede med i dag eller bruge det som kommentarer til dine samarbejdspartnere, når de skal overtage arbejdet. Smart.

Klik på et gammelt checkpoint for at se transskriptionen, som den så ud dengang. Vil du tilbage til den, så vælg at lave en ny transskription ud fra den. Så har du begge dele. Med det andet valg smider du alt det nyere væk.

Ingen af delene er det samme som at gemme. Til venstre for ”Checkpoints” kan du se, om din transskription er ”Saved” eller ”Unsaved”. Står der ”Unsaved” med rødt, så tryk CTRL+S \[⌘+S\].

### 6. Import/export

Alle funktioner som relaterer sig til import af andre filer eller projekter foregår ved ”Import”. Skal du eksportere dit projekt eller din transskription så klikker du på ”Export”. Begge dele har deres eget afsnit: [Importer](#importer) og [Eksporter](#eksporter).

::: {.page_break_inside_avoid}

### 7. Project info

![Project info.](images/project-info.png){#fig:project-info width="30%"}

:::

Her finder du de mest basale informationer om dit projekt. Til en start står der ikke meget. Men i takt med at du arbejder på dit projekt, så fylder DOTE automatisk informationerne ud. Du kan se hvilke mediefiler som er tilknyttet projektet, statistik om din transskription (antal linjer og hvem der taler), antallet af clips og annotationer, antal af sync-codes og video-cues og dine checkpoints og autobackups. Med project info kan du hurtigt få et overblik over dit projekt.

Øverst ligger der to ”Open” knapper. De åbner mappen med dit projekt eller din transskription på din computer. Det er nemt, når du skal tage en backup. Det er også her du finder ”Merge Transcripts”, hvis du skal samle flere transskriptioner til én (se afsnittet om at [samarbejde og merge transskriptioner](#samarbejde)).

### 8. DOTE settings

Her kan du foretage alle mulige former for tilpasninger af DOTE. Du skal ikke blive skræmt, der er virkelig mange indstillinger. Nogle er relevante for dig, hvor andre indstillinger er mere relevante for andre. Start med at se på, hvor ofte DOTE skal lave en autobackup, og hvilke genveje du vil bruge.

Indstillinger der kun gælder den transskription du sidder med, ligger et andet sted, nemlig under ”Options” (tandhjulet) i selve transskriptionseditoren.


## Interface – de forskellige paneler {.page_break_before}

Lad os se lidt nærmere på de forskellige paneler. Vi gennemgår dem en for en. I og med at du kan tilpasse de forskellige paneler til dine behov har vi ikke inkluderet et screenshot af det hele.

### Medieafspiller

Du kan sidde og klikke med din mus på de forskellige knapper – spild af tid. Du vil opleve at du kan få lavet meget mere arbejde ved at bruge nogle få shortcuts.

![Medieafspilleren.](images/medieafspiller.png){#fig:medieafspiller}

Derfor har jeg kun fokus på genveje på dit keyboard:

| Hvad vil du? | Windows | Mac |
|:-----------------------------------------|:-------------------|:-------------|
| Afspil og pause | CTRL+SPACE | ⌘+N |
| Afspil, og hop tilbage til startpunktet når du trykker pause (super fed funktion) | CTRL+SHIFT+SPACE | ⌘+⇧+N |
| 1 sekund tilbage | CTRL+J | ⌘+J |
| 1 sekund frem | CTRL+K | ⌘+K |
| 4 sekunder tilbage | CTRL+SHIFT+J | ⌘+⇧+J |
| 4 sekunder frem | CTRL+SHIFT+K | ⌘+⇧+K |
| 1 billede (frame) tilbage | CTRL+ALT+J | ⌘+⌥+J |
| 1 billede (frame) frem | CTRL+ALT+K | ⌘+⌥+K |

Lær de fire første, så er du kørende. Billede for billede er godt, når du skal finde det præcise sted hvor en hånd flytter sig eller et blik skifter. Og ja, på Mac er det ⌘+N og ikke ⌘+SPACE. Den sidste åbner Spotlight.

Hastigheden styrer du i højre side – vælg din ønskede hastighed under ”Speed”. Du kan også åbne menuen med CTRL+0 \[⌘+0\]. Du kan gå helt ned til 0.25x og op til 4x. Lyden bliver lidt mærkelig, når det går langsomt, men det kan stadig hjælpe dig med at høre, hvem der siger noget først.

#### Capture – tag et screenshot fra videoen

Skal du bruge et billede fra din video – fx til at vise en bestemt kropsholdning, et blik eller en genstand i din projektrapport? Så skal du ikke rode med dit operativsystems screenshot-værktøj. I toppen af videopanelet finder du knappen ”Capture”. Spol hen til det sted i videoen du vil have et billede af, sæt videoen på pause og klik på ”Capture” – så tager DOTE et screenshot af det billede, der vises i videoen lige nu.

![Knappen ”Capture” i toppen af videopanelet.](images/capture-knap.png){#fig:capture-knap}

DOTE viser dig billedet, før du gemmer. Her vælger du navn, format (PNG er fint til en rapport) og størrelse. Behold tidspunktet i navnet, så du altid kan finde stedet igen.

Husk, at et screenshot fra din video stadig er data. Har du brug for at anonymisere personerne, før billedet ender i din rapport, så gør det, før du deler billedet med andre.

### Waveform

Her ser vi en visuel repræsentation af lydkilden. Kvaliteten afhænger meget af lyden du har optaget (type af mikrofon, fil-format, etc.). Du kan zoome ind og ud på waveformen. Nederst kan du se den nuværende position i videoen (Current Time), hvor langt et udvalgt segment er (Highlighted Selection Duration) og den samlede længde (Total Length).

Hold SHIFT nede og træk med musen hen over waveformen, så markerer du et segment. Det er smart, når du skal måle en pause: markér fra den ene stemme stopper, til den næste begynder, og læs tallet i midten. Tiden vises i tiendedele sekunder, ligesom du skriver den i transskriptionen.

![Waveform med sync-codes og video-cues.](images/waveform.png){#fig:waveform}

Du kan bruge de lilla (sync-codes) og grønne (video-cues) trekanter til at navigere rundt i din video. Vi ser på hvordan du tilføjer dem i afsnittet om [sync-codes og video-cues](#sync-codes).

Hvis du ikke vil se sync-codes eller video-cues så kan du bare klikke på knappen ”Sync-Codes” eller ”Cues”.

### Transskription

Så er vi kommet til transskriptionseditoren. Her skriver du din transskription eller redigerer i en transskription andre har lavet (inkl. AI baserede transskriptioner). Det ligner lidt et helt almindeligt word-dokument, men lad dig ikke narre. DOTE er bygget til at understøtte transskribering – intet andet. Herunder ser du et billede af editoren:

![Transskriptionseditoren.](images/transskriptionseditor.png){#fig:transskriptionseditor}

Øverst finder du forskellige grupperinger af funktioner:

- Sync codes – alt hvad der drejer sig om tid
  - Slå til/fra: DOTE synkroniserer afspilning af transskriptionen med mediefilen. Så følger teksten med, når du afspiller.
  - Tilføj standard sync-code på den linje din cursor er placeret på.
  - Tilføj ranged sync-code – du skal have markeret et segment i waveformen.
  - Slet sync-code
- Annotations – kommentarer til transskription (kræver licens)
  - Vis/skjul transcript-clips
  - Tilføj et transcript-clip
  - Slet et transcript-clip
- Search and replace
  - Søgefunktion
  - Erstatfunktion
- Formatering – det siger sig selv
  - Du kan lave understregninger af ord eller enkelte bogstaver med CTRL+U \[⌘+U\]. I Jefferson betyder det, at der bliver lagt tryk på.
- Display – DOTE giver dig feedback på din transskription
  - Vis/skjul advarsler (warnings) i din transskription
  - Vis/skjul fejl (errors) i din transskription
- Options
  - Her kan du tilpasse indstillingerne for den enkelte transskription

I de nyeste versioner af DOTE kan knapperne se lidt anderledes ud end på billedet, men grupperne er de samme.

#### Hvad betyder de røde og blå streger?

DOTE læser med, mens du skriver – lidt som stavekontrollen i Word.

- **Dobbelt rød streg** er en fejl. Det kan være et mellemrum hvor der skulle være en tab, eller et gradetegn der mangler sin makker som i linje 17 i +@fig:transskriptionseditor.
- **Bølget blå streg** er en advarsel. Kig på det, men det kan sagtens være i orden.

Hold musen over stregen, så fortæller DOTE, hvad der er galt, og tit også hvad du kan gøre ved det. Få styr på de røde streger, før du eksporterer, ellers kan linjenumre og layout blive noget rod.


## Start nyt projekt {#nyt-projekt .page_break_before}

Et projekt i DOTE er en mappe på din computer med dine optagelser og transskriptioner. Tommelfingerreglen er: én situation, ét projekt. Har du filmet tre gruppemøder, så laver du tre projekter. Har du filmet det samme møde med tre kameraer, så er det ét projekt.

For at komme i gang med et nyt projekt, så skal du vælge File → New project. Så åbner et vindue, og her gør du fire ting:

1.  Klik på ”Browse” og vælg hvor projektet skal gemmes på din computer. Vælg et sted, som ikke er koblet med en cloud service (OneDrive, iCloud, Dropbox, etc.). En cloud-mappe kan gøre DOTE langsom, og det er dine deltageres stemmer og ansigter du lægger op.
2.  Giv dit nye projekt et navn under ”Project name”. Brug situationen, fx ”Gruppemøde 3”.
3.  Giv transskriptionen et navn under ”Transcript name”. Du kan have flere transskriptioner i det samme projekt, så ”transskription” er et dårligt navn.
4.  Vælg konvention. Vi vælger Jeffersonian som standard. Du kan ændre det senere under ”Options” i transskriptionen.

Klik på ”Create”.

![Opret nyt projekt.](images/nyt-projekt.png){#fig:nyt-projekt}

### Importer mediefiler {#mediefiler}

Så har du lavet et projekt med en tilhørende transskription. Nu skal vi have tilknyttet de lyd- eller video-optagelser du skal arbejde med. I toppen af DOTE finder du ”Media Manager” – klik på den. Her kan du importere mediefiler ind i dit projekt (obs. DOTE laver en kopi af din mediefil, så vær opmærksom på plads).

1.  Klik på ”Import Media files” og lokaliser den eller de filer du vil arbejde med. Afhængig af størrelsen på filen kan det tage lidt tid.
2.  Tjek at der er flueben i ”Active” ud for den eller de filer du vil arbejde med.
3.  Har du filmet i 360 grader, så vælg ”360°” under ”Format”.
4.  Klik på ”Close”.

![Importer mediefiler i Media Manager.](images/importer-mediefiler.png){#fig:importer-mediefiler}

Så skulle du gerne se din video, og waveformen bliver tegnet fra venstre mod højre.

#### Hvilke filer kan DOTE lide?

- **Video:** MP4 med H.264 eller H.265. Det er det sikre valg.
- **Lyd:** WAV, MP3 eller OGG.
- **MOV:** pas på. En iPhone gemmer sine videoer som MOV, og det format kan få DOTE til at fryse. Lav videoen om til MP4 først, fx med [HandBrake](https://handbrake.fr). Det er gratis.

Har du flere optagelser af den samme situation, fx to kameraer og en mikrofon, så skal de være klippet til, så de starter og slutter samtidig. Det gør du i et videoredigeringsprogram, før du importerer dem. Ellers passer dine sync-codes kun til den ene af dem.

::: {.page_break_inside_avoid}

### Start ny transskription {#start-transskription}

#### Vælg Jefferson som standard

:::

Jefferson, hva for noget! Gail Jefferson udviklede de tegn, som samtaleanalytikere bruger til at vise, *hvordan* noget bliver sagt og ikke kun hvad der bliver sagt: pauser, overlap, tryk, tempo og styrke. Du kan bruge DOTE uden nogen form for transskriptionskonvention – så skriver du bare løs. Men hvis du vil udnytte DOTEs fulde potentiale, så skal du i gang med Jefferson (eller Mondada). Vi fokuserer udelukkende på Jefferson her, hvis du vil prøve Mondadas konventioner så se vores tutorial om det online.

Her er de tegn du får mest brug for:

| Tegn | Hvad betyder det? | Eksempel |
|:------------|:-----------------------------------|:-------------------------|
| `(.)` | Meget kort pause | `tre og så (.) når jeg sir` |
| `(0.5)` | Pause målt i sekunder | `(0.5)` |
| `[ ]` | Overlap: to taler samtidig | `ka[ffe med]` |
| `° °` | Sagt lavt eller hviskende | `°ja°` |
| `> <` | Hurtigere end resten | `>det ved jeg ikke<` |
| `< >` | Langsommere end resten | `<lad mig se>` |
| `:` | Lyden bliver trukket ud | `je:g` |
| `↑` `↓` | Tonen går op eller ned | `↑nå` |
| `=` | Ingen pause mellem to ytringer | `ja=` |
| `·h` | Indånding | `·h altså` |
| `(( ))` | Din egen kommentar | `((peger på skærmen))` |
| [ord]{.underline} | Tryk på ordet (understregning) | `tre to en` [Go]{.underline} |

Vil du have det hele med, så er den mest udførlige bog om emnet Hepburn og Boldens *Transcribing for Social Research* (Sage, 2017).

#### Metatekst

I toppen af transskriptionen i DOTE er det en god ide med lidt info: hvad er det for en optagelse, hvornår er den lavet, og hvem er med (brug pseudonymer). I DOTE skriver vi denne type info ved at bruge to // - så bliver teksten blå og DOTE ved at det er metatekst. Det er vigtigt, når vi skal eksportere vores transskription senere, for her vælger du, om metateksten skal med. Og det er sådan set også fedt nok at vide hvad transskriptionen handler om – også hvis man skal sende sin transskription til andre i ens projektgruppe.

![Metatekst skrives efter //.](images/metatekst.png){#fig:metatekst}

Du kan også bruge // midt i transskriptionen, hvis du vil skrive en note til dig selv.

#### Initialer : tabs

For at DOTE kan hjælpe dig bedst muligt, så skal du simpelthen følge denne struktur: initialer, kolon og så én tab. Det ser sådan ud:

![Strukturen initialer: tabs.](images/initialer-tabs.png){#fig:initialer-tabs}

Hvis ikke teksten bliver grøn, så har du lavet en fejl fx brugt space i stedet for tabs. Det går ikke → se linje 14.

To ting mere om den tab:

- En linje uden initialer starter også med en tab. Det gælder pauser, kommentarer og når den samme person fortsætter på en ny linje. Se linje 13.
- Hold initialerne korte. Der er som standard plads til 8 tegn i kolonnen.

#### Transskriber

Så er det bare med at komme i gang. DOTE tilføjer automatisk linjenumre til hver linje, så det skal du ikke tænke på. Du skal derimod bare skrive det du kan høre (og se) og følge Jeffersons konventioner. Afspil et par sekunder, sæt på pause, skriv, hop et sekund tilbage og lyt igen. Når du har skrevet de første initialer, så foreslår DOTE dem selv, næste gang du starter på en linje.

Jamen hovsa – DOTE kan hjælpe dig med at følge Jeffersons konventioner. Kan du fx huske genvejstasten til gradetegn? Nej, vel. DOTE kan hjælpe dig – bare skriv s – så kommer DOTE med et forslag. Vælg ”soft”.

![DOTE foreslår Jefferson-symboler.](images/jefferson-forslag.png){#fig:jefferson-forslag}

Så har du brugt det rigtige tegn til at vise at ord/sætninger bliver sagt hviskende eller lavt. DOTE hjælper dig med mange andre symboler og tegn, så du kan følge Jefferson. Skriv f for hurtigt (fast) eller p for tonehøjde (pitch).

Et lille opdigtet eksempel. Læg mærke til at de to firkantede parenteser står lige under hinanden:

```
// Gruppemøde 3 (opdigtet eksempel)
// ANN og BOB er studerende
ANN:    skal vi starte?
        (0.5)
BOB:    ja (.) jeg har ka[ffe med]
ANN:                     [°super°]
```

Husk at gemme med CTRL+S \[⌘+S\]. Det gør DOTE ikke af sig selv. Og sæt sync-codes undervejs og ikke til sidst.


## Sync-codes og video-cues {#sync-codes .page_break_before}

Kender du det? Du er til vejledning, og din vejleder vil lige se det sted i videoen, som linje 212 handler om. Så begynder du at spole. Med sync-codes klikker du på linjen, og så er I der.

En sync-code er et bogmærke. Den binder en linje i din transskription sammen med et tidspunkt i din optagelse. Du skal også bruge dem, hvis du vil merge transskriptioner eller lave undertekster.

### Tilføj en sync-code

1.  Spol hen til det sted, hvor linjen starter, og sæt på pause.
2.  Klik på linjen i transskriptionen.
3.  Tryk CTRL+M \[⌘+M\].

Så kommer der et lille ur ud for linjen (se +@fig:initialer-tabs) og en lilla trekant i bunden af waveformen. Fra nu af kan du klikke på uret, og så hopper DOTE til det sted i optagelsen.

Er det svært at ramme starten præcist? Brug CTRL+SHIFT+SPACE \[⌘+⇧+N\]. Den afspiller, og når du trykker pause, hopper den tilbage til der, hvor du startede. Så kan du lytte dig frem.

Hvor mange skal du sætte? Til at finde rundt er det nok med en for hver ny sekvens. Skal du lave undertekster, så skal der være en for hver ny taletur og hver pause på sin egen linje.

### Ranged sync-code: fra og til

En almindelig sync-code har kun et startpunkt. En ranged sync-code har både start og slut.

1.  Hold SHIFT nede og træk hen over waveformen, så du har markeret det stykke linjen dækker.
2.  Klik på linjen i transskriptionen.
3.  Tryk CTRL+ALT+M \[⌘+⌥+M\].

Den er god til en bestemt gestus eller en lang pause, hvor det betyder noget, hvornår den slutter. Ellers klarer du dig fint med de almindelige.

### Flyt og slet

- **Flyt i tid:** træk i den lilla trekant på waveformen. Skal den kun flyttes en lille smule, så vælg den og tryk CTRL+H \[⌘+H\] for at gå tilbage eller CTRL+L \[⌘+L\] for at gå frem. På Mac er ⌘+H også genvejen til at minimere vinduet. Forsvinder DOTE, så træk i trekanten i stedet.
- **Flyt til en anden linje:** træk uret op eller ned.
- **Slet:** klik på linjen og derefter på den lille skraldespand under ”Sync Codes”. Genvejen er CTRL+SHIFT+M \[⌘+⇧+M\]. I ældre versioner af DOTE tilføjede den en ranged sync-code, så pas på, hvis du har den i fingrene.

En sync-code kan ikke flyttes forbi den næste. Tiden går kun den ene vej.

Pas på når du sletter en hel linje, for så ryger dens sync-code med. Har du flyttet en sync-code ved en fejl, så hjælper CTRL+Z \[⌘+Z\] ikke. Brug de lilla fortryd-knapper ved waveformen eller Undo Manager.

### Lad teksten følge med

Når du har sat sync-codes, så klik på den første knap under ”Sync Codes”. Så markerer DOTE de linjer du hører lige nu og ruller selv med ned. Den er god, når du læser korrektur.

### Video-cues: din egen klipper

Sync-codes styrer teksten. Video-cues styrer billedet. Med en video-cue fortæller du DOTE, at videoen skal zoome ind på hænderne ved 0:42 og ud igen ved 0:51, hver gang du afspiller. Det er smart til analysen, og det er smart, når du skal vise data for andre.

1.  Klik på ”Cues” til højre på tidslinjen, så du kan se de grønne video-cues.
2.  Slå også ”Cues” til i toppen af videopanelet. Ellers følger videoen ikke dine cues.
3.  Spol hen til stedet og sæt på pause.
4.  Zoom ind (rul med musen eller to fingre på touchpad), og træk billedet på plads.
5.  Klik på plusset i det grønne felt til højre på tidslinjen.
6.  Vælg om skiftet skal være et klip (jump cut) eller en glidende bevægelse (smooth transition). Den glidende tager 2 sekunder som standard.

Du får en grøn trekant i toppen af waveformen. Husk at sætte en video-cue mere, når du vil ud i totalen igen.


## Importer {.page_break_before}

Du har modtaget en transskription fra en studiekammerat eller en AI. What to do?

Du klikker på ”Import” i top bjælken. Så åbner ”Import into DOTE”, som guider dig igennem importen i tre trin. I første trin vælger du, hvilket format filen har – og så klikker du på ”Continue” ud for det rigtige format. I andet trin finder du filen under ”Source File”, og så klikker du på ”Start Import”. Er du i tvivl, så klik på det lille i'et ud for formatet, så får du flere detaljer.

![Import into DOTE – vælg formatet på den fil du vil importere.](images/import-format.png){#fig:import-format}

### DOTE Project og DOTE Transcript

Som studerende er det især de to første formater du får brug for:

- **DOTE Project (.doteProject)** – et helt DOTE-projekt med det hele. Det er det du skal vælge, når en fra din projektgruppe sender dig sit projekt, eller når du vil åbne et projekt du selv har eksporteret, fx fra en anden computer. Under ”Unpack Directory” vælger du, hvor projektet skal ligge. Husk: ikke i skyen.
- **DOTE Transcript (.dote)** – en enkelt transskription i DOTEs eget format. Det er det du skal vælge, når en studiekammerat sender dig den del af transskriptionen, som vedkommende har lavet. Du skal have det projekt åbent, som den hører til, og det skal være med den samme optagelse. Når transskriptionen er importeret i dit projekt, så kan du merge jeres transskriptioner sammen (se afsnittet om at [samarbejde og merge transskriptioner](#samarbejde)).

Pas på fluebenet ”Overwrite”. Det overskriver det du har i forvejen med samme navn, og det kan ikke fortrydes. Giv hellere det nye et andet navn.

### Andre formater

DOTE kan også importere en række andre formater:

| Format | Filtype | Hvornår? |
|---|---|---|
| Basic Text File | .txt, .rtf | Almindelig tekst eller en rtf-fil, fx fra Word |
| SRT Subtitle | .srt | Undertekstfiler – fx fra et automatisk transskriptionsværktøj |
| CLAN / CHAT Transcript (Experimental) | .cha | Transskriptioner fra CLAN |
| ELAN Transcript (Experimental) | .eaf | Annotationer fra ELAN |
| Whisper Format | .whisper, .whisperx, .dote, .json | AI-transskriptioner fra Whisper |
| Transcript Clips (JSON) | .json | Transcript-clips (annotationer) |

Formater markeret med *Experimental* er stadig under udvikling – så tjek din transskription grundigt efter importen.

### Har du brugt en AI?

Whisper kan give dig en grov transskription, og DOTE kan lave tidspunkterne om til sync-codes, når du importerer. Smart. Men Whisper skriver kun ordene, og ”øh” og gentagelser forsvinder tit. Pauser, overlap, tryk og tempo skal du selv lytte dig til.

Og inden du sender en optagelse til en AI-tjeneste på nettet: har dine deltagere sagt ja til det?

## Eksporter

I DOTE kan du nemt eksportere dit arbejde. Klik på ”Export” i top bjælken. Det foregår i tre trin ligesom import: vælg format, vælg indstillinger og klik på ”Start Export”.

![Export Data – vælg hvad du vil eksportere til.](images/eksport-format.png){#fig:eksport-format width="75%"}

| Du vil... | Vælg |
|:-------------------------------------------|:---------------------------|
| have transskriptionen med i din rapport | RTF Document (.rtf) |
| sende hele projektet til en anden, eller tage en backup | DOTE Project (.doteProject) |
| sende din del til en, der allerede har projektet | DOTE Transcript (.dote) |
| have undertekster på din video | SRT Subtitle (.srt) |

### Eksporter transskriptioner til Word {#eksporter-word}

De fleste studerende arbejder med mindre udsnit af deres grovtransskriptioner i deres projektrapporter. Derfor kan du med DOTE eksportere din transskription til rtf (en fil der kan læses af Word). Du kan vælge at eksportere hele din transskription eller specifikke dele. Lad os se hvordan.

1.  Vil du kun have et udsnit med, så marker linjerne i transskriptionen først.
2.  Klik på ”Export” og derefter på ”Continue” ud for ”RTF Document”.
3.  Klik på ”Browse”, og vælg hvor filen skal ligge, og hvad den skal hedde.
4.  Vælg indstillinger (se nedenfor). Til højre kan du hele tiden se, hvordan det kommer til at se ud.
5.  Klik på ”Start Export”. Når der står ”Export complete”, så ligger filen klar.

![Export RTF Document – indstillinger til venstre og preview til højre.](images/eksport-rtf.png){#fig:eksport-rtf}

De fire indstillinger du skal kende:

- **Export only selected lines in transcript:** tag kun de linjer med, du har markeret. Linjenumrene starter forfra med 1.
- **Keep syntax highlighting:** behold farverne fra DOTE. Slå det fra, hvis din rapport skal være sort/hvid.
- **Keep technical comments:** tag det med, du har skrevet efter //. Det er slået fra som standard, så din metatekst ryger ikke med ved en fejl.
- **Line numbering:** vælg ”All”, så har hver linje et nummer du kan henvise til i din analyse.

Skal dit udsnit have de samme linjenumre som i DOTE, fx 212 til 230? Så eksporter hele transskriptionen, og sæt flueben ved både ”Keep technical comments” og ”Number the metadata lines”. Ellers tæller DOTE ikke din metatekst med, og så passer numrene ikke. Bagefter kopierer du udsnittet fra Word-dokumentet.

#### Når du er i Word

Kender du det? Overlappene stod så flot i DOTE, og i rapporten er det hele skredet. Det skyldes næsten altid skrifttypen.

- **Behold en skrifttype, hvor alle tegn er lige brede.** DOTE bruger Courier New. Consolas fylder lidt mindre og er også god. Skifter du til Times New Roman eller Calibri, så skrider dine overlap.
- **Hold øje med lange linjer.** Knækker en linje i Word, så passer resten heller ikke. Gør skriften mindre, eller del linjen i DOTE og eksporter igen.
- **Slå stavekontrollen fra** for transskriptionen. Word forstår ikke Jefferson.

### Eksporter projekt eller transskriptioner

Skal en anden arbejde videre i DOTE, så vælger du ”DOTE Project” eller ”DOTE Transcript”. Du vælger selv, hvad der skal med:

- **Mediefiler (kun projekt):** skal med første gang du sender projektet. Så kan filen godt blive stor, og så dur mail ikke. Brug fx [FileSender](https://filesender.deic.dk).
- **Checkpoints og autobackups:** tænk dig om. De indeholder gamle udgaver af din transskription. Har du skrevet deltagernes rigtige navne og rettet dem til pseudonymer senere, så ligger de rigtige navne der stadig.

Filen er pakket, men den er ikke krypteret. Alle der får fat i den, kan åbne den. Så del den kun med dem, der må se dine data.

### Eksporter undertekster

Vil du vise dit klip med undertekster til en fremlæggelse, så vælg ”SRT Subtitle”. Det kræver, at der er en sync-code på hver ny taletur og på hver pause med sin egen linje, for det er dem der bestemmer, hvornår teksten skifter. DOTE fjerner selv fx overlap-parenteserne, men kig previewet igennem, før du eksporterer. Læg srt-filen i samme mappe som videoen, og giv de to filer det samme navn, så finder fx [VLC](https://www.videolan.org) selv underteksterne.


## Samarbejd og merge transskriptioner {#samarbejde .page_break_before}

Transskribering tager tid – og det går hurtigere, når I er flere om det. Med DOTE kan du samarbejde med andre om en transskription: I deler optagelsen op, transskriberer hver jeres del, og bagefter merger I jeres transskriptioner sammen til én samlet transskription. Det kræver DOTE 2.0 og en licens hos den, der merger.

### Del arbejdet op

Inden I går i gang, så aftal hvem der transskriberer hvilken del af optagelsen – fx at du tager de første 15 minutter, og din studiekammerat tager resten. Aftal også hvilke initialer I bruger, og hvor detaljeret I transskriberer. Ellers får I to meget forskellige halvdele.

1.  Én af jer laver projektet, importerer optagelsen og eksporterer det hele som ”DOTE Project” (se [Eksporter](#eksporter)).
2.  Alle andre importerer projektet på deres egen computer.
3.  Hver af jer laver jeres egen transskription i DOTE med jeres eget navn i titlen, fx ”Gruppemøde 3 ANN”. Og I husker at sætte [sync-codes](#sync-codes) i jeres transskription undervejs, men kun i jeres egen del.
4.  Når du er færdig, så eksporterer du din del som ”DOTE Transcript” og sender den til den, der skal samle. Den fil er lille, så den kan sendes på mail.

Læg ikke projektet i en delt mappe, hvor I arbejder i det samtidig. DOTE er ikke Google Docs, og I kan komme til at overskrive hinandens arbejde.

### Merge transskriptionerne

Når I er færdige, så samler du transskriptionerne i samme projekt: importer dem én ad gangen som ”DOTE Transcript”. ”Merge Transcripts” gemmer sig under ”Project info” i top bjælken (nummer 7). Her ser du alle transskriptioner i projektet og hvilket tidsrum de dækker (fra første til sidste sync-code).

![Merge Transcripts – vælg de transskriptioner, der skal merges.](images/merge-transcripts.png){#fig:merge-transcripts width="45%"}

1.  Sæt flueben ud for de transskriptioner, du vil merge. Den første du vælger, får mærket ”Source Settings”. Det er dens indstillinger (konvention, tabs og skriftstørrelse), som den samlede transskription får.
2.  Giv den nye transskription et navn under ”New Transcript Name”.
3.  Klik på ”Merge”.

DOTE laver så en ny transskription, hvor jeres dele er sat sammen i rækkefølge efter sync-codes. De gamle transskriptioner ligger der stadig. Læs overgangene igennem bagefter, for det er dér, der ryger en linje eller kommer en for meget.

### Pas på dine sync-codes

Det er sync-codes der styrer, hvordan DOTE sætter transskriptionerne sammen. Derfor er det vigtigt at være opmærksom på to ting:

- **Sync-codes må ikke overlappe hinanden.** Hvis din del går fra 0:00 til 15:00, så skal din studiekammerats første sync-code ligge efter 15:00. Overlapper tidsrummene, så kan DOTE ikke vide, hvilken linje der kommer først.
- **En transskription uden sync-codes kan ikke merges.** Den bliver vist med gråt og teksten ”No sync-codes” – som ”test” i +@fig:merge-transcripts. Tilføj sync-codes til den, før du prøver igen.


## Tips og tricks {.page_break_before}

Her kommer en kort samling med mine bedste tips og tricks. Du kan finde mange flere i vores [help-guide](https://bigsoftvideo.github.io/DOTE/tips.html).

### Transskriber i loop

Kender du det? Du spoler tilbage, lytter, spoler tilbage, lytter – og spoler tilbage igen. Det kan DOTE gøre for dig. Sæt et startpunkt med CTRL+ALT+SPACE \[⌘+⌥+N\] og et slutpunkt med samme genvej. Så afspiller DOTE det udsnit igen og igen. Du sætter loopet på pause og starter det igen med CTRL+SPACE \[⌘+N\], og du fjerner det igen med CTRL+ALT+SPACE \[⌘+⌥+N\] (nogle gange skal du trykke to gange). Husk at sætte sync-codes undervejs. Super fed funktion.

### Find det rigtige symbol

Du behøver ikke kunne alle Jeffersons symboler udenad. Tryk CTRL+ENTER \[⌘+ENTER\] i transskriptionen – så får du en liste med alle symbolerne. Symboler der hører sammen i par, fx `(( ))`, sætter DOTE selv ind.

### Lad DOTE rette dine overlap

At få overlap til at stå lige under hinanden er træls. Klik i den linje hvor overlappet er, så dukker der en lille pære op. Klik på pæren eller tryk CTRL+. \[⌘+.\] – så retter DOTE overlappet for dig. Det går ikke altid helt rigtigt i meget komplicerede tilfælde, så kig lige efter.

### Tabs – kun ét sted

Den gyldne regel: initialer, kolon og så én tab. Det er det eneste sted du må bruge tabs. Inde i selve teksten bruger du mellemrum – også når du skal have overlap til at stå på linje. Bruger du tabs inde i teksten, så kan DOTE ikke hjælpe dig.

### Del dine linjer selv

DOTE laver ikke automatisk linjeskift. Det er dig der bestemmer hvor en linje slutter. Den lodrette streg i editoren (som standard ved 70 tegn) er kun en hjælpelinje – men det er en god idé at holde sig inden for den, hvis transskriptionen skal med i din rapport.

### Gem – og tag backup

DOTE gemmer ikke dit arbejde i skyen, men på din computer. Og autobackup er ikke det samme som at gemme – autobackup tager kun en kopi med et vist interval (som standard hvert 5. minut). Så husk at gemme, og lav et checkpoint med en kort besked, når du er færdig for i dag. Tag også jævnligt en backup af dit projekt et andet sted – DOTE kan ikke gendanne et projekt du har slettet.

### Copy/paste mister noget på vejen

Når du kopierer tekst i DOTE, så kommer understregninger, sync-codes og video-cues ikke med. De sidder fast i transskriptionen og følger ikke med teksten. Skal du bruge et udsnit med understregninger i din rapport, så [eksporter til Word](#eksporter-word) i stedet for at kopiere.

### Start en ny transskription med de samme sync-codes

Skal du transskribere den samme optagelse på en ny måde – fx med Mondada i stedet for Jefferson – så behøver du ikke sætte alle sync-codes igen. Vælg File → Save As New Transcript, fjern fluebenet ved Copy Transcript text og behold Copy Sync-codes. Smart.

### Ret mange steder på én gang

Har du stavet et navn forkert 40 gange? Marker ordet – så kan du se alle de steder det står i transskriptionen. Højreklik og vælg Change All Occurrences, så kan du rette dem alle på én gang.

### Videoen vil ikke importeres

Hvis DOTE ikke vil importere din video, eller waveformen mangler, så tjek under Settings at FFmpeg er installeret – der er en knap til det. Genstart DOTE og prøv igen. Hjælper det ikke, så kan du konvertere videoen med fx [HandBrake](https://handbrake.fr). Meget store videoer (over 4K) kan også give problemer.

### Alt er for småt (eller for stort)

F10 zoomer ind på hele DOTE og F9 zoomer ud. Vil du kun have større tekst i transskriptionen, så ændrer du skriftstørrelsen under Options i transskriptionen. På nogle bærbare skal du holde FN nede for at bruge F-tasterne.


## Versionshistorik {#versionshistorik .page_break_before}

Guiden er *permanent beta* – den bliver opdateret, når DOTE bliver opdateret. Her kan du se hvad der er nyt i hver version. Har du en gammel PDF liggende, så tjek om der er kommet en nyere version: den nyeste version finder du altid via [DOI'en](https://doi.org/10.5281/zenodo.23417099) eller på [hjemmesiden](https://codeslayer84.github.io/DOTEQUICK/).

Vil du have besked, når der kommer en ny version? Så kan du følge guiden med [RSS](https://github.com/codeslayer84/DOTEQUICK/releases.atom) – fx i Outlook eller din RSS-læser. Har du en GitHub-konto, så kan du også klikke på *Watch → Custom → Releases* på [guidens GitHub-side](https://github.com/codeslayer84/DOTEQUICK).

### Version 1.6 – 30. december 2026

- Rettet: genvejen til ranged sync-codes er CTRL+ALT+M \[⌘+⌥+M\]. Den genvej der stod i version 1.5, sletter linjens sync-code.
- Rettet: du kan åbne ”Speed” med CTRL+0 \[⌘+0\].
- Overskrifter står ikke længere alene nederst på en side i PDF'en.

### Version 1.5 – 30. december 2026

- Nye afsnit: ”Har du travlt?” og ”Sync-codes og video-cues”.
- Eksport er skrevet færdig: Word, projekt, transskription og undertekster.
- Tabel med de Jefferson-tegn du får mest brug for.
- Installation, licens, genveje og samarbejde er rettet til og gjort mere præcise.

### Version 1.4 – 19. oktober 2026

- Nyt afsnit: Versionshistorik – og versionsnummer på forsiden.
- Du kan nu følge nye versioner med RSS.

### Version 1.3 – 18. oktober 2026

- Nyt afsnit: Tips og tricks.

### Version 1.2 – 17. oktober 2026

- Nyt afsnit: Capture – tag et screenshot fra videoen.
- Nyt afsnit: Samarbejd og merge transskriptioner.
- Import er udvidet med DOTE Project, DOTE Transcript og de andre formater.
- PDF'en hedder nu ”Quickguide til DOTE 2.0.pdf”.

### Version 1.1 – 16. oktober 2026

- Guiden har fået en DOI, så du kan citere den.

### Version 1.0 – 16. oktober 2026

- Første version af guiden som hjemmeside og PDF.


## Referencer {.page_break_before}

<!-- Explicitly insert bibliography here -->
<div id="refs"></div>

