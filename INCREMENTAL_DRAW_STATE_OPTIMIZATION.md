# AstroHybrid 1.2.33 – Kyty int21 CPU-Optimierung

## Ziel und feste Basis

- Ziel ist ausschließlich `Build/RunHybrid/kyty_gpu.dll`; AstroBot, AnyPS5, Launcher und Spieldateien bleiben unverändert.
- Basis-Kyty: `Jetsku/KytyPS5`, Tag `u59-windows-20261024-int21`, Commit `744705ee1df4b0acb1af382ff5c32ca4a20aa5f7`.
- Für die geplante Reproduktion ist die vollständige Patch-Serie `Source/kyty-hybrid/0001…0097` zu berücksichtigen, nicht nur die 64 Patches aus der bisherigen README-Angabe. Die tatsächliche Branch-Inventur enthält 97 nummerierte Patches bis 0097; 0062 ist vorhanden.
- Patches werden in Dateinamen-Reihenfolge mit `git am --keep-cr` angewendet. Patch-Dateien sind nicht gleichbedeutend mit bereits angewendeten oder getesteten Änderungen.
- **Wichtige Kompatibilitätsprüfung:** 0094 und 0095 sind ausdrücklich als int22-Backports bezeichnet. Sie müssen gegen den festgelegten int21-Basistag einzeln geprüft werden. Nicht stillschweigend überspringen, aber auch nicht als int21-kompatibel voraussetzen. Bei Konflikten ist die Anpassung an int21 separat zu dokumentieren und zu testen.
- Die getestete int22-Implementierung ist Referenz für das Verhalten, aber kein ungeprüftes Copy/Paste-Ziel.

## Patch-Kompatibilitätsprüfung (27. Dezember 2026)

Die relevanten Hunks wurden gegen die echten Dateien des int21-Tags geprüft und in einem lokalen In-Memory-Patchlauf in Reihenfolge angewendet. Das ist eine Kontext-/Anwendbarkeitsprüfung, **kein** vollständiges `git am`, kein Compile und kein Testlauf.

- `0024` und `0025` passen auf die int21-Dateien. Sie sind Voraussetzung für den BufferCache-Zustand, auf dem `0080` aufsetzt.
- `0080` scheitert mit einem Hunk, wenn man es fälschlich direkt auf den unveränderten int21-Basistag ansetzt. Nach `0024` und `0025` passen alle geprüften Hunks von `0080`. Damit ist die Reihenfolge wichtig.
- `0085`, `0094` und `0095` passen danach in den geprüften überlappenden Dateien. Alle drei Hunks von `0094` sowie alle neun Hunks von `0095` wurden angewendet.
- `0095` ändert die BDA-Store-Log-Kapazität auf 262144 Einträge, lädt zunächst den 4096-Einträge-Präfix und holt den Rest separat nach. Der Codegen-Fingerprint wird um die Kapazität ergänzt. Die dazugehörigen Hunks passen auf int21, einschließlich `CodegenFingerprint.cpp`.
- Die TextureCache-Hunks von `0053`, `0065`, `0074` und anschließend `0096` passen in der geprüften Überlappung. `0096` selbst passt mit allen vier Hunks.
- `0039` und anschließend `0097` passen in `cpuPlacement.cpp`; alle fünf Hunks von `0097` passen einschließlich Header und Tests.

**Einschränkung:** Das ist noch keine vollständige Prüfung aller 97 Patches als zusammenhängende Serie. Beim zusätzlichen Stichprobenlauf wurde beispielsweise `0053` auf dem nackten int21-Baum in drei `streamBuffer.cpp`-Hunks nicht gefunden; seine TextureCache-Hunks passten. Das weist auf Abhängigkeiten aus früheren Patches hin und ist ein weiterer Grund, die ganze Serie in exakter Reihenfolge zu prüfen, statt isolierte Patch-Ergebnisse zu verallgemeinern. Vor dem DLL-Build müssen die restlichen Patch-Abhängigkeiten und alle Konflikte im vollständigen 0001–0097-Lauf geklärt werden.

## Sprint 1 – State-Key-Reuse (jetzt begonnen)

**Ziel:** Den Hash des vollständigen `HW::Context` nicht bei jedem Draw erneut berechnen.

