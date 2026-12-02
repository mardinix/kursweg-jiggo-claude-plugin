# Kursweg mit Jiggo

Jiggo begleitet dich direkt im normalen Claude-Chat bei der Suche nach beruflicher Weiterbildung und Umschulung. Du nutzt ein Eingabefeld. Kursweg liefert die Kursdaten; passende Kurse, Details und Vergleiche erscheinen über den verbundenen Kursweg-Connector. Du kannst zum Beispiel schreiben: „Hallo Jiggo, ich suche zwei Python-Kurse für Einsteiger“ oder „Vergleiche diese beiden Kurse nach Kosten, Einstieg und Abschluss“.

## Einrichten

1. Füge das Plugin in Claude hinzu. Für einen eigenen Test lässt sich der Plugin-Ordner als ZIP über „Add > Upload plugin“ hochladen.
2. Öffne beim Plugin den Bereich „Connectors“ und füge Kursweg hinzu beziehungsweise verbinde den Connector. Die feste Serveradresse lautet `https://kursweg.de/api/claude/mcp`; für die öffentlichen Katalogwerkzeuge ist kein Kursweg-Login erforderlich.
3. Beginne einen Chat und sprich Jiggo an. Das Plugin nutzt die vorhandene Claude-Eingabe. Es öffnet für eine gewöhnliche Beratung keinen zweiten Chat.

Wenn Kursweg bereits verbunden ist, verwende diese bestehende Verbindung. Das Plugin verweist auf dieselbe Serveradresse, damit kein zweiter Satz Kurswerkzeuge nötig ist.

## Was du nutzen kannst

- Öffentliche Kursweg-Kurse suchen.
- Details zu einem gefundenen Kurs lesen.
- Zwei bis drei ausgewählte Kurse vergleichen.

Claude führt die Beratung mit den Anweisungen dieses Plugins und den von Kursweg abgerufenen Kursdaten. Das ist nicht dieselbe KI-Sitzung wie der Jiggo-Chat auf der Website. Private Website-Verläufe und eine Website-Anmeldung werden nicht übernommen. Die zusätzliche Originaloberfläche wird nur auf ausdrücklichen Wunsch geöffnet. Für Originalchecks und freiwillige Anfragen führt das Plugin zu den passenden Kursweg-Seiten; die Person gibt ihre Angaben und Bestätigungen dort selbst ein. Das Plugin bucht keine Kurse und verarbeitet keine Zahlungen.

## Drei Beispiele

- „Jiggo, suche zwei Python-Weiterbildungen für Einsteiger und zeige die Kurskarten.“
- „Zeige die Details des ersten Kurses: Inhalte, Voraussetzungen und Abschluss.“
- „Vergleiche die beiden gefundenen Kurse nach Dauer, Inhalten und Abschluss. Was bleibt offen?“

Kosten und Startangaben werden von den aktuellen Katalogwerkzeugen nicht mitgeliefert. Im verlinkten Kursprofil können weitere Angaben stehen.

## Daten und Voraussetzungen

Die Kurswerkzeuge erhalten die auf das Suchziel reduzierte Anfrage oder die Kennungen ausgewählter Kurse. Der Skill weist Claude an, keine privaten Hauptchat-Verläufe, Dateien, Kontaktdaten oder Zugangsdaten an diese Werkzeuge zu übergeben. Gespräche in Claude unterliegen Claudes Verarbeitung und Kontoeinstellungen. Aufrufe des Kursweg-Connectors werden von Kursweg verarbeitet; die tatsächlichen Speicher- und Datenschutzregeln stehen in der [Datenschutzerklärung für die Claude-Anbindung](https://kursweg.de/claude/datenschutz). Es wird keine Speicherfreiheit zugesagt.

Plugin-Bundles sind nach Claudes derzeitiger Dokumentation für Pro, Max, Ultra, Team und Enterprise verfügbar. Die Verfügbarkeit einzelner Plugin- und Darstellungsfunktionen hängt vom Claude-Client und gegebenenfalls den Vorgaben der Organisation ab. Die Skill- und Remote-Connector-Komponenten dieses Pakets sind für den normalen Chat ausgelegt. Maßgeblich sind die [aktuelle Plugin-Hilfe](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) und die [Plattformübersicht](https://claude.com/docs/plugins/platform-support).

Dieses Paket enthält keine lokalen Server, Programme, Hooks oder Zugangsschlüssel. Neue Kursdaten werden beim jeweiligen Werkzeugaufruf abgerufen; Änderungen an den Plugin-Anweisungen benötigen eine neue Paketversion.

## Hilfe und Rechte

- [Kursweg](https://kursweg.de)
- [Dokumentation](https://kursweg.de/claude)
- [Checkcenter](https://kursweg.de/checkcenter)
- [Kontakt und Unterstützung](https://kursweg.de/kontakt), kontakt@kursweg.de
- [Datenschutz](https://kursweg.de/claude/datenschutz)
- [Nutzungsbedingungen](https://kursweg.de/nutzungsbedingungen)

Das Plugin verwendet die bestehende Jiggo-Darstellung mit schwarzer Brille. Die beigefügte `LICENSE` gilt ausschließlich für dieses Pluginpaket; sie gibt keine Plattform-Quelltexte, Kursdaten oder Markenrechte allgemein frei.
