# Refleksjonsrapport – Programmering med KI (IBE160)

## 1. Gruppeinformasjon

**Gruppenavn:** G123 – DVR (IBE160 Kursassistent)

**Gruppemedlemmer:**
- Majlinda Gjika – (GitHub: Maj-linda)
- Djani Husomanovic – (GitHub: Djahus)
- Ronja Flack Sandven – (GitHub: ronjafshimolde)
- Vilde G Viggen – (GitHub: TesAgi)

**Dato:** 15.12.2026

---

## 2. Utviklingsprosessen

### 2.1 Oversikt over prosjektet
I emnet IBE160 Programmering med KI har vi laget **IBE160 Kursassistent**, en KI-basert chatbot som hjelper studenter med å finne informasjon i emnet *IBE160 Programmering med KI* ved Høgskolen i Molde. Målet med applikasjonen er å gjøre det raskere og enklere for studenter å finne svar i forelesningsnotater, oppgavebeskrivelser og FAQ-er uten å måtte lete manuelt gjennom mange ulike filer i Canvas.

I stedet for å bruke generelle søkemotorer som ofte gir svar som ikke passer for dette spesifikke emnet, kan studenten stille spørsmål med egne ord. Kursassistenten bruker RAG (Retrieval-Augmented Generation) for å hente relevante tekstutdrag fra emnets kunnskapsbase og lage et kort svar basert på dette materialet. Hvert svar skal vise hvilken kilde informasjonen er hentet fra slik at studenten kan sjekke kilden selv. Hvis kunnskapsbasen ikke inneholder svaret, skal assistenten gi tydelig beskjed om det i stedet for å gjette. Første versjon er begrenset kun til IBE160 for å holde datamengden oversiktlig og gjøre det lettere å teste kvaliteten på svarene.

### 2.2 Arbeidsmetodikk
Vi organiserte arbeidet med inspirasjon fra smidig utvikling og BMAD-metodikken, der vi skrev ned plan, mål og arkitektur i Markdown-filer før vi begynte å sette sammen koden.

- **Oppgavefordeling:** Arbeidet ble delt inn i ulike deler basert på planlegging, kode og dokumentasjon:
  - *Planlegging og krav (`product-brief-kurs-faq-chatbot.md`, `PLAN.md`):* Definere målgruppe, brukerbehov, tekniske valg og strukturere student-FAQ-er.
  - *Brukergrensesnitt (`app.py`):* Sette opp selve chat-grensesnittet i Streamlit med tittel og enkel visning for brukeren.
  - *Kjernelogikk og retrieval (`src/`):* Modulær oppdeling for innlasting av dokumenter (`ingest.py`), lagring i vektordatabase (`store.py`), søk (`retrieve.py`), svargenerering (`generate.py`) og anonym logging (`query_log.py`).
  - *Testing og dokumentasjon (`tests/`, `eval/`, `README.md`, `CLAUDE.md`):* Oppsett av tester med `pytest`, evalueringssett i `eval/testset.yaml` og veiledning for å kjøre appen lokalt.
- **Samarbeidsverktøy:** Vi brukte **GitHub** (repository `G123-husomanovic-sandven-viggen`) og **GitHub Desktop** for versjonskontroll, og **Canvas** for emneinformasjon og kontakt. GitHub gjorde det mulig å følge med på endringer og dokumentasjon underveis selv om vi jobbet på ulike tidspunkter.
- **KI-verktøy i prosessen:** KI ble brukt som støtte gjennom hele prosessen – til å strukturere product brief og utviklingsplan, foreslå Python-kode, skrive installasjonsveiledning og hjelpe til med feilsøking.

### 2.3 Teknologi og verktøy
Vi valgte verktøy som gjør at applikasjonen kan kjøres lokalt på vanlig PC eller Mac uten behov for egne eksterne servere:

- **Frontend:** **Streamlit** (`app.py`) – valgt fordi det gir et enkelt chat-grensesnitt i ren Python uten at vi måtte bygge en egen frontend i HTML/JavaScript fra bunnen av.
- **Backend:** **Python 3.12** med en ryddig mappestruktur under `src/` (`ingest.py`, `store.py`, `retrieve.py`, `generate.py` og `query_log.py`).
- **Database og embeddings:** **ChromaDB** (lokal og persistent vektordatabase) kombinert med en lokal flerspråklig embedding-modell via **`fastembed`**, som fungerer godt på norsk og kjører uten behov for PyTorch.
- **KI-verktøy:** **Anthropic Claude API** (`claude-opus-5`) for å generere svar med innebygd støtte for kildehenvisninger (*citations*), lagt bak en egen funksjon slik at man også kan teste med en lokal modell (Ollama) ved behov. Under utvikling brukte vi **Claude** og **Gemini** som hjelpemidler.
- **Andre verktøy:** **Visual Studio Code (VS Code)**, **GitHub Desktop**, **`uv`** og **`venv`** for pakkehåndtering (`requirements.txt`), samt **`pytest`** (`pytest.ini`) og YAML-filer i `data/` og `eval/` for kildemetadata og testspørsmål.

### 2.4 Utviklingsfaser

**Fase 1: Planlegging og kravspesifikasjon**
- *Hva vi gjorde i denne fasen:* Vi startet med å beskrive problemet studenter opplever når de leter etter informasjon i IBE160, og skrev dette ned i `product-brief-kurs-faq-chatbot.md`. Deretter laget vi `PLAN.md` med tabell over tekniske valg og mappestruktur, oppdaterte FAQ-spørsmålene og la inn regler for prosjektet i `CLAUDE.md` og `README.md`.
- *Hvordan vi brukte KI her:* Vi brukte KI til å rydde opp i strukturen på dokumentene, utvide listen med typiske student-FAQ-er og formulere kravene til hvordan chatboten skal oppføre seg når den ikke finner svar i materialet.
  - *Prompt brukt i planlegging:* `"Lag en strukturert product brief i Markdown for en KI-basert kursassistent i faget IBE160. Assistenten skal kun svare basert på utdelt kursmateriale, alltid oppgi kilder, og tydelig si ifra hvis svaret ikke finnes i kunnskapsbasen."`
  - *Prompt for FAQ:* `"Utvid student-FAQ-en for et innføringskurs i programmering med KI med typiske spørsmål om innleveringer, API-nøkler, RAG og Python-oppsett."`

**Fase 2: Utvikling og oppsett**
- *Hva vi gjorde i denne fasen:* Vi satte opp prosjektstrukturen i GitHub med `app.py` (konfigurert med `st.set_page_config(page_title="IBE160 Kursassistent")`), samt struktur for `src/`, `data/raw/`, `data/sources.yaml`, `eval/` og `tests/`. Vi sørget også for sikker oppsett av miljøvariabler ved å lage `.env.example` for `ANTHROPIC_API_KEY` og dokumentere installasjon med både `uv` og vanlig `venv` i `README.md`.
- *Hvordan vi brukte KI her:* KI ble brukt til å generere utkast til Python-filer, sette opp `pytest`-struktur og skrive tydelige steg-for-steg-kommandoer i `README.md`.
  - *Prompt for kode og struktur:* `"Lag en oversiktlig mappestruktur for en RAG-chatbot i Python med Streamlit og ChromaDB. Del logikken inn i separate filer for ingest, store, retrieve, generate og logging, og lag et oppsett for eval med testset.yaml."`
  - *Prompt for systeminstruks:* `"Skriv en systemprompt for Claude API-et som sikrer at svarene kun hentes fra konteksten i data/, og at modellen sier tydelig ifra dersom svaret ikke finnes i kildene."`

---

## 3. Utfordringer og løsninger

### 3.1 Tekniske utfordringer