1. Hash auf dem langlebigen Command-Processor-Kontext berechnen, bevor `DrawPrep::Engine::FillSlot()` den Kontext in den Draw-Snapshot kopiert.
2. Cache-Wert und Valid-Bit mit dem Snapshot kopieren.
3. Jede mutierende `Context::Set*`-Methode invalidiert den Cache; `Reset()` setzt durch Zuweisung eines frischen Kontextes ebenfalls einen ungültigen Cache.
4. `StructureKey()` verwendet den gecachten Register-Hash. UserConfig (mit den bisherigen per-draw-Ausnahmen), Shader-Identitäten sowie Textur-/Sampler-Deskriptoren bleiben draw-spezifisch.
5. Draw-Reihenfolge, DrawRun-Vergleich, Eligibility-Prüfungen und Fallbacks bleiben unverändert.

**Patch begonnen:** `Source/kyty-hybrid/0098-perf-context-hash-reuse.patch`.

Die int21-Headerdatei enthält 98 `void Set*`-Definitionen (der Gesprächsstand für int22 nennt 101). Der Patch invalidiert aktuell alle 98 gefundenen Setter. Die Differenz ist bewusst als Prüfpunkt festgehalten; sie darf nicht durch blindes Übernehmen der int22-Zahl übergangen werden. Der Patch ist noch nicht gegen einen vollständigen Windows-Build verifiziert.

**Noch offene technische Prüfung vor einem Build:**
- Prüfen, dass der Hash-Präfix bis zum Cache-Feld byte-identisch zur bisherigen `sizeof(HW::Context)`-Region ist (keine Änderung am Hash-Inhalt).
- Alle Mutationspfade erfassen, nicht nur die aktuell gezählten Setter; besonders Reset, Copy/Restore und mögliche direkte Registeränderungen.
- Prüfen, ob der Cache nur auf dem GPU/Command-Processor-Thread beschrieben wird und vor dem Snapshot sichtbar ist.
- Build und Verify-Lauf mit DrawRun-Diagnostik; keine Spieltests vor erfolgreichem DLL-Build.

## Sprint 2 – Binding-State-Diffing

**Implementierung angelegt:** `Tools/hybrid/apply_0099_binding_state_diff.py` wird im Windows-Workflow nach OPT_98 auf den gepinnten int21-Quellbaum angewendet.

- Der Shadow gehört zur `CommandBuffer`-Instanz, nicht zum globalen Renderer.
- `CommandSink::bindVertexBuffers2` vergleicht Startslot, Anzahl, Buffer-Handles, Offsets sowie optionale Größen-/Stride-Arrays. Nur ein exakt gleicher, bereits aufgezeichneter Bind-Aufruf wird ausgelassen.
- `CommandSink::bindIndexBuffer` vergleicht Buffer-Handle, Offset und Index-Typ.
- Encode- und Direct-Window-Aufzeichnung laufen über denselben Shadow und behalten so dieselbe Befehlsreihenfolge.
- Beide Shadow-Gültigkeiten werden in `CommandBuffer::Begin()` zurückgesetzt. Bei unbekanntem Zustand bleibt der bisherige Vulkan-Bind-Pfad aktiv.
- Es wird nur der zuletzt exakt aufgezeichnete Vertex-Bind-Aufruf gemerkt. Andere Slot-/Count-Kombinationen führen weiterhin zu einem echten Bind; das ist konservativ und kann lediglich Optimierungspotenzial verschenken.

**Verifikationsstatus:** Die Patch-Anker wurden gegen die gepinnte int21-Basisdatei geprüft. Ein Windows-CI-Build nach OPT_99 liegt noch nicht vor; daher sind weder Kompilierung noch Laufzeitkorrektheit oder Performancegewinn bestätigt. Nächster Schritt ist der Windows-DLL-Build, danach Verify-/Spieltest und Messung der tatsächlich ausgelassenen Bind-Aufrufe. Sprint 1 bleibt durch den vorherigen Commit der Rücksprungpunkt.

## Sprint 3 – Commit-/Recording-Pfad

- CPU-Zeit pro Draw in Vorbereitung, seriellen Commit und Vulkan-Recording trennen.
- Lock-, Queue-, Wait- und Command-Recording-Kosten mit vorhandenen Diagnostiken messen.
- Nur klar belegte Engpässe optimieren; keine Änderungen an der Guest-Draw-Reihenfolge.
- Gröbere Worker-Pakete nur prüfen, wenn Messungen zeigen, dass Scheduling/Übergaben dominieren.

## Nicht Teil dieses Plans

