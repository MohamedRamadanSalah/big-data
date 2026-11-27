# PageSearch (big-data)

Offline full-text search in Flutter over a bundled SQLite FTS5 database, ranked by BM25.

## Features

- Full-text search over a large local dataset using SQLite **FTS5**
- **BM25** relevance ranking
- Fully offline: the database ships as an asset and is copied to device storage on first launch
- Dark-themed, portrait UI with Google Fonts

## Tech stack

- **Flutter** (Dart >= 3.5)
- `sqflite` + `sqflite_common_ffi` + `sqlite3_flutter_libs` — the FFI-backed factory is what enables FTS5 support on every platform

## How it works

1. `InitScreen` copies `assets/search_data.db` to the app's documents directory on first run.
2. `DbHelper.initFfi()` bootstraps an FFI-backed SQLite factory so FTS5 virtual tables work consistently.
3. Search queries run against the FTS5 index and results come back ordered by BM25 rank.

## Getting started

1. Install the Flutter SDK (Dart >= 3.5).
2. Clone the repo and run `flutter pub get`.
3. `flutter run`
