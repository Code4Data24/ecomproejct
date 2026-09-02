
# MeshLedger — Offline Payment Relay System

<p align="center">
  <b>A Spring Boot project exploring offline payment delivery through encrypted device-to-device mesh networking.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk" />
  <img src="https://img.shields.io/badge/Spring%20Boot-3.3-brightgreen?logo=springboot" />
  <img src="https://img.shields.io/badge/Security-RSA%20%2B%20AES--GCM-blue" />
  <img src="https://img.shields.io/badge/Database-H2-lightgrey" />
  <img src="https://img.shields.io/badge/Build-Maven-red?logo=apachemaven" />
</p>

---

## Overview

**MeshLedger** is a Spring Boot-based prototype that demonstrates how payment instructions can be transferred between devices without requiring a continuous internet connection.

The system uses a simulated device-to-device mesh network to relay encrypted payment packets. When a device with internet connectivity becomes available, it acts as a bridge and forwards stored packets to the backend for validation and settlement.

The project combines backend payment processing, hybrid encryption, duplicate detection, transactional settlement, and a software-based mesh simulator into a single runnable application.

**The main objective:** Demonstrate secure payment-packet delivery and exactly-once settlement behaviour in an unreliable network environment.

---

## Dashboard Preview

<p align="center">
  <img src="docs/dashboard.png" alt="MeshLedger Dashboard" width="100%">
</p>

---

## Key Features

- **Offline Packet Relay:** Simulates payment delivery across multiple virtual devices without direct server connectivity.
- **Hybrid Encryption:** Uses RSA-OAEP and AES-256-GCM to protect payment instructions.
- **Tamper Detection:** Authenticated encryption prevents modified payloads from being processed.
- **Idempotent Ingestion:** SHA-256-based packet identification prevents duplicate settlement.
- **Concurrent Request Handling:** Uses atomic operations to handle simultaneous packet deliveries.
- **Replay Protection:** Validates payment timestamps and unique nonces.
- **Transactional Settlement:** Performs sender debit, receiver credit, and ledger insertion within a database transaction.
- **Interactive Dashboard:** Provides a visual interface to execute and monitor the complete demo workflow.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 21 | Backend development |
| Spring Boot 3.3 | Application framework |
| Spring Data JPA | Database persistence |
| H2 Database | In-memory database |
| RSA-OAEP | AES key encryption |
| AES-256-GCM | Payload encryption and integrity |
| SHA-256 | Packet fingerprinting |
| ConcurrentHashMap | Atomic idempotency checks |
| Maven | Build and dependency management |
| HTML, CSS, JavaScript | Dashboard interface |
| JUnit | Automated testing |

---

## Architecture

The application follows a layered architecture, separating packet creation, mesh simulation, cryptographic operations, bridge ingestion, and settlement.

```text
                  SENDER DEVICE
                       |
                       v
               Payment Instruction
                       |
                       v
                 Hybrid Encryption
                  RSA + AES-GCM
                       |
                       v
                   Mesh Packet
                       |
                       v
              Virtual Device Network
                       |
                 Gossip Protocol
                       |
                       v
                 Bridge Device
                 (Internet Access)
                       |
                       v
               Backend Ingestion API
                       |
                       v
                 SHA-256 Hash
                       |
                       v
                Idempotency Check
                       |
                       v
                    Decrypt
                       |
                       v
              Freshness Validation
                       |
                       v
                  Settlement
                       |
                +------+------+
                |             |
                v             v
          Account Update   Transaction
                             Ledger
```

### Packet Processing Pipeline

Every packet received by the bridge endpoint passes through the following stages:

1. Calculate the SHA-256 hash of the ciphertext.
2. Attempt to claim the packet hash in the idempotency cache.
3. Reject packets that have already been claimed.
4. Decrypt the payload using the server's private key.
5. Validate the payment timestamp.
6. Execute the settlement transaction.
7. Record the transaction in the ledger.

---

## Demo Workflow

The dashboard provides four primary operations to demonstrate the complete flow.

### 1. Create a Payment

Select the sender, receiver, amount, and PIN, then submit the payment.

The backend generates a payment instruction, assigns a unique nonce and timestamp, encrypts the payload, and injects the resulting mesh packet into the sender's virtual device.

### 2. Run Mesh Gossip

Execute gossip rounds to simulate packet propagation between virtual devices.

Each device broadcasts the packets it holds to other devices in the simulated network. TTL is reduced during forwarding to limit packet propagation.

### 3. Flush Bridge Packets

The bridge device simulates regaining internet connectivity and uploads its stored packets to the backend.

The ingestion service validates each packet before allowing it to reach the settlement layer.

### 4. Verify Settlement

Once a packet is successfully processed:

- The sender's balance is debited.
- The receiver's balance is credited.
- A transaction record is created.
- The dashboard displays the updated account balances and transaction history.

The same packet can also be submitted multiple times to demonstrate duplicate detection.

---

## Core Engineering Concepts

### 1. Hybrid Encryption

MeshLedger uses RSA-OAEP together with AES-256-GCM to encrypt payment instructions.

Instead of encrypting the complete JSON payload with RSA, the implementation generates a fresh AES key for each packet.

**Encryption flow:**

1. Generate a random AES-256 key.
2. Generate a fresh initialization vector.
3. Encrypt the payment payload using AES-GCM.
4. Encrypt the AES key using the server's RSA public key.
5. Combine the encrypted AES key, IV, and encrypted payload.

Only the server holding the corresponding private key can recover the AES key and decrypt the instruction.

AES-GCM additionally provides authenticated encryption, allowing the backend to reject modified ciphertext.

### 2. Idempotent Payment Processing

A payment packet may reach the backend through multiple bridge devices.

Without duplicate protection, multiple deliveries could cause the same payment to be settled more than once.