- Kein Frame-Limiter als Performance-Ersatz.
- Kein pauschales Draw-Sortieren.
- Kein Multi-Draw-Indirect-Umbau in diesen Sprints.
- Keine Änderung an AstroBot oder AnyPS5.

## Build- und Release-Protokoll

Der DLL-Build soll dem dokumentierten Windows-int21-Release-Verfahren entsprechen:

- Visual Studio 2022 Build Tools x64-Umgebung.
- LLVM 22.1.3 `clang-cl`, Ninja und derselbe Vulkan-SDK-Stand wie beim 1.2.33-Build.
- Release, IPO an, Launcher aus, derselbe int21-PGO-Datensatz `tools/pgo/u59-int21-1.profdata`.
- Dieselben gepinnten FetchContent-Abhängigkeiten und optionalen SDKs wie beim Release; anschließend `kyty_emulator` bauen und mit `tools/hybrid/build_kyty_gpu.py` ausschließlich `kyty_gpu.dll` linken.
- Vor dem Build die vollständige Serie 0001–0097 auf dem int21-Basistag anwenden und jeden Konflikt protokollieren. Insbesondere 0094/0095 auf int21-Kompatibilität prüfen. Danach den erwarteten Source-Tree-Hash neu bestimmen; der bisherige README-Hash gilt nur für die dort dokumentierte Patch-Auswahl.
- Release erst nach erfolgreichem Build, Symbol-/Export-Prüfung und DLL-Hash/Artefaktkontrolle veröffentlichen.

## Akzeptanzkriterien Sprint 1

- Cache-Hits bei unverändertem Kontext; Invalidierung nach jeder relevanten Setter-Mutation und Reset.
- Keine Abweichung im DrawRun-Verify-Modus.
- Keine Änderungen an Shader-/Descriptor-/UserConfig-Schlüsseln.
- Erfolgreicher Windows-DLL-Build mit identischer Toolchain/PGO-Basis.
- Erst danach Spieltest mit derselben Astro-Bot-Szene und identischen Einstellungen; Framezeiten/1%-Lows dokumentieren.


## BDA-Store-Log: asynchrones Readback (Entscheidung 27. Dezember 2026)

**Messung verworfen.** Die Kapazitäts-/CPU-Messung ist keine Voraussetzung und wird nicht weiter verfolgt. Ziel ist stattdessen, den BDA-Write-Settle ohne synchronen GPU->CPU-Wait im normalen Pfad auszuführen.

### Vorgesehene Implementierung

- Das Readback wird zweistufig: `RecordBdaWrites()` zeichnet Bitmap-Kompaktierung, Counter- und Store-Log-Präfix-Kopien in einen freien Download-Slot auf und liefert Slot-ID plus Submission-Tick zurück. Es wartet nicht auf die GPU.
- Ein begrenzter Ring aus 8 Slots hält die Readbacks samt Tick/Shader-ID und vorhergesagten Schreibbereichen am Leben. Ein Slot darf erst wiederverwendet werden, nachdem sein Tick abgeschlossen und sein Inhalt ausgewertet wurde.
- `ProcessPendingBdaSettles(false)` verarbeitet nur bereits abgeschlossene Slots; bei vollem Ring darf gezielt auf den ältesten Slot gewartet werden. So bleibt Backpressure begrenzt und Speicherverbrauch konstant.
- `ParseBdaWrites(slot)` invalidiert und liest erst nach Tick-Abschluss den Download-Puffer. Das 4096-Einträge-Präfix wird wie bisher übernommen.
- Der Rest des Logs (Tail) darf nicht aus einem einzelnen gemeinsam genutzten Puffer nachgeladen werden, solange spätere Dispatches ihn überschreiben könnten. Die Slot-/Tick-Verwaltung muss die Datenlebensdauer sichern. Nicht rechtzeitig auswertbare Tail-Einträge werden ausdrücklich als nicht übernommen gezählt; keine stillschweigende falsche Zuordnung zu einem späteren Dispatch.
- Für die asynchrone Settling-Seite werden bekannte Schreibbereiche pro Shader vorhergesagt und vorab gesettelt. Tatsächliche, später erkannte Bereiche korrigieren die Vorhersage; bei neuen/abweichenden Schreibern wird für eine begrenzte Lernphase synchron zurückgefallen. Bei fehlender Vorhersage darf kein potenziell sichtbarer Schreibzugriff verloren gehen.
- Der synchrone Pfad bleibt als konservativer Fallback und zum Anlernen/Recovern bestehen. Die Umstellung verändert weder Shader-Code noch Guest-Draw-Reihenfolge.

