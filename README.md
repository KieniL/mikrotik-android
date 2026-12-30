# MikroTik Console – Android-Projekt (Phase 1)

Native Android-App mit integrierter, UniFi-inspirierter HTML-Oberfläche. Java (kein Node.js/npm, kein Server). Der Java-Netzwerkclient führt einen echten, ausschließlich lesenden GET auf `/rest/system/resource` aus. Browser-CORS greift für diesen nativen Aufruf nicht.

## Bauen
1. Projektordner in Android Studio öffnen.
2. Android SDK 35 und JDK 17 bereitstellen; Gradle-Synchronisation durchführen.
3. `Build > Build APK(s)` auswählen, APK auf dem Android-Gerät installieren.

Dies ist **Quellcode, keine fertige APK**. Der Build wurde in dieser Umgebung nicht ausgeführt. Es ist kein Gradle-Wrapper enthalten; Android Studio kann die Projekt-Gradle-Version verwenden.

## Einschränkungen und Sicherheit
- Bis zu fünf Geräte auswählbar, IPs nur im Arbeitsspeicher; keine persistente Speicherung.
- Keine Konfigurationsänderungen. Weitere Bereiche folgen nach Verbindungstest.
- HTTP ist auf ausdrücklichen Wunsch erlaubt, aber unsicher. Das Android-Manifest erlaubt Klartext-Verbindungen für diese Testversion; produktiv auf HTTPS umstellen.
- HTTPS verwendet die normale Android-Zertifikatsprüfung. Selbstsignierte, nicht vertrauenswürdige Zertifikate werden abgewiesen. **Keine** unsichere Trust-all-Implementierung.
- Zugangsdaten werden nicht in Preferences, Dateien oder Storage geschrieben. Native Requests enthalten sie kurzzeitig im Speicher. Ein laufender Request lässt sich mit „Abmelden“ nicht zuverlässig zurückrufen; Antworten werden nach Abmelden verworfen.
- Die WebView lädt ausschließlich die mitgelieferte lokale HTML-Datei und blockiert Navigation. Native Bridge nimmt nur Host und das feste lesende API-Ziel an. Keine fremden Skripte einbinden.
- Android- und Router-Konfiguration wurden nicht live getestet.

## GitHub Actions APK-Build
1. Den **Inhalt** des Ordners `MikroTikConsole` in die Wurzel eines GitHub-Repositories hochladen (also `app/`, `.github/`, `settings.gradle` usw. direkt im Repository).
2. Im Repository unter **Actions → Android APK bauen → Run workflow** starten. Alternativ wird auf `main`/`master` bei relevanten Änderungen gebaut.
3. Nach erfolgreichem Lauf unter **Artifacts → MikroTikConsole-debug-apk** die ZIP-Datei herunterladen, entpacken und `app-debug.apk` auf Android installieren.
4. Es handelt sich um eine **Debug-APK** mit Debug-Signatur, nicht um eine Play-Store-Release-APK.

Der Workflow ist vorbereitet, aber noch nicht auf GitHub ausgeführt. Es werden keine Router-Zugangsdaten als GitHub-Secrets benötigt.