**Utfordring 1: Unngå at modellen gjetter eller bruker ekstern kunnskap**
- *Problem:* Språkmodeller ønsker som regel alltid å gi et svar, og i tidlige tester kunne modellen bruke generell kunnskap utenfor IBE160-materialet når den ikke fant direkte treff i dokumentene.
- *Løsning:* Vi la inn en egen terskel for treff i søkesteget (`src/retrieve.py`) og en streng instruks i `src/generate.py` om at modellen kun skal bruke konteksten som sendes med, og ellers svare at informasjonen ikke finnes i kursmateriellet.
- *KI sin rolle:* KI hjalp oss med å forbedre formuleringen i systemprompten slik at modellen følger reglene mer konsekvent.

**Utfordring 2: Navnekonflikter og sikker håndtering av API-nøkler**
- *Problem:* Under planleggingen av filstrukturen oppdaget vi at en fil med navn `logging.py` ville kollidere med Python sin egen innebygde `logging`-modul. I tillegg måtte vi sikre at ingen lastet opp sin personlige `ANTHROPIC_API_KEY` til GitHub, samtidig som faglærer enkelt kan teste appen med egen nøkkel.
- *Løsning:* Vi ga loggfilen navnet `src/query_log.py` i stedet, la `.env` inn i `.gitignore` og opprettet `.env.example` med kun variabelnavnet.
- *KI sin rolle:* KI pekte på navnekonflikten med Python sitt standardbibliotek og hjalp oss med å skrive tydelige instruksjoner for `.env` og virtuelt miljø i `README.md`.

### 3.2 Samarbeidsutfordringer
- *Utfordringer:* Som nettstudenter med ulike hverdager og timeplaner var det til tider vanskelig å få til tett kommunikasjon i sanntid. Særlig i dagene rett før innleveringsfristen den 15. desember opplevde vi manglende respons i gruppen når vi skulle koordinere ferdigstillelsen av refleksjonsrapporten og gruppeoppsettet i WISEflow.
- *Hvordan vi løste det:* Gjennom semesteret brukte vi GitHub som felles arbeidsområde der vi kunne se hverandres commits og planer i `PLAN.md` og `README.md`. For å sikre at innleveringen ble klar til fristen, ble det sendt påminnelser til gruppen i Canvas, samtidig som refleksjonsrapporten ble skrevet ferdig basert på arbeidet og dokumentasjonen som lå i repositoryet.

### 3.3 KI-spesifikke utfordringer
- *Utfordringer:* KI foreslo av og til unødvendig tunge løsninger (for eksempel biblioteker som krever PyTorch, noe som skaper problemer på eldre Intel-Mac-er) eller genererte kode som ikke passet helt med filnavnene vi hadde bestemt i `PLAN.md`.
- *Hvordan vi håndterte disse:* Vi la inn prosjektreglene i `CLAUDE.md` slik at KI hadde fast kontekst om prosjektet, og valgte lettere alternativer som `fastembed` og lokal `ChromaDB` etter å ha vurdert forslagene kritisk.

---

## 4. Kritisk vurdering av KI sin påvirkning

### 4.1 Fordeler med KI-assistanse
KI gjorde at vi kom mye raskere i gang enn vi ville gjort på egen hånd. Det sparte oss for mye tid når vi skulle sette opp `README.md`, strukturere `PLAN.md`, lage maler for Python-moduler og sette opp `pytest`-tester. For oss med mindre erfaring i programmering fungerte KI også som en nyttig forklaringspartner som gjorde det lettere å forstå hvordan deler som embeddings, vektordatabaser (ChromaDB) og API-kall henger sammen i praksis.

### 4.2 Begrensninger og ulemper
Ulempen med KI er at det er lett å bli for avhengig av ferdige forslag uten å forstå alt som skjer i koden. Når KI genererer mye kode på én gang, blir det vanskeligere å feilsøke hvis noe ikke virker. Vi merket også at KI ofte foreslår veldig standardiserte løsninger hvis man ikke gir den tydelige rammer og krav først.

