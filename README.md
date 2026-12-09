# Hikore V4 Premium — Hike and Explore

A complete Flutter project for VS Code (Android / iOS / Web). This version builds on Hikore V3 Web Fixed without changing the package identifier `hikore` or the existing local favorites, Booked, and Draft storage keys.

## Open the project

1. Extract `Hikore_V4_Premium.zip`.
2. Open the **Hikore_V4_Premium** folder in VS Code.
3. Run:

```bash
flutter clean
flutter pub get
flutter analyze
flutter test
flutter run -d chrome
```

To run on a connected Android phone use `flutter run`. If Chrome keeps showing a previously cached app, stop the old Flutter process, start the new process and use Ctrl + Shift + R.

## What's new

- **Photo issue fixed at its actual root:** the old image crop showed mostly sky on the Arjuno–Welirang hero and other wide cards. This version includes **23 optimized 1160×680 landscape assets** in `assets/images/cards/`, framed around the mountain itself. All destination card images now load locally, without relying on external image hotlinks. `pubspec.yaml` explicitly bundles the nested directory.
- **Dynamic recommendation:** ten curated mountains with actual user-supplied photos rotate on refresh. `lastRecommendedId` is saved via `shared_preferences`, so another recommendation is chosen when the app reloads with working local storage. There's also a shuffle button.
- **Premium home screen:** animated mountain backdrop, editorial recommendation card, Scenic / Challenging filters, immersive carousel, favorite buttons, and quick links to planning tools.
- **Improved Tickets:** photo-first cards, category filters, offline-image indication, favorites and source-backed closure notices.
- **Booking improvement:** choose a planned route, start/return dates, group size and contact details; save drafts immediately or mark a completed local booking as **Booked**. Booked summaries can be reopened from Saved. Route names are planning suggestions, not confirmation of access.
- **Saved upgrade:** counts and separate Favorites / Booked / Drafts views; reopen Booked details; edit drafts and remove saved records.
- **Gear checklist:** ten useful items with locally saved progress, available from the home page, account, or booking form.
- **Languages:** English by default on a clean install; Indonesian can be selected in Settings. A profile is optional.

## Photography & illustration policy

All 23 cards display an offline image. **16 use real photos supplied earlier in this project.** Seven destinations (Lawu, Ijen, Andong, Papandayan, Penanggungan, Wilis, Raung) do not have a verified, bundled destination photograph. They show **clearly marked local scenic illustrations**, not photos of another mountain or an unlicensed / unreliable hotlink.

To add an authentic image later, replace its `assets/images/cards/<id>.jpg` with your properly licensed/owned **1160×680 JPEG**. Then set `hasLocalPhoto` accordingly in `lib/data/mountains.dart`. The remaining original images are retained in `assets/images/` for onboarding and easy replacement.

## Important scope

- Booked is a local project state only, not an official ticket or reservation with a national park. The operator's live quota is not connected.
- Trail statuses and rules are not fetched live. Check conditions with the respective park or trail operator.
- The optional local profile does **not** provide server authentication.
- Flutter SDK is not installed in the environment used to package this source. The package, images, Dart bracket structure and asset references have been checked, **but** `flutter analyze`, `flutter test`, emulator execution, and Chrome runtime tests still need to be performed on your computer.

## Main files

- `lib/screens/home.dart` — photo-rich dynamic recommendations and carousel
- `lib/screens/tickets.dart` — photo-first destination browsing and filters
- `lib/screens/saved.dart` — favorites, Booked, drafts, and booking details
- `lib/screens/booking.dart` — route, dates, group and local booking form
- `lib/screens/packing_checklist.dart` — locally saved checklist
- `lib/data/recommendations.dart` — curated recommendations and no-repeat selection
- `lib/data/route_options.dart` — planning route choices
- `lib/core.dart` — app state, photo widget and shared components
- `assets/images/cards/` — 23 optimized offline cards