### Status / Sicherheitsgrenze

Diese Notiz hält die beschlossene Architektur fest; sie behauptet **nicht**, dass der asynchrone Code bereits implementiert, kompiliert oder getestet ist. Der int22-Referenzstand enthält ein Slot-basiertes `RecordBdaWrites`/`ParseBdaWrites`-Muster und eine Pending-Settle-Verwaltung in `BufferCache`; das ist als Designreferenz zu verwenden, aber wegen der int21-Basis und der Abhängigkeiten aus Patch-Serie 0001–0098 kontrolliert zurückzuportieren. Vor Freigabe sind insbesondere Slot-Wiederverwendung, GPU-Tick-Reihenfolge, Tail-Überlauf, Shader-Wechsel und Fallback bei verspäteten/abweichenden Schreibbereichen zu prüfen.

## Windows-DLL-CI für int21 (27. Dezember 2026)

Der Workflow `.github/workflows/build-kyty-windows.yml` bildet den vorhandenen Windows-PGO-Buildweg auf `windows-2022` ab. Er baut ausschließlich `kyty_gpu.dll`; AstroBot, AnyPS5, Launcher und Spielinhalte werden nicht verändert.

- Basis: `Jetsku/KytyPS5` Commit `744705ee1df4b0acb1af382ff5c32ca4a20aa5f7`.
- Toolchain: MSVC x64, LLVM/clang-cl + lld-link 22.1.3, Ninja, Vulkan SDK 1.4.363.0.
- Patchfolge: `Source/kyty-hybrid/*.patch` in Namensreihenfolge; die int22-Backports 0094 und 0095 werden ausgelassen. Die ursprüngliche Patchdatei 0098 wird nicht direkt mit `git am` angewendet, sondern anschließend durch `Tools/hybrid/apply_0098_context_hash.py` auf den tatsächlich gepatchten int21-Baum übertragen.
- Buildziel: `kyty_emulator`; anschließend erzeugt `tools/hybrid/build_kyty_gpu.py` die DLL.
- Ergebnis: GitHub Actions Artefakt `kyty-gpu-windows-int21`, 14 Tage verfügbar.

**Historischer Status (vor dem erfolgreichen Lauf):** Der erste Workflow-Lauf diente als Integrationstest und legte den MSVC-Pfadfehler im DLL-Link-Schritt offen. Nach dem in diesem Dokument beschriebenen MSVC-Kompatibilitätsfix hat der Nutzer einen erfolgreichen Build bestätigt. Der Build ist damit als erfolgreich bestätigt; eine eigenständige Laufzeit-/Spielprüfung ist davon getrennt.


## Anpassung von ASTROHYBRID_OPT_98 an int21 (27. Dezember 2026)

**Ausgangsproblem:** Der ursprüngliche Patch `0098-perf-context-hash-reuse.patch` ließ sich nach Anwendung der Patches 0001–0097 nicht anwenden. Die Hunk-Kontexte in `hardwareContext.h`, `drawRun.cpp` und `drawRun.h` passten nicht zum resultierenden int21-Quellstand; außerdem enthielt der Patch Platzhalter-Blob-IDs. Ein erneuter Versuch mit `git am --3way` oder ein blindes `git apply --reject` ist deshalb nicht der gewählte Weg.

**Neue Umsetzung:** Die eigentliche Optimierung wird jetzt durch `Tools/hybrid/apply_0098_context_hash.py` auf dem fertig gepatchten int21-Quellbaum eingepflegt. Der Windows-Workflow nimmt die ursprüngliche 0098-Datei von der normalen `git am`-Patchfolge aus und ruft das Skript nach den übrigen Patches auf.

Das Skript:
- ergänzt in `HW::Context` einen gecachten Structure-Hash samt Validitätsflag;
- instrumentiert die im resultierenden Quelltext gefundenen `void Set*()`-Mutatoren mit einer Cache-Invalidierung;
- hält die Cache-Felder am Ende von `Context`, sodass der Hash weiterhin nur den ursprünglichen Context-Präfix umfasst;
- ergänzt `DrawRun::CacheContextHash()` und verwendet den Cache in `StructureKey()`;
- berechnet den Hash vor dem Kopieren des Live-Contexts in den Draw-Snapshot.

