# Download Link
Über die Releases können Sie die APK und die Docker Compose Datei für das Backend herunterladen. Laden Sie den aktuellsten Release herunter.
![image](uploads/f241d25f823e9b7b6274ee0ad61f6580/image.png)

# Video
Sollte das Video nicht embedded abgespielt werden können, muss es zum Ansehen zuvor heruntergeladen und manuell gestartet werden.

![Installationsanleitung-StepUp](uploads/3f9049da7387ab3f2b892449d70ad90d/Installationsanleitung-StepUp.mp4)

# Schriftliche Anleitung

## Backend aufsetzen
Um die App verwenden zu können, muss das StepUp Backend laufen

1. Laden Sie die `docker-compose.yml` Datei in ein Verzeichnis Ihrer wahl herunter

2. Erstellen Sie das Verzeichnis "stepupbackend" im selben Verzeichnis wie die docker-compose.yml

![image](uploads/80c6db7af7feb99427a0ffd02e2aefc2/image.png)

4. Erstellen Sie nun in dem Verzeichnis "stepupbackend" eine leere Textdatei. Der Name der Textdatei sollte "fhir_settings.dat" lauten

![image](uploads/7729f3bc4efce62c99363e6b04f01899/image.png)

5. Starten Sie ein Konsole in dem Verzeichnis, indem auch die `docker-compose.yml` Datei ist.

![image](uploads/82c0ce18b875912b27b3f74db324c3aa/image.png)

6. Starten Sie das Backend mit dem Kommando `docker-compose up`

![image](uploads/822c583b0f2e32cc559573b32d47723e/image.png)

7. Nachdem der Spring Banner zu sehen ist, sollte das Backend erfolgreich gestartet sein

![image](uploads/9f09bc24447eded9837b40fb6c3f7f18/image.png)

## App installieren

1. Transferieren Sie die APK Datei auf Ihr Smartphone. Zum Beispiel per SD Karte, Google Drive, USB.

![image](uploads/dc68369f1636987ce6767fc9eb2e1745/image.png)

2. Klicken Sie auf die APK Datei. Eventuell kommt eine Sicherheitsmeldung. Um die App zu installieren, müssen Sie diese Meldung bestätigen.

![image](uploads/b5fe7886ecba2756223d1177f96111b6/image.png)

3. Nun sollte abgefragt werden, ob Sie die App wirklich installieren möchten. Um die App zu installieren, bestätigen Sie mit "Install"

![image](uploads/770d0db076d4b4e0406c03e738f3b0ba/image.png)

4. Nachdem die App erfolgreich installiert wurde, erscheint eine Erfolgsmeldung. Nun können Sie entscheiden, ob Sie die App direkt starten möchten.

![image](uploads/63c241caaad6472d295bc4f7a7b3f956/image.png)

**Nun sollte alles fertig aufgesetzt sein. Um die App nun ohne Einschränkungen zu benutzen, sollten Sie als nächstes die [App konfigurieren](https://ops.hs-kempten.de/grundlagen-ehealth-2021/g_ehlth_gr1/ehealth_anwendung_fhir1/-/wikis/Konfiguration-der-App)**