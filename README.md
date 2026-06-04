# SkillTrade

SkillTrade is an iOS application built with SwiftUI that helps homeowners discover local service providers, request bookings, chat with providers, and leave reviews. The app combines a polished mobile interface with Firebase-backed authentication and data storage, plus AI-assisted service classification to make provider discovery more intuitive.

---

## Overview

SkillTrade is designed to demonstrate modern iOS development skills in a complete end-to-end product. It brings together:

- a clean SwiftUI frontend for homeowners and service providers
- Firebase Authentication and Firestore for real-time user and booking data
- AI-powered service categorization to match user problems with the right provider type
- messaging and review flows to support trust and communication

This project is ideal for showcasing mobile app development, cloud integration, and user-centered design in a real-world service marketplace experience.

---

## Tech stack

- **Frontend / Mobile:** SwiftUI, Xcode, iOS app architecture
- **Backend / Cloud:** Firebase Auth, Firebase Firestore, Firebase Cloud services
- **AI / Smart Matching:** Anthropic Claude API for service-category classification
- **Configuration:** Plist-based environment values, Firebase config files
- **Tools:** Git, Xcode, Swift package-compatible project structure

---

## Key features

- **Homeowner discovery flow** for browsing provider listings and service categories
- **AI-assisted search** that classifies problem descriptions into relevant service types
- **Booking requests and status tracking** for homeowners and providers
- **Provider profile management** with services, availability, and location details
- **In-app messaging** after bookings are accepted
- **Review and rating system** to build trust and credibility
- **Role-based experience** for both homeowners and service providers

---

## Process on creating the project

1. Defined the product goal: a mobile marketplace for connecting homeowners and local service providers.
2. Designed the app flow for onboarding, provider browsing, booking requests, and messaging.
3. Built the SwiftUI interface for both homeowner and provider experiences.
4. Integrated Firebase Authentication to support sign-in, sign-up, and user role handling.
5. Connected Firestore to manage providers, bookings, conversations, and reviews.
6. Added AI-based classification to help homeowners find the most relevant service category.
7. Implemented provider profile editing, availability management, and booking acceptance logic.
8. Added messaging and review features to complete the service lifecycle.

---

## What I learned

- How to build a real iOS app with SwiftUI and reusable view-based architecture.
- How to combine Firebase Auth and Firestore for secure, real-time mobile data flows.
- How to implement role-based user experiences for homeowners and providers.
- How to use AI classification in a practical app flow to improve search relevance.
- How to design a mobile interface that supports booking, communication, and trust signals.

---

## How it can be improved

- Add a polished onboarding and tutorial experience for first-time users.
- Introduce push notifications for booking updates and new messages.
- Add image upload and provider portfolio features.
- Expand the AI matching logic with more service categories and better intent detection.
- Improve error handling, analytics, and app monitoring for production use.
- Add payment, scheduling, and advanced admin tools for a full marketplace platform.

---

## How to run the project

### Prerequisites

- Xcode 15 or newer
- iOS Simulator or a physical iPhone/iPad
- Firebase project setup
- Anthropic API key for AI classification support

### 1. Open the project in Xcode

If you have the Xcode project file available, open the app project directly in Xcode.

If the project is stored as a zip archive, unzip it first and then open the generated Xcode project.

### 2. Add the required Firebase files

Make sure the app includes:

- GoogleService-Info.plist
- Config.plist

The Config.plist file should contain the API key used by the AI classification service, such as:

- ANTHROPIC_API_KEY

### 3. Run the app

From Xcode:

1. Select your target simulator or device.
2. Build and run the app.
3. Sign in or create an account as a homeowner or service provider.

---

## Project summary

SkillTrade is a practical iOS app project that showcases:

- SwiftUI mobile interface design
- Firebase-backed authentication and storage
- AI-enhanced service discovery
- Booking and messaging workflows
