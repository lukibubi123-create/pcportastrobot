# AstroHybrid 1.2.33 – Kyty int21 CPU-Optimierung

## Ziel und feste Basis

- Ziel ist ausschließlich `Build/RunHybrid/kyty_gpu.dll`; AstroBot, AnyPS5, Launcher und Spieldateien bleiben unverändert.
- Basis-Kyty: `Jetsku/KytyPS5`, Tag `u59-windows-20261024-int21`, Commit `744705ee1df4b0acb1af382ff5c32ca4a20aa5f7`.
- AstroHybrid-Patches bleiben separat und werden in Dateinamen-Reihenfolge mit `git am --keep-cr` angewendet.
- Die getestete int22-Implementierung ist Referenz für das Verhalten, aber kein ungeprüftes Copy/Paste-Ziel.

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

## Sprint 2 – Binding-State-Diffing (nach Sprint 1)

- Vorhandene Command-Buffer-State-Shadows und Vertex-Buffer-Bindings im int21-Baum kartieren.
- Nur redundante Bind-Aufrufe auslassen, wenn Handle, Offset, Größe und relevante Slot-Identität exakt übereinstimmen.
- Bei Unsicherheit vollständigen bisherigen Bind-Pfad verwenden.
- Encode-Offload und Verify-Pfad müssen dieselbe Zustandsentscheidung treffen.
- Eigenständiger Patch und eigener Build/Test-Zyklus; Sprint 1 bleibt Rücksprungpunkt.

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
- Vor dem Build die Patch-Anzahl und den erwarteten Source-Tree-Hash in `Source/README.md` gegen die tatsächliche Release-1.2.33-Patch-Serie abgleichen. Derzeit ist die README-Angabe (64 Patches) nicht konsistent mit den im Branch sichtbaren Patch-Dateien (bis 0097); nicht stillschweigend einen anderen Stand bauen.
- Release erst nach erfolgreichem Build, Symbol-/Export-Prüfung und DLL-Hash/Artefaktkontrolle veröffentlichen.

## Akzeptanzkriterien Sprint 1

- Cache-Hits bei unverändertem Kontext; Invalidierung nach jeder relevanten Setter-Mutation und Reset.
- Keine Abweichung im DrawRun-Verify-Modus.
- Keine Änderungen an Shader-/Descriptor-/UserConfig-Schlüsseln.
- Erfolgreicher Windows-DLL-Build mit identischer Toolchain/PGO-Basis.
- Erst danach Spieltest mit derselben Astro-Bot-Szene und identischen Einstellungen; Framezeiten/1%-Lows dokumentieren.
