## ANSI tags

| Tag name | Code | Description |
|--------|--------|--------|
| / *(slash)* | 0 | Reset |
| B | 1 | Bold |
| FAINT | 2 | Faint |
| I | 3 | Italic |
| U | 4 | Underline |
| SBLINK | 5 | Slow blink |
| RBLINK | 6 | Rapid blink |
| INVERT | 7 | Swap foreground with background (limited support) |
| CONCEAL, /REVEAL | 8 | Conceal (limited support) |
| STRIKE | 9 | Strikethrough (limited support) |
| FONT | 10 | Default font |
| FONT1 ... FONT9 | 11...19 | Font 1 to 9 |
| FRAKTUR | 20 | Fraktur font (very limited support) |
| DBLU | 21 | Double underline ("disable bold" in some terminals) |
| /B | 21 | Disable bold ("double underline" in some terminals) |
| NORMAL | 22 | Normal intensity (disable bold & faint) |
| /I | 23 | Disable italic and blackletter |
| /U | 24 | Disable underlines |
| /BLINK | 25 | Disable blinking |
| /REV | 27 | Not reversed |
| REVEAL, /CONCEAL | 28 | Disable conceal |
| /STRIKE | 29 | Disable strikethroughs |

### Foreground

| Tag name | Code | Description |
|--------|--------|--------|
| BLACK | 30 | Black |
| RED | 31 | Red |
| GREEN | 32 | Green |
| YELLOW | 33 | Yellow |
| BLUE | 34 | Blue |
| MAGENTA | 35 | Magenta |
| CYAN | 36 | Cyan |
| WHITE | 37 | White |
| GRAY, GREY, BRBLACK | 90 | Bright black (gray) |
| BRRED | 91 | Bright red |
| BRGREEN | 92 | Bright green |
| BRYELLOW | 93 | Bright yellow |
| BRBLUE | 94 | Bright blue |
| BRMAGENTA | 95 | Bright magenta |
| BRCYAN | 96 | Bright cyan |
| BRWHITE | 97 | Bright white |
| FG | 38 | Custom foreground color |
| FGDEFAULT | 39 | Default foreground |

### Background

| Tag name | Code | Description |
|--------|--------|--------|
| BGBLACK | 40 | Black |
| BGRED | 41 | Red |
| BGGREEN | 42 | Green |
| BGYELLOW | 43 | Yellow |
| BGBLUE | 44 | Blue |
| BGMAGENTA | 45 | Magenta |
| BGCYAN | 46 | Cyan |
| BGWHITE | 47 | White |
| BGGRAY, BGGREY, BGBRBLACK | 100 | Bright black (gray) |
| BGBRRED | 101 | Bright red |
| BGBRGREEN | 102 | Bright green |
| BGBRYELLOW | 103 | Bright yellow |
| BGBRBLUE | 104 | Bright blue |
| BGBRMAGENTA | 105 | Bright magenta |
| BGBRCYAN | 106 | Bright cyan |
| BGBRWHITE | 107 | Bright white |
| BG | 48 | Custom background color |
| BGDEFAULT | 49 | Default background |

### Other

| Tag name | Code | Description |
|--------|--------|--------|
| FRAMED | 51 | |
| ENCIRCLED | 52 | |
| OVERLINED | 53 | |
| /FRAMED | 54 | Disable frames and circles |
| /OVERLINED | 55 | Disable overlines |
| UCOLOR | 58 | Custom underline color |
| UDEFAULT | 59 | Default underline color |
| SUPER | 73 | Superscript |
| SUB | 74 | Subscript |
| /SUPER, /SUB | 75 | Disable superscript and subscript |

## Behavioral tags

| Tag name | Code | Description |
|--------|--------|--------|
| TAB | `\t` | A tab space |
| CR | `\r` | A carriage return |
| LF | `\n` | A line feed |