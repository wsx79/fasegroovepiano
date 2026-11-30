<p align="center"><img src="docs/logo.png" alt="Fase Groove Piano" width="720"></p>

<p align="center">
  <b>Giri di piano funky per soulful &amp; deep house, pronti da trascinare nella tua DAW.</b><br>
  by <b>Fabio 'Pitch' Serra</b> · VST3 / AU · Windows &amp; macOS · gratuito e open source
</p>

<p align="center"><a href="README.md">🇬🇧 English</a> · <b>🇮🇹 Italiano</b></p>

<p align="center">
  <a href="docs/GUIDA.md"><b>📖 Guida di utilizzo</b></a> ·
  <a href="CHANGELOG.it.md">🆕 Novità</a> ·
  <a href="#download">⬇️ Download</a> ·
  <a href="#supporta-il-progetto">☕ Supporta il progetto</a> ·
  <a href="#crediti">Crediti</a> ·
  <a href="PRIVACY.it.md">Privacy</a> ·
  <a href="#licenza">Licenza</a>
</p>

---

**Fase Groove Piano** è uno strumento VST3/AU che **crea MIDI** di giri di piano: scegli
tonalità, scala e progressione e ottieni accordi estesi (9ª, 11ª, 13ª), voicing da tastierista,
groove sincopati con swing, basso alla mano sinistra e fill pentatonici. Lo ascolti col suono
guida e lo **trascini nella DAW come clip MIDI**, per suonarlo col tuo piano, Rhodes o synth.

![Fase Groove Piano mentre suona](docs/demo.gif)

