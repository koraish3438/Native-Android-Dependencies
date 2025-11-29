# 📱 Native Android Development

**Repo Name:** `Native-Android-Dependencies`
**Description:** A complete reference of essential dependencies for native Android app development using Kotlin, XML, Jetpack Compose, AndroidX, Firebase, Hilt, Room, Retrofit, Coil, and more. Perfect for beginners and advanced developers to quickly set up Android projects with modern architecture and best practices.

---

![Kotlin](https://img.shields.io/badge/Kotlin-Orange?logo=kotlin\&logoColor=white)
![Android](https://img.shields.io/badge/Android-Green?logo=android\&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Blue?logo=android\&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Yellow?logo=firebase\&logoColor=white)

---

## 🔹 About

This repository contains a **complete list of dependencies** commonly used in Android native development.
It includes both **XML-based UI** and **Jetpack Compose**, **state management**, **navigation**, **networking**, **image loading**, **local database**, **dependency injection**, and more.
Where applicable, both **kapt** and **ksp** annotation processors are included.

---

## 📦 Dependency List

### 🟦 Kotlin + Coroutines

```
========== Kotlin Coroutines Core ==========
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.9.0")

========== Kotlin Coroutines Android ==========
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.9.0")
```

### 🟪 AndroidX Core + AppCompat + Material

```
========== AndroidX Core KTX ==========
implementation("androidx.core:core-ktx:1.13.1")

========== AppCompat ==========
implementation("androidx.appcompat:appcompat:1.7.0")

========== Material Design ==========
implementation("com.google.android.material:material:1.12.0")
```

### 🟩 XML UI Essentials

```
========== ConstraintLayout ==========
implementation("androidx.constraintlayout:constraintlayout:2.2.0")

========== RecyclerView ==========
implementation("androidx.recyclerview:recyclerview:1.3.2")
```

### 🟧 Jetpack Compose Essentials

```
========== Compose BOM ==========
implementation(platform("androidx.compose:compose-bom:2024.10.01"))

========== Compose UI ==========
implementation("androidx.compose.ui:ui")

========== Compose UI Preview ==========
implementation("androidx.compose.ui:ui-tooling-preview")

========== Material 3 ==========
implementation("androidx.compose.material3:material3")

========== Activity Compose ==========
implementation("androidx.activity:activity-compose:1.9.2")

========== Compose Tooling (Debug) ==========
debugImplementation("androidx.compose.ui:ui-tooling")

========== Compose Test Manifest (Debug) ==========
debugImplementation("androidx.compose.ui:ui-test-manifest")
```

### 🟥 Lifecycle + ViewModel + LiveData

```
========== ViewModel ==========
implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:2.10.0")

========== LiveData ==========
implementation("androidx.lifecycle:lifecycle-livedata-ktx:2.10.0")

========== Lifecycle Runtime ==========
implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.10.0")
```

### 🟦 Navigation Components

```
========== Navigation Fragment ==========
implementation("androidx.navigation:navigation-fragment-ktx:2.8.0")

========== Navigation UI ==========
implementation("androidx.navigation:navigation-ui-ktx:2.8.0")

========== Navigation Compose ==========
implementation("androidx.navigation:navigation-compose:2.8.0")
```

### 🟫 Networking – Retrofit + OkHttp + Gson

```
========== Retrofit ==========
implementation("com.squareup.retrofit2:retrofit:2.11.0")

========== Retrofit Gson Converter ==========
implementation("com.squareup.retrofit2:converter-gson:2.11.0")

========== OkHttp ==========
implementation("com.squareup.okhttp3:okhttp:4.12.0")
```

### 🟩 Dependency Injection – Hilt

```
========== Hilt Android ==========
implementation("com.google.dagger:hilt-android:2.51.1")

========== Hilt Compiler (kapt) ==========
kapt("com.google.dagger:hilt-android-compiler:2.51.1")

========== Hilt Compiler (ksp) ==========
ksp("com.google.dagger:hilt-android-compiler:2.51.1")

========== Hilt Navigation Compose ==========
implementation("androidx.hilt:hilt-navigation-compose:1.2.0")
```

### 🟦 Local Database – Room

```
========== Room KTX ==========
implementation("androidx.room:room-ktx:2.6.1")

========== Room Compiler (kapt) ==========
kapt("androidx.room:room-compiler:2.6.1")

========== Room Compiler (ksp) ==========
ksp("androidx.room:room-compiler:2.6.1")
```

### 🟨 Image Loading – Coil

```
========== Coil (XML) ==========
implementation("io.coil-kt:coil:2.6.0")

========== Coil (Compose) ==========
implementation("io.coil-kt:coil-compose:2.6.0")
```

### 🟥 Firebase (Auth + Firestore + Storage)

```
========== Firebase BOM ==========
implementation(platform("com.google.firebase:firebase-bom:33.3.0"))

========== Firebase Auth ==========
implementation("com.google.firebase:firebase-auth")

========== Firebase Firestore ==========
implementation("com.google.firebase:firebase-firestore")

========== Firebase Storage ==========
implementation("com.google.firebase:firebase-storage")
```

### 🟧 Permissions + Location

```
========== Google Play Services Location ==========
implementation("com.google.android.gms:play-services-location:21.3.0")
```

### 🟩 DataStore

```
========== DataStore Preferences ==========
implementation("androidx.datastore:datastore-preferences:1.1.1")
```

### 🟦 WorkManager

```
========== WorkManager Runtime ==========
implementation("androidx.work:work-runtime-ktx:2.9.1")
```

### 🟫 Testing

```
========== JUnit ==========
testImplementation("junit:junit:4.13.2")

========== AndroidX JUnit ==========
androidTestImplementation("androidx.test.ext:junit:1.2.1")

========== Espresso ==========
androidTestImplementation("androidx.test.espresso:espresso-core:3.6.1")
```

---

## 🔹 Notes

* Room, Hilt, Moshi ইত্যাদি যেগুলো annotation processor ব্যবহার করে, সেখানে **kapt + ksp দুইটাই** দেওয়া হয়েছে।
* সব dependency category-wise সাজানো।
* Copy-paste ready এবং future-proof setup।

---

## 📌 License

This repository is open-source and available under the MIT License.

---

# ✅ Ready for Production

একটি Android Project setup করার সময় এই README reference হিসেবে ব্যবহার করতে পারো।
সব dependency **latest stable version** সহ দেওয়া আছে।