MeshLedger uses the SHA-256 hash of the encrypted payload as its idempotency key.

The current implementation uses Java's `ConcurrentHashMap.putIfAbsent()`:

```java
Instant previous = seen.putIfAbsent(packetHash, now);

return previous == null;
```

This operation is atomic, meaning only one concurrent request can successfully claim a particular packet hash.

Other requests containing the same ciphertext are rejected as duplicates.

The database also maintains a unique constraint on the transaction packet hash as an additional safeguard.

### 3. Replay Protection

Each encrypted payment instruction contains:

- A unique nonce.
- A creation timestamp.
- Sender and receiver details.
- Payment amount.

The backend checks whether the payment timestamp falls within the configured 24-hour validity window.

The nonce distinguishes independently generated payment instructions, while the ciphertext hash helps identify repeated delivery of an existing instruction.

### 4. Transactional Settlement

The settlement service uses Spring's `@Transactional` mechanism to group the debit, credit, and transaction-ledger operations.

The `Account` entity also uses JPA optimistic locking through `@Version` to help detect concurrent account modifications.

---

## Project Structure

```text
MeshLedger/
│
├── docs/
│   └── dashboard.png
│
├── src/
│   │
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── demo/
│   │   │           └── upimesh/
│   │   │               │
│   │   │               ├── config/
│   │   │               ├── controller/
│   │   │               ├── crypto/
│   │   │               ├── model/
│   │   │               └── service/
│   │   │
│   │   └── resources/
│   │       └── templates/
│   │
│   └── test/
│       └── java/
│           └── com/
│               └── demo/
│                   └── upimesh/
│
├── target/                  # Generated build output
│   ├── classes/
│   └── test-classes/
│
├── pom.xml
└── README.md
```

### Package Responsibilities

| Package | Responsibility |
|---|---|
| `config` | Application configuration and scheduled tasks |
| `controller` | REST endpoints and dashboard routing |
| `crypto` | Key generation, encryption, and decryption |
| `model` | Entities, repositories, and packet structures |
| `service` | Payment workflow, mesh simulation, ingestion, and settlement |

> **Note:** The `target/` directory is generated automatically by Maven during compilation and testing. It does not need to be maintained manually or committed to Git.

---

## Getting Started

### Prerequisites

Make sure the following are installed on your system:

- **Java 21 or newer (JDK)**
- **Apache Maven 3.8+**
- Git (optional, for cloning the repository)

Verify the installations:

```bash
java -version
mvn -version
```

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd MeshLedger
```

### 2. Build the Project

Download dependencies and compile the application:

```bash
mvn clean install
```

### 3. Start the Application

Run the Spring Boot application:

```bash
mvn spring-boot:run
```

Once the application starts successfully, open:

**http://localhost:8080**

The MeshLedger dashboard will be available in your browser.

### 4. Run Tests

Execute the complete test suite:

```bash
mvn test
```

To run the concurrency test independently:

```bash
mvn test -Dtest=IdempotencyConcurrencyTest#singlePacketDeliveredByThreeBridgesSettlesExactlyOnce
```

### 5. Stop the Application

Press `Ctrl + C` in the terminal where the application is running.

---

## REST API Reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Application dashboard |
| GET | `/api/server-key` | Retrieve server public key |
| GET | `/api/accounts` | Fetch account balances |
| GET | `/api/transactions` | Fetch recent transactions |
| GET | `/api/mesh/state` | Inspect virtual device states |
| POST | `/api/demo/send` | Create and inject a payment |
| POST | `/api/mesh/gossip` | Execute a gossip round |
| POST | `/api/mesh/flush` | Upload packets through bridge devices |
| POST | `/api/mesh/reset` | Reset mesh and idempotency state |
| POST | `/api/bridge/ingest` | Process incoming bridge packets |
| GET | `/h2-console` | Access H2 database console |

### Bridge Ingestion

**Endpoint:**

```http
POST /api/bridge/ingest
Content-Type: application/json
```

**Example request:**

```json
{
  "packetId": "550e8400-e29b-41d4-a716-446655440000",
  "ttl": 2,
  "createdAt": 1730000000000,
  "ciphertext": "base64-encoded-encrypted-payload"
}
```

**Example response:**

```json
{
  "outcome": "SETTLED",
  "packetHash": "a3f8c9...",
  "reason": null,
  "transactionId": 42
}
```

Possible outcomes:

| Outcome | Meaning |
|---|---|
| `SETTLED` | Payment processed successfully |
| `DUPLICATE_DROPPED` | Packet was already claimed |
| `INVALID` | Packet failed validation |

---

## Testing

The project includes tests covering the main cryptographic and payment-processing scenarios.

| Test Case | What It Verifies |
|---|---|
| `encryptDecryptRoundTrip` | Encryption and decryption consistency |
| `tamperedCiphertextIsRejected` | Rejection of modified ciphertext |
| `singlePacketDeliveredByThreeBridgesSettlesExactlyOnce` | Concurrent duplicate protection |

The concurrency test starts three threads that submit the same packet to `BridgeIngestionService`.

**Expected result:**

- 1 request returns `SETTLED`.
- 2 requests return `DUPLICATE_DROPPED`.
- The sender is debited only once.

---

## Current Limitations

MeshLedger is a software prototype designed to demonstrate backend processing and offline packet-relay concepts. It is not a production UPI implementation.

| Current Setup | Potential Production Extension |
|---|---|
| Virtual device network | Real Bluetooth / BLE communication |
| H2 in-memory database | Persistent database |
| JVM-local idempotency cache | Redis or distributed cache |
| Single default bridge | Multiple authenticated bridge devices |
| Startup-generated RSA keys | Secure key provisioning and management |
| Simulated account settlement | Authorized banking/payment integration |






