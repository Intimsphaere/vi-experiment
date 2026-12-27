# vi-experiment

**Nackte Tatsachen** ist ein experimentelles Windows-x64-Plugin für GTA VI 1.0.2.1 mit VISE. Es ergänzt ein Mod-Menü, Schnellmarkierungen, eine Wegpunktfahrt, einen Beenden-Dialog und experimentellen Co-op.

## Installation

1. VISE für den verwendeten Runner installieren und das Spiel schließen.
2. Unter [Releases](https://github.com/Intimsphaere/vi-experiment/releases/latest) das Windows-x64-ZIP herunterladen. Das ZIP enthält `plugins/Nackte Tatsachen.asi`.
3. Das ZIP in den Runner-Ordner entpacken und eine vorhandene `Nackte Tatsachen.asi` ersetzen. Bei VODKA ist das der Ordner, in dem `vodka.exe` liegt. Wenn du VODKA über AmericasLauncher startest, verwende den Pluginordner genau dieses Runners.
4. Spiel starten und **M** drücken. Eine vorhandene `plugins/Nackte Tatsachen.ini` enthält deine Einstellungen und kann beim Update erhalten bleiben.

Die einzelne Release-ASI ist ebenfalls verfügbar. GitHub zeigt ihren Dateinamen mit Punkten an. Bei manueller Installation als `Nackte Tatsachen.asi` in den Pluginordner kopieren. Für eine einfache Erstinstallation ist das ZIP bereits passend benannt.

## Updates in VODKA 0.9.2

In **Mods → Plugins** bei **Nackte Tatsachen.asi** auf **Repository verknüpfen** klicken. Als Repository `https://github.com/Intimsphaere/vi-experiment` eintragen. Im optionalen Versionsfeld den tatsächlich installierten Tag eintragen, beispielsweise `v0.3.11`. Anschließend **Verknüpfung speichern → Nach Updates suchen**. Der Austausch über den Launcher wird beim ersten Versionswechsel geprüft. Ein manuelles Update über das ZIP ist bereits möglich.

## Bedienung

- **M** öffnet das Mod-Menü. Mit den Pfeiltasten navigieren, mit **Enter** auswählen und mit **Esc** zurückgehen.
- **Schnellmarkierung** mit **A/D** oder **Links/Rechts** umschalten und mit **Enter** setzen.
- Für die **Wegpunktfahrt** im Fahrersitz anhalten, einen Wegpunkt setzen und die eingeblendete Taste halten. Im M-Menü unter **Autopilot** stehen die Tempoeinstellungen.
- Unter **Einstellungen** lässt sich die zusätzliche Vergleichsglyphe für unterstützte Mod-Hinweise wählen.
- **Co-op** startet in **Solo**. Im Co-op-Menü kann jeder seinen Anzeigenamen ändern. Der Host wählt **Hosten → Host starten**. Der Mitspieler wählt **Beitreten**, fügt die private IPv4-Adresse des Hosts mit **Strg+V** ein und bestätigt mit **Enter**. Beide brauchen dieselbe ASI-Version. Der aktuelle Stand synchronisiert Partnerfigur und selbst gefahrene Pkw in Sichtweite. Gemeinsame Sitzplätze und Missionsfortschritt sind noch nicht umgesetzt.
