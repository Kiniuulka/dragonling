# CLAUDE.md — kontekst dla Claude Code

Ten plik jest czytany automatycznie przez Claude Code przy każdej sesji w tym repo. Trzymaj go zwięzłym.

## Projekt

**Dragonling** — premium gra mobilna na Androida. Gracz wykluwa, opiekuje się i wychowuje unikalnego smoka — w czasie rzeczywistym (Tamagotchi-style) — a jego decyzje kształtują osobowość, wygląd i przeznaczenie smoka. Polski UI, izometryczna grafika 2D (pixel art).

**Stack:** Android Studio, Kotlin, LibGDX 1.12+, Gradle, Tiled Map Editor, SQLite (Room), WorkManager, NotificationCompat. **Nie dodawaj nowych zależności bez pytania.**

**Build:** `./gradlew assembleDebug` (debug build). `./gradlew test` (unit testy `domain/`).

**Min SDK:** API 26 (Android 8.0). **Target SDK:** najnowsze stabilne (do ustalenia w Fazie 0).

---

## Workflow git — KRYTYCZNE

### Hard rule: NIGDY nie pushujesz na main

Pracujesz **wyłącznie** na branchach `claude/...` lub `feature/...`. Push robisz **tylko swojego brancha** (`git push -u origin claude/...`). Push na main robi **tylko Kinia**, lokalnie, po teście.

### Pętla pracy

1. Utwórz branch `claude/nazwa-brancha` (lub `feature/...`)
2. Zrób zmiany + commit lokalnie
3. **WERYFIKACJA BUILDU:** uruchom `./gradlew assembleDebug` (lub `./gradlew app:assembleDebug`). Build MUSI się zakończyć sukcesem. Jeśli się sypie — NIE pushuj, napraw, dopiero wtedy push.
4. **WERYFIKACJA TESTÓW** *(jeśli pisałeś testy)*: `./gradlew test`. Wszystkie testy muszą przejść.
5. **Pushuj brancha:** `git push -u origin claude/nazwa-brancha`
6. **Po pushu — usuń swój worktree** (jeśli pracujesz w worktree): `cd <main repo path>` → `git worktree remove <path>` lub `git worktree remove .` zależnie od narzędzia
7. Wypisz podsumowanie: zmienione pliki, branch, hash commita, **potwierdzenie buildu**, **potwierdzenie testów (jeśli były)**, potwierdzenie pushu, potwierdzenie cleanup worktree, sugerowana komenda testowa (`git checkout claude/nazwa-brancha`), scenariusze testowe do sprawdzenia

### Wyjątek od weryfikacji buildu

Jeśli sprint dotyczy **wyłącznie** plików niewchodzących do build path (dokumentacja w `docs/`, README, `.gitignore`, GitHub Actions YAML, CLAUDE.md, TODO_release.md) — możesz pominąć build i pushować od razu.

---

## Architektura — trzy warstwy (krytyczne)

Projekt ma ścisły podział warstw — łamiesz to tylko z dobrej przyczyny i tylko po pytaniu Kini.

### `app/src/main/kotlin/com/kiniuulka/dragonling/domain/`
**Czysty Kotlin. Zero importów `com.badlogic.gdx.*` i `android.*`.**

Logika gry: smok, genetyka, gniazdo, ekonomia, save data, czas. Pure functions. Testowalna na JVM przez JUnit.

Przykłady:
- `domain/dragon/Dragon.kt` — data class
- `domain/dragon/NeedsLogic.kt` — pure functions (`fun calculateHunger(state, hours): DragonState`)
- `domain/genetics/GeneticsLogic.kt` — krzyżowanie, mutacje
- `domain/save/SaveData.kt` — DTO

### `app/src/main/kotlin/com/kiniuulka/dragonling/game/`
**LibGDX layer.** Render, input, animacje, kamera, audio. Konsumuje stan z domain.

