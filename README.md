# Currency Exchange - Overview

### Project repositories

* **Backend & Tiny Terminal Client:** <https://github.com/ahmadyardimli/nbp-currency-exchange-backend>
* **Android App:** <https://github.com/ahmadyardimli/nbp-currency-exchange-android>

A simple, end-to-end currency exchange system:

* **Backend:** Java 17 SOAP (JAX-WS) service with MySQL for users & transactions. Exchange rates are fetched live from the National Bank of Poland (NBP) — no currency tables are stored.
* **Clients:**

  * **Android app (Java):** login/register/profile, live conversion, perform exchange, transaction history.
  * **Tiny terminal client:** a console menu for quick testing.
  
---

## Architecture at a glance

```
Android App (OkHttp SOAP)         Terminal Client (JAX-WS stub)
            \                               /
             \                             /
              --> SOAP Service (JAX-WS, Java 17) ----> MySQL (users, transactions)
                                |
                                +--> NBP API (live FX rates)
```

* **Persistence:** only `users` and `transactions`. No currency/rate tables; all rates come live from NBP.
* **Security:** passwords hashed with BCrypt; DB credentials are read from env/system properties via placeholders (see `database.properties`).

---

## Repository layout

```
/backend
  ├─ src/main/java
  │   ├─ com.ahmadyardimli.exchange.App               # SOAP server entrypoint
  │   ├─ com.ahmadyardimli.exchange.client.ClientApp  # Tiny terminal client
  │   ├─ ... dao, models, services, utils, NBP client
  ├─ src/main/resources/database.properties           # Uses ${...} placeholders
  └─ pom.xml

/android
  ├─ app/src/main/java/com/ahmadyardimli.currencyexchangemobileapp
  │   ├─ MainActivity + activities/ (Login, Register, Profile, Transactions)
  │   ├─ network/SoapClient.java (OkHttp SOAP)
  │   └─ tasks/* (Async tasks)
  ├─ app/src/main/res/* (layouts, menu, colors, themes)
  └─ app/build.gradle, settings.gradle, etc.
```

---

## Data model (MySQL)

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL UNIQUE,
  password_hash VARCHAR(100) NOT NULL,
  email VARCHAR(120) UNIQUE,
  first_name VARCHAR(80),
  last_name VARCHAR(80),
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

CREATE TABLE transactions (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  from_currency CHAR(3) NOT NULL,
  to_currency   CHAR(3) NOT NULL,
  amount        DECIMAL(18,4) NOT NULL,
  exchange_rate DECIMAL(18,8) NOT NULL,
  result_amount DECIMAL(18,4) NOT NULL,
  transaction_date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_tx_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
) ENGINE=InnoDB;

