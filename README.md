<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Pelesir: tour booking app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Pelesir is a tour booking interface. Travellers browse tours and adventures on the home page, open a tour with overview and reviews tabs, search, bookmark trips and adjust settings.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample tours.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |   |
|---|---|
| <img src="https://i.postimg.cc/1XMkGDp4/Screenshot-2023-06-26-at-09-40-47.png" alt="Pelesir 1" width="200" /> | <img src="https://i.postimg.cc/L5Hdgxgr/Screenshot-2023-06-26-at-09-40-55.png" alt="Pelesir 2" width="200" /> |

Demo video: [Instagram](https://www.instagram.com/p/Ct7-MVuBwv-/)

## Background

This project practises tabbed detail pages and a snake-style animated bottom bar, with flutter_animate for entrance effects.

## Features

**Tours**
- Home with Tour and Adventures tabs.
- Tour detail with overview and reviews, duration and rating.
- Search and bookmarks.

**Navigation**
- Snake-style bottom bar for Home, Search, Bookmark and Settings.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Interface | Google Fonts, flutter_svg |
| Animation | flutter_animate |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/pelesir.git
cd pelesir
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
