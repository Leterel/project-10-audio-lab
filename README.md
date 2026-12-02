# Audio Lab — öffentliche Audio-Code-Werkstatt

Früher `project-10-sonic-pi`, jetzt `project-10-audio-lab`. Die endgültige
Entscheidung vom 02.11.2026 führt Audio Lab und Chiptune Demoscene öffentlich
zusammen. Die GitHub-Repository-ID bleibt erhalten.
Hier werden eigene Audio-Code-Skizzen, Live-Performance-Ideen, Tracker-Patterns,
Wissen und Dokumentation gesammelt. Kein Fork der kompletten Sonic-Pi-Anwendung.

## Sofort nutzbar: eigener Mini-Tracker

Node.js 22+; keine npm-Pakete installieren:

```powershell
npm start
# http://127.0.0.1:8870 öffnen
npm test
npm run render -- default build/mein-erster-trash.wav
```

Im Browser Pattern-JSON direkt bearbeiten, starten/stoppen, JSON sichern/laden
und WAV rendern. Der CLI-Renderer erzeugt aus demselben Produktionscode eine
Mono-PCM-WAV. Vorhandene Zieldateien werden nicht überschrieben. Es werden eigene
synthetische Wellenformen verwendet; keine fremden Samples oder Aufnahmen.
Tabwechsel stoppt die Wiedergabe. Der Browser-Prototyp ist kein DAW-Ersatz:
keine samplegenaue Änderung laufender Patterns, MIDI-Hardware, Audioaufnahme,
ASIO-Konfiguration oder professionelle Bühnensicherheitszusage.

## Reihenfolge nach deinem Auftrag

1. Direkt von Codex/ChatGPT/Claude bearbeitbarer Textcode und eigener Tracker.
2. Tracker als eigener, hoch priorisierter Bereich: Patterns, Konvertierung und
   später einzeln isolierte Engines/Tools.
3. Sonic Pi, SuperCollider, REAPER-Skripte und browserbasierte Live-Coding-Werkzeuge.
4. Pure Data und Max/MSP samt zusätzlichem Host-/GUI-Setup.
5. Später lokale Qwen-/andere Agenten mit begrenzten isolierten Werkzeugen.

Windows zuerst. Der Node-Kern ist plattformneutral geschrieben; separate
Abnahmen auf macOS und Linux stehen aus. Werkzeuge mit mehr Installation und
Frickelei werden dokumentiert und erst anschließend integriert.

## Sammlung

- `examples/sonic-pi/trash-loop.rb`: eigene Live-Loop-Skizze für Sonic Pi.
- `examples/supercollider/trash-pulse.scd`: eigene Synthese-Skizze.
- `docs/TOOLS.md`: Tool-/Tracker-Katalog mit Integrationsstatus und Primärquellen.
- `docs/AGENT-ISOLATION.md`: konkrete Grenzen für spätere lokale Agenten.
- `docs/HARDWARE.md`: Raspberry Pi, zwei Arduinos, genannte Sensorkits und die
  Zielplattformen Windows/macOS/Linux; Angaben noch nicht am Gerät verifiziert.

Die externen Hosts und Beispielskizzen wurden hier nicht in ihren jeweiligen
Programmen ausgeführt. Die Kernprüfungen betreffen unseren eigenen Tracker,
WAV-Daten und Browserabläufe. Keine Software, Modelle oder Treiber automatisch
installiert. Kein autonomer Agent aktiviert. Keine Zugangsdaten in dieses Repo.

## Gemeinsame Sammlung und Freigaben

Chiptune Demoscene ist unter `projects/rastergarten/` integriert und über
http://127.0.0.1:8870/demos/rastergarten/ erreichbar. Beide Historien und das
ursprüngliche #14-Repository bleiben erhalten; siehe docs/MERGE-20261102.md.

Der eigene Audio-Lab-Root steht nach ausdrücklicher Freigabe unter MIT
(siehe LICENSE und LICENSE-SCOPE.md). Die vorhandene MIT-Lizenz des
importierten Unterprojekts bleibt unverändert; fremde Inhalte behalten ihre Bedingungen.

Große Medien, Samples und generierte Dateien gehören nicht unkontrolliert in
Git; siehe docs/STORAGE.md und npm run check:storage. Keine fremden Samples,
Kontodaten, privaten Aufnahmen oder Zugangsdaten automatisch veröffentlichen.


## Zukunftsvision und Forschungsbacklog (02.12.2026)

**Status: Zukunftsnotizen, keine Implementierungszusage.**

Audio Lab soll eine offene, genreübergreifende, plattformübergreifende Audio-Code-Werkstatt werden: ausführbares Wissen über Klang, Musik, Mathematik und kreative Systeme. Alles und nichts: Rhythmus, Struktur, Chaos, Zufall, Stille, Improvisation und bewusste Regelbrüche. Genres sind Tags und Referenzen, keine verpflichtenden Verzeichnisse. Keine künstliche Aufteilung in neue Repositories.

