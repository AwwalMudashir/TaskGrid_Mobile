# TaskGrid Mobile

TaskGrid is a location-aware service marketplace for clients and local workers in Lagos, Nigeria. Clients can publish tasks, review applicants, secure payment, communicate with an accepted worker, monitor the journey, review completion evidence, and approve or dispute the work. Workers can discover nearby tasks, apply, communicate with clients, share journey progress with consent, submit completion evidence, receive earnings, and request withdrawals.

This repository contains the Expo React Native Android application used by both clients and workers. TaskGrid also has a Spring Boot backend and a separate React administrator dashboard.

## Contents

1. [Recommended evaluator route](#recommended-evaluator-route)
2. [System components](#system-components)
3. [Main features](#main-features)
4. [Prerequisites](#prerequisites)
5. [Option 1: install and test the latest APK](#option-1-install-and-test-the-latest-apk)
6. [Option 2: run the mobile source with the live backend](#option-2-run-the-mobile-source-with-the-live-backend)
7. [Option 3: run the complete system locally](#option-3-run-the-complete-system-locally)
8. [Run the administrator dashboard](#run-the-administrator-dashboard)
9. [Build a new Android APK](#build-a-new-android-apk)
10. [Testing and verification commands](#testing-and-verification-commands)
11. [External services](#external-services)
12. [Troubleshooting](#troubleshooting)
13. [Project structure](#project-structure)
14. [Security notes](#security-notes)
15. [Repository links](#repository-links)

## Recommended evaluator route

The easiest way to evaluate TaskGrid is to install the latest preview APK from Expo EAS and use the hosted backend. This route does not require Android Studio, Java, Maven, PostgreSQL, Docker, or Metro.

Latest Android APK build: [Download TaskGrid from Expo EAS](https://expo.dev/accounts/awwals-team/projects/taskgrid-mobile/builds/908e2d55-65c4-4672-b60d-ef97c5599bb9)

The live backend base URL is:

```text
https://api--taskgrid-server--glqzmhjlzbpt.code.run/api/v1
```

Check that the server is available before opening the application:

```text
https://api--taskgrid-server--glqzmhjlzbpt.code.run/api/v1/actuator/health
```

A healthy response should contain:

```json
{
  "status": "UP"
}
```

If the service has been idle, its hosting provider may need a short time to start it. Open the health URL, wait for an `UP` response, and then open TaskGrid again.

Use this order for a straightforward evaluation:

1. Open the latest Expo EAS build link above and download the TaskGrid APK.
2. Install the APK on an Android phone.
3. Allow notifications, camera, microphone, photos, and location when the relevant feature requests them.
4. Confirm that the live health URL reports `UP`.
5. Open TaskGrid directly from the phone's application list.
6. Register a client or worker account, or use prepared evaluator accounts when available.
7. Use separate client and worker accounts to test the complete task lifecycle.

> The preview APK is independent of Expo Go and does not need a computer after installation. It contains the live API address used at build time.

## System components

| Component | Technology | Default local address |
| --- | --- | --- |
| Mobile application | Expo, React Native, TypeScript | Metro on `http://localhost:8081` |
| Backend API | Java 17, Spring Boot, Maven | `http://localhost:8080/api/v1` |
| Database | PostgreSQL with PostGIS | `localhost:5434` |
| Cache and messaging support | Redis | `localhost:6379` |
| Local email inbox | Mailpit | `http://localhost:8025` |
| Administrator dashboard | React, Vite, TypeScript | `http://localhost:5173` |

## Main features

- Client and worker registration, email verification, login, password reset, and token refresh.
- Role-specific onboarding and first-login feature guidance.
- Dojah identity verification for clients and workers.
- Worker skills, service radius, profile image, ratings, and reviews.
- Task creation with location, category, budget, urgency, and optional images.
- Voice-to-Task transcription and AI-assisted field extraction.
- Unsafe task-content checks and administrator review flags.
- Nearby task discovery using PostGIS, MapLibre, and OpenStreetMap.
- Worker applications with price, distance, estimated arrival time, and match score.
- Paystack checkout, held funds, wallet ledger, payout account, and withdrawals.
- Task-linked real-time chat using WebSockets.
- Journey sharing, arrival checks, maps, and lifecycle notifications.
- Completion evidence, client review deadline, automatic release, and reviews.
- Disputes with evidence, frozen funds, and administrator resolution.
- Emergency SOS with task and location context.
- Role-aware AI help assistant.
- Administrator oversight of users, skills, tasks, KYC, payments, disputes, reviews, alerts, and flagged content.

## Prerequisites

Only install the tools needed for the route you intend to use.

### For the latest APK only

- An Android phone.
- Internet access.
- Permission to install an APK from the browser or file manager used to download it.

### For running the mobile source

- Windows 10 or Windows 11 is recommended for the commands in this guide.
- Git.
- Node.js 20 LTS or later.
- npm, which is included with Node.js.
- Android Studio with the Android SDK and platform tools.
- Android SDK Platform 36.
- A physical Android phone with Developer options and USB debugging enabled, or an Android emulator.
- Java 17 for native Android builds.

Check the installations in PowerShell:

```powershell
git --version
node --version
npm --version
java -version
adb version
```

### Additional tools for the local backend

- Docker Desktop with Docker Compose.
- Java Development Kit 17.
- Free local ports `5434`, `6379`, `8025`, `8080`, and `8081`.

Check them with:

```powershell
docker --version
docker compose version
java -version
```

## Option 1: install and test the latest APK

This is the recommended route for a project demonstration or academic evaluation.

### Step 1: obtain the APK

Open the [latest TaskGrid Expo EAS build](https://expo.dev/accounts/awwals-team/projects/taskgrid-mobile/builds/908e2d55-65c4-4672-b60d-ef97c5599bb9) and select the option to download the Android APK.

### Step 2: install it

1. Open the downloaded `.apk` file on the Android phone.
2. If Android blocks the installation, select **Settings** when prompted.
3. Permit the current browser or file manager to install unknown applications.
4. Return to the installer and select **Install**.
5. Open TaskGrid from the phone's application list.

### Step 3: check the backend

Open this address in a browser:

```text
https://api--taskgrid-server--glqzmhjlzbpt.code.run/api/v1/actuator/health
```

Wait until it reports `UP`. The APK can then call the hosted TaskGrid backend.

### Step 4: test the application

For the most complete demonstration, use two accounts and preferably two phones:

1. Register or sign in as a client.
2. Register or sign in as a worker.
3. Complete the required email and identity checks.
4. From the client account, create a task.
5. From the worker account, locate and apply for the task.
6. From the client account, inspect and accept the application.
7. Continue through payment, chat, journey, arrival, completion evidence, approval, review, wallet, or dispute actions as required.

Some provider dashboards run in sandbox mode. The project owner should supply any prepared test identity, Paystack test card, and evaluator account details separately instead of placing them in this public README.

## Option 2: run the mobile source with the live backend

Use this route when inspecting or changing the mobile code while still relying on the deployed backend and database.

### Step 1: clone and enter the repository

```powershell
git clone https://github.com/AwwalMudashir/TaskGrid_Mobile.git
cd TaskGrid_Mobile
```

If it is already cloned, open PowerShell in the folder containing `package.json`, `app.json`, and `eas.json`.

### Step 2: install the exact dependencies

```powershell
npm.cmd ci
```

`npm ci` uses `package-lock.json` and runs the project's required post-install Dojah diagnostics patch.

### Step 3: create the local Expo environment file

```powershell
Copy-Item .env.example .env.local
```

Open `.env.local` and set:

```properties
EXPO_PUBLIC_API_URL=https://api--taskgrid-server--glqzmhjlzbpt.code.run/api/v1
```

The value must include `/api/v1`. Restart Metro whenever it changes.

### Step 4: prepare a physical Android phone

1. On the phone, open **Settings > About phone > Software information**.
2. Tap **Build number** seven times to enable Developer options.
3. Open **Settings > Developer options**.
4. Enable **USB debugging**.
5. Connect the phone with a data-capable USB cable.
6. Accept the USB-debugging authorization message on the phone.

Confirm the connection:

```powershell
adb devices
```

The device should appear with the word `device`, not `unauthorized`.

### Step 5: install the native development build once

TaskGrid uses native packages for Dojah KYC, maps, location, notifications, camera access, and speech recognition. Therefore, the complete application cannot run inside Expo Go.

Install the native development version:

```powershell
npx expo run:android --device
```

Select the connected phone if prompted. The first Android build can take several minutes because Gradle downloads and compiles native dependencies.

### Step 6: start later development sessions

After the development app has been installed once, use:

```powershell
npm.cmd run start:device
```

The helper script:

- confirms that an authorized Android device is connected;
- forwards phone port `8081` to Metro;
- forwards phone port `8080` to a local backend when one is used;
- checks for a stale process on port `8081`; and
- starts Expo in development-client mode.

Open the installed **TaskGrid** application, not Expo Go. Keep the terminal running while using the development build.

### Step 7: stop the session

Press `Ctrl+C` in the Metro terminal. The installed application can remain on the phone for the next session.

## Option 3: run the complete system locally

This route runs PostgreSQL/PostGIS, Redis, Mailpit, Spring Boot, and the React Native app on the evaluator's computer. Features that depend on Dojah, Paystack, Cloudinary, Groq, Brevo, Infobip, Expo Push, or Firebase also require valid provider credentials.

The submitted SWE6010 project folder includes two sanitised database scripts:

```text
SWE6010/
`-- db/
    |-- 01-enable-postgis.sql
    `-- 02-seed-reference-data.sql
```

They contain only the PostGIS prerequisite, the default skills, their starting prices, and the Lagos pilot GeoZone. They do not contain hosted users, passwords, tokens, KYC records, tasks, messages, payments, images, or other private records.

If the live backend is being used, skip these database-loading instructions. Its database is already configured.

### Part A: clone the backend

```powershell
git clone https://github.com/AwwalMudashir/TaskGrid-Backend.git
cd TaskGrid-Backend\TaskGrid_Backend
```

If the clone contains `pom.xml` directly in its root, remain there. Run the next commands from the folder containing `pom.xml`, `mvnw.cmd`, and `docker-compose.yml`.

### Part B: create the backend environment file

```powershell
Copy-Item .env.example .env
```

Open `.env` and make sure these local values are present. Replace the sample password and JWT value.

```properties
PORT=8080

DB_PASSWORD=choose-a-local-database-password
DATABASE_URL=jdbc:postgresql://localhost:5434/taskgrid
DATABASE_USERNAME=taskgrid
DATABASE_PASSWORD=choose-a-local-database-password

JWT_SECRET=replace-this-with-a-long-random-development-secret-of-at-least-64-characters
JWT_ACCESS_TOKEN_MINUTES=15
JWT_REFRESH_TOKEN_DAYS=30

FRONTEND_URL=http://localhost:8081
MOBILE_DEEP_LINK_BASE=taskgridmobile:///
PUBLIC_API_URL=http://localhost:8080/api/v1
ADMIN_DASHBOARD_URL=http://localhost:5173
CORS_ALLOWED_ORIGINS=http://localhost:8081,http://localhost:19006,http://localhost:5173

EMAIL_PROVIDER=smtp
MAIL_HOST=localhost
MAIL_PORT=1025
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_SMTP_AUTH=false
MAIL_STARTTLS=false
MAIL_HEALTH_ENABLED=false
MAIL_FROM=no-reply@taskgrid.local
MAIL_FROM_NAME=TaskGrid
SUPPORT_EMAIL=support@taskgrid.local

PUSH_NOTIFICATIONS_ENABLED=false
INFOBIP_SMS_ENABLED=false
RECOMMENDATIONS_AI_ENABLED=false
TASK_ASSISTANT_AI_ENABLED=false
HELP_ASSISTANT_AI_ENABLED=false
EVIDENCE_COMPARISON_AI_ENABLED=false
IS_PAYSTACK_BUSINESS=false
PAYMENTS_AUTO_RELEASE_ENABLED=false
```

`DB_PASSWORD` configures the Docker PostgreSQL container. `DATABASE_PASSWORD` is used by Spring Boot. They must be identical.

The remaining variables in `.env.example` can be filled when testing their integrations. Never invent provider keys or commit the completed `.env` file.

### Part C: start PostgreSQL, Redis, and Mailpit

Start Docker Desktop and wait until its engine is running. Then execute:

```powershell
docker compose up -d
```

Confirm the services:

```powershell
docker compose ps
```

Expected services:

- `postgres` on computer port `5434`;
- `redis` on port `6379`;
- `mailpit` SMTP on port `1025` and browser inbox on port `8025`.

If PostgreSQL was previously created with another password and authentication fails, restore the original password or remove only the development volume and recreate it. Removing a volume permanently deletes that local database, so do not do this when it contains required data.

### Part D: enable PostGIS in the local database

This step must be completed before Spring Boot starts for the first time. In PowerShell, set the path to the `db` folder included in the submitted SWE6010 project folder:

```powershell
$taskGridSeedDir = "C:\path\to\SWE6010\db"
```

Remain in the backend folder containing `docker-compose.yml`, then run:

```powershell
Get-Content -Raw (Join-Path $taskGridSeedDir "01-enable-postgis.sql") |
    docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U taskgrid -d taskgrid
```

The command should display the installed PostGIS version and finish without an SQL error. The script is idempotent, so running it again does not duplicate anything.

### Part E: run backend tests

On Windows:

```powershell
.\mvnw.cmd test
```

On macOS or Linux:

```bash
chmod +x mvnw
./mvnw test
```

### Part F: start Spring Boot and create the tables

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

On macOS or Linux:

```bash
./mvnw spring-boot:run
```

Wait for output similar to:

```text
Tomcat started on port 8080
Started TaskGridBackendApplication
```

Useful local addresses:

| Purpose | Address |
| --- | --- |
| API base | `http://localhost:8080/api/v1` |
| Health check | `http://localhost:8080/api/v1/actuator/health` |
| Swagger UI | `http://localhost:8080/api/v1/swagger-ui/index.html` |
| Mailpit inbox | `http://localhost:8025` |

Mailpit captures local verification and password-reset emails. It does not send them to an external inbox.

### Part G: load safe reference data

Keep Spring Boot running. Open another PowerShell terminal in the backend folder containing `docker-compose.yml`, set the submitted database-script location, and run the reference-data script:

```powershell
$taskGridSeedDir = "C:\path\to\SWE6010\db"

Get-Content -Raw (Join-Path $taskGridSeedDir "02-seed-reference-data.sql") |
    docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U taskgrid -d taskgrid
```

On a fresh database, the verification output should show:

- 12 active skills; and
- an active `LAGOS_METRO_PILOT` zone with a valid boundary.

The backend also has a startup seeder for these 12 default skills. Therefore, the skills may already exist by the time this command runs. The SQL uses conflict-safe inserts and does not overwrite skills that an administrator has edited.

The reference-data script is safe to run again. It does not create demonstration users or copy information from the hosted database. Register local client and worker accounts normally. Local email-verification messages appear in Mailpit at `http://localhost:8025`.

### Part H: connect the mobile app to the local backend

Open a second PowerShell terminal in the mobile repository:

```powershell
npm.cmd ci
Copy-Item .env.example .env.local
```

For an Android phone connected by USB, use:

```properties
EXPO_PUBLIC_API_URL=http://127.0.0.1:8080/api/v1
```

Then run:

```powershell
adb devices
npm.cmd run start:device
```

The helper creates this forwarding route:

```text
Phone 127.0.0.1:8080 -> computer 127.0.0.1:8080
```

If TaskGrid has not been installed as a development build, first use:

```powershell
npx expo run:android --device
```

For the standard Android Studio emulator, use:

```properties
EXPO_PUBLIC_API_URL=http://10.0.2.2:8080/api/v1
```

Then run:

```powershell
npx expo run:android
```

For a phone on the same Wi-Fi instead of USB:

1. Run `ipconfig` on Windows.
2. Find the computer's active Wi-Fi IPv4 address, such as `192.168.1.25`.
3. Set `EXPO_PUBLIC_API_URL=http://192.168.1.25:8080/api/v1`.
4. Allow Java and port `8080` through Windows Firewall if prompted.
5. Ensure the phone and computer use the same network.

### Part I: stop the local system safely

1. Press `Ctrl+C` in the Metro terminal.
2. Press `Ctrl+C` in the Spring Boot terminal.
3. Stop supporting containers without deleting data:

```powershell
docker compose down
```

Do not add `-v` unless the local PostgreSQL data is intentionally being erased.

## Run the administrator dashboard

The administrator dashboard is optional for ordinary client and worker testing.

### Step 1: clone and install it

```powershell
git clone https://github.com/AwwalMudashir/TaskGrid-Admin.git
cd TaskGrid-Admin
npm.cmd ci
```

### Step 2: create its environment file

```powershell
Copy-Item .env.example .env.local
```

To use the hosted backend:

```properties
VITE_API_URL=https://api--taskgrid-server--glqzmhjlzbpt.code.run/api/v1
VITE_DOJAH_DASHBOARD_URL=https://app.dojah.io/dashboard
```

To use the local backend:

```properties
VITE_API_URL=http://localhost:8080/api/v1
VITE_DOJAH_DASHBOARD_URL=https://app.dojah.io/dashboard
```

### Step 3: start Vite

```powershell
npm.cmd run dev
```

Open `http://localhost:5173`.

An administrator account is required. Request evaluator administrator credentials from the project owner. Do not publish an administrator password here.

## Build a new Android APK

### Cloud preview APK with Expo EAS

Sign in to the Expo account with project access:

```powershell
npx eas-cli@latest login
```

Create the preview APK:

```powershell
npx eas-cli@latest build --platform android --profile preview --clear-cache
```

The `preview` profile produces an installable APK and embeds the hosted API URL defined in `eas.json`. When complete, the terminal and Expo build page provide a download link.

The Expo free plan has a monthly build allowance. If it is exhausted, wait for the stated reset date or use the local development-build command.

### Local debug build for a connected phone

```powershell
npx expo run:android --device
```

This installs a debug development client. It requires Metro during later sessions and is not the same as a standalone preview APK.

## Testing and verification commands

### Mobile type checking

```powershell
npm.cmd run typecheck
```

### Backend automated tests

Run from the backend folder containing `pom.xml`:

```powershell
.\mvnw.cmd test
```

### Administrator dashboard checks

```powershell
npm.cmd run typecheck
npm.cmd run build
```

### Suggested manual smoke test

You can confirm the following:

- The selected health endpoint reports `UP`.
- A user can register, receive verification email, and sign in.
- Skills load during worker registration.
- A client can create a task.
- The task appears in the worker's nearby list or map.
- The worker can apply and the client can inspect the application.
- Chat messages are delivered and read state updates.
- The accepted worker can start the journey and report arrival.
- Completion images can be submitted and reviewed.
- Wallet and transaction records reflect the completed flow.
- The administrator dashboard can view the relevant records.

## External services

The hosted backend is configured for the integrations needed by the demonstration. A new local backend requires the relevant credentials before these features work fully.

| Service | Purpose | Without local credentials |
| --- | --- | --- |
| Dojah | BVN/NIN, face, and liveness verification | KYC cannot complete |
| Paystack | Checkout, payment verification, recipients, and transfers | Sandbox payment calls cannot complete |
| Cloudinary | Profile, task, completion, and dispute images | Media upload fails |
| Groq | AI reranking, task extraction, chatbot, and advisory image comparison | Deterministic fallbacks remain where implemented |
| Brevo | Hosted transactional email | Use local Mailpit through SMTP |
| Infobip | Emergency SMS delivery | SMS stays disabled when `INFOBIP_SMS_ENABLED=false` |
| Expo Push and Firebase | Android push notifications | In-app flows remain, but remote push may be unavailable |
| MapLibre and OpenStreetMap | Maps and map tiles | Internet is required for public tiles |

Local webhooks from Dojah, Paystack, and Infobip cannot call `localhost` directly. Testing them locally requires a public HTTPS tunnel and corresponding provider-dashboard changes. Use the hosted backend for ordinary evaluation to avoid changing webhook addresses.

## Troubleshooting

### The application says it cannot connect

1. Open the selected backend health URL and confirm `UP`.
2. Ensure `EXPO_PUBLIC_API_URL` ends with `/api/v1`.
3. If using USB and a local backend, run:

```powershell
adb reverse tcp:8080 tcp:8080
adb reverse tcp:8081 tcp:8081
```

4. Confirm Spring Boot is on port `8080`.
5. Restart Metro after changing `.env.local`:

```powershell
npx expo start --dev-client --clear
```

### The development app remains on its splash screen

- Confirm Metro is running.
- Open the installed TaskGrid development app, not Expo Go.
- Confirm the USB cable supports data.
- Run `adb devices` and accept authorization on the phone.
- Restart with `npm.cmd run start:device`.

### Port 8081 is already occupied

Find the process:

```powershell
Get-NetTCPConnection -LocalPort 8081 -ErrorAction SilentlyContinue |
    Select-Object LocalAddress, LocalPort, State, OwningProcess
```

Inspect it:

```powershell
Get-Process -Id <PROCESS_ID>
```

If it is a stale Metro or Node process, stop only that process:

```powershell
Stop-Process -Id <PROCESS_ID>
```

Then run `npm.cmd run start:device` again.

### `adb devices` shows `unauthorized`

1. Disconnect the cable.
2. Revoke USB debugging authorizations on the phone.
3. Reconnect it.
4. Select **Allow** on the phone.
5. Run `adb devices` again.

### Gradle builds are slow

The first native build downloads Android and native-library dependencies. Keep a stable connection and sufficient free disk space. Later builds normally reuse Gradle caches.

Avoid very long or cloud-synchronised build paths. A short folder such as `C:\TaskGrid_Mobile` is safer than a deeply nested OneDrive folder.

### PostgreSQL cannot bind to port 5434

```powershell
Get-NetTCPConnection -LocalPort 5434 -ErrorAction SilentlyContinue |
    Select-Object LocalAddress, LocalPort, State, OwningProcess
```

Stop the conflicting local database or container, or change both the Docker port mapping and `DATABASE_URL` to the same free port.

### Login works against one backend but not another

The local and hosted databases contain different account records. An account created against the live API does not automatically exist in a new local database. Register locally or deliberately reconnect to the hosted API.

### Verification or password-reset email is missing locally

Open Mailpit at `http://localhost:8025`. Local email is captured there instead of being delivered to Gmail or another external inbox.

### A native feature works in the APK but not Expo Go

This is expected. TaskGrid depends on native modules that Expo Go does not include. Use `npx expo run:android --device`, an EAS development build, or the preview APK.

## Project structure

```text
TaskGrid_Mobile/
|-- app/                      Expo Router screens and navigation
|-- src/
|   |-- components/           Reusable interface components
|   |-- features/             Feature-specific screens and logic
|   |-- services/             API, authentication, notifications, and sockets
|   |-- theme/                Shared colours, spacing, and typography
|   `-- types/                Shared TypeScript types
|-- assets/                   Images, icons, fonts, and branding
|-- scripts/                  Device-start and dependency patch scripts
|-- android/                  Generated native Android project when present
|-- app.json                  Expo and native plugin configuration
|-- eas.json                  EAS development and preview build profiles
|-- package.json              Dependencies and npm scripts
`-- .env.example              Example mobile API configuration
```

## Security notes

- Never commit `.env`, `.env.local`, API keys, database passwords, private Firebase service-account files, or signing keystores.
- Paystack, Groq, Dojah, Cloudinary, Brevo, and Infobip secrets belong only on the backend.
- The mobile application should receive only public configuration and API responses.
- Use sandbox provider credentials for academic demonstrations.
- Replace shared demonstration credentials before any real deployment.
- Do not delete Docker volumes or production records without an intentional backup and deletion plan.

## GitHub Repository links

- Mobile application: https://github.com/AwwalMudashir/TaskGrid_Mobile
- Backend API: https://github.com/AwwalMudashir/TaskGrid-Backend
- Administrator dashboard: https://github.com/AwwalMudashir/TaskGrid-Admin
