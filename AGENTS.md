# Hinweise für weiterarbeitende Agenten

## Einstieg
Lies zuerst Handover-Hermes-Codex.txt, insbesondere den aktualisierten Übergabestand am Anfang. Der historische Teil dokumentiert ältere Beobachtungen und ist nicht automatisch der aktuelle Zustand. Prüfe danach die aktuellen GitHub-Issues, Projektjournal.txt und die CUA-Dokumente unter Referenz/.

## Ziel und Status
Hermes-Dive soll eine Voice-/Koordinationsrolle und einen Hermes/CUA-Worker verbinden: Sprache soll weiterlaufen, während der Worker Aufgaben ausführt. Eingaben auf demselben Desktop müssen kontrolliert und synchronisiert werden. Das Projekt ist nicht als fertig oder Ende-zu-Ende verifiziert anzusehen.

## Vorgehen
Beginne mit dem Inventar in Issue #15: Herkunft, Versionen, Abhängigkeiten und projektbezogene Änderungen des lokalen Codes ermitteln und gegen Upstream abgleichen. Dokumentiere, welche Artefakte reproduzierbar benötigt werden und wie sie bereitgestellt werden können. Prüfe den aktuellen Stand der Issues auf Überschneidungen, bevor du neue anlegst.

Kläre anschließend die offenen Architekturentscheidungen und arbeite die Issues ab, insbesondere Isolation, CUA-Vertrag und Berechtigungen, Voice-Worker-Kette, kooperativen Stopp, Eingabe-Lock, Webhooks und ADRs. Behalte die bestehende Installation und Daten als Alternative; ändere sie nicht unnötig.

## Daten und Veröffentlichung
Das Repository ist öffentlich. Sandbox-HOME, Konfiguration, Zugangsdaten, Logs und Sitzungsdaten nicht pauschal hochladen. Inhalte und Berechtigungen vor jeder Veröffentlichung prüfen; sensible Daten aussparen. Laufzeiten und Quellarchiv waren beim Übergabestand noch lokal und sind kein Nachweis für einen vollständigen, sauberen Checkout.

## Nachweis
Änderungen klein und nachvollziehbar halten. Tests in einer geeigneten isolierten Umgebung durchführen; Befehle, Versionen, Ergebnisse und verbleibende Grenzen dokumentieren. Keine Funktion als fertig oder getestet ausgeben, wenn der Nachweis fehlt. Übergabe und betroffene Issues bei neuem Stand aktualisieren.
