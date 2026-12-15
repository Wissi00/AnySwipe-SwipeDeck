# Contributing to SwipeDeck

Thanks for taking the time to help. Bug reports, questions, documentation fixes
and code are all welcome.

## Asking a question or reporting a bug

Open an [issue](https://github.com/Wissi00/AnySwipe-SwipeDeck/issues/new/choose).
For a bug, the most useful things are:

- the versions of `anyswipe-swipedeck`, `react-native`,
  `react-native-reanimated` and `react-native-gesture-handler`;
- the platform (Android, iOS or web) and whether you use Expo;
- the smallest piece of code that shows the problem;
- what you expected and what happened instead (a screen recording helps a lot
  for animation bugs).

## Setting up the project

```sh
git clone https://github.com/Wissi00/AnySwipe-SwipeDeck.git
cd AnySwipe-SwipeDeck
npm install
npx expo start
```

The repository has two parts:

- `lib/` is the library published on npm. This is where most changes go.
- `app/` is an Expo demo app that imports `lib/` directly, so you see your
  changes immediately. Press `w` in the Expo terminal to open it in a browser.

Before opening a pull request, run:

```sh
npm run typecheck
npm test
```

The tests in `tests/` cover the deck's state logic (`lib/state.ts` and
`lib/stack.ts`). If you change how cards are added, swiped or restored, add a
test there.

## Pull requests

- One concern per pull request.
- Match the existing style: TypeScript, named exports, no default exports from
  library files.
- Animation and gesture code runs on the UI thread as worklets. Avoid reading
  React state or calling JS callbacks directly from inside a worklet; wrap
  them in `runOnJS`, as the existing code does.
- If your change is visible to users of the library, add a line to the
  "Unreleased" section of [CHANGELOG.md](CHANGELOG.md) (create the section if
  it is missing).
- For a new feature or a larger change, open an issue first so we can agree on
  the API before you write the code.

## License

By contributing, you agree that your contributions are licensed under the
[MIT License](LICENSE).
