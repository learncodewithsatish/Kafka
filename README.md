# 🚀 Spring Boot Apache Kafka Implementation (Kafka 3.9.1)

This project demonstrates how to integrate **Apache Kafka with Spring Boot** for publishing and consuming messages.  
It also includes complete steps to run Kafka in:

- **ZooKeeper mode (traditional mode)**
- **KRaft mode (Kafka without ZooKeeper)**

Kafka Version used: **3.9.1**

Download Kafka from the official site:

👉 https://kafka.apache.org/downloads

---

# 📁 Project Overview

This Spring Boot project explains:

- ✔️ Kafka Producer configuration  
- ✔️ Kafka Consumer configuration  
- ✔️ Publishing JSON messages  
- ✔️ Reading messages in consumer console  
- ✔️ Running Kafka with ZooKeeper  
- ✔️ Running Kafka without ZooKeeper (KRaft mode)  

---

# 🟦 1. Kafka Installation (Windows)

## ✅ Step 1: Download Kafka

Download Kafka 3.9.1 from:

https://kafka.apache.org/downloads

## ✅ Step 2: Extract Kafka

Extract the downloaded ZIP file and move Kafka to your preferred directory.

---

# 🟦 2. Running Kafka with ZooKeeper (Traditional Mode)

Kafka < 4.0 requires ZooKeeper. Kafka 3.9.1 supports both ZooKeeper and KRaft modes.

### 📌 Default Ports

| Service     | Port |
|-------------|------|
| ZooKeeper   | 2181 |
| Kafka Broker | 9092 |

---

## ▶️ Step 1: Start ZooKeeper

Open CMD inside Kafka directory and run:

```bash
.\bin\windows\zookeeper-server-start.bat .\config\zookeeper.properties
```

## ▶️ Step 2: Start Kafka Server

Start Kafka Server by running:

```bash
.\bin\windows\kafka-server-start.bat .\config\server.properties
```

## ▶️ Step 3: Publish Message Using API

Use this API request to publish data into Kafka:

```bash
curl --location 'localhost:8181/publish' \
--header 'Content-Type: application/json' \
--data-raw '{
    "id": 1,
    "name": "Satish",
    "email": "satish@gmail.com",
    "company": "XYZ",
    "address": {
        "id": 101,
        "city": "Lucknow"
    }
}'
```
After executing the above API, you will see the message on the Kafka consumer console.

# 🟦 3. Running Kafka WITHOUT ZooKeeper (KRaft Mode)
Kafka 3.x supports KRaft Mode, which removes ZooKeeper dependency.

Follow these steps:

## ▶️ Step 1: Update Log Directory
Open:
```bash
config/kraft/server.properties
```
Update the log.dirs property:
```bash
log.dirs=<your preferred directory>
```

## ▶️ Step 2: Generate Cluster UUID

Navigate to:
```bash
/bin/windows
```
Run:
```bash
kafka-storage.bat random-uuid
```
Copy and save the generated UUID.

## ▶️ Step 3: Format the Storage Directory

Run:
```bash
kafka-storage.bat format -t <GENERATED_UUID> -c <PATH_TO>\config\kraft\server.properties
```
Example:
```bash
kafka-storage.bat format -t EkI6fdKURcOLLLJdUy-izw -c F:\kafka\config\kraft\server.properties
```

## ▶️ Step 4: Start Kafka in KRaft Mode
Run:
```bash
kafka-server-start.bat <PATH_TO>\config\kraft\server.properties
```
---

# ⚠️ Important Notes

If you get an exception after running random-uuid, it means the directory is already formatted.

To reformat, delete the kraft-combined-logs directory from the log path.

If UUID formatting is already done, you can skip formatting and directly start Kafka.