**Geänderte Dateien / Commits auf `astrohybrid-1.2.33`:**
- `Tools/hybrid/apply_0098_context_hash.py` – Commit `0607f0867e58dbe234abbe0bf1c591cd5eb99780`.
- `.github/workflows/build-kyty-windows.yml` – Commit `f23a1d33da9da770bfb230ec288166227085a6ab`.

**Verifikationsstatus (aktualisiert):** Der Windows-int21-DLL-Build wurde nach dem MSVC-Kompatibilitätsfix vom Nutzer als erfolgreich bestätigt. Damit ist ASTROHYBRID_OPT_98 mindestens durch den Build gelaufen. Nicht automatisch nachgewiesen sind damit Hash-Gleichheit in allen Mutationspfaden, vollständige Reset-/Copy-Abdeckung, DrawRun-Verify-Korrektheit oder Laufzeit-Performance. Diese Punkte bleiben gezielte Sprint-1-Nachtests; die asynchrone BDA-Readback-Implementierung bleibt ausdrücklich außerhalb dieses Schritts.


## Windows-DLL-Build erfolgreich – MSVC-Umgebungsfix (27. Dezember 2026)

**Status: vom Nutzer bestätigter erfolgreicher Build.** Der Windows-GitHub-Actions-Lauf hat nach dem MSVC-Fix funktioniert und die Kyty-DLL konnte gelinkt werden. Eine konkrete Run-ID, DLL-Größe und SHA-256-Prüfsumme wurden in dieser Dokumentationsänderung nicht mitgeliefert und werden daher nicht behauptet.

### Fehlerursache

Der separate Link-Schritt in `tools/hybrid/build_kyty_gpu.py` rief in `vs_environment()` fest den Pfad

```text
C:\\Program Files (x86)\\Microsoft Visual Studio\\2022\\BuildTools\\VC\\Auxiliary\\Build\\vcvars64.bat
```

auf. Der GitHub-Runner hatte die x64-MSVC-Umgebung jedoch bereits über `ilammy/msvc-dev-cmd@v1` eingerichtet und verwendete Visual Studio 2022 Enterprise. Der fest codierte BuildTools-Pfad existierte auf diesem Runner nicht; der Fehler trat vor dem eigentlichen DLL-Linken auf.

### Lösung

- Neues Repo-Skript `Tools/hybrid/patch_kyty_vs_env.py` ergänzt.
- Das Skript patcht die zur Laufzeit geklonte Kyty-Datei `tools/hybrid/build_kyty_gpu.py` unmittelbar vor dem Link-Schritt.
- Wenn `VCToolsInstallDir`, `WindowsSdkDir` und `VSCMD_ARG_TGT_ARCH=x64` vorhanden sind, gibt `vs_environment()` eine Kopie der bereits eingerichteten Prozessumgebung zurück.
- Andernfalls bleibt der ursprüngliche `vcvars64.bat`-Pfad als Fallback erhalten.
- Der Patch ist absichtlich fail-fast: Bei fehlender Zieldatei oder unerwarteter Anzahl der Funktionsdefinitionen wird der Build abgebrochen, statt die externe Datei blind zu verändern.

### Commits

- `7a92222` – `Tools/hybrid/patch_kyty_vs_env.py` hinzugefügt.
- `1c3a43a` – Windows-Workflow führt den Kompatibilitätspatch vor `build_kyty_gpu.py` aus.

### Verifikation und Grenzen

Der Nutzer hat bestätigt, dass der Build nach diesem Commit funktioniert hat. Damit ist der zuvor blockierende MSVC-Initialisierungsschritt behoben. Diese Bestätigung ersetzt keine separate Laufzeit-/Spielprüfung der DLL und belegt für sich allein keine Performance-Verbesserung durch ASTROHYBRID_OPT_98. Für einen reproduzierbaren Release-Datensatz sollten Run-URL, Artefaktname, DLL-Größe und SHA-256 aus dem erfolgreichen Actions-Lauf ergänzt werden.

## Nächster Sprint – Sprint 2: Binding-State-Diffing

**Ziel:** Redundante Vulkan-/GPU-Bind-Aufrufe nur dann überspringen, wenn der bereits gebundene Zustand nachweislich identisch ist. Keine Änderung an Guest-Draw-Reihenfolge, Shader-Ausführung oder Descriptor-Semantik.

### Arbeitspakete

