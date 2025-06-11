Welcome to the inno_firebase_cloud_messaging wiki!

## 🎯 Purpose

To display Firebase push notifications in a Flutter app depending on app state (foreground, background, or terminated).

---

## 📦 Dependencies

- [`firebase_messaging`](https://pub.dev/packages/firebase_messaging)

---

## 📁 Folder Structure (Flutter)

- `main.dart`: Firebase initialization + FCM listener
- `notification_handler.dart`: Handles local notifications
- `main_page.dart`: UI to display the FCM token + test buttons

---

## 🔄 FCM Handling Flow

```mermaid
sequenceDiagram
participant Application
participant FirebaseCloudMessaging
participant SecureStorage
participant Serveur
participant BDD

Application->>FirebaseCloudMessaging: getFcmToken()
FirebaseCloudMessaging-->>Application: return newToken
Application->>SecureStorage: getLocalFcmToken()
SecureStorage-->>Application: return localFcmToken alt newToken != null && newToken != localFcmToken
Application->>Serveur: upsert newToken
Serveur->>BDD: upsert newToken
Application->>SecureStorage: save newToken else tokens are equal or newToken is null
Application->>Application: do nothing end
```

