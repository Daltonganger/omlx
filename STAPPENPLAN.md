# Stappenplan: oMLX als lokaal AI-platform op Apple Silicon

Peildatum: 28 december 2026. Upstream-commit: [`2aa6f365`](https://github.com/jundot/omlx/commit/2aa6f365e7c83c3632824dbe2afb6b3a1a7e8d77).

Dit plan werkt het projectvoorstel "Universele AI-manager voor Apple Silicon" uit en corrigeert het waar de code, de issues of de metingen iets anders laten zien. Cijfers van leveranciers staan als zodanig vermeld. Op onze eigen Macs is nog niets gemeten.

## 1. Oordeel

**Haalbaar, als we klein beginnen.** Voortbouwen op oMLX is de juiste keuze. Een eigen app is niet nodig, en een groot deel van het voorstel bestaat al.

De volgorde verandert wel:

1. **Eerst meten, dan bouwen.** Splash 1.9.3 is al getest op een M5 Max met 32 GPU-cores en 36 GB, precies onze Mac Studio. Het haalt daar snelheden die LookAtMyQuant (LAMQ) niet publiceert.
2. **LAMQ bouwen we alleen als het een meetbaar gat vult.** Dat gat is waarschijnlijk geheugen: draaien naast Colima.
3. **LAMQ koppelen we als los proces**, via `lamq serve`. De bestaande PR laadt het in het oMLX-proces en mist daardoor tool calling en prompt-cache.
4. **DeepSeek V4.1 Flash valt af** voor deze Macs.
5. **De generieke engine-laag stemmen we eerst af met de maintainer.** Zonder zijn akkoord wordt het een fork die we zelf moeten onderhouden.

## 2. Wat het voorstel goed ziet en wat verandert

| Onderwerp | Voorstel | Bevinding | Gevolg |
| --- | --- | --- | --- |
| Basis | oMLX | Klopt: native app, API, downloader, geheugenbewaking, profielen en agent-integraties bestaan | Behouden |
| Splash | Al geïntegreerd | Klopt, maar de code is specifiek voor Splash: [`EXTERNAL_ENGINES`](https://github.com/jundot/omlx/blob/2aa6f365e7c83c3632824dbe2afb6b3a1a7e8d77/omlx/engine/splash.py#L124) bevat één engine | Een tweede engine vraagt eerst een refactor |
| LAMQ | Geen tool calling, batching of prefix-cache | Geldt voor [PR #6343](https://github.com/jundot/omlx/pull/6343). `lamq serve` 0.8.14 heeft wel tool calling en prompt-cache; batching op de Mac alleen voor Inkling | Los proces in plaats van in-process |
| LAMQ-voorstel | Van 27 december | De PR is van 11 december, [discussie #7131](https://github.com/jundot/omlx/discussions/7131) van 27 december. Nog geen reactie van de maintainer | Aansluiten, geen dubbele PR |
| llama.cpp | Fallback, later | De maintainer noemde `llama-server` en `ds4-server` zelf als eerste adapters ([PR #1850](https://github.com/jundot/omlx/pull/1850#issuecomment-5225353619)) | Goede testkandidaat voor de generieke laag |
| Automatische router | Fase 3 | Het bestandsformaat bepaalt meestal al de engine: een LAMQ-pack draait alleen op LAMQ, een GGUF nu alleen op Splash | Later en klein houden |
| Expert-streaming | Reden voor LAMQ | oMLX heeft zelf [MoE Expert Offload](docs/experimental/MoE_Expert_Offload.md), Splash heeft het ook | Meenemen in de meting |
| Compacte quantisatie | Reden voor LAMQ | oMLX heeft een eigen trellis-formaat, [oQh](docs/oQ_Quantization.md) | Meenemen in de meting |
| Colima | Apart meewegen | De geheugengrens van oMLX volgt het vrije geheugen van macOS en ziet Colima dus indirect al | Testen, niet bouwen |
| Multi-Mac | Latere uitbreiding | [Distributed inference](docs/experimental/distributed-cluster.md) bestaat al, experimenteel. Losse requests verdelen over twee Macs vond ik daar niet | Alleen testen |
| 95,8% kwaliteitsbehoud | Niet geverifieerd | Niet teruggevonden in de LAMQ-README | Laten vallen |

## 3. Wat past op onze Macs

Rekenbudget uit het voorstel: 36 GB min 8 GB Colima min 5 GB macOS is 23 GB. De werkelijke Metal-grens meten we in fase 0.

### Mac Studio, M5 Max, 36 GB

| Model | Engine en bestand | Geheugen | Snelheid volgens de leverancier |
| --- | --- | ---: | --- |
| Qwen4-35B-A3B | Splash, `UD-Q4_K_M` (35 GB op schijf) | niet vermeld | 328 tok/s code, 7.500 tok/s lezen bij 8K |
| Qwen4-35B-A3B | LAMQ 14.0GB | 14,0 GB piek | 85 tok/s, 128 met MTP |
| Mistral 5 Nano | Splash, `UD-IQ2_XXS` (27 GB) | bijna alles, met `--language-only` | 200-205 tok/s code, 145-155 proza |
| Mistral 5 Nano | LAMQ 24GB, `24gb_mac` | 16,2 GB piek | 46 tok/s |
| DeepSeek V4.1 Flash | alle | zie hieronder | niet zinvol |

Bronnen: [Splash-metingen](https://github.com/incoai/splash/blob/1.9.3/docs/performance.md), [Splash 1.9.3](https://github.com/incoai/splash/blob/1.9.3/docs/release-notes/1.9.3.md) en de [LAMQ-README](https://github.com/ShinMegamiBoson/lookatmyquant).

- De Splash-cijfers komen van dezelfde configuratie als onze Studio, zonder ander GPU-werk. LAMQ noemt alleen "M5 Max", zonder aantal cores.
- De bestanden verschillen in quantisatie. De tabel vergelijkt dus geen kwaliteit.
- **Hier zit de kans voor LAMQ:** Nano past op Splash alleen volledig als er vrijwel niets anders draait. Met Colima erbij zal Splash waarschijnlijk experts van de externe SSD moeten lezen, terwijl LAMQ 16,2 GB opgeeft. Fase 0 moet dat uitwijzen.

### MacBook Air, M5, 24 GB

Splash mat Qwen4 `UD-Q4_K_M` op 57-72 tok/s op een M6 met 24 GB; de helft van de experts blijft daar op SSD. Voor de M5 Air zijn er geen cijfers. LAMQ 11.8GB en 14.0GB zijn hier de tegenkandidaten.

### DeepSeek V4.1 Flash valt af

- De kleinste Unsloth-GGUF is 233 GB.
- De kleinste LAMQ-versie vraagt 177 GB plus 104 GB aan Engram-tabellen. Het gemeten piekgebruik is 26,6 GB op een NVIDIA-kaart, en de modelkaart noemt 6 tok/s op een H100.
- DwarfStar richt zich voor DeepSeek op 96 GB of meer en adviseert SSD-streaming zelfs op 128 GB.

### Externe SSD van circa 1.000 MB/s

De LAMQ-splitversies van Qwen4 lezen veel per token. In de stand `fast` is dat 79 MB, in `stock` omgerekend circa 143 MB. Bij 1.000 MB/s ligt het plafond dan rond 12 en 7 tok/s (eigen berekening). Kies op deze schijf dus versies die volledig in het geheugen passen. Nano met `24gb_mac` leest 10,4 MB per token en heeft dat probleem veel minder.

### Abliterated varianten

- **GGUF:** ruim aanbod voor Qwen4 en Mistral 5 Nano, te draaien via Splash of llama.cpp.
- **LAMQ:** klein aanbod. De Qwen4-variant van `linboxin` vereist een gepatchte LAMQ op een vaste commit en werkt dus niet met de gewone installatie.

### Licenties

oMLX, Splash en OXIL zijn Apache-2.0; LAMQ, llama.cpp en DwarfStar zijn MIT. Mistral 5 Nano heeft een eigen licentie: een aparte overeenkomst is nodig bij Model-as-a-Service of een jaaromzet boven 1 miljard dollar.

## 4. Wat upstream wil

- **8 augustus:** de maintainer overweegt een algemene laag voor externe engines. De gebruiker installeert de engine zelf; oMLX start, bewaakt en stopt hem. Voorwaarden: een voorzichtige geheugenreservering, één externe engine tegelijk, en MLX-modellen eerst ontladen.
- **26 oktober:** bij [Sushi](https://github.com/jundot/omlx/discussions/4721) schrijft hij dat elke externe engine extra onderhoud is en dat Splash daar al veel van vraagt. [PR #4572](https://github.com/jundot/omlx/pull/4572) (2.290 regels) staat sinds 15 oktober open.
- **3 november:** gebruiker publicExcess stelt in dezelfde discussie een gedeelde `ExternalEngine`-basis voor met een JSON-bestand per engine, en heeft die lokaal werken. De maintainer heeft daar nog niet op gereageerd. Een andere gebruiker steunde het idee op 28 december.

**Conclusie:** een losse LAMQ-engine maakt weinig kans. Een gedeelde basis die het onderhoud verlaagt, past bij wat hij zelf beschreef.

### Regels die ons direct raken

Uit [CONTRIBUTING.md](docs/CONTRIBUTING.md) en [AGENTS.md](AGENTS.md):

- **De TL;DR van elke PR schrijf je zelf**, in elke taal. Anders sluit de PR zonder review.
- **Ook de vinkjes in de checklist zet je zelf.**
- Boven 1.000 regels, of bij een nieuw subsysteem, is eerst een discussie nodig.
- Bestaat er al een PR voor hetzelfde, dan openen we geen tweede.
- UI-wijzigingen vragen screenshots van voor en na. Snelheidsclaims vragen metingen op dezelfde Mac.

## 5. Architectuur

```text
OpenCode / Vibe / Open WebUI
            |
      oMLX API (één adres)
            |
        EnginePool ---- geheugenbewaking, idle time-out, profielen
       /          \
 MLX in-process   ExternalEngine (gedeelde basis)
                  |-- Splash        eigen adapter
                  |-- LAMQ          `lamq serve`
                  `-- llama-server  algemene adapter
```

### Gedeeld en specifiek

| Naar de gedeelde basis | Blijft bij Splash |
| --- | --- |
| Vrije poort, starten, wachten tot gereed, stoppen van de procesgroep | Versiecontroles en ondersteunde families |
| Watchdog die de engine stopt als oMLX wegvalt | Drafts, KV-formaten en YaRN |
| Logbestand en foutsamenvatting | Klaarzetten van het model in een eigen HF-cache |
| SSE doorgeven, annuleren, tool calls verzamelen | Uitlezen van `/status` |
| Geheugen van de procesgroep, live requests | Contextberekening binnen het budget |

### Schets van het contract

De definitieve vorm volgt uit het overleg met upstream.

```python
class ExternalEngineAdapter(Protocol):
    id: str
    label: str
    capabilities: EngineCapabilities  # tools, vision, response_format, progress

    def problem(self, entry, settings) -> str: ...            # leeg = bruikbaar
    def command(self, entry, port, options) -> list[str]: ...
    def environment(self, api_key: str | None) -> dict[str, str]: ...
    async def ready(self, client) -> bool: ...
    def memory_estimate(self, entry, context) -> int: ...
```

### Ontwerpregels

- Eén externe engine tegelijk in de eerste versie.
- Reserveer geheugen vooraf en controleer daarna het echte gebruik van de procesgroep. De maintainer zag bij DwarfStar 57 MB RSS voor een model van 95 GB, dus RSS is onbruikbaar.
- Een functie die een engine mist, wordt gemeld en niet stil genegeerd.
- Startcommando's komen alleen uit een lokaal bestand van de gebruiker. Ze zijn **niet** via de admin-API of webinterface te wijzigen, want dan kan iedereen met de API-sleutel programma's starten.
- Elke engine krijgt een eigen omgeving. oMLX vereist exact `mlx==0.33.0`, LAMQ installeert MLX zonder vaste versie.

### Aandachtspunten van LAMQ 0.8.14

Gecontroleerd in de broncode:

| Punt | Gevolg |
| --- | --- |
| Met `LAMQ_API_KEY` gaat de prompt-cache uit | Zonder sleutel op `127.0.0.1` draaien, of LAMQ vragen dit te wijzigen. Zonder sleutel kan elk lokaal programma de poort gebruiken; browserverzoeken blokkeert LAMQ standaard |
| `--context` is standaard 32.768 | Altijd zelf meegeven; coding-agents hebben meer nodig |
| Geen ondersteuning voor `response_format` in de server | Structured output als "niet ondersteund" melden |
| `/health` geeft alleen `ok` | Geheugen zelf schatten en meten |
| Geen `--version` | Versie uit de Python-omgeving lezen |
| Verzoeken tot 1 MiB | Grote afbeeldingen mislukken |
| Tool choice voor Qwen4 alleen `auto` of `none` | Vastleggen in de capabilities |

## 6. Fasen

### Fase 0: meten zonder te bouwen

Doel: vaststellen of LAMQ iets toevoegt. Er is geen code voor nodig.

- [ ] oMLX (laatste stabiele versie, nu 0.8.9) en Splash 1.9.3 installeren op de Mac Studio.
- [ ] LAMQ in een eigen omgeving installeren.
- [ ] Modellen en `HF_HOME` op de externe SSD zetten.
- [ ] De Metal-grens, leessnelheid van de SSD en swap in rust vastleggen.
- [ ] De vijf configuraties hieronder meten, met Colima uit en met Colima op 8 GB.

```bash
brew install --cask omlx
brew install incoai/tap/splash
uv venv --python 3.12 ~/.omlx/engines/lamq
uv pip install --python ~/.omlx/engines/lamq/bin/python lookatmyquant==0.8.14

export HF_HOME=/Volumes/<externe-ssd>/huggingface

# Eén tegelijk draaien
splash serve --model unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF:UD-IQ2_XXS \
  --language-only --host 127.0.0.1 --port 8101
~/.omlx/engines/lamq/bin/lamq serve shinmegamiboson/Mistral-5-Nano-LookAtMyQuant-24GB \
  --preset 24gb_mac --context 65536 --port 8102
```

| # | Model | Engine |
| --- | --- | --- |
| 1 | Qwen4 `UD-Q4_K_M` | Splash |
| 2 | Qwen4, een MLX-versie van vergelijkbare grootte | oMLX zelf |
| 3 | Qwen4 LAMQ 14.0GB | `lamq serve` |
| 4 | Nano `UD-IQ2_XXS` | Splash |
| 5 | Nano LAMQ 24GB, `24gb_mac` | `lamq serve` |

Per meting vastleggen: versies, bestand, context, sampling, koude of warme cache, tijd tot eerste token bij 2K en 32K, tok/s, piekgeheugen, toename van swap, en 20 vaste agent-taken met tool calls. Draai elke snelheidsmeting drie keer en noteer de mediaan.

**Beslismoment A.** We gaan door met LAMQ als het met Colima aan minstens één van deze punten haalt:

- het blijft zonder extra swap waar Splash dat niet doet, of waar Splash onder 30 tok/s zakt;
- het lost minstens 3 van de 20 agent-taken meer op bij gelijk of lager geheugengebruik.

Haalt LAMQ geen van beide, dan stopt het LAMQ-deel. We gebruiken dan oMLX met Splash en eventuele verbeteringen gaan als kleine PR's naar upstream. De drempels zijn een voorstel; pas ze aan **voor** de meting, niet erna.

### Fase 1: fork en werkwijze

- [x] Fork gemaakt van `jundot/omlx`.
- [x] `main` is een exacte kopie van upstream. Daar komt nooit eigen werk op.
- [x] Branch `2631` bevat dit plan en later alleen wat upstream niet wil.
- [ ] Actions inschakelen via het tabblad Actions en alleen `ci.yml` actief laten. Standaard macOS-runners zijn gratis voor publieke repo's.
- [ ] De testsuite één keer op ongewijzigde `main` draaien als nulmeting.

```bash
git clone https://github.com/Daltonganger/omlx.git && cd omlx
git remote add upstream https://github.com/jundot/omlx.git

# main gelijktrekken en in 2631 verwerken
gh repo sync Daltonganger/omlx --source jundot/omlx --branch main
git fetch --all && git checkout 2631 && git merge origin/main

# werk voor upstream begint altijd op upstream/main, zodat dit plan niet meelift
git checkout -b feat/<onderwerp> upstream/main

# CI op een eigen branch
gh workflow run ci.yml --repo Daltonganger/omlx --ref feat/<onderwerp>
```

Synchroniseer minstens wekelijks. Upstream kreeg in de laatste 30 dagen 611 commits, en `splash.py` is sinds 1 oktober 53 keer gewijzigd.

**Klaar als** de nulmeting groen is, of als bekend is welke tests ook upstream falen.

### Fase 2: afstemmen met upstream

- [ ] In [#4721](https://github.com/jundot/omlx/discussions/4721) vragen of een gedeelde basis welkom is, met de resultaten van fase 0.
- [ ] publicExcess vragen of de bestaande uitwerking gedeeld kan worden, zodat we samen één PR maken.
- [ ] In [#7131](https://github.com/jundot/omlx/discussions/7131) de route via `lamq serve` voorleggen aan de auteur van PR #6343.
- [ ] Vragen welke tweede engine de maintainer als bewijs wil: `llama-server` of LAMQ.

**Beslismoment B.**

| Reactie | Vervolg |
| --- | --- |
| Akkoord | Fase 3 als PR's naar upstream |
| Alleen de basis, geen LAMQ | Basis naar upstream, LAMQ als lokaal configuratiebestand |
| Afwijzing, of na vier weken geen reactie | Terugvaloptie hieronder |

**Terugvaloptie zonder fork:** draai `lamq serve` naast oMLX en voeg het in OpenCode, Vibe en Open WebUI toe als tweede provider. Dat kost geen onderhoud, maar oMLX beheert dan het geheugen van LAMQ niet.

### Fase 3: gedeelde engine-laag

Twee opeenvolgende PR's, elk onder 1.000 regels.

**PR 1: basis zonder gedragsverandering**

- [ ] `omlx/engine/external.py` met het gedeelde deel uit [`splash.py`](https://github.com/jundot/omlx/blob/2aa6f365e7c83c3632824dbe2afb6b3a1a7e8d77/omlx/engine/splash.py#L1321): `_free_port`, `_wait_group_exit`, `_watchdog_command`, `_failure_summary`, `_LiveRequest`, `_StreamState` en de start-, stop- en streamlogica.
- [ ] `SplashEngine` laten erven van de basis.
- [ ] [`engine_pool.py`](https://github.com/jundot/omlx/blob/2aa6f365e7c83c3632824dbe2afb6b3a1a7e8d77/omlx/engine_pool.py#L2540): `external_engine_id`, `_selected_splash_target`, `_external_engine_for` en `_splash_memory_budget` via het register laten lopen.

**Klaar als** alle bestaande Splash-tests ongewijzigd slagen en Splash op de Mac Studio even snel is als voor de wijziging.

**PR 2: tweede engine**

- [ ] De in fase 2 gekozen engine toevoegen.
- [ ] [`_external_engines_for_model`](https://github.com/jundot/omlx/blob/2aa6f365e7c83c3632824dbe2afb6b3a1a7e8d77/omlx/admin/routes.py#L1177) en de instellingen per engine laten werken.
- [ ] Integratiescherm in web en Mac-app aanpassen; dat verwijst nu vast naar `splash`.

Testen met een nagebootste server:

- [ ] start, gereed, streamen, tool call, annuleren, ontladen;
- [ ] crash tijdens laden en tijdens genereren;
- [ ] `kill -9` op oMLX ruimt de engine op;
- [ ] poort bezet, binary weg, verkeerde versie, externe SSD losgekoppeld.

### Fase 4: LAMQ

Alleen na een positief beslismoment A.

- [ ] Herkenning via het veld `format` in `manifest.json`. PR #6343 heeft dit al; overnemen in overleg en met naamsvermelding.
- [ ] Starten met `lamq serve <map> --host 127.0.0.1 --port <vrij> --context <n> --model-id <id>`, plus `--preset` voor Nano.
- [ ] Geheugen schatten uit formaat, preset en context, en controleren tegen de meting uit fase 0.
- [ ] Beperkingen uit hoofdstuk 5 tonen bij het model.
- [ ] Voorstel bij LAMQ indienen: prompt-cache toestaan met een sleutel op loopback, en `--version`.
- [ ] Installatie-instructie schrijven. oMLX installeert LAMQ niet zelf.

**Klaar als** dit op beide Macs lukt:

- [ ] een agent-sessie van een uur in OpenCode zonder vastlopen of oplopende swap;
- [ ] een vervolgvraag die aantoonbaar de prompt-cache gebruikt (`cached_tokens` boven nul);
- [ ] 20 keer wisselen tussen LAMQ, Splash en een MLX-model zonder achterblijvend proces;
- [ ] na ontladen is het geheugen binnen 10 seconden weer vrij.

### Fase 5: dagelijks gebruik

- [ ] oMLX-profielen maken: `zuinig` voor naast Colima, `snel` voor exclusief gebruik. Dit kan met bestaande functies.
- [ ] OpenCode en Vibe koppelen via de ingebouwde integraties; Open WebUI via het API-adres.
- [ ] Open WebUI draait in een container en kan `127.0.0.1` van de Mac niet gebruiken. Gebruik het hostadres van Colima en zet een API-sleutel op oMLX.
- [ ] Per engine streaming, tool calls, structured output, annuleren en contextmeldingen controleren.
- [ ] De metingen van fase 0 herhalen via oMLX, zodat de overhead zichtbaar is.
- [ ] Eén opslaglimiet bepalen. De SSD-cache van Splash geldt **per model**, dus drie modellen met 100 GB kunnen 300 GB innemen.

### Fase 6: alleen bij aangetoond nut

| Onderdeel | Pas beginnen als |
| --- | --- |
| llama.cpp | Een gewenst GGUF-model niet op Splash draait |
| OXIL | Er een versie is die op 36 GB beter presteert dan Splash en LAMQ. Het project bestaat sinds 12 december; het eigen Nano-pack is bedoeld voor 48 GB. In de servercode vond ik geen API-sleutel |
| Automatische keuze | Er modellen zijn die op twee engines draaien en waarvan we metingen hebben |
| Multi-Mac | Een model op geen van beide Macs apart past. Begin dan met de bestaande clusterfunctie |
| DwarfStar | Er een Mac met minstens 96 GB is |

## 7. Risico's

| Risico | Kans | Maatregel |
| --- | --- | --- |
| Maintainer wil geen extra engine | Hoog | Beslismoment B en de terugvaloptie |
| Fork loopt achter | Hoog | `main` schoon houden, wekelijks synchroniseren, weinig eigen code |
| Splash of LAMQ verandert opties | Hoog | Geteste versies vastleggen en bij de start controleren |
| Geheugentekort naast Colima | Middel | Vooraf reserveren, één externe engine tegelijk, meten met Colima aan |
| Externe SSD te traag of losgekoppeld | Middel | Geen splitversies, duidelijke foutmelding |
| Lage quantisatie levert slechtere antwoorden | Middel | Agent-taken meten, niet alleen tok/s |

## 8. Rolverdeling

| Wie | Wat |
| --- | --- |
| Ontwikkeling | Code, tests, meetscripts, documentatie, synchronisatie en conceptteksten waar upstream die toestaat |
| Eigenaar | Beslismomenten A en B, de TL;DR en vinkjes van elke PR, akkoord op berichten naar upstream, beoordelen van antwoordkwaliteit |
| Mac Studio en Air | Alle echte metingen; een Linux-server kan Metal niet testen |

Code schrijven is niet de bottleneck. De doorlooptijd zit in modeldownloads, metingen en de reactie van upstream. Dat laatste is niet te plannen: de Sushi-PR wacht al sinds 15 oktober.

## 9. Eerstvolgende stap

Fase 0 op de Mac Studio, te beginnen met configuratie 4 en 5: Mistral 5 Nano op Splash tegenover LAMQ, met Colima aan. Die vergelijking bepaalt of de rest van het LAMQ-werk nodig is.
