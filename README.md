<p align="center">
  <img src="docs/images/icon.png" width="128" alt="PocketBar-Icon">
</p>

<h1 align="center">PocketBar</h1>

<p align="center">
  <strong>Deine Menüleiste, aufgeräumt.</strong><br>
  Ein kleines natives Menüleisten-Tool für Apple Silicon, ab macOS 26. Ein Chevron, dahinter alles, was gerade nicht wichtig ist.
</p>

<p align="center">
  <a href="https://github.com/iamadesignerusually/pocketbar-releases/releases/latest"><strong>Neueste Testversion herunterladen</strong></a> ·
  <a href="#installation">Installation</a> ·
  <a href="#freigabe-reparieren">Freigabe reparieren</a> ·
  <a href="#lizenz--eula">Lizenz &amp; EULA</a>
</p>

<p align="center">
  <img src="docs/images/settings-bar.png" width="600" alt="PocketBar-Einstellungen, Reiter Leiste: Aufteilung der Menüleiste">
  <br><sub>Einstellungen, Reiter „Leiste“. Alle Bilder zeigen Version 2.0.0 auf macOS 26 mit Beispieldaten.</sub>
</p>

## Was PocketBar macht

- **Ein Klick auf und zu.** Ein Linksklick auf den Chevron zeigt die versteckten Symbole, ein zweiter verbirgt sie wieder. Ein Rechtsklick öffnet das Menü.
- **Du ordnest, PocketBar versteckt.** Links vom Trenner **|** liegen die versteckten Symbole, rechts vom Chevron bleibt alles sichtbar. Du verschiebst Symbole mit ⌘-Ziehen, so wie macOS es vorsieht.
- **Nie zeigen (optional).** Ein zweiter Trenner **‖** hält Symbole auch bei offener Leiste verborgen.
- **Der Chevron bleibt erreichbar.** Wird er hinter die Kamera-Aussparung gedrängt, rückt PocketBar ihn wieder nach rechts.
- **Pocket (optional).** Symbole, die hinter der Kamera-Aussparung verschwinden, öffnest du aus einer kleinen Liste unter dem Chevron.
- **Auto-Schließen.** Nach 3, 5, 10 oder 30 Sekunden klappt die Leiste von selbst zu, solange kein Menü offen ist.
- **Lokal.** Kein Konto, keine Telemetrie, keine Bildschirmaufnahme. Nur die Update-Prüfung fragt bei GitHub an.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/images/settings-general.png" width="400" alt="Reiter Allgemein: Autostart, Auto-Schließen, Tastenkürzel und Symbol"><br><sub>Allgemein: Autostart, Auto-Schließen, Kürzel, Symbol</sub></td>
    <td width="50%" align="center"><img src="docs/images/settings-pocket.png" width="400" alt="Reiter Pocket: Liste für verdeckte Symbole und Freigabe"><br><sub>Pocket: verdeckte Symbole und Freigabe</sub></td>
  </tr>
</table>

## Voraussetzungen

| | |
|---|---|
| macOS | 26. Unterstützung für macOS 27 ist eingebaut, aber noch nicht auf einem echten Gerät geprüft. |
| Chip | Apple Silicon |
| Freigaben | macOS 26: keine fürs Verstecken, Bedienungshilfen nur für Pocket. macOS 27: Bedienungshilfen fürs Verstecken. |

## Installation

1. Lade die Datei `PocketBar-….pkg` von der [Seite der neuesten Testversion](https://github.com/iamadesignerusually/pocketbar-releases/releases/latest).
2. Öffne das PKG. Hält macOS es an, klicke auf „Fertig“ und dann unter *Systemeinstellungen → Datenschutz & Sicherheit* auf „Dennoch öffnen“.
3. Starte PocketBar aus *Programme*. Klicke im Willkommensfenster auf „Weiter“ und dann auf „Jetzt anordnen“.
4. Halte ⌘ gedrückt und ziehe die Symbole, die immer sichtbar bleiben sollen, rechts neben den Chevron. „Fertig“ schließt die Leiste.

<p align="center">
  <img src="docs/images/welcome.png" width="480" alt="Willkommensfenster: Deine Menüleiste, aufgeräumt">
</p>

Neue Versionen prüft PocketBar anschließend selbst und installiert sie. Beides lässt sich unter *Info* ausschalten.

**Du kommst von 0.1.8?** Das Update kommt über PocketBar selbst. Profile, der Fokusfilter und das Ein- und Ausblenden von Apple-Symbolen fallen weg, und deine Anordnung wird nicht übernommen. Ordne die Symbole nach dem Update einmal neu.

## Freigabe reparieren

Die Testfassungen sind noch nicht notarisiert. macOS kann nach Updates erneut eine Bedienungshilfen-Freigabe verlangen, auch wenn der Schalter noch auf *an* steht. Setze sie dann unter *Pocket* zurück und erteile sie neu. PocketBar entfernt dabei nur den eigenen Eintrag. Im Terminal geht dasselbe so:

```sh
tccutil reset Accessibility app.chevron.utility
```

## Über dieses Repository

Dieses Repository enthält nur öffentliche Downloads. Die Entwicklung findet getrennt statt. Feed und Update-Archive sind Ed25519-signiert.

## Lizenz & EULA

Der [Lizenzhinweis](LICENSE) und die [PocketBar EULA](EULA.md) sind hier öffentlich lesbar. Die EULA ist ein englischer **Entwurf zur juristischen Prüfung** für künftige Versionen, die mit diesen Bedingungen veröffentlicht werden und für die sie wirksam vereinbart wurden. Diese Dokumente ändern keine bereits verteilten Binärdateien.

Bereits wirksam eingeräumte Rechte an früheren Kopien und Bestandteilen sowie Drittanbieter-Lizenzen bleiben bestehen. Das Herunterladen, Installieren, Nutzen oder automatische Aktualisieren von PocketBar ist für sich keine Zustimmung zu diesem Entwurf oder zu geänderten Bedingungen.

Künftige Builds enthalten die EULA und den Lizenzhinweis offline unter *Info → Hilfe → Lizenz & EULA…*. Bereits veröffentlichte Testversionen erhalten diesen Zugang erst mit einem späteren App-Update.