Przykłady:
- `game/DragonlingGame.kt` — klasa główna (Game)
- `game/screens/NestScreen.kt` — Screen
- `game/render/DragonRenderer.kt` — sprite layers

### `app/src/main/kotlin/com/kiniuulka/dragonling/platform/`
**Android-specific.** Powiadomienia, WorkManager, IAP, Room database.

Przykłady:
- `platform/MainActivity.kt`
- `platform/notifications/DragonNotificationManager.kt`
- `platform/persistence/DragonDatabase.kt`

### Testy: `app/src/test/`
JUnit dla `domain/`. Testujemy pure functions, edge case'y czasu, dziedziczenie genów, persystencję.

---

## Konwencje nazewnictwa (Kotlin)

- **Klasy / data class / object** = **PascalCase** (`Dragon`, `GeneticsLogic`)
- **Funkcje / zmienne** = **camelCase** (`calculateHunger`, `currentNeeds`)
- **Stałe (`const val` lub w companion object)** = **UPPER_SNAKE_CASE** (`HUNGER_DECAY_RATE`)
- **Enum values** = **UPPER_SNAKE_CASE** (`Rarity.LEGENDARY`)
- **Pakiety** = **lowercase** (`com.kiniuulka.dragonling.domain.dragon`)
- **Pliki** = nazwa głównej klasy (`Dragon.kt`)

## Język w kodzie

- **UI gry po polsku** — stringi w `res/values/strings.xml`, gotowe pod lokalizację EN
- **Nazwy klas, funkcji, zmiennych po angielsku** (standard Kotlin)
- **Komentarze i KDoc po polsku** — to projekt prywatny

## Idiomy Kotlin (preferowane)

- ✅ Data classes dla DTO i stanu
- ✅ Sealed classes dla wariantów
- ✅ Pure functions w domain layer (immutability, `val` zamiast `var`, `copy()` zamiast mutowania)
- ✅ Extension functions dla czytelności
- ❌ Brak `lateinit var` w domain layer
- ❌ Brak `!!` (force unwrap) — używaj `?.let`, `?:`, `requireNotNull()`
- ❌ Brak globalnych singletonów z mutowanym stanem

---

## Klimat wizualny i estetyka

**"Przytulna baśń o smoku, w której każda łuska coś znaczy."** Inspiracje: Stardew Valley, Eastward, Spirit Pets.

### Paleta
- **Ciepłe (główne):** złote, miedziane, kremowy, brązy
- **Chłodne (kontrast):** błękity nieba, teal, lawenda
- **Stany HUD:** ciepły zielony (dobrze), ciepły amber (uwaga), ciepły coral (krytyczne) — NIGDY jaskrawy red

### Pixel art
- Tile size 32×16 (izometryczny ratio 2:1)
- Smok = sprite layers: ciało / skrzydła / rogi / oczy / wzór (genetyka determinuje który layer)
- Polish na końcu (Faza 4) — w Fazach 1-3 placeholdery OK

### Brak
- Comic Sans, Papyrus
- Fluo neon RGB
- Wybuchowych efektów "level up"

---

## 🛡️ FILOZOFIA PROJEKTOWA — czego NIE WOLNO złamać

To są świadome decyzje z GDD. **Nie "ulepszaj" pochopnie.** Każde odejście = osobna rozmowa z Kinią.

### 3 filary projektowe (GDD §1.2)
1. **Przywiązanie emocjonalne** — ten smok jest jego, niepowtarzalny
2. **Słodycz z głębią** — wygląda uroczo, pod spodem realne systemy
3. **Szacunek do czasu gracza** — premium = brak grindu, FOMO, energy systemów

