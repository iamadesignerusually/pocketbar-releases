<p align="center">
  <img src="docs/images/icon.png" width="128" alt="PocketBar-Icon">
</p>

<h1 align="center">PocketBar</h1>

<p align="center">
  <strong>Deine Menüleiste, aufgeräumt.</strong><br>
  Ein kleines natives Menüleisten-Tool für macOS 26 und Apple Silicon. Ein Chevron, dahinter alles, was gerade nicht wichtig ist.
</p>

<p align="center">
  <a href="https://github.com/iamadesignerusually/pocketbar-releases/releases/latest"><strong>Neueste Testversion herunterladen</strong></a> ·
  <a href="#installation">Installation</a> ·
  <a href="#freigabe-reparieren">Freigabe reparieren</a> ·
  <a href="#lizenz--eula">Lizenz &amp; EULA</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/symbols-dark.png">
    <img src="docs/images/symbols-light.png" width="640" alt="PocketBar, Seite Symbole: Sichtbarkeit je App">
  </picture>
  <br><sub>Für jede App legst du fest, ob ihr Symbol sichtbar bleibt. Alle Bilder zeigen Version 0.1.8 mit Beispieldaten.</sub>
</p>

## Was PocketBar macht

- **Ein Klick auf und zu.** Ein Linksklick auf den Chevron zeigt die versteckten Symbole, ein weiterer verbirgt sie wieder. Ein Rechtsklick öffnet die Einstellungen.
- **Drei Bereiche.** Jedes Symbol steht auf *Immer anzeigen*, *Verstecken* oder *Nie zeigen*. Was auf *Nie zeigen* steht, bleibt auch bei offener Leiste verborgen.
- **Profile und Fokus.** Du legst mehrere Layouts an und lässt sie über den macOS-Fokusfilter wechseln, zum Beispiel eins für Präsentationen und eins für Schreibzeit.
- **Apple-Symbole.** WLAN, Bluetooth, Ton oder Batterie blendest du direkt in PocketBar ein und aus. WLAN und Bluetooth selbst bleiben dabei eingeschaltet.
- **Auto-Close.** Die Leiste klappt auf Wunsch nach 3, 5, 10 oder 30 Sekunden zu, solange du kein Menü bedienst.
- **Lokal.** Kein Konto, keine Telemetrie, keine Bildschirmaufnahme. Nur die Update-Prüfung fragt bei GitHub an.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/profiles-dark.png">
    <img src="docs/images/profiles-light.png" width="560" alt="PocketBar, Seite Profile und Fokus">
  </picture>
  <br><sub>Profile lassen sich mit einem macOS-Fokus verknüpfen</sub>
</p>

PocketBar ordnet Symbole über die Bedienungshilfen von macOS an, mit einem kurzen ⌘-Ziehen, so wie du es von Hand machen würdest.

## Voraussetzungen

| | |
|---|---|
| macOS | 26 |
| Chip | Apple Silicon |
| Freigabe | Datenschutz & Sicherheit → Bedienungshilfen |

## Installation

1. Lade die Datei `PocketBar-….pkg` von der [Seite der neuesten Testversion](https://github.com/iamadesignerusually/pocketbar-releases/releases/latest).
2. Beende PocketBar, falls es schon läuft.
3. Öffne das PKG. Hält macOS es an, klicke auf „Fertig“ und dann unter *Systemeinstellungen → Datenschutz & Sicherheit* auf „Dennoch öffnen“.
4. Starte PocketBar aus *Programme* und klicke auf „PocketBar einrichten“.
5. Mit „Bedienungshilfen freigeben …“ öffnest du die richtige Seite in macOS. Schalte PocketBar dort ein, danach geht es mit „Symbole auswählen“ weiter.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/welcome-dark.png">
    <img src="docs/images/welcome-light.png" width="560" alt="PocketBar beim ersten Start">
  </picture>
  <br><sub>Der erste Start</sub>
</p>

Neue Versionen prüft PocketBar anschließend selbst und installiert sie auf Wunsch beim Beenden. Beides lässt sich unter *Allgemein* ausschalten.

## Freigabe reparieren

Die Testfassungen sind noch nicht notarisiert. macOS kann nach Updates erneut eine Bedienungshilfen-Freigabe verlangen, auch wenn der Schalter noch auf *an* steht. Dann hilft „Freigabe zurücksetzen …“ unter *Allgemein → Bedienungshilfen*: PocketBar entfernt nur den eigenen Eintrag, macOS fragt neu, und du schaltest PocketBar einmal wieder ein. Im Terminal geht dasselbe so:

```sh
tccutil reset Accessibility app.chevron.utility
```

Das Verhalten mit echten Menüleistensymbolen wird noch praktisch geprüft.

## Über dieses Repository

Dieses Repository enthält nur öffentliche Downloads. Die Entwicklung findet getrennt statt. Feed und Update-Archive sind Ed25519-signiert.

## Lizenz & EULA

Der [Lizenzhinweis](LICENSE) und die [PocketBar EULA](EULA.md) sind hier öffentlich lesbar. Die EULA ist ein englischer **Entwurf zur juristischen Prüfung** für künftige Versionen, die mit diesen Bedingungen veröffentlicht werden und für die sie wirksam vereinbart wurden. Diese Dokumente ändern keine bereits verteilten Binärdateien.

Bereits wirksam eingeräumte Rechte an früheren Kopien und Bestandteilen sowie Drittanbieter-Lizenzen bleiben bestehen. Das Herunterladen, Installieren, Nutzen oder automatische Aktualisieren von PocketBar ist für sich keine Zustimmung zu diesem Entwurf oder zu geänderten Bedingungen.

Künftige Builds enthalten die EULA und den Lizenzhinweis offline unter *Info → Hilfe → Lizenz & EULA…*. Bereits veröffentlichte Testversionen erhalten diesen Zugang erst mit einem späteren App-Update.
