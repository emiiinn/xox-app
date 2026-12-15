# XOX

A simple Tic-Tac-Toe (XOX) app I built while learning Flutter. Two players, one device, nothing fancy.

## What I learned

- `StatefulWidget` and `setState` to update the screen when the game changes
- Generating the 3x3 board with `List.generate`
- Checking win conditions by looping over a list of winning combinations
- Keeping the board data in a small model class, separate from the UI
- Using a package from pub.dev (`hugeicons`)

## Run it

```bash
git clone https://github.com/emiiinn/xox-app.git
cd xox-app
flutter pub get
flutter run
```

## Ideas for later

- Play against the computer
- Score counter
- Cleaner code structure
