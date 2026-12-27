# REW-Verzerrungsanalysator

### [Quellcode herunterladen](https://github.com/Klaus-ctrl-prog/rew-distortion-analyzer/archive/refs/heads/main.zip) · Python ab 3.12

Nutze im entpackten Projektordner eine virtuelle Umgebung und installiere mit `python -m pip install .`. Eine fertige App gibt es bisher nicht.

[English](README.en.md) · [Handbuch und bisherige Prüfungen](HANDBUCH.md) · [Spezifikation](docs/SPECIFICATION.md)

Die Klirranalyse zeigt Gesamtklirr (THD), Harmonische H2 bis H9 und Rauschen über der Frequenz. Sie vergleicht Messungen und hilft bei der Prüfung der Messkette.

Unabhängiges Projekt ohne Verbindung zu Room EQ Wizard (REW).

## Grenzen

Nur Sinus-Sweeps mit Verzerrung über der Frequenz sind geeignet. Die lokale REW-Schnittstelle wird nur gelesen. Ein auffälliger Wert allein belegt keinen Lautsprecherfehler.

## Start in drei Schritten

1. Entpacke den Quellcode und öffne im Ordner mit `pyproject.toml` ein Terminal. Verwende Python ab 3.12 in einer eigenen virtuellen Umgebung.
2. Installiere die lokale Version mit `python -m pip install .`
3. Öffne die Befehlsübersicht mit `python -m rew_distortion.compare --help`. Das startet keine Messung. Die genauen Eingabedaten und Optionen stehen im [Handbuch](HANDBUCH.md).

## Prüfstand

Die Vergleichshilfe wurde offline geöffnet. Die Tests prüfen das Einlesen und Auswerten der REW-Angaben. Der fachliche Nachweis mit einem echten Nah- und Fernpaar fehlt.

## Ablauf

![Sweep auswählen – Lokale Messordner. Klirr vergleichen – THD, H2 bis H9, Rauschen. Befunde lesen – Markdown und JSON](docs/start-de.svg)

[Problem melden](https://github.com/Klaus-ctrl-prog/rew-distortion-analyzer/issues) · [Sicherheitsproblem vertraulich melden](SECURITY.md)
