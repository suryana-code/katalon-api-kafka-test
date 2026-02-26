# 🚀 Katalon API & Kafka Automation Project

## 📌 Overview

Project ini dibuat untuk mendemonstrasikan automation testing menggunakan:

- Katalon Studio
- RESTful API Testing
- Apache Kafka Testing
- Docker
- Groovy Script

Project ini mencakup:

1. API Testing (Producer & Consumer)
2. Kafka Message Validation
3. End-to-End Flow Validation

---

# 🏗️ Architecture Overview

```

Docker (Kafka Server)
↓
Apache Kafka (Topic: test-topic)
↓
Katalon Studio (Kafka Consumer & API Testing)

```

Penjelasan:

- Docker menjalankan Kafka server
- Kafka menyimpan message di dalam topic
- Katalon membaca dan memvalidasi message tersebut

---

# 🛠️ Tech Stack

| Technology     | Purpose              |
| -------------- | -------------------- |
| Katalon Studio | Automation Testing   |
| Apache Kafka   | Message Broker       |
| Docker         | Containerized Kafka  |
| Groovy         | Test Script Language |
| REST API       | Endpoint Testing     |

---

# 📂 Project Structure

```

katalon-api-kafka-test/
│
├── Test Cases/
│ ├── TC_API_Create_Post
│ └── TC_API_Get_Post
│ └── TC_Kafka_Consume_Message
│
├── Object Repository/
│ ├── API/
│ │ ├── Create_Post
│ │ └── Get_Post
├── Drivers/
│ └── kafka-clients.jar
│
├── docker-compose.yml
└── README.md

```

---

# 🔧 Prerequisites

Sebelum menjalankan project ini, pastikan sudah menginstall:

1. Docker Desktop
2. Katalon Studio
3. Git (optional)

---

# 🐳 Step 1 – Menjalankan Kafka dengan Docker

Masuk ke folder project yang berisi `docker-compose.yml`

Jalankan:

```bash
docker compose up -d
```

Cek apakah container berjalan:

```bash
docker ps
```

Pastikan muncul:

- zookeeper
- kafka

---

<!-- # 📌 Step 2 – Membuat Kafka Topic

Masuk ke container Kafka:

```bash
docker exec -it kafka bash
```

Buat topic:

```bash
kafka-topics --create \
--topic test-topic \
--bootstrap-server localhost:9092 \
--replication-factor 1 \
--partitions 1
```

Cek topic:

```bash
kafka-topics --list --bootstrap-server localhost:9092
```

---

# 📤 Step 3 – Mengirim Message ke Kafka

Jalankan producer:

```bash
kafka-console-producer \
--topic test-topic \
--bootstrap-server localhost:9092
```

Ketik contoh message:

```json
{ "message": "hello from kafka" }
```

Tekan ENTER. -->

---

# 🧪 Step 2 – Menjalankan Test di Katalon

1. Buka Katalon Studio
2. Open project
3. Jalankan test case:

```
Test Cases → Kafka → TC_Kafka_Consume_Message
```

Jika berhasil, di Log Viewer akan muncul:

```
Received: {"message":"hello from kafka"}
```

Status harus:
PASSED

---

# 🔍 Validation Logic

Test melakukan:

- Connect ke Kafka server
- Subscribe ke topic `test-topic`
- Poll message
- Validate message tidak kosong
- Print message ke log
- Assert records.count() > 0

---

# 🌐 API Testing

Project ini juga mencakup API Testing menggunakan:

[https://jsonplaceholder.typicode.com](https://jsonplaceholder.typicode.com)

Test mencakup:

- POST Create Data
- GET Retrieve Data
- Status Code Validation
- Response Body Validation

---

# 📊 Expected Result

Jika semua setup benar:

- Docker container berjalan
- Kafka topic tersedia
- Message berhasil dikirim
- Katalon berhasil membaca message
- Test status PASSED

---

# ❗ Troubleshooting

Jika records.count() = 0:

- Pastikan message sudah dikirim
- Gunakan group.id yang unik
- Set auto.offset.reset = earliest
- Pastikan Kafka berjalan (docker ps)

---

# 🎯 Why This Project Matters

Project ini menunjukkan kemampuan:

- Backend Automation Testing
- Kafka Message Validation
- Integration Testing
- Environment Setup (Docker)
- End-to-End Flow Understanding

---

# 👨‍💻 Author

[Suryana](www.msuryana.site)
QA Automation Engineer Candidate

```

```