### 4.3 Sammenligning: Med og uten KI
Uten KI ville dette prosjektet tatt mye lengre tid, og vi hadde sannsynligvis bare rukket å lage et veldig enkelt tekstbasert program i Python uten Streamlit-grensesnitt, ChromaDB eller automatisert evaluering. Med KI fikk vi på plass en mye bedre arkitektur og dokumentasjon, men det krevde at vi leste gjennom forslagene og tilpasset dem til vårt faktiske oppsett.

### 4.4 Samlet vurdering
Alt i alt har KI vært en veldig god støtte i prosjektet. Den viktigste lærdommen er at KI fungerer best når vi selv har gjort et godt forarbeid med planlegging og struktur, og når vi bruker KI steg for steg i stedet for å be den lage alt på én gang.

---

## 5. Etiske implikasjoner

### 5.1 Ansvar og eierskap
Selv om KI hjelper til med å skrive kode, er det alltid vi som utviklere som har ansvaret for at applikasjonen virker som den skal. Hvis kursassistenten gir feil svar om en eksamensdato eller et arbeidskrav, er det vårt ansvar å ha lagt inn riktige kilder og gode nok begrensninger i systemet. Kvalitet sikres gjennom testing (`pytest`), evaluering (`eval/`) og ved at brukeren alltid får se kilden bak svaret.

### 5.2 Transparens
Det er viktig å være åpen om når KI er brukt, både i utviklingen og overfor brukerne av appen. I vårt prosjekt dokumenteres KI-bruken i GitHub-historikken, i denne rapporten og i KI-erklæringsskjemaet i WISEflow. Hvis man skjuler KI-bruk, blir det vanskelig å vurdere reell læring og kompetanse.

### 5.3 Påvirkning på læring og kompetanse
Hvis man bruker KI til å kopiere ferdige løsninger uten å lese og teste dem, risikerer man å lære lite grunnleggende programmering og feilsøking. Den beste måten å bruke KI på som student er å be den forklare hvordan koden fungerer, og selv ha kontroll på filstruktur, tester og kravspesifikasjon.

### 5.4 Arbeidsmarkedet
Bruk av KI vil endre hvordan utviklere jobber fremover. Enkle rutineoppgaver vil gå raskere, mens det blir enda viktigere å kunne planlegge gode systemer, forstå brukerens behov, sikre personvern og kontrollere kvaliteten på det KI produserer.

### 5.5 Datasikkerhet og personvern
I dette prosjektet delte vi kun åpent kursmateriell, FAQ-er og vanlig programkode med KI-verktøyene, og ingen personopplysninger eller sensitive data. Vi passet også på å holde API-nøkler utenfor GitHub ved hjelp av `.gitignore` og `.env`.

---

## 6. Teknologiske implikasjoner

### 6.1 Kodekvalitet og vedlikehold
KI-generert kode kan bli uoversiktlig hvis ulike filer skrives på forskjellige måter uten en felles plan. Ved å dele opp koden i små, tydelige moduler under `src/` og bruke `CLAUDE.md` og `PLAN.md` som rettesnor, blir prosjektet mye enklere å forstå og vedlikeholde videre.

### 6.2 Standarder og beste praksis
KI følger ikke alltid beste praksis automatisk – for eksempel kan den foreslå tunge pakker eller glemme god feilhåndtering hvis man ikke spør spesifikt om det. Derfor må alle forslag fra KI testes og vurderes før de tas i bruk.

### 6.3 Fremtidig utvikling
Fremover tror vi utviklere vil jobbe enda mer som arkitekter og kontrollører som styrer KI-verktøy gjennom tydelige spesifikasjoner, tester og versjonskontroll, slik vi har øvd på i dette emnet.

---

## 7. Konklusjon og læring

