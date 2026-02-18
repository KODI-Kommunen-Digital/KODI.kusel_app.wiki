# Introduction

Welcome to the **KUSEL — Kommunen Digital** platform installation guide. This document provides
step-by-step instructions for installing, configuring, and deploying the KUSEL platform across web
and mobile environments. KUSEL is a comprehensive digital platform designed for municipalities in
the Kusel region, offering modern citizen services, tourism features, DigiFit exercise trails, interactive
games, and participation tools.
The platform consists of three main components: the React-based web application, the Flutter-based
mobile application (iOS and Android), and the Node.js backend infrastructure hosted on Hetzner
Cloud. This guide covers the installation and configuration of each component, along with database
setup, caching layer configuration, and deployment best practices.

<img width="763" height="211" alt="image" src="https://github.com/user-attachments/assets/352f396d-4115-4aca-b232-e480ff524dbc" />

### System Requirements:-

**Backend Server Requirements**
The Node.js backend server forms the core of the KUSEL platform, handling all API requests,
authentication, and database connectivity. The following system requirements ensure optimal
performance:

• Operating System: Ubuntu 20.04 LTS or Ubuntu 22.04 LTS (recommended), Debian 11+, or
CentOS 8+
• CPU: Minimum 2 vCPUs (4 vCPUs recommended for production)
• RAM: Minimum 4GB (8GB recommended for production environments)
• Storage: Minimum 40GB SSD (100GB+ recommended for production with logs and media)
• Node.js: Version 16.x, 18.x, or 20.x LTS
• PM2: Latest stable version for process management
• Network: Static IP address and open ports 80 (HTTP), 443 (HTTPS), and 3000 (Node.js
default)

**Database Server Requirements**
The MySQL database servers store all platform data, including user credentials, city-specific content,
and configuration:
• MySQL: Version 5.7 or MySQL 8.0+ (8.0 recommended)
• CPU: Minimum 2 vCPUs (4+ vCPUs for high-traffic deployments)
• RAM: Minimum 4GB (16GB+ recommended for production with multiple city databases)
• Storage: Minimum 50GB SSD (varies based on number of cities and data volume)
• Network: Secure internal network access to backend servers

**Redis Server Requirements**
Redis provides in-memory caching for DeepL translation tokens, session data, and frequently
accessed records:
• Redis: Version 6.x or 7.x
• RAM: Minimum 2GB (4GB+ recommended based on cache size)
• CPU: 1-2 vCPUs sufficient for most deployments
• Network: Low-latency connection to Node.js backend


### Development Environment Requirements

**Web Application Development**
• Node.js 16+ and npm or Yarn package manager
• React 18.x with TypeScript support
• Modern code editor (VS Code, WebStorm, or Sublime Text)
• Git for version control
• Chrome, Firefox, or Safari for testing

**Mobile Application Development**
• Flutter SDK 3.6.1 or higher
• Dart SDK 3.6.1 or higher
• Android Studio (for Android development) with Android SDK 21+
• Xcode 14+ (for iOS development, macOS only)
• iOS Simulator or physical iOS device for testing
• Android Emulator or physical Android device for testing


### Backend Installation:-

**Step 1: Server Preparation**

Begin by setting up a fresh Ubuntu 22.04 LTS server on Hetzner Cloud or your preferred hosting
provider:
1. Log into your Hetzner Cloud console and create a new cloud server
2. Select Ubuntu 22.04 LTS as the operating system
3. Choose an appropriate server type (CX21 minimum, CX31 or higher recommended)
4. Add your SSH key for secure access
5. Create the server and note the assigned IP address
6. Connect to your server via SSH:
ssh root@your-server-ip

**Step 2: Install Node.js**
Install Node.js LTS version using the NodeSource repository:
7. Update the package index:
sudo apt update && sudo apt upgrade -y
8. Install Node.js 20.x LTS:
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash - sudo apt
install -y nodejs
9. Verify the installation:
node --version npm --version

**Step 3: Install PM2 Process Manager**
PM2 ensures the Node.js backend runs continuously with automatic restarts:
10. Install PM2 globally:
sudo npm install -g pm2
11. Configure PM2 to start on boot:
pm2 startup systemd sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u
root --hp /root

**Step 4: Clone the Backend Repository**
Clone the KUSEL backend repository from your version control system:
12. Navigate to your application directory:
cd /var/www
13. Clone the repository (replace with your actual repository URL):
git clone https://github.com/your-org/kusel-backend.git cd kusel-backend
14. Install Node.js dependencies:
npm install --production

**Step 5: Configure Environment Variables**
Create a .env file with your configuration settings:
15. Create the .env file:
nano .env
16. Add the following configuration (adjust values for your environment):
`NODE_ENV=production PORT=3000 DB_HOST=localhost DB_PORT=3306`
`DB_USER=kusel_user DB_PASSWORD=your_secure_password DB_NAME=kusel_core`
`REDIS_HOST=localhost REDIS_PORT=6379 DEEPL_API_KEY=your_deepl_api_key`
`JWT_SECRET=your_jwt_secret_key HETZNER_S3_ENDPOINT=https://yourendpoint.hetzner.com HETZNER_S3_ACCESS_KEY=your_access_key`
`HETZNER_S3_SECRET_KEY=your_secret_key`
17. Save and exit (Ctrl+O, Enter, Ctrl+X)