### Kreative Richtung und erweiterbares Vokabular

- Psytrance, Goa, Full-On, Progressive Trance, Minimal Techno, Acid, House, Eurodance, IDM, Glitch, Breakbeat, Jungle, DnB, Breakcore, Dubstep, UK Garage, Ambient, Dark Ambient, Drone, Industrial, Noise, Harsh Noise, Power Electronics, Chiptune, Demoscene, Jazz, Fusion, Free Jazz, Math Jazz, progressive Musik und experimentelle Klangkunst.
- Polyrhythmik, Polymetrik, ungerade Takte, Tuplets, euklidische Rhythmen, Microtiming, alternative Skalen, Mikrotonalität, alternative Stimmungssysteme, Kontrapunkt, Atonalität, mathematische und generative Komposition.
- Tracker, Sequencer, Pattern-Sprachen, Modularsynthese, additive/subtraktive Synthese, FM/AM/PM, Wavetable, Granular, Physical Modeling, Feedback, Filter, FFT, Faltung, Resampling, spektrale Verarbeitung, räumliches Audio, Psychoakustik.
- MIDI, OSC, DTMF, akustische Modems, ggwave, Sonifikation, Synchronisation, Live Coding, Hardwaresteuerung, audiovisuelle Systeme und dynamische Spielmusik.
- Referenzen: Psysex vs Rocky – Japanese Awa (2004), frühe Psytrance-Ästhetik, Stars of the Lid, experimentelle Industrial-/Noise-Ästhetik, Acid- und historische Synthesizerklänge. Referenzen analysieren, keine fremden Werke kopieren.
- Forschungskeime: vier synchronisierte textbasierte Chiptune-Stimmen (Pulse/Pulse/Wave/Noise), deterministischer WAV-Export, akustische Daten als musikalisches Material, Vocal Ambient mit Drones und granularer Verarbeitung, synthetische Stimmen/Vocoder, Rolling Bass, mathematische Rhythmik, alternative Skalen, Feedback und Kontraste, MIDI-/DAW-Integration und reproduzierbare Hardware-Audio-Diagnose.
- Bekannte Nutzerinteressen, verwandte KI-Entdeckungen und neue experimentelle Kombinationen getrennt kennzeichnen. Das Vokabular bleibt grundsätzlich offen.

Künstlerische Freiheit, Originalität, Humor und Experimentierfreude haben ihren eigenen Wert. Nicht alles muss optimiert oder monetarisiert werden. Gescheiterte Experimente können Wissen liefern. Menschliche und KI-gestützte Kreativität ergänzen sich; technische Qualität und subjektive Kunstbewertung bleiben getrennt.

### Wissens- und Entwicklungsfunnel (geplant)

Discovery → Research → Documentation → Specification → Implementation → Validation → Review → Release. Rücksprünge, Verzweigungen, Kombinationen und verworfene Experimente sind zulässig.

Einzelne Wörter, Referenzen und Prompts sollen in verknüpfte Wissenseinträge und kleine ausführbare Aufgaben überführt werden. Pro Konzept: stabile ID, Definition, Aliase, Tags, Beziehungen, Quellen/Lizenzen, Guide, Manual, Spezifikation, wiederverwendbare Prompts, Beispiele, Code, Tests, Plattformstatus, offene Fragen und Herkunft. Mensch und KI können Inhalte erstellen und verbessern. Ungeprüfte Behauptungen und Vorschläge ausdrücklich kennzeichnen.

Eine gemeinsame Datenbasis soll später über GUI, CLI, TUI, Browser, API und natürliche Sprache nutzbar sein. Datenformat, Architektur und konkrete Interfaces bleiben offen. Bestehende Tracker-/Rastergarten-Funktionen und Tests erhalten; keine vorschnelle Umstrukturierung.

### KPI-Ideen (geplant, keine aktuellen Messwerte)

Erfasste, dokumentierte und validierte Konzepte; ausführbare Experimente; bestandene/fehlgeschlagene Tests; Reproduzierbarkeit; Dokumentationsgrad; Plattformkompatibilität; CPU/RAM, Latenz und Renderleistung; akzeptierte/abgelehnte Agentenänderungen und menschlicher Reviewaufwand. Keine Bewertung allein anhand der Anzahl generierter Codezeilen oder Dateien.

### Plattformen und Agenten (geplant)

Windows, Linux, macOS, Browser, Android, iOS und Embedded-Systeme (Raspberry Pi, Arduino) soweit technisch sinnvoll. Plattformen separat testen. Node-Kern weiterhin möglichst abhängigkeitsarm; weitere Sprachen und Werkzeuge (Python, Rust, C/C++, Faust, Sonic Pi, SuperCollider, Pure Data, Max/MSP, Strudel, TidalCycles, REAPER, DAWs) bedarfsbezogen ergänzen.

