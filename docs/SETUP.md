# 🛠️ دليل التثبيت والإعداد

## المتطلبات

### الحد الأدنى من المتطلبات
- **JDK 17+** ([تحميل](https://www.oracle.com/java/technologies/downloads/))
- **Kotlin 1.9+** (يتم تثبيته تلقائياً عبر Gradle)
- **Git** ([تحميل](https://git-scm.com/))
- **Docker & Docker Compose** ([تحميل](https://www.docker.com/))

### لتطوير Android
- **Android Studio** (أحدث إصدار)
- **Android SDK 34+**
- **Gradle 8.0+**

### لتطوير Backend
- **IntelliJ IDEA** أو **VS Code**
- **Postman** أو **Insomnia** (للاختبار)

---

## خطوات التثبيت

### 1. استنسخ المستودع

```bash
git clone https://github.com/Suspect885/ParallelFlow.git
cd ParallelFlow
```

### 2. أعدّ متغيرات البيئة

```bash
cp .env.example .env
```

عدّل الملف `.env` إذا لزم الأمر:

```bash
# في ملف .env
DB_PASSWORD=your_secure_password
JWT_SECRET=your_secure_jwt_secret
```

### 3. شغّل خدمات Docker

```bash
# ابدأ جميع الخدمات
docker-compose up -d

# تحقق من حالة الخدمات
docker-compose ps
```

**الخدمات المتاحة:**
- **PostgreSQL**: `localhost:5432`
- **Redis**: `localhost:6379`
- **pgAdmin**: `http://localhost:5050`
- **Redis Commander**: `http://localhost:8081`
- **MailHog**: `http://localhost:8025`

---

## تطوير Backend (Ktor)

### 1. أنشئ هيكل المشروع

```bash
mkdir -p server/src/main/kotlin/com/parallelflow
mkdir -p server/src/test/kotlin
mkdir -p server/resources
```

### 2. أنشئ ملف `build.gradle.kts` للـ Server

```kotlin
plugins {
    kotlin("jvm") version "1.9.0"
    id("io.ktor.plugin") version "2.3.0"
}

group = "com.parallelflow"
version = "0.1.0"

repositories {
    mavenCentral()
}

dependencies {
    // Ktor
    implementation("io.ktor:ktor-server-core:2.3.0")
    implementation("io.ktor:ktor-server-netty:2.3.0")
    implementation("io.ktor:ktor-server-cors:2.3.0")
    
    // Kotlin
    implementation("org.jetbrains.kotlin:kotlin-stdlib:1.9.0")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.7.0")
    
    // Database
    implementation("org.postgresql:postgresql:42.6.0")
    implementation("org.jetbrains.exposed:exposed-core:0.41.1")
    
    // Redis
    implementation("io.lettuce:lettuce-core:6.2.0")
    
    // JWT & Security
    implementation("com.auth0:java-jwt:4.4.0")
    
    // Logging
    implementation("ch.qos.logback:logback-classic:1.4.0")
    
    // Testing
    testImplementation("io.ktor:ktor-server-test-host:2.3.0")
    testImplementation("junit:junit:4.13.2")
}
```

### 3. أنشئ Main Application

```kotlin
// server/src/main/kotlin/com/parallelflow/Application.kt
package com.parallelflow

import io.ktor.server.application.*
import io.ktor.server.engine.*
import io.ktor.server.netty.*
import io.ktor.server.plugins.cors.routing.*

fun main() {
    embeddedServer(
        Netty,
        port = System.getenv("SERVER_PORT")?.toInt() ?: 8080,
        host = System.getenv("SERVER_HOST") ?: "0.0.0.0",
        module = Application::module
    ).start(wait = true)
}

fun Application.module() {
    install(CORS) {
        anyHost()
    }
    
    routing {
        get("/api/health") {
            call.respondText("OK")
        }
    }
}
```

### 4. شغّل الخادم

```bash
cd server
./gradlew run

# اختبر الخادم
curl http://localhost:8080/api/health
```

---

## تطوير Android App

### 1. افتح المشروع في Android Studio

```bash
# من مجلد المشروع
open android  # على Mac
# أو افتح Android Studio يدويّاً
```

### 2. أنشئ الهيكل الأساسي

```bash
mkdir -p android/app/src/main/kotlin/com/parallelflow/ui
mkdir -p android/app/src/main/kotlin/com/parallelflow/viewmodel
mkdir -p android/app/src/main/kotlin/com/parallelflow/model
mkdir -p android/app/src/main/kotlin/com/parallelflow/repository
```

### 3. شغّل التطبيق

```bash
cd android
./gradlew installDebug

# أو من Android Studio: Run > Run 'app'
```

---

## اختبار الـ API

### استخدام Postman/Insomnia

1. **فتح Postman**
2. **إنشاء طلب GET:**
   ```
   GET http://localhost:8080/api/health
   ```
3. **إرسال الطلب**

### استخدام curl

```bash
# اختبار الخادم
curl -X GET http://localhost:8080/api/health

# مع headers
curl -X GET http://localhost:8080/api/health \
  -H "Content-Type: application/json"
```

---

## حل المشاكل الشائعة

### ❌ الخادم لا يبدأ

```bash
# تحقق من المنفذ
lsof -i :8080

# توقف الخدمة التي تستخدم المنفذ
kill -9 <PID>
```

### ❌ قاعدة البيانات لا تتصل

```bash
# تحقق من Docker
docker-compose logs postgres

# أعد تشغيل PostgreSQL
docker-compose restart postgres
```

### ❌ مشاكل Gradle

```bash
# امسح ذاكرة التخزين
./gradlew clean

# أعد البناء
./gradlew build
```

---

## الخطوة التالية

👉 اقرأ [ARCHITECTURE.md](ARCHITECTURE.md) لفهم هيكل المشروع

👉 اقرأ [API_REFERENCE.md](API_REFERENCE.md) لمرجع API الكامل

👉 اقرأ [CONTRIBUTING.md](../CONTRIBUTING.md) للمساهمة في المشروع
