<img src="https://raw.githubusercontent.com/Tensai75/nzb-monkey-go/refs/heads/main/resources/nzb-monkey-go.svg" alt="NZB Monkey Go Logo" width="128"/>

# NZB Monkey Go – lokale Integration

Dies ist der deutsche Hauptzweig des Forks von [Tensai75/nzb-monkey-go](https://github.com/Tensai75/nzb-monkey-go). NZB Monkey Go ist eine Go-Neuimplementierung von [NZB Monkey](https://github.com/nzblnk/nzb-monkey) zur Verarbeitung von [NZBLNK](https://nzblnk.github.io/)-URIs. Neben Indexer-Suchen kann es direkt auf einem Newsserver nach Artikel-Headern suchen und daraus eine NZB erzeugen.

Die ursprüngliche englische Upstream-README bleibt unverändert als [README.EN.md](README.EN.md) erhalten. Urheberschaft, Historie und Lizenzen der Upstream-Projekte, insbesondere von **Tensai75**, bleiben vollständig erhalten; die rechtliche Lizenz steht unverändert in [LICENSE](LICENSE).

## Zweck dieses Forks

Der Branch `local-integration` basiert auf Upstream-Commit `149551416b1c7f87f3a7d456ba33dcaf71072f47` und enthält die Anpassungen für [nzb-monkey-service](https://github.com/mbaumgae81/nzb-monkey-service):

- Exit-Status `4` für eine sauber leere Directsearch, damit der Adapter genau einmal mit dem Vortag wiederholen kann;
- strukturierte `MONKEY_PROGRESS`-Telemetrie einschließlich Zeilen- und Byte-Zählern der Directsearch;
- mitgelieferte Implementierungen für NNTP und NNTP-Pool mit Regressionstests für Transportabbruch und gleichzeitiges Schließen.

Die vollständige technische Herkunft, die eingebundenen Versionsstände und die Abgrenzung der Änderungen stehen in [LOCAL_INTEGRATION.md](LOCAL_INTEGRATION.md).

## Voraussetzungen und Build

Benötigt wird Go gemäß `go.mod` (derzeit Go 1.25.0). Die benötigten lokalen Abhängigkeiten liegen bereits unter `libs/`; die `replace`-Direktiven in `go.mod` verweisen auf `./libs/nntp` und `./libs/nntpPool`. Ein zusätzliches benachbartes `../libs`-Checkout ist nicht erforderlich.

```sh
go build ./...
go test ./...
```

Für einen ausführbaren Build des Programms:

```sh
go build -o nzb-monkey-go .
```

## Verwendung

Die Konfiguration und die Aufrufe entsprechen grundsätzlich dem ursprünglichen NZB Monkey Go. `directsearch` kann zusätzlich in `[SEARCHENGINES]` aktiviert werden; der Abschnitt `[DIRECTSEARCH]` enthält die dafür erforderlichen Newsserver-Einstellungen.

Für Directsearch muss der NZBLNK die Newsgroups als Parameter `g` und das Veröffentlichungsdatum als Parameter `d` enthalten. `d` akzeptiert `TT.MM.JJJJ` oder einen Unix-Zeitstempel. Ohne diese Angaben kann die direkte Newsserver-Suche nicht durchgeführt werden.

Die Ausführung erfolgt beispielsweise mit:

```sh
./nzb-monkey-go <NZBLNK-URI>
```

Weitere allgemeine Installations- und Konfigurationshinweise stehen im [Upstream-Wiki](https://github.com/Tensai75/nzb-monkey-go/wiki). Dieser Fork wird vom Docker-Adapter verwendet; dessen Betrieb, Token-Konfiguration und Queue-Verhalten sind in [nzb-monkey-service](https://github.com/mbaumgae81/nzb-monkey-service) dokumentiert.

## Plattformen und Upstream-Veröffentlichungen

Die von Tensai75 bereitgestellten Windows-, Linux- und macOS-Artefakte sowie die bisherigen Releases sind auf der [Upstream-Release-Seite](https://github.com/Tensai75/nzb-monkey-go/releases) zu finden. Ein von [nzb-tuxxx](https://github.com/nzb-tuxxx) bereitgestelltes AUR-Paket ist unter <https://aur.archlinux.org/packages/nzb-monkey-go-bin> verfügbar.

Beiträge zu diesem Fork sind willkommen. Bitte Änderungen auf die lokale Integration begrenzen und Upstream-Urheberschaft sowie die Lizenzen der eingebundenen Komponenten bewahren.
