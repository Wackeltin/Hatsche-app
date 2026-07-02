# Hatsche – iOS App

Dieses Projekt verpackt das Hatsche-Webspiel (`www/index.html`) mit Capacitor
in eine native iOS-App. GitHub Actions baut daraus automatisch eine
**unsignierte IPA**, die du mit SideStore auf deinem iPhone installieren kannst.

## Nutzung

1. Dieses Repo bei GitHub hochladen (siehe Anleitung im Chat).
2. Im Reiter "Actions" den Workflow "Build unsigned IPA" abwarten.
3. Unter dem fertigen Run im Bereich "Artifacts" die Datei `Hatsche-ipa` herunterladen (ZIP, enthält `Hatsche.ipa`).
4. `Hatsche.ipa` per AirDrop/Dateien-App aufs iPhone bringen und in SideStore installieren.

## Spiel aktualisieren

Einfach `www/index.html` ersetzen, committen und pushen — der Workflow baut automatisch neu.
