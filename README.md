# Gallery - Advanced Media Manager & Creative Suite for Android

![Kotlin](https://img.shields.io/badge/Kotlin-2.1.0-blue.svg?logo=kotlin)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-2024.09.00-brightgreen.svg?logo=jetpackcompose)
![Material 3](https://img.shields.io/badge/Material%203-1.3.1-orange.svg)
![Min SDK](https://img.shields.io/badge/Min%20SDK-24%20(Android%207.0)-informational.svg)
![Target SDK](https://img.shields.io/badge/Target%20SDK-36-blue.svg)

**Gallery** is a modern, privacy-focused, feature-packed Android media gallery and creative suite built with **Jetpack Compose**, **Material 3**, **ML Kit**, **Media3**, **Room**, and **LiteRT**. It combines local photo & video organization with AI-powered face detection, on-device security, photo/video editing, creative tools, and storage optimization.

---

## 🌟 Key Features

### 🖼️ Photos & Media Organization
- **Chronological & Grid View**: Fast, responsive grid with pinch-to-zoom, date headers, and smooth scrolling.
- **Media Viewer & EXIF Inspector**: Full-resolution viewing with interactive EXIF metadata panel, geotag map preview, and details.
- **Protected Viewing & Slideshow**: High-privacy viewer and custom slideshow engine.

### 👤 AI People & Face Grouping
- **On-Device Face Recognition**: Integrates **ML Kit Face Detection** and **MobileFaceNet 3D Biometric Embeddings** for zero-cloud, private face recognition.
- **Rank-Order Clustering**: Automatically groups photos by people and allows custom naming and group management.

### 🔒 Private Vault & Security Scanner
- **Encrypted Vault**: Securely lock sensitive photos and videos behind PIN or Biometric (Fingerprint/Face) authentication using AES-256 hardware-backed encryption.
- **File Security Scanner**: Scans media files for security vulnerabilities, hidden metadata, or suspicious payloads.

### 🎨 Photo & Video Editors
- **Smart Photo Editor**: Professional editing pipeline with crop, rotation, filters, brightness/contrast/saturation adjustments, and markup.
- **AI Background Remover**: Cut out subjects cleanly using on-device ML segmentation.
- **Video Editor Engine**: Trim videos, adjust playback parameters, export modified clips with Media3 Transformer.

### 🛠️ Creative Tools Studio
- **Collage Studio**: Custom multi-layout collage builder with blank canvas, borders, stickers, and ratios.
- **Story Generator**: Automatic story creation with AI background music synthesis.
- **GIF & PDF Creator**: Convert image sequences into animated GIFs or multi-page PDF documents.
- **Wallpaper Studio**: Live preview wallpaper customizer and engine.
- **Batch Utilities**: Batch rename files with customizable pattern templates, and side-by-side media comparison tool.

### 🎵 Audio Player & Documents Manager
- **Built-in Audio Player**: Full-featured background audio player powered by **Media3 / ExoPlayer**, complete with artwork extractor, playlists, and notification controls.
- **Document Management**: Organize and view PDF and text documents right inside the gallery.

### 📊 Storage Insights & Smart Clean
- **Storage Analyzer**: Visual overview of storage consumption across photos, videos, audio, and documents.
- **Duplicate & Similar Photo Finder**: On-device perceptual hashing to locate and remove identical or duplicate photos.
- **Recycle Bin**: Soft-delete system with automatic or manual restoration and permanent purge options.

---

## 🛠️ Architecture & Tech Stack

- **UI Framework**: [Jetpack Compose](https://developer.android.com/jetpack/compose) with Material 3 design system.
- **Architecture Pattern**: MVVM with Kotlin `StateFlow`, `SharedFlow`, and `ViewModel`.
- **Concurrency**: Kotlin Coroutines & Asynchronous Flows.
- **Data & Persistence**: [Room Database](https://developer.android.com/training/data-storage/room) for local caching, [DataStore Preferences](https://developer.android.com/topic/libraries/architecture/datastore) for app options.
- **Image & Video Loading**: [Coil](https://coil-kt.github.io/coil/) (with video frame decoder support).
- **Media Playback & Editing**: [AndroidX Media3](https://developer.android.com/guide/topics/media/media3) (ExoPlayer, Transformer, Effect).
- **On-Device AI / ML**: 
  - Google ML Kit (Face Detection, Text Recognition, Barcode Scanning).
  - Google LiteRT (TensorFlow Lite) for MobileFaceNet embeddings.

---

## 🚀 Getting Started

### Prerequisites
- **Android Studio**: Ladybug (2024.2.1) or newer recommended.
- **JDK**: 17+
- **Android Device / Emulator**: Running Android 7.0 (API level 24) or higher.

### Building & Running

1. Clone or download the repository into Android Studio:
   ```bash
   git clone <repository-url>
   ```
2. Open the project folder in Android Studio.
3. Allow Gradle sync to download dependencies.
4. Run the app on an attached Android device or emulator:
   ```bash
   ./gradlew assembleDebug
   ```

---

## 📂 Project Structure

```
app/src/main/java/com/example/gallery/
├── audio/          # Media3 audio playback engine & service
├── data/           # Repositories, Room Database, Models, DataStore
├── editor/         # Photo & Video Editing & Background Removal Engines
├── playback/       # Video playback & Media3 session coordinators
├── security/       # Private Vault encryption & security scanner
├── tools/          # Face recognition, collage, wallpaper, story generator, storage analyzer
├── ui/             # Jetpack Compose screens, components, and design system
└── viewmodel/      # Core GalleryViewModel managing application state
```

---

## 📄 License
Designed & developed as a private, high-performance Android media solution.
