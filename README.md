# NotesApp

> A notes app with local storage - create, edit, search, share and flag important notes - built with Flutter and sqflite.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![Storage](https://img.shields.io/badge/Storage-sqflite-044B8A)
![Platform](https://img.shields.io/badge/Platform-Mobile-0175C2)

## What is it?

A notes app that stores everything locally in SQLite: write notes with a title and content, search them, flag the important ones, share them through the system share sheet, and switch between light and dark themes.

## Features

- Create, edit and delete notes (empty title becomes "Untitled Note")
- Search notes by title or content (case-insensitive)
- Flag notes as important, with a filter to show important notes only
- Share a note through the system share sheet
- Light / dark theme, saved on device
- Auto colour accent per note card, Zilla Slab typography and fade transitions

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.2.2 <3.0.0`) |
| Storage | `sqflite` 1.1.5 (local SQLite, table `notes`) |
| Preferences | `shared_preferences` 0.5.3+1 (theme only) |
| Sharing | `share` 0.6.1+1 (system share sheet) |
| Other | `intl` 0.15.8, `url_launcher` 5.0.3, `outline_material_icons` 0.1.0 |

## Getting started

**Prerequisites:** Flutter (Dart 2 era).

```bash
git clone https://github.com/MuhammadGamalHamam/NotesApp.git
cd NotesApp
flutter pub get
flutter run
```

## Project structure

```
lib/
  main.dart               # Entry point, loads saved theme
  components/cards.dart   # Note card + add-note card, 8 accent colours
  components/faderoute.dart  # Fade transition between screens
  data/models.dart        # Note model: id, title, content, isImportant, date
  data/theme.dart         # Light/dark themes
  screens/home.dart       # Note list, search, important filter
  screens/edit.dart       # Add/edit note
  screens/view.dart       # View note: share, delete, flag, edit
  screens/settings.dart   # Light/dark theme setting
  services/database.dart  # sqflite: notes.db, table notes
  services/sharedPref.dart  # Theme persistence
fonts/                    # Zilla Slab (10 files, 3 referenced in pubspec.yaml)
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
