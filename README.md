# LearnLa

App iPhone per imparare l'inglese partendo dall'italiano, pensata attorno a un **widget interattivo**: la parola del momento sta nella schermata Home, si tocca per vedere la traduzione e si risponde a un mini-quiz senza aprire l'app. Dietro c'è un percorso completo (vocabolario, grammatica, ascolto, ripasso a intervalli) che funziona **interamente offline**: nessuna chiamata di rete, nessun account, nessun dato che lasci il telefono.

<p align="center">
  <img src="docs/screenshots/04-oggi.png" width="170" alt="Oggi">
  <img src="docs/screenshots/06-impara.png" width="170" alt="Impara">
  <img src="docs/screenshots/09-lezione.png" width="170" alt="Lezione di grammatica">
  <img src="docs/screenshots/03-quiz.png" width="170" alt="Quiz">
  <img src="docs/screenshots/05-progressi.png" width="170" alt="Progressi">
</p>

- **Piattaforma:** iPhone, iOS 17 o successivo. SwiftUI, Observation, SwiftData, WidgetKit, App Intents, AVFoundation.
- **Lingue dell'interfaccia:** italiano e inglese (String Catalog).
- **Contenuti:** 8.378 voci tra parole, phrasal verb, frasi e verbi irregolari (A1–C1), con IPA, traduzione ed esempio; 106 lezioni di grammatica con 841 esercizi.
- **Stato:** progetto personale in sviluppo, non pubblicato sull'App Store.

---

## Indice

