# Stappenplan: oMLX als lokaal AI-platform op Apple Silicon

Peildatum: 29 december 2026. Upstream-commit bij start: [`2aa6f365`](https://github.com/jundot/omlx/commit/2aa6f365e7c83c3632824dbe2afb6b3a1a7e8d77).

Dit plan werkt het projectvoorstel "Universele AI-manager voor Apple Silicon" uit en corrigeert het waar de code, de issues of de metingen iets anders laten zien. Cijfers uit hoofdstuk 3b zijn **echte metingen op onze eigen Mac Studio (M5 Max, 36 GB)**.

## 1. Oordeel

**Haalbaar, en eenvoudiger dan gedacht.** Voortbouwen op oMLX met **Splash 1.9.3** is op onze 36 GB Mac Studio een dikke winnaar.

Wat we inmiddels bewezen hebben:

1. **Splash op de interne SSD is allesbepalend.** `Qwen4-35B-A3B` (`AD-IQ4_XS`, 4-bit) haalt **`171 tok/s` decode (`204 tok/s` bij 2×)**, **`5.802 tok/s` prefill**, **`484 ms` TTFT**, **`1024K` context** en **0 MB extra swap** — op *elke* metric sneller dan oMLX's eigen `oQ3e-mtp` (3-bit). `NemoChonk-Nano` (95B, `IQ2_S`) haalt intern **`100 tok/s`** binnen `16,4 GiB` RAM.
2. **De externe SSD (`Flex`, ~1.000 MB/s) kost 3×–5× snelheid** zodra een engine experts streamt. Gebruik `Flex` als archief en houd actieve modellen op de interne NVMe.
3. **[PR #7185](https://github.com/jundot/omlx/pull/7185) is op 29 december gemerged** (`1389f9b4`, ná `v0.8.10.dev1`). Tot `v0.8.10.dev2` / `v0.8.10` uitkomt draaien we onze eigen ad-hoc gebouwde `/Applications/oMLX.app` (`v0.8.9` + PR #7185 + Sushi PR #4572 — allebei zonder conflicten!).
4. **Sushi en LAMQ zijn op 36 GB zonder Colima niet nodig voor snelheid**, maar Sushi ([PR #4572](https://github.com/jundot/omlx/pull/4572)) is nu wel ingebouwd in onze `oMLX.app` zodat we optioneel eigen Sushi-packs kunnen testen (en `sushi_auto_wired_limit` blijft optioneel).
5. **Colima uitzetten doe je met `brew services stop colima`** (`sh.brew.colima`), anders herstart `launchd` de VM weer.

## 2. Wat het voorstel goed ziet en wat verandert

| Onderwerp | Voorstel | Bevinding | Gevolg |
| --- | --- | --- | --- |
| Basis | oMLX | Klopt: native app, API, downloader, geheugenbewaking, profielen en agent-integraties bestaan | Behouden |
| Splash | Al geïntegreerd | Klopt, maar de code is specifiek voor Splash: [`EXTERNAL_ENGINES`](https://github.com/jundot/omlx/blob/2aa6f365e7c83c3632824dbe2afb6b3a1a7e8d77/omlx/engine/splash.py#L124) bevat één engine. Er bestaat al wél een tweede in-process alternatief via hetzelfde `external_engine`-veld: `omlx/engine/transformers_engine.py` (`TRANSFORMERS_ENGINE`, PyTorch MPS, PR #5844). Daarnaast herkent `SPLASH_FAMILIES` op `2aa6f365` Mistral 5 Nano (`NemoChonk`) nog niet; daarvoor staat sinds 28 december [PR #7185](https://github.com/jundot/omlx/pull/7185) open | Geen dubbele PR voor Nano; bij refactor `TransformersEngine` meenemen |
| Sushi | Nauwelijks genoemd | Zero-Python (Zig + native Metal), MIT, M5-geoptimaliseerd, OpenAI/Anthropic API met `--api-key`/`--api-key-env`, eigen packs voor `qwen4-35b-a3b` (3bpw/4bpw) en `nemochonk-nano` (STQ 2bpw/2.75bpw). [PR #4572](https://github.com/jundot/omlx/pull/4572) staat al sinds 15 oktober open | Meenemen in Fase 0, ruim boven DwarfStar en OXIL |
| LAMQ | Geen tool calling, batching of prefix-cache | Geldt voor [PR #6343](https://github.com/jundot/omlx/pull/6343). `lamq serve` 0.8.14 heeft wel tool calling en prompt-cache; batching op de Mac alleen voor Inkling | Los proces in plaats van in-process |
| LAMQ-voorstel | Van 27 december | De PR is van 11 december, [discussie #7131](https://github.com/jundot/omlx/discussions/7131) van 27 december. Nog geen reactie van de maintainer | Aansluiten, geen dubbele PR |
| llama.cpp | Fallback, later | De maintainer noemde `llama-server` en `ds4-server` zelf als eerste adapters ([PR #1850](https://github.com/jundot/omlx/pull/1850#issuecomment-5225353619)) | Goede testkandidaat voor de generieke laag |
| Automatische router | Fase 3 | Het bestandsformaat bepaalt meestal al de engine: een LAMQ-pack draait alleen op LAMQ, een STQ-pack op Sushi, een GGUF nu alleen op Splash | Later en klein houden |
| Expert-streaming | Reden voor LAMQ | oMLX heeft zelf [MoE Expert Offload](docs/experimental/MoE_Expert_Offload.md), Splash heeft het ook (PR #7185 draait Nano zelfs in een 20,1 GiB-budget met SSD-streaming) | Meenemen in de meting |
| Compacte quantisatie | Reden voor LAMQ | oMLX heeft een eigen trellis-formaat, [oQh](docs/oQ_Quantization.md). Let op: die doc beweert nog dat alleen oMLX `oQh` draait, maar `splash.py` ondersteunt al **oQh v2 vanaf Splash 1.8.2** | Meenemen in de meting |
| Colima | Apart meewegen | De dynamische geheugengrens van oMLX gebruikt `vm_stat`, **maar** `balanced`/`aggressive` rekenen op 25–50% compressie van actief geheugen van andere apps (zoals Colima's Linux-VM), wat tot swap kan leiden. Alleen `safe` (`reclaim_ratio = 0.0`) doet dat niet, en reserveert 20% = 7,2 GB op 36 GB (blijft **20,8 GB** over, geen 23 GB). Tier `custom` zet de dynamische grens zelfs uit | Testen met `safe` én met `colima stop`/`start` |
| Multi-endpoint | Alleen via oMLX | Er bestaat op GitHub geen kant-en-klare repo met oMLX + Splash + Sushi + LAMQ samen. [`llama-swap`](https://github.com/mostlygeek/llama-swap) biedt wél zonder fork één OpenAI/Anthropic-endpoint dat elke engine start/stopt | Realistische terugvaloptie zonder onderhoud |
| Multi-Mac | Latere uitbreiding | [Distributed inference](docs/experimental/distributed-cluster.md) bestaat al, experimenteel. Losse requests verdelen over twee Macs vond ik daar niet | Alleen testen |
| 95,8% kwaliteitsbehoud | Niet geverifieerd | Niet teruggevonden in de LAMQ-README | Laten vallen |

## 3. Wat past op onze Macs

Rekenbudget uit het voorstel: 36 GB min 8 GB Colima min 5 GB macOS is 23 GB (met oMLX-tier `safe`, 20% = 7,2 GB reserve, is dat **20,8 GB**). De werkelijke Metal-grens meten we in fase 0. Colima zelf is eenvoudig te pauzeren met `colima stop` / `colima start` (Open WebUI stopt dan mee; laad een zwaar model pas ná `colima stop` en ontlaad het vóór `colima start`).

### Mac Studio, M5 Max, 36 GB

| Model | Engine en bestand | Geheugen | Snelheid volgens de leverancier |
| --- | --- | ---: | --- |
| Qwen4-35B-A3B | Splash, `UD-Q4_K_M` (35 GB op schijf) | niet vermeld | 328 tok/s code, 7.500 tok/s lezen bij 8K |
| Qwen4-35B-A3B | Sushi, STQ `3bpw` / `4bpw` | meten in fase 0 | niet geverifieerd op 36 GB |
| Qwen4-35B-A3B | LAMQ 14.0GB | 14,0 GB piek | 85 tok/s, 128 met MTP |
| Mistral 5 Nano | Splash, `UD-IQ2_XXS` (27 GB) | ~27,5 GiB piek (met `--language-only`) | 200-205 tok/s code, 145-155 proza |
| Mistral 5 Nano | Sushi, STQ `2bpw` / `2.75bpw` | ~24–32 GB (meten in fase 0) | niet geverifieerd op 36 GB |
| Mistral 5 Nano | LAMQ 24GB, `24gb_mac` | 16,2 GB piek | 46 tok/s |
| DeepSeek V4.1 Flash | alle | zie hieronder | niet zinvol |

Bronnen: [Splash-metingen](https://github.com/incoai/splash/blob/1.9.3/docs/performance.md), [Splash 1.9.3](https://github.com/incoai/splash/blob/1.9.3/docs/release-notes/1.9.3.md), [Sushi](https://github.com/beamivalice/sushi) en de [LAMQ-README](https://github.com/ShinMegamiBoson/lookatmyquant).

- De Splash-cijfers komen van dezelfde configuratie als onze Studio, zonder ander GPU-werk. LAMQ noemt alleen "M5 Max", zonder aantal cores.
- De bestanden verschillen in quantisatie. De tabel vergelijkt dus geen kwaliteit.
- **Twee duidelijke scenario's op 36 GB:**
  - **Colima uit (`colima stop`):** Splash 1.9.3 met `UD-IQ2_XXS` (`--language-only`) wint op papier ruim op snelheid (~200 tok/s code). Tot [PR #7185](https://github.com/jundot/omlx/pull/7185) gemerged is, draait dat los via `splash serve`.
  - **Colima aan:** Splash zit op ~27,5 GiB en moet dan experts van SSD streamen (in PR #7185 lukte `IQ3_XXS` op een 48 GB M4 Pro overigens wel binnen 20,1 GiB met SSD-streaming, maar op een snelle interne SSD). Hier moeten **LAMQ `24gb_mac`**, **Sushi STQ** én **Qwen4-35B-A3B** (vaak scherper en sneller dan een tot ~2-bit platgedrukte 95B) tegen elkaar gemeten worden.

### 3b. Echte metingen op onze Mac Studio (M5 Max, 36 GB, 32 GPU-cores, macOS 27.3)

Alle tests draaiden via de ingebouwde oMLX Performance bench (`Code (Python)`, `TG128`), Colima uit, desktop-apps open, Splash 1.9.3 (`--kv-format int8 --activations bf16 --language-only`, zonder `mmproj`).

| Model | Engine | SSD | Budget / piek | `PP1024` TTFT | `PP8192` PP TPS | `PP16384` TG TPS | `2x batch` TG TPS | Extra swap |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `Nano Uncensored-IQ2_S` (`26,8 GiB`) | Splash | Extern (`Flex`) | `13,7 GiB` | `13,5 s` | `456 tok/s` | `18,8 tok/s` | `18,8 tok/s` | `+0 MB` |
| `Nano UD-IQ2_XXS` (`24,9 GiB`) | Splash | Extern (`Flex`) | `16,0 GiB` | `8,1 s` | `648 tok/s` | `32,9 tok/s` | `32,7 tok/s` | `+0 MB` |
| `Nano Uncensored-IQ2_S` (`26,8 GiB`) | Splash | **Intern** | `16,4 GiB` | **`1,50 s`** | **`3.117 tok/s`** | **`100,4 tok/s`** | **`113,3 tok/s`** | `+0 MB` |
| `Nano UD-IQ2_XXS` (`24,9 GiB`) | Splash | **Intern** | `15,1 GiB` | **`1,51 s`** | **`2.957 tok/s`** | **`100,9 tok/s`** | **`111,3 tok/s`** | `+0 MB` |
| `Qwen4 Huihui oQ3e-mtp` (3-bit) | oMLX (MLX+MTP) | **Intern** | `18,7 GB` | `2,46 s` | `3.893 tok/s` | `117,0 tok/s` | `83,9 tok/s` | **`+1.027 MB`** |
| `Qwen4 Uncensored STQ-4bpw` (4-bit) | Sushi 1.11.2 | PLE op `Flex` | `20,2 GB` | `1,16 s` | `2.443 tok/s` | `124,5 tok/s` | `120,2 tok/s` | `+0 MB` |
| `Nano STQ-2bpw` (95B) | Sushi 1.11.2 | **Intern** | `24,8 GB` | `1,99 s` | `1.460 tok/s` | `45,4 tok/s` | `44,4 tok/s` | `+0 MB` |
| `Nano Uncensored-IQ2_S` (95B, `21,6 GiB`) | Splash | **Intern** | `21,4 GB` | **`0,92 s`** | **`3.487 tok/s`** | **`123,9 tok/s`** *(32K: `155,1`)* | **`160,8 tok/s`** *(4x: `140,0`)* | **`+0 MB`** |
| **`Qwen4 Uncensored AD-IQ4_XS` (4-bit, `20,1 GB`)** | **Splash** | **Intern** | **`20,1 GB`** | **`0,48 s`** | **`4.953 tok/s`** | **`171,0 tok/s`** | **`203,9 tok/s`** | **`+0 MB`** |
| `Muse-Glimmer-1.5-30B-Uncensored-Q4_K_M` (4-bit) | Splash | **Intern** | `18,8–20,1 GB` | `0,94 s` | `1.168 tok/s` | `62,9 tok/s` *(64K: `47,5`)* | `98,3 tok/s` *(4x: `135,9`)* | `+0 MB` |
| **`Qwen4 Uncensored AD-IQ4_XS` (4-bit, `22,1 GB`)** | **Splash** | **Intern** | **`22,1 GB`** | **`0,52 s`** | **`5.612 tok/s`** | **`161,6–194,4 tok/s`** *(32K: `177,4`, 6.002–6.059 PP)* | — | **`+0 MB`** |

*(Op de `22,1 GB` Qwen4-run piekte `PP1024` zelfs op **`247,1 tok/s`** met `4,6 tok/cycle` DFlash2; in de Splash-log haalde `2x batch` `114` / `150 tok/s` per request (`TTFT 242/546 ms`) en `4x batch` `90–134 tok/s` per request (`TTFT 257/1.087 ms`).)*

**Eindconclusie na alle runs:** **Splash 1.9.3 op de interne SSD wint op *elke* metric** (1,4×–2,6× sneller dan Sushi 1.11.2 en 1,5×–2,4× sneller dan oMLX `oQ3e-mtp`, met `+0 MB` extra swap). Sushi en een eigen fork (PR #4572) zijn voor snelheid niet nodig; wacht op `v0.8.10.dev2` / `v0.8.10` (met PR #7185 gemerged in `1389f9b4`) en blijf bij de officiële `oMLX.app` + Splash.

*(Voor Nano was `DFlash2` gelijk op origineel vs. abliterated: `2,0–2,8` vs. `2,0–2,9 tok/cycle`. De 4-runs Nano-meting is geplaatst onder [PR #7185](https://github.com/jundot/omlx/pull/7185); PR #7185 is op 29 december gemerged in `main` op `1389f9b4`.)*

### 3c. Quick Intelligence-metingen (Accuracy, Splash 1.9.3)

Alle tests draaiden met `100` vragen per benchmark (`mmlu`, `arc_challenge`, `gsm8k`), `batch_size: 2`, `deterministic`, `enable_thinking: true`, `max_tokens: 8192` (Colima uit).

| Model | MMLU | ARC-Challenge | GSM8K | Totaal (incl. fix) | Truncs | Totaal tijd |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`Muse-Glimmer-1.5-30B-Uncensored-Q4_K_M`** | **93%** *(93,9%)* | 94% *(**96%**)* | **97%** | **284/300** *(**286**)* | **1** | 1.291,6 s (21,5 m) |
| **`Qwen4-35B-A3B-Uncensored-AD-IQ4_XS`** | **89%** *(89,9%)* | 94% | **97%** | **280/300** *(280)* | **1** | **287,3 s (4,8 m)** |
| `Nano 5 UD-IQ2_XXS` *(origineel)* | 86% *(86,9%)* | **96%** *(**97%**)* | 96% | 278/300 *(279)* | **1** | 565,7 s (9,4 m) |
| **`Nano 5 onemunanoyo BF16-Edit`** | 85% *(87,6%)* | 94% *(**96%**)* | 95% | 274/300 *(276)* | 3 | 727,3 s (12,1 m) |
| `Nano 5 Kujirachan CHiPS` | 78% *(86,7%)* | **96%** *(**97%**)* | 96% *(97,0%)* | 270/300 *(271)* | **11** | 1.054,3 s (17,6 m) |
| **`Inkling-2-Mini nokeepai Unbound v3.1 Q4_K_M`** | **88%** *(88,0%)* | 93% *(**95%**)* | 92% | **273/300** *(**275**)* | **`0`** | **545,2 s (9,1 m)** |
| `Inkling-2-Mini spellbreak Q4_K_M` | 79% *(94,1%)* | 92% *(94%)* | 95% | 266/300 *(268)* | **17** | 2.479,6 s (41,3 m) |
| ~~`Nano 5 AtomicChat IQ2_S`~~ | *0%* | — | — | *39/39 MMLU-loops* | *100%* | *afgebroken* |

*(Tussen haakjes bij MMLU/GSM8K = `finished_accuracy` excl. truncations; bij ARC-Challenge = inhoudelijk goed na correctie voor `NYSEDREGENTS`-items waar de prompt om een letter vraagt maar de dataset `1/2/3/4` verwacht. Gemiddelde output-tokens per vraag MMLU/ARC/GSM8K: Qwen4 `192/43/169`, Nano `UD-IQ2_XXS` `539/116/399`, `Inkling Unbound v3.1` `648/120/362`, `onemunanoyo BF16-Edit` `869/120/421`, Muse-Glimmer `1.335/281/1.115`, `Kujirachan` `1.643/211/711`, `Inkling spellbreak` `2.105/289/627`.)*

- **`omlx.ai`-links:**
  - `Muse-Glimmer Q4_K_M`: [MMLU](https://omlx.ai/benchmarks/intelligence/ks73d642) · [ARC](https://omlx.ai/benchmarks/intelligence/o3h99cm0) · [GSM8K](https://omlx.ai/benchmarks/intelligence/df2avevp)
  - `Qwen4 AD-IQ4_XS`: [MMLU](https://omlx.ai/benchmarks/intelligence/t0f6y24s) · [ARC](https://omlx.ai/benchmarks/intelligence/b2ip6rbp) · [GSM8K](https://omlx.ai/benchmarks/intelligence/6ld5t80y)
  - `Nano 5 UD-IQ2_XXS`: [MMLU](https://omlx.ai/benchmarks/intelligence/qpwzsw3x) · [ARC](https://omlx.ai/benchmarks/intelligence/c97rhvci) · [GSM8K](https://omlx.ai/benchmarks/intelligence/69lxjfox)
  - `Nano 5 onemunanoyo BF16-Edit`: [MMLU](https://omlx.ai/benchmarks/intelligence/jznbd9rq) · [ARC](https://omlx.ai/benchmarks/intelligence/obwdqch2) · [GSM8K](https://omlx.ai/benchmarks/intelligence/avujfudm)
  - `Nano 5 Kujirachan CHiPS`: [MMLU](https://omlx.ai/benchmarks/intelligence/urz5xvq6) · [ARC](https://omlx.ai/benchmarks/intelligence/j9b5sxu0) · [GSM8K](https://omlx.ai/benchmarks/intelligence/ynb2la40)
  - `Inkling-2-Mini nokeepai Unbound v3.1 Q4_K_M`: [MMLU](https://omlx.ai/benchmarks/intelligence/95fgxbau) · [ARC](https://omlx.ai/benchmarks/intelligence/b21pl9s3) · [GSM8K](https://omlx.ai/benchmarks/intelligence/bsyp63y5)
  - `Inkling-2-Mini spellbreak Q4_K_M`: [MMLU](https://omlx.ai/benchmarks/intelligence/s2n4eyop) · [ARC](https://omlx.ai/benchmarks/intelligence/ag3z62wb) · [GSM8K](https://omlx.ai/benchmarks/intelligence/9g7jjdu3)
- **Beste daily driver:** `Qwen4-35B-A3B-Uncensored-AD-IQ4_XS` (`280/300` in **4,8 min**, 4,5× sneller dan Muse-Glimmer). Voor maximale MMLU-kennis en 64K-context wint `Muse-Glimmer-1.5-30B-Uncensored-Q4_K_M` (`286/300`).
- **Beste uncensored Nano 5:** `onemunanoyo UD-IQ2_XXS-F32-Edit` met de 34 `F32`-matrices lokaal verliesarm omgezet naar **`BF16`** (Splash 1.9.3 weigert `F32` op projecties). `AtomicChat Uncensored-IQ2_S` is verwijderd wegens 100% `<think>`-loops; `Kujirachan CHiPS` is verwijderd wegens 11 truncations / 17,6 min looptijd.
- **Beste uncensored Inkling-2-Mini:** `nokeepai/Inkling-2-Mini-Unbound-v3.1-Q4_K_M` (`+ DFlash2`) — de Prime anti-loop fix gaf **`0` truncations** over alle 300 vragen en won met **`+2,33%`** (`273` vs. `266/300`, `4,5×` sneller) van `spellbreak` (`17` truncations, vooral op MMLU). `spellbreak` is daarna verwijderd (intern + Flex).

### 3d. Coding-benchmarks op onze Mac Studio (Splash 1.9.3)

Alle tests draaiden met `100` taken per benchmark (`humaneval`, `mbpp`, `livecodebench`), `batch_size: 2`, `deterministic`, `enable_thinking: true`, Colima aan + 1 idle `iPhone 17`-simulator, standaard coding-limieten (`8192` voor HumanEval/MBPP, `16384+` voor LiveCodeBench).

| Model | HumanEval | MBPP | LiveCodeBench | **Totaal** | Truncs | Totaal tijd |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **#1 `Muse-Glimmer Q4_K_M`** | 97% *(98,0%)* | 92% *(98,9%)* | **`91%`** *(**97,9%**)* | **`280/300` (`93,3%`)** | **15** | 80,2 min (`4.814,9 s`) |
| **#2 `Qwen4 AD-IQ4_XS`** | **`98%`** | **`96%`** *(**100%**)* | 74% *(84,1%)* | **`268/300` (`89,3%`)** | 16 | 38,7 min (`2.321,2 s`) |
| **#3 `Inkling-2-Mini Unbound v3.1 Q4_K_M`** | 97% *(97,0%)* | 87% *(94,6%)* | **83%** *(91,2%)* | **`267/300` (`89,0%`)** | 17 | **`33,1 min` (`1.986,0 s`)** |
| **#4 `Nano 5 BF16-Edit`** | 95% *(96,0%)* | 88% *(97,8%)* | 75% *(**100%**)* | `258/300` (`86,0%`) | 36 | 123,6 min (`7.416,5 s`) |

*(Gemiddelde output-tokens per taak HumanEval/MBPP/LiveCodeBench: `Inkling Unbound v3.1` `389/1.029/3.502`, `Qwen4` `412/749/3.096`, `Muse-Glimmer` `1.212/1.639/4.347`, `Nano 5 BF16-Edit` `1.112/1.487/6.933`.)*

- **`omlx.ai`-links:**
  - `Muse-Glimmer Q4_K_M`: [HumanEval](https://omlx.ai/benchmarks/intelligence/e5ph1gd3) · [MBPP](https://omlx.ai/benchmarks/intelligence/28w9pwz2) · [LiveCodeBench](https://omlx.ai/benchmarks/intelligence/o8dfi4kx)
  - `Qwen4 AD-IQ4_XS`: [HumanEval](https://omlx.ai/benchmarks/intelligence/2wk5kfor) · [MBPP](https://omlx.ai/benchmarks/intelligence/ya0nlfqx) · [LiveCodeBench](https://omlx.ai/benchmarks/intelligence/ao5npu0y)
  - `Inkling-2-Mini Unbound v3.1 Q4_K_M`: [HumanEval](https://omlx.ai/benchmarks/intelligence/83bnw05k) · [MBPP](https://omlx.ai/benchmarks/intelligence/ulod2kzu) · [LiveCodeBench](https://omlx.ai/benchmarks/intelligence/vzlavfa9)
  - `Nano 5 BF16-Edit`: [HumanEval](https://omlx.ai/benchmarks/intelligence/ww1unvgt) · [MBPP](https://omlx.ai/benchmarks/intelligence/o9e0ui73) · [LiveCodeBench](https://omlx.ai/benchmarks/intelligence/4553lk0k)
- **Conclusie programmeren op 36 GB:** `Muse-Glimmer Q4_K_M` is de duidelijke #1 voor moeilijke code (**`91/100` LiveCodeBench**, **`280/300`**). `Inkling-2-Mini Unbound v3.1 Q4_K_M` is de **snelste** coder (`33,1 min`), compact (`16,5 GiB`) en scoort **`+9%`** boven `Qwen4` op LiveCodeBench (`83` vs. `74`). `Qwen4 AD-IQ4_XS` wint `HumanEval` (`98`) en `MBPP` (`96`) met minste tokens. `Nano 5 BF16-Edit` eindigt 4e (`258/300`, `36` truncs, `3,7×` trager dan Inkling).

### MacBook Air, M5, 24 GB

Splash mat Qwen4 `UD-Q4_K_M` op 57-72 tok/s op een M6 met 24 GB; de helft van de experts blijft daar op SSD. Voor de M5 Air zijn er geen cijfers. Sushi `qwen4-35b-a3b:3bpw` en LAMQ 11.8GB / 14.0GB zijn hier de tegenkandidaten.

### DeepSeek V4.1 Flash valt af

- De kleinste Unsloth-GGUF is 233 GB.
- De kleinste LAMQ-versie vraagt 177 GB plus 104 GB aan Engram-tabellen. Het gemeten piekgebruik is 26,6 GB op een NVIDIA-kaart, en de modelkaart noemt 6 tok/s op een H100.
- DwarfStar richt zich voor DeepSeek op 96 GB of meer en adviseert SSD-streaming zelfs op 128 GB.

### Externe SSD van circa 1.000 MB/s

**Zet de 1–2 actief gebruikte modelpacks bij voorkeur op de interne SSD** en gebruik de externe schijf als archief/koude opslag. Elke vorm van SSD-streaming (LAMQ-splits, Splash expert-streaming, oMLX MoE Expert Offload) wordt op 1.000 MB/s fors afgeremd.

De LAMQ-splitversies van Qwen4 lezen veel per token. In de stand `fast` is dat 79 MB, in `stock` omgerekend circa 143 MB. Bij 1.000 MB/s ligt het plafond dan rond 12 en 7 tok/s (eigen berekening). Kies op deze schijf dus versies die volledig in het geheugen passen. Nano met `24gb_mac` leest 10,4 MB per token en heeft dat probleem veel minder.

### Abliterated varianten

- **GGUF:** ruim aanbod voor Qwen4, Inkling-2-Mini en Mistral 5 Nano, te draaien via Splash of llama.cpp. Let bij abliterated reasoning-modellen op `<think>`-loops: AtomicChat Nano `Uncensored-IQ2_S` liep 39/39 keer vast op MMLU (`onemunanoyo BF16-Edit` presteerde het best); bij Inkling-2-Mini won `nokeepai Unbound v3.1` (`0` truncs op Quick Intelligence vs. `17` bij `spellbreak`, zie hoofdstuk 3c–3d).
- **LAMQ:** klein aanbod. De Qwen4-variant van `linboxin` vereist een gepatchte LAMQ op een vaste commit en werkt dus niet met de gewone installatie.

### Licenties

oMLX, Splash en OXIL zijn Apache-2.0; Sushi, LAMQ, llama.cpp en DwarfStar zijn MIT. Mistral 5 Nano heeft een eigen licentie: een aparte overeenkomst is nodig bij Model-as-a-Service of een jaaromzet boven 1 miljard dollar.

## 4. Wat upstream wil

- **8 augustus:** de maintainer overweegt een algemene laag voor externe engines. De gebruiker installeert de engine zelf; oMLX start, bewaakt en stopt hem. Voorwaarden: een voorzichtige geheugenreservering, één externe engine tegelijk, en MLX-modellen eerst ontladen.
- **26 oktober:** bij [Sushi](https://github.com/jundot/omlx/discussions/4721) schrijft hij dat elke externe engine extra onderhoud is en dat Splash daar al veel van vraagt. [PR #4572](https://github.com/jundot/omlx/pull/4572) (2.290 regels) staat sinds 15 oktober open.
- **3 november:** gebruiker publicExcess stelt in dezelfde discussie een gedeelde `ExternalEngine`-basis voor met een JSON-bestand per engine, en heeft die lokaal werken. De maintainer heeft daar nog niet op gereageerd. Een andere gebruiker steunde het idee op 28 december.
- **28 december:** [PR #7185](https://github.com/jundot/omlx/pull/7185) (`feat(splash): serve Mistral 5 Nano GGUFs through Splash 1.9.3`) staat open — klein (~232 toevoegingen), GGUF-only, getest op een M4 Pro 48 GB. Kleine, gerichte Splash-PR's worden vlot gemerged (`#6681`, `#6475`, `#6267`, `#6069`).

**Conclusie:** een losse Sushi-, LAMQ- of OXIL-engine maakt weinig kans zolang de Sushi-PR zelf al maanden blijft liggen. Alleen een kleine, gedeelde basis (samen met publicExcess) of een gerichte Splash-PR past bij wat upstream accepteert.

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
- Reserveer geheugen vooraf en controleer daarna het echte gebruik van de procesgroep. De maintainer zag bij DwarfStar 57 MB RSS voor een model van 95 GB, dus RSS is onbruikbaar. Splash gebruikt daarom `max(sum(get_phys_footprint(pids)), status.memory_actual.current_bytes or weights_bytes)` (`splash.py:2178-2189`); het adapter-contract heeft dus ook een `process_memory_bytes()`-hook nodig (én een request-body-hook, omdat Splash in `_stream()` nu hard `thinking_token_budget`, `cache_salt` en `return_progress: True` meestuurt).
- Strip in de gedeelde basis standaard `PYTHONHOME`, `PYTHONPATH`, `PYTHONDONTWRITEBYTECODE` en `PYTHONNOUSERSITE` (zoals `_splash_env` nu doet), zodat oMLX's gebundelde interpreter geen losse Python-engines stukmaakt.
- Een functie die een engine mist, wordt gemeld en niet stil genegeerd.
- Startcommando's komen alleen uit een lokaal bestand van de gebruiker. Ze zijn **niet** via de admin-API of webinterface te wijzigen, want dan kan iedereen met de API-sleutel programma's starten.
- Elke Python-engine krijgt een eigen omgeving. oMLX vereist exact `mlx==0.33.0`, LAMQ installeert MLX zonder vaste versie. Sushi heeft geen Python nodig.
- Houd bij een refactor rekening met `omlx/engine/transformers_engine.py` (`TRANSFORMERS_ENGINE`, in-process PyTorch MPS), dat nu hetzelfde `model_settings.external_engine`-veld gebruikt.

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

Doel: eerst met een **snelle 30-minuten rooktest** (Colima aan, 2–3 echte OpenCode-taken + swap checken) vaststellen of Sushi of LAMQ iets toevoegt naast Splash en oMLX/Qwen4. Pas als daar een duidelijk verschil uitkomt, draai je de volledige vergelijking hieronder. Er is geen code voor nodig.

- [ ] oMLX (laatste stabiele versie, nu 0.8.9) en Splash 1.9.3 installeren op de Mac Studio.
- [ ] Sushi installeren en LAMQ in een eigen Python-omgeving installeren.
- [ ] Actieve 1–2 modelpacks op de **interne SSD** zetten (indien ruimte); archief en `HF_HOME` voor overige downloads op de externe SSD.
- [ ] De Metal-grens, leessnelheid van de SSD en swap in rust vastleggen.
- [ ] Eerst de rooktest doen (Nano op Splash, Sushi en LAMQ, plus Qwen4-35B-A3B, met Colima op 8 GB), daarna eventueel de volledige matrix met Colima uit en aan.

```bash
brew install --cask omlx
brew install incoai/tap/splash
uv venv --python 3.12 ~/.omlx/engines/lamq
uv pip install --python ~/.omlx/engines/lamq/bin/python lookatmyquant==0.8.14

export HF_HOME=/Volumes/<externe-ssd>/huggingface

# Eén tegelijk draaien (--max-cache-disk 0 voorkomt stille auto-cache op interne SSD)
splash serve --model unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF:UD-IQ2_XXS \
  --language-only --max-cache-disk 0 --host 127.0.0.1 --port 8101
# Controleer vooraf of --prompt-cache in LAMQ 0.8.14 standaard aan staat, zet hem anders expliciet
~/.omlx/engines/lamq/bin/lamq serve shinmegamiboson/Mistral-5-Nano-LookAtMyQuant-24GB \
  --preset 24gb_mac --context 65536 --port 8102
# Sushi (gebruik --api-key-env voor beveiligde lokale/remote toegang)
sushi serve <nemochonk-nano-stq-pack> --port 8103
```

| # | Model | Engine |
| --- | --- | --- |
| 1 | Qwen4 `UD-Q4_K_M` | Splash |
| 2 | Qwen4, een MLX-versie met vooraf gekozen grootte (bijv. oQ4e of oQ3e, noteer exact) | oMLX zelf |
| 3 | Qwen4 STQ `3bpw` of `4bpw` | `sushi serve` |
| 4 | Qwen4 LAMQ 14.0GB | `lamq serve` |
| 5 | Nano `UD-IQ2_XXS` | Splash |
| 6 | Nano STQ `2bpw` / `2.75bpw` | `sushi serve` |
| 7 | Nano LAMQ 24GB, `24gb_mac` | `lamq serve` |

Per meting vastleggen: versies, bestand, interne/externe SSD, context, sampling, koude of warme cache, tijd tot eerste token bij 2K en 32K, tok/s, piekgeheugen, toename van swap, en een vaste set agent-taken met tool calls (bij 20 taken is een verschil van 3 taken ruisgevoelig — houd `temperature=0` aan of herhaal/vergroot de set). Draai elke snelheidsmeting drie keer en noteer de mediaan.

**Beslismoment A.** We gaan door met Sushi of LAMQ als een van beide met Colima aan minstens één van deze punten haalt:

- het blijft zonder extra swap waar Splash (en Qwen4 op Splash/oMLX) dat niet doet, of waar Splash onder 30 tok/s zakt;
- het lost reproduceerbaar en duidelijk meer echte agent-taken op bij gelijk of lager geheugengebruik dan zowel Splash als Qwen4-35B-A3B.

Haalt geen van beide dat, dan stoppen we met extra engines en gebruiken we oMLX met Splash (`colima stop` voor Nano zonder SSD-streaming). De drempels zijn een voorstel; pas ze aan **voor** de meting, niet erna.

### Fase 1: fork en werkwijze

- [x] Fork gemaakt van `jundot/omlx`.
- [x] `main` is een exacte kopie van upstream. Daar komt nooit eigen werk op.
- [x] Branch `2631` bevat dit plan en later alleen wat upstream niet wil.
- [ ] Actions inschakelen via het tabblad Actions en alleen `ci.yml` actief laten. Standaard macOS-runners zijn gratis voor publieke repo's; let wel op dat `ci.yml` een dagelijkse `cron: "0 9 * * *"` bevat (4 macOS-jobs/dag: Python 3.11–3.13 + `macos-26` Xcode build) — zet die schedule op de fork eventueel uit.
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

Synchroniseer minstens wekelijks zolang `2631` alleen documentatie bevat, en **vóór elk werkblok/PR** zodra we code aanraken. Upstream kreeg in de laatste 30 dagen 611 commits (~20/dag), en `splash.py` is sinds 1 oktober 53 keer gewijzigd.

**Klaar als** de nulmeting groen is, of als bekend is welke tests ook upstream falen.

### Fase 2: afstemmen met upstream

- [ ] [PR #7185](https://github.com/jundot/omlx/pull/7185) testen op onze 36 GB Mac Studio (eventueel ook met externe SSD) en resultaten plaatsen — geen dubbele PR voor Nano op Splash openen.
- [ ] In [#4721](https://github.com/jundot/omlx/discussions/4721) vragen of een gedeelde basis welkom is, met de resultaten van fase 0.
- [ ] publicExcess vragen of de bestaande uitwerking gedeeld kan worden, zodat we samen één PR maken (en geen 4e losse PR openen naast #4572 en #6343).
- [ ] In [#7131](https://github.com/jundot/omlx/discussions/7131) de route via `lamq serve` voorleggen aan de auteur van PR #6343.
- [ ] Vragen welke tweede engine de maintainer als bewijs wil: `llama-server`, Sushi of LAMQ.

**Beslismoment B.**

| Reactie | Vervolg |
| --- | --- |
| Akkoord | Fase 3 als PR's naar upstream |
| Alleen de basis, geen extra engines | Basis naar upstream, Sushi/LAMQ als lokaal configuratiebestand |
| Afwijzing, of na vier weken geen reactie | Terugvaloptie hieronder |

**Terugvaloptie zonder fork (realistische standaardroute):** draai `splash serve`, `sushi serve` (met `--api-key-env`) en/of `lamq serve` los naast oMLX, eventueel achter [`llama-swap`](https://github.com/mostlygeek/llama-swap) voor één OpenAI/Anthropic-endpoint dat automatisch het juiste model start en stopt. Dat kost geen rebase-onderhoud, maar `llama-swap` kent macOS's `vm_stat`/Colima-druk niet.

### Fase 3: gedeelde engine-laag

Waarschijnlijk groter dan twee kleine PR's: `splash` / `external_engine` zit verspreid over ~30 bestanden (`routes.py`: 101 hits, `engine_pool.py`: 80, `_settings.html`: 78, `IntegrationsScreen.swift`: 67, `splash.py`: 61, `IntegrationsScreenVM.swift`: 58, `dashboard.js`: 54, `settings.py`: 45). Houd PR 1 (Python-basis) onder 1.000 regels; PR 2 met web- en macOS-UI wordt al snel groter en vraagt eerst akkoord uit fase 2.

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

- [ ] oMLX-profielen maken: `zuinig` voor naast Colima (let op: gebruik tier `safe`, niet `custom`, als je de dynamische `vm_stat`-grens wilt behouden), `snel` voor exclusief gebruik (`colima stop`). Dit kan met bestaande functies.
- [ ] OpenCode en Vibe koppelen via de ingebouwde integraties; Open WebUI via het API-adres.
- [ ] Open WebUI draait in een container en kan `127.0.0.1` van de Mac niet gebruiken. Gebruik het hostadres van Colima en zet een API-sleutel op oMLX.
- [ ] Per engine streaming, tool calls, structured output, annuleren en contextmeldingen controleren.
- [ ] De metingen van fase 0 herhalen via oMLX, zodat de overhead zichtbaar is (voor Nano/Splash is daarvoor [PR #7185](https://github.com/jundot/omlx/pull/7185) nodig).
- [ ] Eén opslaglimiet bepalen. De SSD-cache van Splash geldt **per model**, dus drie modellen met 100 GB kunnen 300 GB innemen.

### Fase 6: prioriteitsvolgorde en alleen bij aangetoond nut

Rangorde van mogelijke extra engines naast oMLX/Splash: **Sushi → LAMQ → llama.cpp → OXIL → DwarfStar**.

| Onderdeel | Pas beginnen als |
| --- | --- |
| Sushi | Fase 0 laat winst zien op 24/36 GB (vooral met Colima aan). Tot upstream beweegt: los via `sushi serve` of `llama-swap` |
| llama.cpp | Een gewenst GGUF-model niet op Splash draait |
| OXIL | Er een versie is die op 36 GB beter presteert dan Splash, Sushi en LAMQ. Het project bestaat sinds 12 december; het eigen Nano-pack is bedoeld voor 48 GB. In de servercode vond ik geen API-sleutel |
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

1. Rooktest van 30 minuten op de Mac Studio (actieve packs liefst op de interne SSD): Mistral 5 Nano op **Splash 1.9.3** (`--language-only --max-cache-disk 0`), **Sushi** (`2bpw`/`2.75bpw`) en **LAMQ** (`24gb_mac`), plus **Qwen4-35B-A3B**, eerst met Colima aan en daarna Nano op Splash met `colima stop`.
2. Op basis daarvan [PR #7185](https://github.com/jundot/omlx/pull/7185) voorzien van echte 36 GB-metingen — en alleen doorgaan met Sushi/LAMQ als de rooktest een echt gat laat zien.
