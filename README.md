# Public Media Bridge für Jellyfin

Jellyfin-Plugin, das die Mediatheken der öffentlich-rechtlichen Sender in Jellyfin einbindet: Filme, Serien, Dokus,
Hörbücher und mehr aus ARD, ZDF, 3sat, ARTE, KiKA, phoenix, den Dritten, ORF und SRF. Die Titel stehen in einer eigenen
Bibliothek "Öffentlich-Rechtliche" und erscheinen in der normalen Suche. Gestreamt wird direkt vom Sender, auf Wunsch
lassen sich Titel dauerhaft speichern.

*English: A Jellyfin plugin that brings the media libraries of German-language public broadcasters into Jellyfin.
Browse, stream and permanently save content to your server. The interface and documentation are in German.*

## Funktionen

- **Geordnete Bibliothek:** Anbieter / Art / Titel, mit Postern, Beschreibungen und Staffeln
- **Suche:** Findet Titel aus den Mediatheken, gleicht Tippfehler aus und versteht "Löwenzahn S2025E01"
- **Beste Qualität:** Fragt bei ARD, ZDF, 3sat, KiKA und ARTE nach besseren Fassungen, bis 1080p und 4K, wo der Sender es
  frei anbietet
- **Fassungen:** Originalton, Audiodeskription und Gebärdensprache zur Auswahl unter "Version"
- **Untertitel** des Senders, geladen beim ersten Abspielen
- **Speichern und Herunterladen** als MKV, auf Wunsch in H.265, mit mehreren Sprachen und ohne Senderlogo oder schwarze Balken
- **Filter** nach Länge, 4K, Untertiteln, Audiodeskription, Gebärdensprache und Originalfassung
- **Getrennt von eigenen Medien:** nicht unter "Kürzlich hinzugefügt" und nicht in TMDb-Sammlungen

Nachrichten, Sport und Livestreams fehlen absichtlich.

## Voraussetzungen