1. [Cosa fa](#cosa-fa)
2. [Schermate](#schermate)
3. [Architettura](#architettura)
4. [Scelte tecniche](#scelte-tecniche)
5. [La pipeline dei contenuti](#la-pipeline-dei-contenuti)
6. [Test e qualità](#test-e-qualità)
7. [Cosa dimostra questo progetto](#cosa-dimostra-questo-progetto)
8. [Provarlo](#provarlo)
9. [Struttura del repository](#struttura-del-repository)
10. [Limiti noti e prossimi passi](#limiti-noti-e-prossimi-passi)

---

## Cosa fa

L'app ha cinque schede.

| Scheda | A cosa serve |
|---|---|
| **Oggi** | Carta del giorno, serie di giorni consecutivi, anello dell'obiettivo giornaliero, stato dei ripassi. |
| **Impara** | *Introduce* materiale nuovo, in cinque modi: **Nuove parole** (carta, "la so già" / "la studio", mini-verifica), **Grammatica** (lezioni in italiano con esempi, errori tipici e 8 esercizi), **Ascolto e dettato** (scegli le parole o scrivi), **Verbi irregolari** (passato e participio), **Frasi da ricomporre** (dalla traduzione italiana all'ordine delle parole inglesi). |
| **Libreria** | Tutte le voci, filtrabili per livello e tipo, con ricerca e scheda di dettaglio (IPA, ascolto UK/US, esempio). |
| **Pratica** | *Consolida*: **Ripasso del giorno** (mix di domande sulle voci in scadenza), **Quiz parole** (5 tipi di domanda), **Parole difficili** (quelle che si sbagliano più spesso) e **Sfida a tempo** (60 secondi, un errore toglie 3 secondi). |
| **Profilo** | Livello, accento britannico o americano, voce (femminile/maschile), obiettivo giornaliero. |

Altri punti da segnalare:

- **Test di livello adattivo** al primo avvio, oppure scelta manuale del livello.
- **Widget** piccolo e medio per la Home e rettangolare/in linea per la Lock Screen. Il widget medio è un mini-quiz interattivo: risposta sbagliata in rosso, la parola non cambia finché non si indovina, poi verde e dopo un paio di secondi passa alla successiva. Un pulsante riproduce la pronuncia.
- **Nessuna ripetizione** della stessa carta nell'arco della giornata.
- **Ripasso a intervalli** (SM-2 semplificato) condiviso da tutte le sezioni e dal widget.
- **Cinque tipi di domanda** sulla stessa parola: significato, traduzione, frase da completare, scrittura e ascolto. Le voci appena iniziate ricevono solo quelle di riconoscimento; più la voce è conosciuta, più spesso la domanda è difficile.
- **Audio** con la voce di sistema (offline), lettura normale o lenta e parola per parola.
- **Deep link** `learnla://item/<id>` dal widget alla scheda della voce.

## Schermate

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/01-benvenuto.png" width="200"><br><sub>Primo avvio</sub></td>
    <td align="center"><img src="docs/screenshots/04-oggi.png" width="200"><br><sub>Oggi: serie e obiettivo</sub></td>
    <td align="center"><img src="docs/screenshots/05-progressi.png" width="200"><br><sub>Progressi</sub></td>
    <td align="center"><img src="docs/screenshots/11-profilo.png" width="200"><br><sub>Profilo</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/06-impara.png" width="200"><br><sub>Impara</sub></td>
    <td align="center"><img src="docs/screenshots/07-nuova-parola.png" width="200"><br><sub>Nuova parola</sub></td>
    <td align="center"><img src="docs/screenshots/08-grammatica.png" width="200"><br><sub>Grammatica: elenco</sub></td>
    <td align="center"><img src="docs/screenshots/09-lezione.png" width="200"><br><sub>Grammatica: lezione</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/10-frasi-da-ricomporre.png" width="200"><br><sub>Frasi da ricomporre</sub></td>
    <td align="center"><img src="docs/screenshots/02-pratica.png" width="200"><br><sub>Pratica</sub></td>
    <td align="center"><img src="docs/screenshots/03-quiz.png" width="200"><br><sub>Quiz parole</sub></td>
    <td></td>
  </tr>
</table>

### Widget

<p>
  <img src="docs/screenshots/widget-small.png" height="190" alt="Widget piccolo">
  &nbsp;
  <img src="docs/screenshots/widget-medium.png" height="190" alt="Widget medio con mini-quiz">
</p>

> Le immagini dell'app sono generate dal test `ScreenshotTests` (si attiva solo se esiste la cartella `/tmp/learnla-shots`); quelle del widget vengono dalle anteprime di Xcode.

## Architettura

Tre target che condividono un pacchetto Swift locale, più uno strumento Python fuori dall'app.

```mermaid
flowchart LR
    subgraph APP["LearnLa (app, SwiftUI + MVVM)"]
        V["Views"] --> VM["ViewModel @Observable"]
    end
    subgraph WID["LearnLaWidget (WidgetKit + App Intents)"]
        TP["TimelineProvider"]
        IN["Intent: svela, avanti, rispondi, ascolta"]
    end
    subgraph CORE["Core (Swift Package locale)"]
        SV["Services"]
        DOM["Dominio: sessioni, SM-2,<br/>test di livello, quiz, dettato"]
        PER["Persistenza"]
        CON["Contenuti JSON"]
        AUD["Audio: voce di sistema"]
    end
    subgraph STORE["App Group (condiviso)"]
        SD[("SwiftData: progressi")]
        UD[("UserDefaults: stato del widget,<br/>registro, attività, preferenze")]
    end
    VM --> SV
    TP --> SV
    IN --> SV
    SV --> DOM
    SV --> PER
    SV --> CON
    SV --> AUD
    PER --> SD
    PER --> UD

    subgraph TOOLS["Tools/ContentPipeline (Python, sul Mac)"]
        PIPE["generate.py + pipeline.py + grammar.py"]
    end
    PIPE -. "scrive i JSON" .-> CON
```

**Livelli**

- **View**: solo presentazione. Ogni schermata complessa ha un *ViewModel* `@MainActor @Observable` che orchestra e non contiene regole di dominio.
- **Core**: tutta la logica, senza dipendenze dall'interfaccia. L'app, il widget e i test importano lo stesso pacchetto.
- **Dominio come macchine a stati pure**: `PracticeSession`, `ReviewSession`, `StudySession`, `ListeningSession`, `OrderingSession`, `TimedChallenge`, `PlacementTest`… sono `struct` con metodi `mutating`, senza timer, senza I/O. Il tempo (`AppClock`) e il caso (`RandomSource`) sono **iniettati**, quindi tutto è deterministico nei test.
- **`Services`**: unico punto di accesso (con dipendenze sostituibili) per app, widget e intent. Contiene i casi d'uso: costruire una sessione, registrare un esito, pianificare la timeline del widget.
- **Contenuti**: file JSON per livello (`en-it.b1.json`) caricati solo quando servono, perché il widget ha poca memoria. Gli id iniziano dal livello (`b1-pv-give-up`) così la ricerca per id sa in quale file guardare.
- **Persistenza**: SwiftData per i progressi (nell'App Group, così app e widget vedono gli stessi dati) e `UserDefaults` dell'App Group per stato del widget, registro delle carte mostrate, registro giornaliero delle attività e preferenze.

**Dove sta il codice**

| Cartella | Contenuto |
|---|---|
| `LearnLa/` | App: `App/`, `DesignSystem/`, `Features/` (una cartella per schermata), `Audio/` |
| `LearnLaWidget/` | Estensione widget: provider, viste, `AppIntentsPackage` |
| `Packages/Core/` | Pacchetto: `Domain/`, `Grammar/`, `Persistence/`, `Content/`, `Audio/`, `Intents/`, `Support/`, `Resources/` (i JSON) |
| `Tools/ContentPipeline/` | Pipeline di generazione e controllo dei contenuti (Python) |
| `LearnLaTests/`, `LearnLaUITests/`, `Packages/Core/Tests/` | Test dell'app, dell'interfaccia e del pacchetto |

## Scelte tecniche

**Il widget è il punto di partenza, non un'aggiunta.**
Un intent interattivo gira in un processo separato e di breve durata, quindi tutto lo stato sta nell'App Group e il widget *legge* una timeline già pianificata invece di calcolare. La timeline conserva l'orario originale della carta in mostra: senza questo, ogni ricarica (il sistema ne fa di extra) allungherebbe la carta di 15 minuti. Un registro delle carte mostrate evita le ripetizioni nella giornata, ed è coperto da test di simulazione su più giorni.

**Risposte del widget veloci: `DeferringProgressStore`.**
Aprire SwiftData in un processo appena avviato costa, e il widget si ridisegna solo quando l'intent ha finito. Le risposte date dal widget vengono quindi *accodate* come pochi byte nelle impostazioni condivise e scritte nel database alla prima lettura successiva (di norma all'apertura dell'app), senza contarle due volte.

**Un intent che gira nell'app, in un pacchetto.**
Il pulsante audio del widget è un `AudioPlaybackIntent`, che il sistema esegue nell'app. L'intent sta nel pacchetto `Core`, quindi app ed estensione dichiarano `AppIntentsPackage` per includerlo nei propri metadati. La sessione audio si attiva fuori dal thread principale, con ritentativi e un ripiego su una sessione propria del sintetizzatore se l'app, avviata in background, non riesce ad attivare la sua.

**Ripasso a intervalli (SM-2 semplificato).**
Tutti i modi di rispondere alimentano lo stesso calendario. Una voce incontrata in *Impara* parte da uno stato scelto ("la so già": prima verifica fra 14 giorni; "la studio": domani), non da una risposta di ripasso. Le risposte giuste della mini-verifica non spostano il calendario, per non contare due volte la stessa conoscenza.

**Test di livello adattivo.**
Una scala a gradini (si parte da B1; giusta sale, sbagliata scende; il passo si dimezza a ogni inversione) con tre formati di domanda. La stima è limitata dal livello della voce risposta, per non salire oltre ciò che è stato provato.

**Scelta dei formati di domanda.**
Le voci con intervallo corto ricevono domande di riconoscimento; con l'aumentare dell'intervallo, circa il 70% delle domande passa a quelle di richiamo (frase da completare, scrittura, ascolto). La frase con il buco copre solo parole intere e tutte le occorrenze della voce, perché la risposta non resti scritta nella frase.

**Dettato e ordinamento.**
Il confronto del dettato usa la sottosequenza comune più lunga, così una parola dimenticata non rende sbagliate tutte le successive. Le tessere da riordinare non sono mai già nell'ordine giusto, e la prima parola perde la maiuscola per non rivelare l'inizio.

**Accessibilità come criterio di accettazione.**
Il colore non è mai l'unico segnale (icona e testo accanto agli esiti, sottolineatura per le parole sbagliate), le aree toccabili sono almeno 44 punti, il testo scala con Dynamic Type e un audit automatico di Xcode gira in chiaro e in scuro.

## La pipeline dei contenuti

I contenuti non sono scritti a mano: li genera **Claude** offline, sul Mac dello sviluppatore, con controlli di qualità. L'app non chiama mai l'API e la chiave non entra mai nel repository né nell'app.

Fasi (ognuna riprende da dove era arrivata e costa solo ciò che manca):

| Fase | Cosa fa |
|---|---|
| `lemmas` / `enrich` | Elenco delle voci per livello e tipo; poi IPA, traduzione, esempio e traduzione dell'esempio, con uscita strutturata (JSON schema). |
| `build` / `tidy` | Assemblaggio dei file; normalizzazione, deduplica fra livelli (anche per punteggiatura o forme irregolari) e quarantena di voci inventate. |
| `audit` / `relevel` | Il modello valuta *alla cieca* il livello di ogni parola; la scala viene **calibrata** (il valutatore tende a spostare i livelli di uno da B1 in su) prima di spostare qualcosa, con una protezione contro audit anomali. |
| `review` | Rilettura *alla cieca* di significato ed esempio: il modello scrive prima le proprie traduzioni, poi giudica quelle nostre. Applicabile solo dopo aver visto l'elenco. |
| `grammar` / `grammar-check` / `grammar-build` | 106 argomenti con lezione, errori tipici ed esercizi; ogni esercizio viene **risolto alla cieca** e scartato se la risposta non coincide con la chiave o se le risposte giuste sono più d'una. |
| `validate` | Controlli di forma sui file che finiscono nell'app. |

Altri aspetti: confronto fra modelli (Opus, Sonnet, Haiku) su qualità e costo prima di scegliere, conteggio dei token e del costo a ogni comando, stima dei costi prima di spendere (`--yes` obbligatorio) e 99 test con un finto modello, quindi senza rete né spesa. A titolo di esempio, la rilettura di tutte le traduzioni è costata circa 16 dollari e la grammatica circa 7.

## Test e qualità

Oltre 330 test automatici.

| Livello | Strumento | Cosa copre |
|---|---|---|
| **Pacchetto `Core`** | Swift Testing, 188 test | Macchine a stati, SM-2, test di livello, selezione delle carte, timeline del widget (con simulazioni di più giorni e prove di stress), dettato, ordinamento, verbi irregolari, sfida a tempo, persistenza, coerenza dei contenuti inclusi. |
| **App** | Swift Testing, 17 test | Logica delle viste (Libreria, lettore di pronuncia con un finto motore vocale). |
| **Interfaccia** | XCUITest, circa 30 test | Flussi completi di ogni sezione, con stato isolato (`-UITesting`) e **audit di accessibilità** in chiaro e in scuro. |
| **Pipeline** | `unittest`, 99 test | Ogni fase con un finto modello. |

Tra i controlli sui contenuti: id univoci, tutte le 170 forme dei verbi irregolari leggibili, una sola risposta giusta in ognuna delle 340 domande sui verbi, nessuna risposta lasciata nella frase con il buco.

## Cosa dimostra questo progetto

- **Architettura che si può provare.** Logica di dominio fuori dalle viste, in macchine a stati pure con tempo e casualità iniettati: è ciò che permette di testare in millisecondi una giornata intera di widget o una sessione di sfida a tempo.
- **WidgetKit e App Intents a un livello non banale.** Stato condiviso tra processi, timeline coerenti con ciò che l'utente vede, intent interattivi, intent eseguiti nell'app da un pacchetto, vincoli di memoria dell'estensione.
- **Un prodotto coerente, non una raccolta di schermate.** Una divisione chiara fra *Impara* e *Pratica*, un solo calendario di ripasso che tutte le sezioni alimentano, serie e obiettivo giornaliero che contano ciò che l'utente fa davvero.
- **Offline per progetto.** Nessuna rete, nessuna chiave, nessun dato che esce dal dispositivo: una scelta di privacy e di robustezza, con i contenuti generati in anticipo.
- **Uso dell'IA come strumento di ingegneria dei contenuti, con rigore.** Uscite strutturate, valutazioni *alla cieca*, calibrazione di un valutatore imperfetto, soglie contro i risultati anomali, applicazione solo dopo revisione, costi misurati. Il modello produce; il codice verifica.
- **Qualità verificabile.** Test a più livelli, audit di accessibilità automatico, localizzazione in due lingue, e un'abitudine: ogni difetto trovato (una ripetizione nel widget, una frase con il buco che lasciava la risposta) diventa un test.
- **Lavoro iterativo su feedback reale.** Molte scelte nascono da prove su un iPhone vero: la lentezza del widget, il blocco dell'audio, i caratteri che scalano, le voci incomprensibili.

## Struttura del repository

```
LearnLa/                 App (SwiftUI)
  App/  Audio/  DesignSystem/  Features/{Today,Learn,Study,Grammar,Listening,Irregular,Ordering,Library,Practice,Progress,Profile,Onboarding}
LearnLaWidget/           Estensione widget
Packages/Core/           Logica condivisa, contenuti e test
  Sources/Core/{Domain,Grammar,Persistence,Content,Audio,Intents,Support,Resources}
LearnLaTests/            Test dell'app
LearnLaUITests/          Test dell'interfaccia e immagini del README
Tools/ContentPipeline/   Generazione e controllo dei contenuti (Python)
docs/screenshots/        Immagini del README
```

## Limiti noti e prossimi passi

**Limiti**

- I **livelli** sono relativi: da B1 in su le etichette sono circa un livello sotto rispetto a un secondo valutatore (documentato dall'audit), quindi non vanno lette come certificazioni CEFR.
- I contenuti sono generati da un modello e **riletti solo in parte**: una rilettura automatica completa delle traduzioni e un controllo a campione di circa 210 voci e di tutti gli errori tipici di grammatica non hanno trovato errori gravi, ma non c'è una revisione umana sistematica.
- La **voce** è quella di sistema: la qualità dipende dalle voci installate sul dispositivo (le versioni "migliorate" si scaricano da Impostazioni).
- Nelle frasi da ricomporre il controllo è rigoroso: una sola frase è giusta, anche se in inglese certi avverbi possono stare in più posti.
- Nessun **privacy manifest** e nessun obiettivo di distribuzione sull'App Store, per ora.

**Prossimi passi**

- Ripasso della grammatica con promemoria a intervalli e verifica periodica del livello.
- Letture graduate con tocco sulla parola.
- Promemoria giornaliero, configurazioni del widget e StandBy.
- Voci neurali pre-generate (valutato il costo: poche unità di dollari per le sole parole in due accenti, alcune decine includendo le frasi d'esempio; pesa anche sulle dimensioni dell'app).

## Licenza

Da definire.