🌐 **Sito:** [wsx79.github.io/fasegroovepiano](https://wsx79.github.io/fasegroovepiano/)

**Versione attuale: [v0.23.0](https://github.com/wsx79/fasegroovepiano/releases/tag/v0.23.0).** Rinumerata da 2.23.0; chi ha già una versione 2.x deve installare manualmente 0.23.0 una volta.

**Preset Arranger:** nel menu degli stili trovi tredici nuove voci `Arranger: …`, coordinate con Fase Groove Arranger 0.4.7. Scegli lo stesso genere in Piano, Drums e Guitar e usa LINK per tonalità, tempo e trasporto. Il Jackin segue la direzione funky/disco indicata, con chops, basso articolato e chitarra percussiva. I preset precedenti restano disponibili e i progetti già salvati conservano le proprie scelte; i livelli e gli effetti della DAW partecipano sempre al mix finale. I nuovi preset separano il suono guida del basso da quello della tastiera e impostano il basso sul canale MIDI 2, opzione già presente. Il basso guida è centrato e asciutto; gli archi Jackin partono spenti ma si possono riattivare. Per pilotare strumenti esterni usa i canali 1 (tastiera), 2 (basso) e 3 (archi). Il controllo del suono guida continua a scegliere il timbro della tastiera.

## Funzioni

- 🎻 **Archi:** una terza parte per dare corpo e volume, sul canale MIDI 3: 10 tipi: un pad con voice leading che tiene ogni accordo (anche alto, largo o a mezza battuta), string stab col piano o in levare, risposte nelle pause del piano, ottavi pulsanti, ottave disco e corse dentro ogni accordo. Si esportano da soli (clip *Strings ...*) o come traccia separata.
- ✨ **Interfaccia**, pulita e professionale: aspetto da studio grafite, pulsanti con icone, un vero trasporto (▶ ❚❚ ■), interruttori chiari per sentire il piano o il basso.
- 🎹 **Armonia:** 12 tonalità × 13 scale/modi (Maggiore, Dorian, Minore, Mixolydian, Lydian,
  Phrygian, Locrian, Minore armonica e melodica, Maggiore armonica, Lidia dominante, Misolidia b6,
  Frigia dominante). Triadi, 7ª, 9ª, 11ª/13ª, **6/9**, **add9**, **9sus4** e il **V alterato
  13(b9)** gospel, **m11 / maj9#11** ricche, **13e** soulful e **7#9** funky; tensioni gestite in automatico.
- 🎛️ **Voicing:** Close, Drop 2, Drop 2+4, Rootless, Shell, Wide (due mani), Quartal, Triadi in ottava (disco), Triade superiore (stab house), Decime aperte, Quinte aperte (pad deep), con voice
  leading automatico.
- ↗️ **Accordi di passaggio:** lo slide gospel di mezzo tono verso ogni cambio d'accordo (da sopra o da sotto).
- 🔁 **Progressioni:** 1–8 accordi, 116 preset in un menu diviso per stile (tra cui le progressioni sul circolo delle quinte e quelle cromatiche con accordi presi in prestito)
  e **DICE** per progressioni casuali ma musicali.
- ⭕ **Circolo delle quinte** interattivo: gli accordi della scala coi numeri romani, la progressione con punti numerati uniti da curve morbide, trascina i punti per cambiare gli accordi (anche fuori scala).
- 🌈 **Colori dell'armonia:** accordi e passaggi colorati in base a quanto suonano bene insieme (verde = benissimo, grigio = stride).
- 🎚️ **STILE:** impostazioni pronte per genere con un clic (deep, soulful, gospel, jackin', piano anni '90, garage, afro, neo soul…) e **RESET** per ripartire da zero.
- 🥁 **179 groove** a due mani in 13 generi (loop di **piano house**, soulful, deep, gospel, **jackin' house**, **piano jackin'**, garage, afro, funky e disco, piano house anni '90, neo soul, chill, stab dance), suonati nel classico stile piano house: una nota in alto condivisa (**Pedale house**), il basso sotto ogni stab
  più **NEW RIFF**, che genera riff funky casuali sul momento, e fill opzionali (11 stili, dalle scale gospel ai glissati di piano).
- 🎚️ **Strum** (accordi arpeggiati come un pianista vero) e **Top +8va** (nota alta raddoppiata all'ottava).
- 🎼 **Piano roll** di tutte le note che suonano (accordi, basso, fill) coi nomi degli accordi e la testina, che si apre in grande per **modificare le note una per una** (zoom, corsia della dinamica), con pulsanti separati per ascoltare e visualizzare **PIANO / BASSO / ARCHI**.
- ✏️ **Griglia ritmica modificabile** a mano, divisa in parti **A/B/C/D** da combinare,
  randomizzare (RND) e bloccare (LOCK), con una pagina **VELOCITY**: ogni colpo è un fader verde
  per regolarne la velocity a mano.
- 🎛️ **Novation Launchpad** (Mini MK3, X, Pro MK3) o **Ableton Push 2 / 3** come griglia hardware: vedi e modifichi il groove sui pad.
- 🔍 **Interfaccia ridimensionabile** e finestra mini durante il trascinamento della clip.
- 🌍 **Interfaccia in 6 lingue:** English, Italiano, Español, Français, Deutsch, Português
  (**OPZIONI → IMPOSTAZIONI**).
- 🎬 **Sezioni del brano:** Intro, Main, Break, Build-up, Drop, Outro, automatizzabili, e una
  **finestra del brano** (timeline delle sezioni, variazione e fill per sezione) per trascinare o salvare il **brano intero** coi marker, o un `.mid` per sezione.
- ⏱️ **Tempo:** agganciato alla DAW o impostato a mano.
- 📤 **MIDI:** trascina la clip nella DAW (completa, solo accordi, solo basso), salvala in
  `.mid` oppure usa il MIDI in tempo reale (basso su un canale separato, se vuoi).
- 🔊 **Suoni guida:** Rhodes, Soulful Grand, House Piano (stile M1), House Organ, Wurlitzer,
  Gospel Organ (Leslie) e Warm Pad, con chorus e **sidechain** regolabile (interno a tempo, o
  esterno dall'ingresso sidechain del plug-in, con ritmo e rilascio), più **PREVIEW**
  per sentire il riff a DAW ferma.
- 🎵 **Linea in alto** (la melodia delle note alte: morbida, ferma, in salita, in discesa, ad
  arco) e **rivolti ▲▼** su ogni accordo.
- 🎹 **IMPARA:** suona gli accordi sulla tastiera MIDI e diventano la progressione.
- 🎛️ **Chord Variation Lab:** versioni più soulful, gospel, deep o cromatiche della tua progressione, A/B mentre suona.
- 🧬 **Musical DNA:** un clic = un passo più soulful, più funky, più minimale, più energico o più raffinato.
- 🔀 **Morphing** dal tuo groove a un altro, e **arrangiamento del brano** con una variazione per sezione e un .mid per sezione.
- 🆎 **Voicing Coach:** confronta due voicing della tua progressione (estensione, movimento delle voci, linea in alto) e passa dall'uno all'altro mentre suona.
- 🎸 **Libreria di linee di basso:** 26 linee disco, funky, house, deep, garage, soulful e afro, ognuna col suo ritmo, con note di passaggio e note stoppate, che seguono i tuoi accordi.
- 🔎 **Analizzatore MIDI:** trascina un file .mid e stima tonalità, accordi e durata degli accordi, poi li carica come progressione.
- 🔄 **Variazioni** ogni 4 o 8 battute, groove da 1, 2 o 4 battute, basso **walking** e a
  **ottave sincopate**, e crescendo automatico nel build-up.
- 💾 **Preset personali**, **annulla / ripeti** (Ctrl+Z) e **salva tutte le parti** (loop e brano
  intero, completo / accordi / basso) in una cartella con un clic.

Tutti i dettagli sono nella **[guida di utilizzo](docs/GUIDA.md)**.

## Download

Le versioni compilate si trovano nella pagina
**[Releases](https://github.com/wsx79/fasegroovepiano/releases)** del repository. Le build di
sviluppo si trovano in **[Actions](https://github.com/wsx79/fasegroovepiano/actions) → Build → Artifacts**.

| Sistema | Pacchetto | Contenuto |
|---|---|---|
| **Windows 10/11 (64 bit)** | **`FaseGroovePiano-Windows-Setup.exe`** | **Installer: scegli VST3, Standalone o entrambi** |
| Windows 10/11 (64 bit) | `FaseGroovePiano-Windows.zip` | VST3 + Standalone (installazione manuale) |
| macOS 11+ (Intel e Apple Silicon) | `FaseGroovePiano-macOS.zip` | VST3 + AU + Standalone |
| Linux | `FaseGroovePiano-Linux.zip` | VST3 + Standalone |

Per l'installazione segui la [guida](docs/GUIDA.md#1-installazione).

## Supporta il progetto

Fase Groove Piano è **gratuito**. Se ti è utile e vuoi sostenerne lo sviluppo puoi fare una
donazione libera:

<p align="center">
  <a href="https://ko-fi.com/fabios1979"><b>☕ Ko-fi – ko-fi.com/fabios1979</b></a> ·
  <a href="https://paypal.me/fabios79"><b>💙 PayPal – paypal.me/fabios79</b></a>
</p>

Le stesse donazioni si raggiungono dal plugin: **OPZIONI → INFO → DONA: Ko-fi / DONA: PayPal**.

Grazie! Anche una stella ⭐ al repository o una condivisione aiutano tantissimo.

### Ascolta la mia musica

- 🎧 **Ascolta le mie produzioni su Spotify:** [Fabio 'Pitch' Serra su Spotify](https://open.spotify.com/artist/29iQGuXML8LEw3xRp1dNRP)
- 🛒 **Scarica le mie canzoni** sui maggiori distributori digitali di musica: cerca **Fabio 'Pitch' Serra**.

## Crediti

<p align="center"><img src="docs/credits.png" alt="Crediti" width="440"></p>

| | |
|---|---|
| **Idea, direzione musicale e sound** | **Fabio 'Pitch' Serra** – DJ & Producer |
| **Codice** | **Claude** (Anthropic) – assistente di programmazione AI |
| **Framework** | [JUCE](https://juce.com) |

Nel plugin i crediti si aprono da **OPZIONI → INFO** (oppure cliccando il logo in alto a sinistra).
Il pulsante **SPOTIFY** porta alla mia pagina artista.

## Privacy

Il plugin **non raccoglie dati**. L'unica connessione a internet è il controllo aggiornamenti su
GitHub, che puoi spegnere in OPZIONI → IMPOSTAZIONI. Tutto il resto resta sul tuo computer.
Vedi la [privacy policy](PRIVACY.it.md).

## Licenza

Fase Groove Piano è **software libero**: puoi usarlo, studiarlo, modificarlo e ridistribuirlo
secondo i termini della **GNU Affero General Public License v3.0 o successiva**
([LICENSE](LICENSE)).

In pratica:

- puoi usarlo **gratis**, anche per musica commerciale: la licenza riguarda il codice, non i
  brani che crei. Il MIDI e la musica che produci sono **tuoi**;
- se distribuisci una versione modificata, devi pubblicarne il codice sorgente con la stessa licenza;
- il software è fornito **"così com'è", senza garanzie**.

Il nome **Fase Groove Piano**, il logo dell'app e il logo **FS PITCH** appartengono a
Fabio 'Pitch' Serra e non sono coperti dalla licenza del codice. Se pubblichi una versione
modificata, usa un nome e un logo diversi.

Componenti di terze parti (JUCE, VST 3 SDK) e marchi: vedi
[THIRD_PARTY_NOTICES.it.md](THIRD_PARTY_NOTICES.it.md).
*VST è un marchio registrato di Steinberg Media Technologies GmbH.*

---

## Per sviluppatori

### Compilare da sorgente

Servono CMake ≥ 3.22 e un compilatore C++17 (Visual Studio 2022 su Windows, Xcode su macOS).
JUCE 8 viene scaricato automaticamente.

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel
ctest --test-dir build -C Release        # test del motore + test del plug-in
```

I plugin compilati si trovano in `build/FaseGroovePiano_artefacts/Release/`.

### Sito web

La pagina del progetto è `docs/index.html` (inglese/italiano). Per pubblicarla: nel repository
**Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/docs` → Save**.
Sarà online su `https://wsx79.github.io/fasegroovepiano/`.

### Firma e notarizzazione su macOS

Senza altre impostazioni la build per macOS è firmata "ad hoc" (l'utente lancia `xattr -cr` una
volta). Con un account Apple Developer aggiungi questi **secret** al repository (Settings →
Secrets and variables → Actions) e ogni release sarà firmata col tuo Developer ID, notarizzata e
"stapled": `MACOS_CERTIFICATE` (il `.p12` *Developer ID Application* in base64),
`MACOS_CERTIFICATE_PASSWORD`, `MACOS_SIGN_IDENTITY` (es. `Developer ID Application: Nome (TEAMID)`),
`APPLE_ID`, `APPLE_APP_PASSWORD` (una password specifica per app) e `APPLE_TEAM_ID`.
Per usare una copia locale di JUCE: `-DJUCE_DIR=/percorso/JUCE`.

Su Linux servono anche: `libasound2-dev libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev
libxext-dev libfreetype-dev libfontconfig1-dev libxcomposite-dev`.

### Pubblicare una release

1. Aggiungi in cima a [CHANGELOG.md](CHANGELOG.md) (inglese, usato per il testo della release) e
   a [CHANGELOG.it.md](CHANGELOG.it.md) la sezione della nuova versione (es. `## [1.2.0] - data`)
   e aggiorna `VERSION` in `CMakeLists.txt`, guide (EN/IT) e README (EN/IT).
2. Su GitHub apri **Actions → Build → Run workflow**, scrivi la versione in *release_tag*
   (es. `v1.2.0`) e avvia. GitHub compila per Windows, macOS e Linux e pubblica una Release con
   i tre zip. Il testo della release viene preso in automatico dalla sezione del changelog inglese.

In alternativa al punto 2 puoi pubblicare un tag:

```bash
git tag v1.1.0 && git push origin v1.1.0
```

Per correggere il testo di una release già pubblicata senza ricompilare:
**Actions → Update release notes → Run workflow** con il tag (es. `v1.1.0`).

### Struttura del codice

```
Source/engine/Theory.*        scale, accordi diatonici, nomi accordi, voicing e voice leading (C++ puro)
Source/engine/GrooveEngine.*  pattern ritmici, progressioni, swing/humanize, fill → eventi nota
Source/engine/Generators.*    riff casuali, progressioni casuali, sezioni del brano, arrangiamento
Source/GuideVoice.h           suoni guida: Rhodes, Soulful Grand, House Piano, House Organ
Source/PluginProcessor.*      parametri, tempo/sincronizzazione, MIDI in/out, esportazione clip
Source/PluginEditor.*         interfaccia grafica e pagina crediti
Source/Product.cpp            nome, link e testi del prodotto per il modulo comune
Source/Translations.inc       le traduzioni proprie del prodotto
ThirdParty/fasegroove-common/ modulo comune della famiglia (aggiornamenti, traduzioni, logo, tema, circolo delle quinte),
                              copiato dal repo fasegroove con scripts/sync.sh: si modifica lì
Resources/                    logo dell'app (SVG), icona, logo FS PITCH
installer/windows/            installer per Windows (script Inno Setup, icona, immagini, testi)
tests/EngineTests.cpp         test del motore (nessuna dipendenza da JUCE)
tests/PluginTests.cpp         test del plug-in: stato/preset, export MIDI, trasporto DAW, aggiornamento
```

Per aggiungere un groove, aggiungi una riga in `groovePatterns()` (`GrooveEngine.cpp`):
ogni carattere è un sedicesimo: `X` accento, `x` colpo, `g` ghost note, `>` anticipo (suona
l'accordo successivo), `=` tieni, `.` pausa.

I link di donazione e del codice sorgente sono in `ThirdParty/fasegroove-common/Branding.h` (`kofiUrl`,
`paypalUrl`) e in `Source/Product.cpp` (`sourceUrl`). Se un link è vuoto, il pulsante corrispondente viene nascosto.