- Jellyfin 12.x (ältere Versionen werden nicht unterstützt)
- Internetzugang des Servers zu den unter [Datenschutz](#datenschutz-und-netzwerkzugriffe) genannten Diensten
- Zum Umrechnen in H.265 genügt das ffmpeg von Jellyfin. Mit Intel QSV geht es deutlich schneller.

## Installation

### Über den Plugin-Katalog (empfohlen)

1. In Jellyfin unter Dashboard > Plugins die Verwaltung der Repositories öffnen und ein neues mit dieser Adresse hinzufügen:

   ```
   https://raw.githubusercontent.com/mountainscatch/jellyfin-plugin-publicmediabridge/main/manifest.json
   ```
2. Im Katalog "Public Media Bridge" installieren.
3. Jellyfin neu starten. Neue Versionen erscheinen danach ebenfalls im Katalog.

Wer vorher "Mediathek Stream" benutzt hat, löscht bei beendetem Jellyfin dessen alten Ordner aus dem Plugin-Ordner.

### Von Hand

1. ZIP von der [Release-Seite](https://github.com/mountainscatch/jellyfin-plugin-publicmediabridge/releases) laden oder das
   Plugin [selbst bauen](#selbst-bauen).
2. Jellyfin beenden und das Plugin in den Plugin-Ordner legen. Übliche Orte:

   | System | Ordner |
   | --- | --- |
   | Docker | `plugins` im eingebundenen Config-Verzeichnis (`/config/plugins`, beim offiziellen Image auch `/config/data/plugins`) |
   | Linux-Paket | `/var/lib/jellyfin/plugins` |
   | Windows | `C:\ProgramData\Jellyfin\Server\plugins` |

   Den genauen Pfad zeigt das Dashboard oder das Startprotokoll. Danach muss es diese Datei geben:
   `plugins/Public Media Bridge_1.4.1.0/Jellyfin.Plugin.PublicMediaBridge.dll`
3. Unter Linux muss der Ordner dem Benutzer gehören, unter dem Jellyfin läuft.
4. Jellyfin starten.

### Nach der Installation

Die Bibliothek entsteht von selbst, das erste Einlesen läuft im Hintergrund (Dashboard > Geplante Aufgaben >
"Mediathek aktualisieren").

Haben Benutzer nur Zugriff auf ausgewählte Bibliotheken, muss die neue dort freigegeben werden. Wer "Intro Skipper"
benutzt, sollte den Ordner der Mediathek dort ausschließen.

## Einstellungen

Zu finden im Dashboard unter Plugins > Public Media Bridge. Die wichtigsten:

| Einstellung | Vorgabe | Bedeutung |
| --- | --- | --- |
| Bei jeder Suche die Mediatheken mitdurchsuchen | an | Schickt Suchtexte an MediathekViewWeb, siehe [Datenschutz](#datenschutz-und-netzwerkzugriffe) |
| Täglich alles Verfügbare einlesen | an | Aus: Es erscheint nur, wonach gesucht wurde |
| Bildhöhe, die höchstens von selbst läuft | 2160 | Höhere Auflösungen stehen unter "Version" |
| Ausgaben je Magazin, Talk oder Show | 30 | Dokus und Konzerte das Fünffache, Serien und Kindersendungen das Zwanzigfache |
| Arten und Sender ausschließen | einige Sender | Durch Komma getrennt |
| Von eigenen Medien trennen | an | Blendet die Bibliothek bei jedem Benutzer einmalig aus "Kürzlich hinzugefügt" aus |
| Ordner für Verweisdateien und gespeicherte Videos | leer | Leer bedeutet Datenordner von Jellyfin und Unterordner `Gespeichert` |

## Speichern und Herunterladen

In der Weboberfläche steht auf der Seite eines Titels ein Knopf mit einer Diskette.

- **Auf dem Server speichern** können nur Administratoren.
- **Auf dieses Gerät herunterladen** darf, wer in Jellyfin das Recht zum Herunterladen hat. Die fertige Datei liegt
  24 Stunden bereit, höchstens bis zum nächsten Neustart.
- Der eigene Punkt "Herunterladen" von Jellyfin liefert ebenfalls eine MKV-Datei. Dabei wird während der Übertragung
  gerechnet, deshalb zeigt der Browser keine Größe an, und ein abgerissener Download beginnt von vorn.
- Laufende Aufträge stehen in der Übersicht des Dashboards und lassen sich dort abbrechen.
- Ist eine Sprachfassung anders geschnitten als das Bild, bleibt ihr Ton weg. HDR-Bilder werden nicht verändert. Nicht
  jedes Senderlogo wird erkannt.

## Datenschutz und Netzwerkzugriffe

Das Plugin enthält keine Telemetrie, keine Werbung und keine Zugangsdaten. Benutzernamen, Kennwörter oder Angaben zu
eigenen Medien überträgt es nicht. Für seine Arbeit fragt es aber fremde Dienste ab, die dabei wie bei jedem Aufruf die
IP-Adresse des Servers sehen:

| Dienst | Wann | Was übertragen wird | Abschalten |
| --- | --- | --- | --- |
| `liste.mediathekview.de` | täglich | nur der Abruf der Filmliste (rund 80 MB) | "Täglich alles Verfügbare einlesen" |
| `mediathekviewweb.de` | bei der Suche nach Filmen, Serien oder Folgen | **der Suchtext**, ab 3 Zeichen, von jedem Benutzer | "Bei jeder Suche die Mediatheken mitdurchsuchen" |
| `api.ardaudiothek.de` | täglich | Abruf der Hörbücher und Hörspiele | "Hörbücher und Hörspiele ... aufnehmen" |
| Schnittstellen, Webseiten und Videoserver der Sender | beim Öffnen und Abspielen, außerdem im Hintergrund für Bilder, Bildgrößen und Verfügbarkeit | welcher Titel abgefragt wird | teilweise: "Beim Abspielen beim Sender ... fragen", "Fehlende Poster ... holen", "Untertitel ... laden" |
| TMDb (über Jellyfin selbst) | nach dem Einlesen | Titel aus der Mediathek | in den Einstellungen der Bibliothek |

Gut zu wissen:

- **Suchtexte:** Auch wer nach eigenen Filmen sucht, schickt den Suchtext an MediathekViewWeb. Ist "Bei jeder
  Suche die Mediatheken mitdurchsuchen" aus, geht kein Suchtext mehr hinaus. Was schon eingelesen ist, bleibt auffindbar.
  Benutzername und Gerät werden nie mitgeschickt.
- **Abspielen:** Je nach Gerät lädt der Client das Video direkt vom Sender. Dann sieht dieser die IP-Adresse des Geräts.
- **Kennung:** Gegenüber den Diensten meldet sich das Plugin mit Namen und Version von Jellyfin.
- **Protokoll:** Im Protokoll von Jellyfin können Titel, Ordnerpfade und bei Störungen Suchtexte stehen.
  Protokolle vor dem Veröffentlichen prüfen, zum Beispiel in einem Issue.
- **Adressen ohne Anmeldung:** Das Skript der Weboberfläche ist frei abrufbar und enthält nichts Vertrauliches.
  Abspiellisten und fertige Downloads sind nur über lange Zufallsschlüssel erreichbar. Links zu Downloads nicht weitergeben.
- **Weboberfläche:** Für den Knopf und die Suchreihe fügt das Plugin beim Ausliefern der Startseite ein Skript ein. Die
  Dateien von Jellyfin bleiben unverändert.

## Selbst bauen

Benötigt das .NET SDK 10 und Zugriff auf nuget.org.

```bash
dotnet build src -c Release -p:DebugType=none
```

Die DLL liegt danach unter `src/bin/Release/net10.0/`. Durch `DebugType=none` steht kein lokaler Pfad des
Rechners in der Datei. Das ist wichtig, wenn sie weitergegeben wird.

## Bekannte Grenzen

- Die Art eines Titels steht nur beim ZDF, bei 3sat und ARTE in den Daten. Bei den anderen wird sie aus dem Namen
  geschlossen und ist nicht immer richtig.
- 4K ist bei den Sendern selten. Beim ZDF gibt es 4K nur mit dem Zugangsschlüssel der ZDF-App, das bleibt außen vor.
- Die eigene Suchreihe und den Knopf mit der Diskette gibt es nur in der Weboberfläche, nicht in den Apps mit eigener Oberfläche.
- Gibt es zu einem Suchtext schon Treffer, erscheinen Titel, die seit dem letzten Einlesen dazugekommen sind, erst beim nächsten Suchen.
- ORF und SRF sind nur dabei, soweit sie in Deutschland abrufbar sind.

## Datenquellen

Filmliste und Suche stammen vom ehrenamtlich betriebenen Projekt [MediathekView](https://mediathekview.de), Hörbücher und
Hörspiele aus der ARD Audiothek.

## Dank

Einige Funktionen sind aus dem Plugin [Mediathek für Jellyfin](https://github.com/cloke-tech/jellyfin-plugin-mediathek)
von cloke-tech stibitzt, das ebenfalls unter der GPL-3.0 steht. Danke dafür!

## Rechtliches

Dies ist ein inoffizielles Projekt. Es steht in keiner Verbindung zu Jellyfin, MediathekView oder den genannten Sendern.
Namen und Marken gehören ihren Inhabern. Die Inhalte sind urheberrechtlich geschützt, gespeicherte Dateien sind nur für
den eigenen Gebrauch gedacht.

Der Quelltext steht unter der [GNU General Public License v3.0](LICENSE).

Was sich zwischen den Versionen geändert hat, steht in [CHANGELOG.md](CHANGELOG.md).