Lokale KI-Agenten sollen nach manueller Aktivierung eigenständig begrenzte Aufgaben auswählen, recherchieren, dokumentieren, implementieren und testen. Kleine Arbeitspakete für begrenzte Modellkontexte, isolierte Workspaces, getrennte Branches, Checkpoints, tatsächliche Testergebnisse und Review. Cloud-Codex für komplexe Architektur, Integration und periodische Qualitätskontrolle. Verteilte Worker-Orchestrierung bleibt im separaten Repository `local-ai-infrastructure`; keine doppelte Infrastruktur. Kein autonomer Zugriff auf main, private Dateien, Zugangsdaten oder andere Projekte. Keine automatische Installation, keine unkontrollierten Downloads oder Veröffentlichungen. Lokale Worker und verteilte Ausführung sind noch nicht als produktionsfähig nachgewiesen.

### Späterer Einstieg

Zuerst vorhandene Architektur und Dokumentation prüfen, dann minimales Wissensschema, Agentenregeln, initialen Backlog und einen isolierten Pilotauftrag definieren. Erst nach Validierung schrittweise erweitern. Diese Notizen sind kein Auftrag zur sofortigen Umsetzung.

Öffentliches Repository: nur projektbezogene, veröffentlichungsfähige Erkenntnisse übernehmen. Keine privaten Chatarchive, persönlichen Daten, fremden Aufnahmen, Zugangsdaten oder unkontrollierten großen Medien/Modellgewichte einchecken. Bestehende Lizenz- und Speicherregeln gelten weiterhin.


### Universal Audio Lab: maximale langfristige Forschungsbreite

Vorhandene persönliche Entwicklungsumgebung: ein Desktop-PC und zwei Laptops, Windows, macOS und Linux. Konkrete Gerätezuordnung, Hardwarefähigkeiten und Plattformtests separat inventarisieren. Weitere Plattformen und Geräte sind Forschungsziele, keine bereits vorhandene Ausstattung.

Langfristiges Ziel: ein kontinuierlich wachsender Weltatlas des Audios. Möglichst sämtliche Musiktraditionen, Genres, Epochen, Kulturen, Instrumente, Tonsysteme, Rhythmen, Kompositionsverfahren, akustischen Phänomene, Audio-Technologien und historischen wie zukünftigen Werkzeuge erfassen. Auch außereuropäische Musik, mündliche Traditionen, experimentelle Musik, Sprache, Umweltklänge, Stille und nichtmusikalische Signale berücksichtigen. Keine abschließende Genre- oder Technologieliste.

Die gesamte Signalkette erforschen:
- Input: Mikrofone, Line-/Instrumenteneingänge, akustische Instrumente, Stimme, Field Recording, Kontaktmikrofone, Sensoren, MIDI, OSC, digitale Streams, Dateien, synthetische Signale, Daten und Sonifikation.
- Verarbeitung: Akustik, Wandler, Sampling, Quantisierung, Clocking, Synchronisation, DSP, Synthese, Analyse, Transkription, Musiktheorie, Komposition, Arrangement, Mixing, Mastering, Restaurierung, räumliches Audio, Echtzeit- und Offline-Verarbeitung.
- Output: Lautsprecher, Kopfhörer, Audiointerfaces, analoge und digitale Ausgänge, Dateien, Streams, Mehrkanalton, räumliche Wiedergabe, audiovisuelle Installationen, Live-Performance, Hardware- und Softwareinstrumente.
- Schnittstellen und Ökosysteme: USB Audio, MIDI, Bluetooth Audio, S/PDIF, ADAT, AES3, Netzwerk-Audio, ASIO, WASAPI, Core Audio, ALSA, JACK, PipeWire, Web Audio, VST3, AU, CLAP, LV2, Audio-Codecs, Containerformate und historische Systeme.
- Wissensatlas: Begriffe, Geschichte, Mathematik, Physik, technische Spezifikationen, Quellen, Lizenzbedingungen, Guides, Manuals, Prompts, Code, reproduzierbare Experimente und tatsächliche Testresultate.

Erfassung und praktische Abdeckung unterscheiden: entdeckt, recherchiert, dokumentiert, implementiert, getestet, reproduziert, nicht verfügbar oder technisch nicht anwendbar. Fehlende Hardware, proprietäre Systeme, Kosten und Zugangsgrenzen transparent dokumentieren. Keine Kauf- oder Installationspflicht. Keine Behauptung vollständiger Weltabdeckung; der Forschungsraum ist offen und wächst fortlaufend.

Maximale kreative und technische Ambition bei inkrementeller Umsetzung: alles erforschen, nichts künstlich ausschließen, aber nicht alles gleichzeitig bauen. Gehörschutz, sichere Wiedergabepegel, Datenschutz, Urheberrecht und überprüfbare Ergebnisse bleiben verbindlich.
