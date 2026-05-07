# 📦 TODO_release.md — żywy dokument projektowy Dragonling

Ten plik to **rejestr decyzji długoterminowych, długu pod release i przyszłych pomysłów**. Aktualizowany w tym samym sprincie co decyzja, której dotyczy.

Sekcja **ADR** (Architecture Decision Records) jest jednocześnie tym, co GDD §9.1 nazywa "DECISIONS.md" — łączymy oba dokumenty w jeden punkt prawdy.

---

## 1. 🪨 Dług pod release

*Sekcja będzie wypełniana w miarę projektu. Faza 0 — pusto, ruszamy z czystą kartą.*

Typowe kategorie do śledzenia w tej sekcji (orientacyjnie):
- Testy automatyczne (JUnit dla `domain/`, Espresso dla UI flows)
- Dokumentacja kodu (KDoc dla pure functions)
- Accessibility (TalkBack, font scaling, color contrast)
- Lokalizacja angielska (UI po polsku → przed release potrzebny EN)
- Performance audit (jak gra chodzi na słabszych telefonach)
- Battery audit (real-time mechanics + WorkManager)
- APK size optimization (atlasy textur, kompresja audio)
- Privacy policy + GDPR compliance
- Crashlytics / monitoring (decyzja: czy w MVP)
- Google Play Store listing (zrzuty, opis, słowa kluczowe — Faza 6)

---

## 2. 📐 ADR — Architecture Decision Records

Numerowane decyzje długoterminowe. Każda ma format: **Kontekst / Wybór / Powody / Konsekwencje / (opcjonalnie) Korekty po teście**.

### ADR-01: Stack technologiczny — Android Studio + Kotlin + LibGDX
**Data:** 2026-05-07
**Kontekst:** Projekt to premium gra mobilna na Androida (Google Play). Trzeba wybrać stack: silnik gry, język, IDE.
**Wybór:** Android Studio (IDE) + Kotlin (język) + LibGDX 1.12+ (silnik gry) + Gradle (build system).
**Powody:** Kotlin = nowoczesny, idiomatyczny, dobrze testowalny. LibGDX = sprawdzony silnik 2D z izometrycznymi mapami i Box2D, działa też na desktop/iOS (możliwość post-launch portu). Android Studio = standard ekosystemu Android. Wszystko za darmo, otwarte, dobrze udokumentowane.
**Konsekwencje:** Zależności w `build.gradle` na start: LibGDX core, Android backend, ewentualnie Box2D, Room (persystencja), WorkManager (offline state). Nowych zależności NIE dodajemy bez ADR.
**Korekty po teście:** —

### ADR-02: Architektura trzywarstwowa — domain / game / platform
**Data:** 2026-05-07
**Kontekst:** GDD §3.3 + `STRUKTURA_PLIKOW.md` definiują ścisły podział kodu na trzy warstwy. Trzeba to wyraźnie zapisać jako decyzję, bo łamanie warstw = trudne testy + plątanina kodu.
**Wybór:**
- `domain/` = czysty Kotlin, BEZ importów `com.badlogic.gdx.*` ani `android.*`. Logika gry, smok, genetyka, ekonomia, save data. Pure functions.
- `game/` = LibGDX. Render, input, kamera, animacje, audio. Konsumuje stan z `domain/`.
- `platform/` = Android-specific. Powiadomienia, WorkManager, Room database, IAP.
**Powody:** Domain layer testowalny na czystym JVM przez JUnit (bez emulatora). Łatwiejszy refactor. Możliwy port na inną platformę (desktop/iOS) bez przepisywania logiki. Claude Code dobrze generuje pure functions i testy do nich.
**Konsekwencje:** Każdy nowy plik trafia do jednej z trzech warstw — decyzja w prompcie sprintu. Testy jednostkowe dla `domain/` są domyślne. Próg refaktora: pojedynczy plik w `game/` >500 linii lub `domain/` >jednoplikowy moduł = rozmowa o refaktorze.
**Korekty po teście:** —

