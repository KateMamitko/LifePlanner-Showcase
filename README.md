<p align="center"><img src="images/icon.png" width="110" alt="LifePlanner icon"/></p>

<h1 align="center">LifePlanner — Calendar & Notes</h1>

<p align="center">
  Calendar and notes in one calm, simple app. iOS & Android, Kotlin Multiplatform.<br/>
  <img src="https://img.shields.io/badge/Kotlin-Multiplatform-7F52FF?logo=kotlin&logoColor=white"/>
  <img src="https://img.shields.io/badge/Compose-Multiplatform-4285F4?logo=jetpackcompose&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLDelight-local%20DB-3DDC84"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black"/>
</p>

> 🔒 **Source code is private.** This repository is a showcase: features, architecture and screenshots.
> I'm happy to walk through the code in an interview — feel free to reach out.

## About

Plan the day, tick off what you've done and keep every note right next to the dates it belongs to.

## Screenshots

<p>
  <img src="images/01-month.jpg" width="200"/>
  <img src="images/02-day.jpg" width="200"/>
  <img src="images/03-week.jpg" width="200"/>
  <img src="images/04-year.jpg" width="200"/>
</p>
<p>
  <img src="images/05-event-details.jpg" width="200"/>
  <img src="images/06-notes.jpg" width="200"/>
  <img src="images/09-settings.jpg" width="200"/>
</p>

**Dark theme**

<p>
  <img src="images/07-month-dark.jpg" width="200"/>
  <img src="images/08-day-dark.jpg" width="200"/>
</p>

## Features

**Calendar views**
- Month view with a card for the selected day
- Day view with a week strip and a daily progress bar
- Week view with 1–14 days to choose from
- Year view — pinch to switch between 1, 2 or 3 months per row
- A green check marks every day where everything is done

**Events**
- Colored labels, all-day or timed events with descriptions
- Repeat daily, weekly, monthly, yearly or on chosen weekdays
- Edit a repeating event for one day, for this and following days, or for the whole series
- Mark events as done; reminders 10 minutes before important ones
- Optional sync to a dedicated LifePlanner calendar in Google Calendar

**Notes**
- Text notes and checklists with tags, pinning
- Attach a note to one or several dates — it shows up in the calendar on each of them

**Widgets, security, personalization**
- Home screen widgets with today's events
- App lock with fingerprint, face or a 4-digit passcode
- Cloud sync with your account, account deletion in-app
- Light/dark themes, accent colors, English & Ukrainian

## Tech stack

| Area | Technologies |
|---|---|
| Language & platforms | Kotlin Multiplatform (Android + iOS) |
| UI | Compose Multiplatform, Material 3 |
| Navigation | Voyager (navigator, tabs, transitions) |
| DI | Koin |
| Local storage | SQLDelight |
| Cloud | Firebase Auth (email + Google), Cloud Firestore (GitLive KMP SDK) |
| Notifications | Alarmee (KMP local notifications) |
| Security | Android BiometricPrompt / iOS LocalAuthentication |
| Other | kotlinx-datetime, kotlinx.serialization |

## Architecture

```
composeApp (KMP)
├── presentation   Compose screens + ViewModels, StateFlow UI state, Voyager navigation
├── domain         use cases, recurrence rules for repeating events
└── data           SQLDelight (offline-first) ⇄ Firestore sync
iosApp             Swift entry point, widgets
```

- **Offline-first**: everything is stored locally in SQLDelight and synced with Firestore.
- **Clean architecture**: presentation / domain (use cases, repository interfaces) / data, wired with Koin.
- Home screen widgets on both platforms (iOS WidgetKit extension).
