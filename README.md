# Agent AI - Android Code Editor

Agent AI adalah aplikasi code editor untuk Android dengan AI assistant yang terintegrasi, menginspirasi dari Cursor. Aplikasi ini menyediakan fitur lengkap untuk coding di Android dengan bantuan AI.

## ✨ Features

- 🎨 **Code Editor** - Editor code dengan syntax highlighting
- 🤖 **AI Assistant** - Integrasi OpenAI/Claude API
- 📁 **File Manager** - Manajemen file dan folder
- 🔍 **Code Search** - Pencarian kode cepat
- 📋 **Terminal** - Terminal emulator untuk menjalankan command
- 🌳 **Project Structure** - Visualisasi struktur proyek
- 🎯 **Autocomplete** - Saran kode otomatis
- 💾 **File Sync** - Sinkronisasi dengan Git

## 🛠 Tech Stack

- **Language**: Kotlin
- **UI Framework**: Jetpack Compose
- **Architecture**: MVVM + Clean Architecture
- **API Integration**: Retrofit + OkHttp
- **Database**: Room Database
- **Coroutines**: Kotlin Coroutines
- **File Management**: Android Storage

## 📁 Project Structure

```
agent_ai/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── kotlin/com/agentai/
│   │   │   │   ├── di/
│   │   │   │   ├── data/
│   │   │   │   ├── domain/
│   │   │   │   ├── presentation/
│   │   │   │   ├── MainActivity.kt
│   │   │   │   └── MainApplication.kt
│   │   │   ├── AndroidManifest.xml
│   │   │   └── res/
│   │   └── test/
│   ├── build.gradle.kts
│   └── proguard-rules.pro
├── build.gradle.kts
├── settings.gradle.kts
└── gradle.properties
```

## 🚀 Getting Started

### Prerequisites

- Android Studio Flamingo or later
- JDK 11+
- Gradle 8.0+

### Installation

1. Clone repository
```bash
git clone https://github.com/afandicl29/agent_ai.git
cd agent_ai
```

2. Setup API Keys
```bash
# Create local.properties
OPENAI_API_KEY=your_api_key_here
```

3. Build & Run
```bash
./gradlew build
./gradlew installDebug
```

## 📝 License

MIT License

## 👤 Author

**afandicl29**