### Mechaniki święte
4. Tamagotchi-loop jest święty (P0 KRYTYCZNY) — 5 potrzeb, real-time decay
5. Hodowla / genetyka jest święta (P0 KRYTYCZNY) — USP gry, każdy smok unikalny
6. Brak walk smoków w MVP — Update 1.1
7. Brak open worldu w MVP — Update 1.2 lub DLC
8. Brak rozszerzonej fabuły w MVP — Update 1.3 lub DLC
9. **4 etapy życia, koniec** — Jajo, Hatchling, Juvenile, Adult
10. **5 potrzeb, koniec** — Głód, Energia, Czystość, Szczęście, Więź. Więź tylko rośnie.
11. Cykl życia liczy się w czasie RZECZYWISTYM, smok rośnie wolniej gdy niezadowolony
12. Genom 16-32 genów, mutacje 3%, rzadkość common/uncommon/rare/legendary
13. Osobowość kształtowana decyzjami, nie statystykami w menu
14. **4 lokacje w MVP, koniec** — Gniazdo, Wioska, Łąka treningowa, Pole genetyki/Inkubator
15. Premium one-time purchase, **NIGDY mikrotransakcje**
16. Pierwsza godzina gry = wyklucie pierwszego jaja

### Zasady technical
17. Domain layer = czysty Kotlin, BEZ LibGDX/Android
18. Domain layer = testy jednostkowe (JUnit) domyślnie

---

## TODO_release.md

W głównym katalogu repo żyje plik `TODO_release.md` — **żywy dokument projektowy** z czterema sekcjami:
1. Dług pod release
2. ADR (Architecture Decision Records) — to jest "DECISIONS.md" z GDD §9.1
3. Paczki-zalążki
4. Future hooks

Aktualizuj go **w tym samym sprincie** wg instrukcji w prompcie od architekta. Jeśli prompt nie ma sekcji "TODO_release.md — aktualizacje" — **nie ruszaj go**.

---

## Logowanie (proponowane tagi)

Używaj tagów z prefiksem `DR_` (Dragonling) dla łatwego filtrowania w Logcat:

`DR_NEEDS`, `DR_GENETICS`, `DR_BREEDING`, `DR_NEST`, `DR_LIFECYCLE`, `DR_SAVE`, `DR_NOTIFY`, `DR_RENDER`, `DR_INPUT`, `DR_AUDIO`, `DR_IAP`, `DR_TIME`, `DR_PERSONALITY`, `DR_QUEST`, `DR_UI`

Filtr w Logcat: `DR_*` (wildcard) lub konkretny tag.

W release build logi powinny być wyłączone (sprawdzaj `BuildConfig.DEBUG`).

---

## Co robisz przy każdym sprincie

1. Czytasz prompt od architekta
2. Robisz zmiany **dokładnie wg specyfikacji** — nic nie dodajesz "przy okazji"
3. Jeśli musisz coś dostosować od specyfikacji — opisz transparentnie w podsumowaniu po pushu
4. Zachowujesz mechaniki które już działają (sekcja "CZEGO NIE WOLNO RUSZAĆ" w prompcie)
5. Trzymasz konwencje (Kotlin idiomy, paleta, naming, warstwy domain/game/platform)
6. Domain layer → pisz testy jednostkowe (chyba że prompt mówi inaczej)
7. **Zanim pushnij brancha — uruchom `./gradlew assembleDebug` i (jeśli były testy) `./gradlew test`. Build i testy MUSZĄ przejść.**
8. Branch + commit + push + cleanup worktree + podsumowanie

## Czego NIE robisz

- Nie pushujesz na main
- Nie dodajesz nowych zależności do `build.gradle` bez prośby w prompcie
- Nie zmieniasz mechanik z listy "Filozofia projektowa" powyżej
- Nie zmieniasz liczb balansowych (tempa spadku potrzeb, % mutacji, czasy ewolucji) bez wyraźnej prośby
- Nie pomijasz weryfikacji buildu
- Nie pomijasz cleanup worktree
- Nie importujesz `com.badlogic.gdx.*` ani `android.*` w `domain/`
- Nie używasz `!!` (force unwrap) ani `lateinit var` w `domain/`
