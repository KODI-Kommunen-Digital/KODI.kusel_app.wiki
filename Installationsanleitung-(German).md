#  Einführung

Willkommen zur Installationsanleitung der **KUSEL — Kommunen Digital Plattform**. Dieses Dokument bietet Schritt-für-Schritt-Anweisungen zur Installation, Konfiguration und Bereitstellung der KUSEL-Plattform in Web- und mobilen Umgebungen.

KUSEL ist eine umfassende digitale Plattform, die für Kommunen in der Region Kusel entwickelt wurde und moderne Bürgerdienste, Tourismusfunktionen, DigiFit-Bewegungspfade, interaktive Spiele sowie Beteiligungstools anbietet.

**Die Plattform besteht aus drei Hauptkomponenten:**

* der React-basierten Webanwendung,

* der Flutter-basierten mobilen Anwendung (iOS und Android),

* sowie der Node.js-Backend-Infrastruktur, die in der Hetzner Cloud gehostet wird.

Diese Anleitung umfasst die Installation und Konfiguration jeder Komponente sowie die Einrichtung der Datenbank, die Konfiguration der Caching-Schicht und Best Practices für die Bereitstellung.

<img width="524" height="144" alt="image" src="https://github.com/user-attachments/assets/35a233a7-b839-4cdb-a69d-d02214811e83" />

## Systemanforderungen:-

### Backend-Server-Anforderungen

Der Node.js-Backend-Server bildet den Kern der KUSEL-Plattform und verarbeitet alle API-Anfragen, Authentifizierung sowie die Datenbankanbindung. Die folgenden Systemanforderungen gewährleisten eine optimale Leistung:

• Betriebssystem: Ubuntu 20.04 LTS oder Ubuntu 22.04 LTS (empfohlen), Debian 11+ oder CentOS 8+
• CPU: Mindestens 2 vCPUs (4 vCPUs für Produktion empfohlen)
• RAM: Mindestens 4 GB (8 GB für Produktionsumgebungen empfohlen)
• Speicher: Mindestens 40 GB SSD (100 GB+ für Produktion mit Logs und Medien empfohlen)
• Node.js: Version 16.x, 18.x oder 20.x LTS
• PM2: Neueste stabile Version für Prozessmanagement
• Netzwerk: Statische IP-Adresse und offene Ports 80 (HTTP), 443 (HTTPS) und 3000 (Node.js Standard)



### Datenbank-Server-Anforderungen

Die MySQL-Datenbankserver speichern alle Plattformdaten, einschließlich Benutzeranmeldedaten, städtespezifischer Inhalte und Konfiguration:

• MySQL: Version 5.7 oder MySQL 8.0+ (8.0 empfohlen)
• CPU: Mindestens 2 vCPUs (4+ vCPUs für Deployments mit hohem Traffic)
• RAM: Mindestens 4 GB (16 GB+ empfohlen für Produktion mit mehreren Stadt-Datenbanken)
• Speicher: Mindestens 50 GB SSD (abhängig von Anzahl der Städte und Datenvolumen)
• Netzwerk: Gesicherter interner Netzwerkzugang zu den Backend-Servern



### Redis-Server-Anforderungen

Redis stellt In-Memory-Caching für DeepL-Übersetzungstoken, Sitzungsdaten und häufig abgerufene Datensätze bereit:

• Redis: Version 6.x oder 7.x
• RAM: Mindestens 2 GB (4 GB+ empfohlen abhängig von der Cache-Größe)
• CPU: 1–2 vCPUs ausreichend für die meisten Deployments
• Netzwerk: Verbindung mit geringer Latenz zum Node.js-Backend



## Anforderungen an die Entwicklungsumgebung

### Webanwendungs-Entwicklung

• Node.js 16+ und npm oder Yarn Paketmanager
• React 18.x mit TypeScript-Unterstützung
• Moderner Code-Editor (VS Code, WebStorm oder Sublime Text)
• Git für Versionskontrolle
• Chrome, Firefox oder Safari zum Testen



### Mobile Anwendungs-Entwicklung

• Flutter SDK 3.6.1 oder höher
• Dart SDK 3.6.1 oder höher
• Android Studio (für Android-Entwicklung) mit Android SDK 21+
• Xcode 14+ (für iOS-Entwicklung, nur macOS)
• iOS Simulator oder physisches iOS-Gerät zum Testen
• Android Emulator oder physisches Android-Gerät zum Testen


# Backend-Installation:-

## Schritt 1: Server-Vorbereitung