**Step 6: Configure SSL/TLS Certificates**
Install and configure SSL certificates using Let's Encrypt and Certbot:
18. Install Certbot:
sudo apt install certbot
19. Obtain SSL certificates:
sudo certbot certonly --standalone -d api.kusel-platform.de
20. Note the certificate locations (typically /etc/letsencrypt/live/your-domain/)

**Step 7: Start the Backend with PM2**
Launch the Node.js backend using PM2:
21. Start the application:
pm2 start server.js --name kusel-backend
22. Save the PM2 process list:
pm2 save
23. Verify the application is running:
pm2 status pm2 logs kusel-backend


### Database Setup:-

**Step 1: Install MySQL Server**
Install MySQL 8.0 on your database server:
24. Update package index:
sudo apt update
25. Install MySQL server:
sudo apt install mysql-server -y
26. Secure the MySQL installation:
sudo mysql_secure_installation

**Step 2: Create Core Database**
Set up the core database that handles authentication and routing:
27. Log into MySQL:
sudo mysql -u root -p
28. Create the core database and user:
CREATE DATABASE kusel_core CHARACTER SET utf8mb4 COLLATE
utf8mb4_unicode_ci; CREATE USER 'kusel_user'@'localhost' IDENTIFIED BY
'your_secure_password'; GRANT ALL PRIVILEGES ON kusel_core.* TO
'kusel_user'@'localhost'; FLUSH PRIVILEGES;
29. Exit MySQL:
EXIT;

**Step 3: Create City Databases**
Create separate databases for each city/municipality:
30. Log into MySQL again:
sudo mysql -u root -p
31. Create city databases (example for multiple cities):
CREATE DATABASE kusel_city_kusel CHARACTER SET utf8mb4 COLLATE
utf8mb4_unicode_ci; CREATE DATABASE kusel_city_lauterecken CHARACTER SET
utf8mb4 COLLATE utf8mb4_unicode_ci; GRANT ALL PRIVILEGES ON kusel_city_*.*
TO 'kusel_user'@'localhost'; FLUSH PRIVILEGES; EXIT;


**Step 4: Run Database Migrations**
Apply database schema migrations to create tables and initial data:
32. Navigate to backend directory:
cd /var/www/kusel-backend
33. Run migrations for core database:
npm run migrate:core
34. Run migrations for each city database:
npm run migrate:cities


### Web Application Installation:-

**Step 1: Clone Frontend Repository**
Set up the React web application:
35. Navigate to web directory:
cd /var/www
36. Clone frontend repository:
git clone https://github.com/your-org/kusel-frontend.git cd kusel-frontend
37. Install dependencies:
npm install

**Step 2: Configure Environment**
Create production environment configuration:
38. Create .env.production file:
nano .env.production
39. Add configuration:
REACT_APP_API_URL=https://api.kusel-platform.de REACT_APP_ENV=production
REACT_APP_DEEPL_ENABLED=true

**Step 3: Build for Production**
Create optimized production build:
40. Run production build:
npm run build
41. The optimized files will be in the 'build' directory


### Mobile Application Installation:-

**Development Setup**

**Step 1: Install Flutter SDK**
Install Flutter on your development machine (macOS, Linux, or Windows):
42. Download Flutter SDK 3.6.1 or higher from https://flutter.dev
43. Extract and add to PATH
44. Run Flutter doctor to verify installation:
flutter doctor

**Step 2: Clone Mobile Repository**
56. Clone the repository:
git clone https://github.com/your-org/kusel-mobile.git cd kusel-mobile
57. Install dependencies:
flutter pub get

**Step 3: Configure API Endpoints**
45. Edit lib/core/config.dart with production API URL
46. Update any hardcoded endpoints to point to production backend
Building for Production
**Android Build**
47. Generate release APK:
flutter build apk --release
48. Or generate App Bundle for Play Store:
flutter build appbundle --release
49. Find build in: build/app/outputs/
**iOS Build (macOS only)**
50. Open Xcode:
open ios/Runner.xcworkspace
51. Configure signing and provisioning
52. Build for release:
flutter build ios --release


### Troubleshooting:-

**Common Issues**

`Backend won't start`
• Check .env file configuration
• Verify database connectivity: mysql -u kusel_user -p
• Check PM2 logs: pm2 logs kusel-backend
• Ensure Node.js version compatibility: node --version

`Database connection errors`
• Verify MySQL is running: sudo systemctl status mysql
• Check database credentials in .env file
• Ensure database exists: mysql -u root -p -e 'SHOW DATABASES;'
• Check firewall rules if database is on separate server

`Redis connection issues`
• Verify Redis is running: sudo systemctl status redis-server
• Test connection: redis-cli ping
• Check Redis configuration in .env file

`Web application not loading`
• Check Nginx status: sudo systemctl status nginx
• Verify SSL certificates: sudo certbot certificates
• Check Nginx error logs: sudo tail -f /var/log/nginx/error.log
• Ensure build directory exists: ls -la /var/www/kusel-frontend/build

`Mobile app crashes`
• Check API endpoint configuration in app
• Verify SSL certificates are valid and trusted
• Test API connectivity from mobile device network

