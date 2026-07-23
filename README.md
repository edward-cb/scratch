# scratch

A tiny vanilla-JS web calculator used as a sandbox for testing.

## Features

- Basic arithmetic: `+`, `−`, `×`, `÷`
- Unary operations: `+/-`, `%`, `√`, `x²`, `1/x`
- Constants: `π`
- History panel showing the last 5 calculations
- Full keyboard support

## Run

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Controls

Click the buttons, or use the keyboard:

- Digits `0`–`9` and `.`
- Operators `+`, `-`, `*`, `/`
- `Enter` or `=` to evaluate
- `Esc` or `C` to clear
- `%` for percent
- `√` for square root, `x²` for square, `1/x` for reciprocal
- `Backspace` to delete the last digit
