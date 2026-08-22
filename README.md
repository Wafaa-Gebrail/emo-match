# EmoMatch

Developed a Flutter-based real-time messaging and relationship application that combines instant communication, interactive relationship games, AI-powered features, and emotion analysis.

## Features

- **Real-Time Messaging**:
  - Send and receive text messages in real time.
  - Support image and voice messages.
  - Message delivery and seen status.
  - Optimistic UI for a faster messaging experience.
  - Automatic message synchronization when reconnecting.

- **Real-Time Communication**:
  - Integrated **SignalR** for real-time messaging and live communication.
  - Handle incoming messages and conversation updates without requiring manual refresh.
  - Synchronize game interactions and other real-time events between users.

- **Relationship Games**:
  - Interactive games integrated directly into conversations.
  - Real-time game challenges and results between connected users.

- **AI & Emotion Features**:
  - AI companion with multiple personalities.
  - AI credit management.
  - Conversation emotion analysis with multiple emotion categories.

- **Push Notifications**:
  - Integrated **Firebase Cloud Messaging (FCM)** for push notifications.
  - Notifications for new messages, connection requests, and important application events.
  - Support notifications while the application is running in the background.

- **Authentication & User Management**:
  - Email/password authentication.
  - Google Sign-In.
  - Profile and relationship management.
  - User search and connection requests.

## Technologies Used

- **Dart & Flutter**: For building the mobile application.
- **Cubit (flutter_bloc)**: For state management and separating business logic from the UI.
- **SignalR**: For real-time messaging, game events, and live application updates.
- **Firebase Cloud Messaging (FCM)**: For push notifications.
- **REST APIs**: For communication with backend services.
- **Secure Storage**: For securely storing authentication and session data.

## Technical Highlights

- Implemented real-time communication using **SignalR**.
- Managed complex application states using **Cubit**.
- Integrated **Firebase Cloud Messaging** for reliable push notifications.
- Implemented real-time message synchronization and optimistic UI.
- Built interactive real-time features such as messaging and relationship games.
- Integrated multiple communication mechanisms including REST APIs, SignalR, and Firebase.
