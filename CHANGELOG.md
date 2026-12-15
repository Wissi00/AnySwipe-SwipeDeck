# Changelog

All notable changes to `anyswipe-swipedeck` are listed here. Versions follow
[Semantic Versioning](https://semver.org). Dates are npm publication dates.

## 1.4.2 (2026-09-26)

Versions 1.4.0 and 1.4.1 were only used inside AnySwipe and never published.

### Fixed

- Rapid swipes and undos no longer drop or duplicate cards: swipe acceptance
  runs on the UI thread with transition tokens, appends are atomic, and the
  undo history is bounded.
- Undo starts instantly: the most recently swiped card stays mounted offscreen,
  so it can animate back before React or host callbacks run.
- The back cards no longer shift twice when a progress sample is missing.
- Callbacks passed to `SwipeDeck` are kept stable between renders.

## 1.3.3 (2026-09-20)

Version 1.3.2 was never published.

### Added

- `overlayConfigForItem`: give each card its own overlays, or return `null`
  for no overlay at all.
- `disableCardPressForItem`: drop the tap recognizer for a card while keeping
  its swipe gestures, so embedded content (for example a native ad) receives
  its own touches.
- `useSwipeableCard`: lets a card know whether it is the front card, so
  content that reports on mount (an ad impression) can wait until it is
  visible.

### Changed

- The pan gesture now activates after 10 pt, so views inside a card can still
  be tapped.

### Fixed

- Cards could disappear from the deck when a gesture and a JS update changed
  their status at the same time. Every status write now happens on the UI
  thread.
- An undo tapped at the very end of an exit animation could render a card
  with no data and crash the host app. Such entries are now skipped.

## 1.3.1 (2026-07-13)

### Fixed

- Cards no longer flicker when undoing a horizontal swipe.

## 1.3.0 (2026-04-14)

### Added

- Custom labels and icon container styles for each swipe overlay direction.

## 1.2.3 (2026-04-13)

### Fixed

- Updating a card's status no longer overwrites other properties of the item,
  and translate values stay in sync while a card animates back in.

## 1.2.2 (2026-04-13)

### Fixed

- Removed runtime warnings.

## 1.2.1 (2026-04-13)

### Changed

- Card status now lives in a Reanimated shared value on the UI thread instead
  of React state, which removes animation stutters and most re-renders.
- `status` and `direction` are no longer part of the `SwipeableData` type.

### Removed

- The `allowBackgroundTouches` prop.

## 1.2.0 (2026-04-12)

### Added

- `onCardPress`: tap the front card without triggering a swipe.

## 1.1.0 (2026-04-12)

### Added

- Customizable swipe overlays: color, icon and opacity for each direction.
- Visual card stack: back cards sit at an offset and scale up as the front
  card is dragged.

## 1.0.0 (2026-04-10)

First release.

- Swipe in four directions, by gesture or programmatically.
- Undo with an animated card restore and an internal history stack.
- `appendData` to feed new cards at any time, and `onRemainingChange` for
  infinite loading.
- Fully generic: `SwipeDeck` renders any component you pass in.
- Optional `debug` logging.