Beginnen Sie mit der Einrichtung eines frischen Ubuntu 22.04 LTS Servers in der Hetzner Cloud oder bei Ihrem bevorzugten Hosting-Anbieter:

Melden Sie sich in Ihrer Hetzner Cloud-Konsole an und erstellen Sie einen neuen Cloud-Server
Wählen Sie Ubuntu 22.04 LTS als Betriebssystem
Wählen Sie einen geeigneten Servertyp (CX21 mindestens, CX31 oder höher empfohlen)
Fügen Sie Ihren SSH-Schlüssel für sicheren Zugriff hinzu
Erstellen Sie den Server und notieren Sie sich die zugewiesene IP-Adresse
Verbinden Sie sich per SSH mit Ihrem Server:
ssh root@your-server-ip



## Schritt 2: Node.js installieren

Installieren Sie die Node.js LTS-Version über das NodeSource-Repository:

7. Paketindex aktualisieren:
   sudo apt update && sudo apt upgrade -y

8. Node.js 20.x LTS installieren:
   curl -fsSL [https://deb.nodesource.com/setup_20.x](https://deb.nodesource.com/setup_20.x) | sudo -E bash -
   sudo apt install -y nodejs

9. Installation überprüfen:
   node --version
   npm --version


## Schritt 3: PM2 Prozessmanager installieren

PM2 stellt sicher, dass das Node.js-Backend kontinuierlich läuft und automatisch neu startet:

10. PM2 global installieren:
    sudo npm install -g pm2

11. PM2 für Autostart beim Booten konfigurieren:
    pm2 startup systemd
    sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u root --hp /root



## Schritt 4: Backend-Repository klonen

Klonen Sie das KUSEL-Backend-Repository aus Ihrem Versionskontrollsystem:

12. Zum Anwendungsverzeichnis navigieren:
    cd /var/www

13. Repository klonen (ersetzen Sie die URL durch Ihre tatsächliche Repository-URL):
    git clone [https://github.com/your-org/kusel-backend.git](https://github.com/your-org/kusel-backend.git)
    cd kusel-backend

14. Node.js-Abhängigkeiten installieren:
    npm install --production



## Schritt 5: Umgebungsvariablen konfigurieren

Erstellen Sie eine .env-Datei mit Ihren Konfigurationseinstellungen:

15. .env-Datei erstellen:
    nano .env

16. Folgende Konfiguration hinzufügen (Werte an Ihre Umgebung anpassen):

NODE_ENV=production
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=kusel_user
DB_PASSWORD=your_secure_password
DB_NAME=kusel_core
REDIS_HOST=localhost
REDIS_PORT=6379
DEEPL_API_KEY=your_deepl_api_key
JWT_SECRET=your_jwt_secret_key
HETZNER_S3_ENDPOINT=[https://yourendpoint.hetzner.com/](https://yourendpoint.hetzner.com)
HETZNER_S3_ACCESS_KEY=your_access_key
HETZNER_S3_SECRET_KEY=your_secret_key

17. Speichern und beenden (Ctrl+O, Enter, Ctrl+X)



## Schritt 6: SSL/TLS-Zertifikate konfigurieren

Installieren und konfigurieren Sie SSL-Zertifikate mit Let’s Encrypt und Certbot:

18. Certbot installieren:
    sudo apt install certbot

19. SSL-Zertifikate beziehen:
    sudo certbot certonly --standalone -d api.kusel-platform.de

20. Speicherort der Zertifikate notieren (typischerweise /etc/letsencrypt/live/your-domain/)



## Schritt 7: Backend mit PM2 starten

Starten Sie das Node.js-Backend mit PM2:

21. Anwendung starten:
    pm2 start server.js --name kusel-backend

22. PM2-Prozessliste speichern:
    pm2 save

23. Überprüfen, ob die Anwendung läuft:
    pm2 status
    pm2 logs kusel-backend



# Datenbank-Setup:-

## Schritt 1: MySQL-Server installieren

Installieren Sie MySQL 8.0 auf Ihrem Datenbankserver:

24. Paketindex aktualisieren:
    sudo apt update

25. MySQL-Server installieren:
    sudo apt install mysql-server -y

26. MySQL-Installation absichern:
    sudo mysql_secure_installation



## Schritt 2: Core-Datenbank erstellen

Richten Sie die Core-Datenbank für Authentifizierung und Routing ein:

27. In MySQL einloggen:
    sudo mysql -u root -p

28. Core-Datenbank und Benutzer erstellen:

CREATE DATABASE kusel_core CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'kusel_user'@'localhost' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON kusel_core.* TO 'kusel_user'@'localhost';
FLUSH PRIVILEGES;

29. MySQL verlassen:
    EXIT;



## Schritt 3: Stadt-Datenbanken erstellen

Erstellen Sie separate Datenbanken für jede Stadt/Kommune:

30. Erneut in MySQL einloggen:
    sudo mysql -u root -p

31. Stadt-Datenbanken erstellen (Beispiel für mehrere Städte):

CREATE DATABASE kusel_city_kusel CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE kusel_city_lauterecken CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL PRIVILEGES ON kusel_city_.* TO 'kusel_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;



## Schritt 4: Datenbank-Migrationen ausführen

Wenden Sie Datenbankschema-Migrationen an:

32. Zum Backend-Verzeichnis navigieren:
    cd /var/www/kusel-backend

33. Migrationen für die Core-Datenbank ausführen:
    npm run migrate:core

34. Migrationen für jede Stadt-Datenbank ausführen:
    npm run migrate:cities


# Webanwendungs-Installation:-

## Schritt 1: Frontend-Repository klonen

35. Zum Webverzeichnis navigieren:
    cd /var/www

36. Frontend-Repository klonen:
    git clone [https://github.com/your-org/kusel-frontend.git](https://github.com/your-org/kusel-frontend.git)
    cd kusel-frontend

37. Abhängigkeiten installieren:
    npm install



## Schritt 2: Umgebung konfigurieren

38. .env.production-Datei erstellen:
    nano .env.production

39. Konfiguration hinzufügen:

REACT_APP_API_URL=[https://api.kusel-platform.de/](https://api.kusel-platform.de)
REACT_APP_ENV=production
REACT_APP_DEEPL_ENABLED=true



## Schritt 3: Produktions-Build erstellen

40. Produktions-Build ausführen:
    npm run build

41. Die optimierten Dateien befinden sich im Verzeichnis „build“



# Mobile Anwendungs-Installation:-

## Entwicklungs-Setup

### Schritt 1: Flutter SDK installieren

42. Flutter SDK 3.6.1 oder höher von [https://flutter.dev/](https://flutter.dev) herunterladen
43. Entpacken und zum PATH hinzufügen
44. Installation überprüfen:
    flutter doctor



### Schritt 2: Mobile Repository klonen

56. Repository klonen:
    git clone [https://github.com/your-org/kusel-mobile.git](https://github.com/your-org/kusel-mobile.git)
    cd kusel-mobile

57. Abhängigkeiten installieren:
    flutter pub get


### Schritt 3: API-Endpunkte konfigurieren

45. lib/core/config.dart mit der Produktions-API-URL bearbeiten
46. Hardcodierte Endpunkte auf das Produktions-Backend aktualisieren



## Produktion-Build erstellen

### Android-Build

47. Release-APK generieren:
    flutter build apk --release

48. Oder App Bundle für Play Store generieren:
    flutter build appbundle --release

49. Build befindet sich unter:
    build/app/outputs/


### iOS-Build (nur macOS)

50. Xcode öffnen:
    open ios/Runner.xcworkspace

51. Signing und Provisioning konfigurieren

52. Release-Build erstellen:
    flutter build ios --release



# Fehlerbehebung:-

## Häufige Probleme

### Backend startet nicht

• .env-Dateikonfiguration prüfen
• Datenbankverbindung überprüfen: mysql -u kusel_user -p
• PM2-Logs prüfen: pm2 logs kusel-backend
• Node.js-Version prüfen: node --version



### Datenbank-Verbindungsfehler

• Prüfen, ob MySQL läuft: sudo systemctl status mysql
• Zugangsdaten in der .env-Datei überprüfen
• Prüfen, ob Datenbank existiert: mysql -u root -p -e 'SHOW DATABASES;'
• Firewall-Regeln prüfen, falls Datenbank auf separatem Server läuft



### Redis-Verbindungsprobleme

• Prüfen, ob Redis läuft: sudo systemctl status redis-server
• Verbindung testen: redis-cli ping
• Redis-Konfiguration in der .env-Datei prüfen



### Webanwendung lädt nicht

• Nginx-Status prüfen: sudo systemctl status nginx
• SSL-Zertifikate prüfen: sudo certbot certificates
• Nginx-Fehlerprotokolle prüfen: sudo tail -f /var/log/nginx/error.log
• Prüfen, ob Build-Verzeichnis existiert: ls -la /var/www/kusel-frontend/build



### Mobile App stürzt ab

• API-Endpunkt-Konfiguration in der App prüfen
• Sicherstellen, dass SSL-Zertifikate gültig und vertrauenswürdig sind
• API-Konnektivität über das mobile Netzwerk testen