CREATE INDEX idx_tx_user_date ON transactions(user_id, transaction_date);
```

> You can host MySQL however you like. The author used an EC2 host and an SSH tunnel from MySQL Workbench for local access — but local MySQL works fine too.

---

## Backend (SOAP) — local setup

### 1) Prereqs

* Java 17
* Maven 3.8+
* MySQL 8.x (local, Docker, remote, or via SSH tunnel)
* Internet access (NBP API)

### 2) Create DB & user

Run the schema above (adjust user/password as you wish).

### 3) Configure DB credentials (no secrets in code)

`src/main/resources/database.properties`:

```properties
db.url=${DB_EXC_URL}
db.user=${DB_EXC_USER}
db.pass=${DB_EXC_PASSWORD}
server.port=8080
server.address=0.0.0.0
```

Provide values via **environment variables** or **JVM system props**:

* **Env vars (recommended):**

  ```
  export DB_EXC_URL="jdbc:mysql://<HOST>:<PORT>/<DB_NAME>?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true"
  export DB_EXC_USER="<DB_USERNAME>"
  export DB_EXC_PASSWORD="<DB_PASSWORD>"
  ```
* **or** JVM flags:

  ```
  -Ddb.url=jdbc:mysql://<HOST>:<PORT>/<DB_NAME>?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
  -Ddb.user=<DB_USERNAME>
  -Ddb.pass=<DB_PASSWORD>
  ```

> The backend’s `DatabaseConnection` resolves `${...}` placeholders from env/system properties, then falls back to system props `db.url|db.user|db.pass` if provided.

### 4) Build & run the server

```bash
cd backend
mvn clean package
mvn exec:java -Dexec.mainClass="com.ahmadyardimli.exchange.App"
```

You should see:

```
Currency Exchange Web Service is running at: http://<BIND_ADDR>:8080/CurrencyExchangeService
WSDL URL: http://<BIND_ADDR>:8080/CurrencyExchangeService?wsdl
Press Enter to stop the service...
```

* Default bind address is `0.0.0.0` and port `8080` (configurable).
* Endpoints are SOAP (document/literal) generated from `IWebService`.

### 5) What the service exposes

Users

* `registerUser(username, password, email, firstName, lastName): boolean`
* `authenticateUser(username, password): boolean`
* `getUserProfile(username): User`
* `updateUserProfile(User): boolean`

Rates (live from NBP; PLN handled specially as 1.0)

* `getAllCurrencies(): List<Currency>`
* `getCurrency(code): Currency`
* `getCurrentRate(currencyCode): ExchangeRate`
* `getAllCurrentRates(): List<ExchangeRate>`
* `getRateHistory(code, startDate, endDate): List<ExchangeRate>`

Exchange & Transactions

* `calculateExchange(from, to, amount): double`
* `performExchange(userId, from, to, amount): Transaction` (persists)
* `getUserTransactions(userId): List<Transaction>`
* `getTransaction(id): Transaction`
* `getUserTotalVolume(userId): double`
* `checkServiceStatus(): boolean`

---

## Tiny terminal client — run

The console client is bundled in the backend project.

* If you want to run it from IDE, set a separate run configuration with the **main class**:

  * `com.ahmadyardimli.exchange.client.ClientApp`
* Or run via Maven exec (after server is up):

  ```bash
  mvn -q -Dexec.mainClass="com.ahmadyardimli.exchange.client.ClientApp" exec:java
  ```

> Always start the **backend first**, then the client. The client connects to the SOAP WSDL, shows a simple menu (register/login, view rates, calculate, etc.).

---

## Android app — local setup

### 1) Prereqs

* Android Studio (AGP 8.6), Java 17 toolchain
* Android SDK 35, minSdk 24
* Device/emulator with internet permission

### 2) Point the app to your backend

Edit `SoapClient.java` and set the service URL:

```java
// SoapClient.java
private static final String URL = "<SOAP_BASE_URL>/CurrencyExchangeService";
// Example for Android emulator talking to backend on your dev machine:
 // http://10.0.2.2:8080/CurrencyExchangeService
// Example for real device on same Wi-Fi:
 // http://<your-computer-LAN-IP>:8080/CurrencyExchangeService
```

Networking notes:

* **Android Emulator → host machine** use `http://10.0.2.2:<port>/...`
* **Physical device → host machine** use your computer’s **LAN IP** (ensure same network and firewall open).
* The app allows cleartext for local development (`android:usesCleartextTraffic="true"` in the Manifest). For production, prefer HTTPS and remove that.

### 3) Build & run

Open `/android` in Android Studio, sync Gradle, and Run.

Features:

* **Auth** — register & login (BCrypt on server).
* **Profile** — load/update username, email, names, optional password change.
* **Exchange** — pick currencies (live list), calculate, perform, save transaction.
* **Transactions** — see your history.
* **UI** — Material 3, Drawer navigation, light theme by default.

---

## Environment & configuration summary

| Component | What you set                                   | How                                                              |
| --------- | ---------------------------------------------- | ---------------------------------------------------------------- |
| MySQL     | DB name, user, password                        | Create locally or remote; can use SSH tunnel if wanted           |
| Backend   | `DB_EXC_URL`, `DB_EXC_USER`, `DB_EXC_PASSWORD` | Env vars (preferred) or `-Ddb.url/db.user/db.pass`               |
| Android   | SOAP base URL                                  | Edit constant in `SoapClient.java` (use `10.0.2.2` for emulator) |

**Placeholders you’ll replace:**

* `<HOST>`, `<PORT>`, `<DB_NAME>`, `<DB_USERNAME>`, `<DB_PASSWORD>`
* `<SOAP_BASE_URL>` (e.g., `http://10.0.2.2:8080` or `http://<LAN-IP>:8080`)

---

## Troubleshooting

* **Client can’t connect:** verify backend is running and reachable from the device/emulator. Try hitting `<SOAP_BASE_URL>/CurrencyExchangeService?wsdl` in a browser *on the same device*.
* **Emulator “localhost” issue:** always use `10.0.2.2` (emulator’s alias to your host).
* **DB auth errors:** recheck env vars or system props; the backend logs resolved values (it won’t print your password).
* **NBP calls failing:** ensure internet and NBP API availability; PLN is handled locally as 1.0 to keep calculations resilient.

---

## Notes on security & production hardening

* Use **HTTPS** for the SOAP endpoint (disable cleartext in Android).
* Store secrets in a proper secret manager or IDE run-configs, not in source.
* Limit DB privileges to the app database only.
* Consider rate limiting and input validation on service methods.

---

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