1. **Ist-Zustand kartieren**
   - Bind-Aufrufe und vorhandene State-Shadows im int21-Quellbaum erfassen.
   - Für jeden Kandidaten notieren: Pipeline/Descriptor-Set, Vertex-/Index-Buffer, Offset, Größe, Slot, Dynamic State und Lebensdauer des gecachten Handles.
   - Prüfen, ob State-Shadows über Command-Buffer-Reset, neuen Encoder, Queue-Wechsel und Resource-Recreation korrekt zurückgesetzt werden.

2. **Kandidaten priorisieren**
   - Mit vorhandenen Diagnostiken die häufigsten redundanten Bind-Aufrufe identifizieren.
   - Zuerst nur einen klar abgegrenzten Bind-Typ optimieren (bevorzugt Vertex-/Index-Buffer oder Descriptor-Set – abhängig von der Messung).
   - Keine breite Refaktorierung und keine gleichzeitige Änderung mehrerer Bind-Klassen.

3. **Sichere Gleichheitsprüfung implementieren**
   - Bind nur überspringen, wenn Handle/Resource-ID und alle semantisch relevanten Parameter identisch sind.
   - Bei unbekanntem Zustand, Reset, Resource-Recreation oder fehlendem Cache-Eintrag immer den bisherigen Bind-Pfad ausführen.
   - Cache invalidieren, sobald der zugrunde liegende Command-Buffer-/Encoder-Zustand nicht mehr sicher bekannt ist.
   - Falls mehrere Threads/Recording-Kontexte beteiligt sind, State nicht ungeschützt global teilen.

4. **Diagnostik und Tests**
   - Debug-Zähler für angeforderte Bindings, tatsächlich ausgegebene Bindings und übersprungene redundante Bindings ergänzen.
   - A/B-Schalter oder klaren Fallback vorsehen, damit optimierter und bisheriger Pfad vergleichbar bleiben.
   - Tests für identische Bindings, geänderte Offsets/Größen, andere Slots, Resource-Recreation, Command-Buffer-Reset und unbekannten Zustand hinzufügen.

5. **Build und Performancevergleich**
   - Eigenständigen Patch erstellen; Sprint 1 bleibt separater Rücksprungpunkt.
   - Windows-int21-DLL mit derselben Toolchain und PGO-Konfiguration bauen.
   - Erst Korrektheit/Verify, dann identische Spielszenen und Einstellungen vergleichen.
   - CPU-Zeit im Recording/Binding-Pfad, Bind-Aufruf-Zähler, Framezeit-Median und 1%-Lows dokumentieren. Eine Optimierung nur behalten, wenn die Messung einen reproduzierbaren Vorteil ohne Korrektheitsabweichung zeigt.

### Sprint-2-Abnahmekriterien

- Kein übersprungener Bind-Aufruf bei unbekanntem oder ungültigem Cache-Zustand.
- Geänderte Resource, Handles, Offsets, Größen oder Slots lösen weiterhin einen echten Bind-Aufruf aus.
- Command-Buffer-Reset und Resource-Recreation invalidieren alle betroffenen Shadows.
- Verify-/Fallback-Pfad zeigt keine Zustandsabweichungen.
- Windows-int21-DLL baut erfolgreich.
- Reproduzierbare A/B-Messung zeigt geringere CPU-Kosten im optimierten Bind-Pfad; keine Verschlechterung der Framezeit-Verteilung.

**Nicht in Sprint 2:** asynchrones BDA-Readback, Draw-Sorting, Multi-Draw-Indirect, Änderungen am Shader-Code oder Änderungen außerhalb von Kyty. Diese Themen bleiben getrennt, damit ein Sprint nur eine klar messbare Zustandsoptimierung enthält.

## ASTROHYBRID_OPT_99 – Vertex-/Index-Binding-State-Diffing

- `Tools/hybrid/apply_0099_binding_state_diff.py` ergänzt den Shadow in `render.h` und invalidiert ihn im `CommandBuffer::Begin()` in `context.cpp`.
- `.github/workflows/build-kyty-windows.yml` führt OPT_99 direkt nach OPT_98 aus.
- Commits: `6f209f9` (Skript angelegt), `a554642` / `1a63ccb` / `77e4189` / `273521e` / `72aedb2` / `cf86af7` / `6cedc94` (Skriptkorrekturen), `b6964f6` (Workflow).
- **Noch nicht gebaut:** Die Änderung ist vorbereitet und die Einfügeanker wurden mit dem int21-Quellstand abgeglichen. Der nächste Windows-Workflow-Lauf muss insbesondere die C++-Kompilierung bestätigen. Ein erfolgreicher DLL-Build ist noch nicht behauptet.