### 7.1 Viktigste lærdommer
1. **God planlegging gir bedre KI-resultat:** Å skrive `product-brief` og `PLAN.md` først gjorde det mye lettere å styre utviklingen.
2. **Sikkerhet og oppsett må på plass tidlig:** Bruk av `.gitignore`, `.env.example` og `venv`/`uv` forhindrer feil og lekkasje av API-nøkler.
3. **Kildehenvisning og fallback skaper tillit:** For en kursassistent er det viktigere at svarene er riktige og etterprøvbare enn at den svarer på alt.

### 7.2 Hva ville dere gjort annerledes?
- **Tekniske valg:** Vi ville kommet enda raskere i gang med å koble sammen alle modulene i `src/` med grensesnittet i `app.py` (som i første fase ble satt opp med statusmeldingen *"Kursassistenten er under utvikling."*), slik at vi fikk kjørt enda flere ende-til-ende-tester.
- **Bruk av KI:** Vi ville tatt vare på alle prompter i en egen loggfil fra første dag.
- **Samarbeid og organisering:** Vi ville avtalt faste tidspunkter for statussjekk i gruppen – spesielt den siste uken før innlevering – for å sikre god kommunikasjon rundt ferdigstilling og innlevering i WISEflow.

### 7.3 Anbefalinger
- Start alltid med en tydelig beskrivelse av hva appen skal gjøre før du genererer kode.
- Jobb i små steg, bruk GitHub aktivt, og test koden underveis med `pytest`.
- Ikke stol blindt på KI – les gjennom koden og sjekk at den passer til prosjektets struktur og krav.

### 7.4 Personlig refleksjon (individuelt)

**Majlinda Gjika:**
For meg som er ny innen programmering og studerer nettbasert, har dette prosjektet vært lærerikt, men også utfordrende. Det har hjulpet meg å forstå hvordan et GitHub-repository er bygget opp, hvordan man bruker Python og Streamlit sammen med et API og en vektordatabase, og hvor viktig det er å planlegge godt i Markdown-filer før man begynner å kode. Jeg har også sett at KI er et veldig nyttig verktøy for å forklare kode og komme videre når man står fast, men at man må lese gjennom og teste alt selv. 
Gjennom arbeidet med prosjektet og refleksjonsrapporten har jeg fått en mye bedre forståelse av hvordan en RAG-arkitektur (Retrieval-Augmented Generation) kobler lokale fagdokumenter med en språkmodell for å redusere hallusinering. Jeg har bidratt med å definere brukersituasjoner i `product-brief-kurs-faq-chatbot.md`, opprette og strukturere testspørsmål i `eval/testset.yaml` (inkludert spørsmål utenfor pensum med `kan_besvares: false`), oppdatere prosjektdokumentasjonen i `README.md`, samt koordinere og ferdigstille refleksjonsrapporten. Å jobbe med Git-grener, Pull Requests og strukturert dokumentasjon i VS Code og GitHub Desktop har gitt meg verdifull praktisk erfaring i KI-assistert programvareutvikling.I tillegg har erfaringen med nettbasert gruppearbeid lært meg hvor viktig det er med tydelig kommunikasjon og eget initiativ for å få levert i tide.

---

## 8. Vedlegg (valgfritt)

- **Lenke til GitHub repository:** `https://github.com/IBE160-2026/G123-husomanovic-sandven-viggen`
- **Viktige filer i prosjektet:**
  - `app.py` – Streamlit-grensesnitt for IBE160 Kursassistent
  - `PLAN.md` & `product-brief-kurs-faq-chatbot.md` – Utviklingsplan, arkitekturvalg og produktbeskrivelse
  - `src/ingest.py`, `src/store.py`, `src/retrieve.py`, `src/generate.py`, `src/query_log.py` – Kjernemoduler for RAG-flyten
  - `data/raw/` & `data/sources.yaml` – Kildedokumenter og metadata
  - `eval/testset.yaml` & `eval/run_eval.py` – Evaluering av svarkvalitet
  - `README.md` & `.env.example` – Veiledning for lokal installasjon og oppsett av `ANTHROPIC_API_KEY`

---

**Ordantall:** Ca. 2 650 ord