### ADR-03: Model monetyzacji — premium one-time purchase, bez mikrotransakcji
**Data:** 2026-05-07
**Kontekst:** GDD §1.2 + §2.3. Filar 3 projektu = "szacunek do czasu gracza". Świadoma decyzja przeciwko F2P pułapkom.
**Wybór:** Premium one-time purchase, cena 14-22 zł (3-5 USD) na Google Play. Bez reklam, bez mikrotransakcji, bez subskrypcji, bez energy systemów, bez battle passów, bez sezonów, bez FOMO.
**Powody:** Filar 3 z GDD. Zaufanie gracza = kupuje raz, dostaje pełną grę. Łatwiejszy do utrzymania kod (brak IAP backendu w MVP, brak balansowania ekonomii pod monetyzację). Pozycjonowanie: premium nisza ("Stardew Valley dla fanów smoków"), nie konkurencja z F2P.
**Konsekwencje:** Możliwy DLC płatny w przyszłości (po sukcesie premiery, GDD §2.4) — ale NIGDY mikrotransakcje. Ryzyko: rynek premium na Androidzie jest niszowy (ryzyko 6 z `AMBICJA_RYZYKA.md`). Mitygacja: marketing organiczny + devlog od fazy 1.
**Korekty po teście:** —

### ADR-04: Kierunek wizualny — pixel art izometryczny
**Data:** 2026-05-07
**Kontekst:** GDD §7.3 oferował 3 opcje (pixel art / hand-painted / vector). Trzeba wybrać.
**Wybór:** Pixel art, izometryczny rzut. Tile size 32×16 (klasyczny ratio 2:1). Smok jako kompozycja sprite layers (ciało / skrzydła / rogi / oczy / wzór).
**Powody:** GDD §7.3 — Opcja A. Łatwiejsza produkcja solo, krótszy czas tworzenia jednego sprite'a, niższa tolerancja na błędy proporcji. Sprite layers = naturalne wsparcie dla genetyki (każdy gen = osobny plik sprite'a). Mood projektu (przytulna baśń, GDD §7.4) dobrze pasuje do pixel artu.
**Konsekwencje:** Tiled Map Editor jako narzędzie map (format TMX). Aseprite/Krita do sprite'ów. TexturePacker (LibGDX built-in) do atlasów. Decyzja zamraża kierunek — zmiana po stworzeniu pierwszych assetów = duża praca.
**Korekty po teście:** —

### ADR-05: Zakres MVP — 4 lokacje, 5 potrzeb, 4 etapy życia. Walki / open world / fabuła poza MVP
**Data:** 2026-05-07
**Kontekst:** GDD §5.1-§5.3 + filozofia projektowa. Solo, 8-10 miesięcy, scope creep = śmierć projektu (ryzyko 1 z `AMBICJA_RYZYKA.md`). Twardo zamykamy zakres MVP.
**Wybór:**
- **4 lokacje:** Gniazdo (edytowalne), Wioska (sklep, NPC, questy), Łąka treningowa (mini-gry), Pole genetyki / Inkubator (rozmnażanie).
- **5 potrzeb:** Głód, Energia, Czystość, Szczęście, Więź (ostatnia tylko rośnie).
- **4 etapy życia:** Jajo, Hatchling, Juvenile, Adult.
- **Świadomie poza MVP:** walki/turnieje (Update 1.1), open world / eksploracja (Update 1.2 lub DLC), rozszerzona fabuła (Update 1.3 lub DLC).
**Powody:** Każdy z odłożonych systemów to OSOBNA gra w skali pracy. Solo + 8-10 mies. = trzeba twardo trzymać scope. Filary GDD §1.2 (przywiązanie emocjonalne, słodycz z głębią, szacunek do czasu) realizują się TYM zakresem — większy zakres je rozcieńcza.
**Konsekwencje:** Każdy nowy feature przechodzi test "czy jest w GDD §5.1 lub fazach 1-4?" — jeśli nie, trafia do "Future hooks" lub odpowiedniego Update'a. Architekt (Claude w chacie) aktywnie blokuje scope creep w planowaniu sprintów.
**Korekty po teście:** —

---

## 3. 📦 Paczki — zalążki

*Pomysły mechaniczne czekające na konkretny sprint. Faza 0 — pusto.*

Format wpisu (do użycia w przyszłości):

### Paczka X (zalążek): krótka nazwa
**Faza:** X
**Otwarte pytania:** ...
**Wymagania techniczne (orientacyjnie):** ...
**Powiązane ADR:** ...

---

## 4. 🪝 Future hooks

*Luźne miejsca w designie — NIE decyzje, tylko zarezerwowane pomysły. Faza 0 — pusto.*

Format wpisu (do użycia w przyszłości):

- **Nazwa pomysłu** (post-MVP / Update 1.x): krótki opis. Otwarte pytania: ...

---

*Wersja 1.0 — założenie pliku w Fazie 0. Plik aktualizowany w każdym sprincie który dotyka decyzji długoterminowych.*
