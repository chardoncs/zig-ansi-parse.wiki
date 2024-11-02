A template may contain some special symbols (a.k.a. "tags") that can be parsed into ANSI escape codes.

For example:

```
I'm <B>bold</> and <BLUE;B>blue</>.
```

can be parsed into

> I'm **bold** and $${\textbf{\color{blue}blue}}$$.

## Tag types

There are two types of tags: ANSI and behavioral.

### ANSI tags

ANSI tags are parsed into ANSI escape codes under the format like `\x1b[...m`, such as:

| Tag | Target code | Description |
|----|----|----|
| `<B>` | `\x1b[1m` | Bold font |
| `<CYAN>` | `\x1b[36m` | Cyan foreground |
| `</>` | `\x1b[0m` | Reset |

Multiple continuous ANSI tags or ANSI escape codes delimited with `;` can be combined into one with
the same delimiter:

```
<CYAN;B>
<FG;10;10;10>
```

For the full list of the ANSI tags, see [here](https://github.com/chardoncs/zig-ansi-parse/wiki/Template-Syntax#list-of-all-ansi-tag-names).

### Behavioral tags

Behavioral tags look slightly different from the ANSI tags, as they begin with an exclamation mark (`!`) after the `<`.

Currently, there are three types of behavioral tags supported: `<!TAB>` (Tab), `<!LF>` (Line feed), and `<!CR>` (Carriage return).

#### Repetition

Behavioral tags can be repeated using a suffix starting with a star (`*`), for example:

```
<!TAB*5>
```

means 5 tabs.

## List of all ANSI tag names

| Tag name | Code | Description |
|--------|--------|--------|
| / | 0 | Reset |
| B | 1 | Bold |
| FAINT | 2 | Faint |
| I | 3 | Italic |
| U | 4 | Underline |
| SBLINK | 5 | Slow blink |
| RBLINK | 6 | Rapid blink |
| INVERT | 7 | Swap foreground with background (limited support) |
| CONCEAL | 8 | Conceal (limited support) |
| STRIKE | 9 | Strikethrough (limited support) |
| FONT | 10 | Default font |
| FONT1 | 11 | Font 1 |
| FONT2 | 12 | Font 2 |
| FONT3 | 13 | Font 3 |
| FONT4 | 14 | Font 4 |
| FONT5 | 15 | Font 5 |
| FONT6 | 16 | Font 6 |
| FONT7 | 17 | Font 7 |
| FONT8 | 18 | Font 8 |
| FONT9 | 19 | Font 9 |
| FRAKTUR | 20 | Fraktur font (very limited support) |
| DBLU | 21 | Double underline |
| NOB | 21 | Disable bold |
| NORMAL | 22 | Normal intensity (disable bold & faint) |
| NOI | 23 | Disable italic and blackletter |
| NOU | 24 | Disable underlines |
| NOBLINK | 25 | Disable blinking |
| NOREV | 27 | Not reversed |
| REVEAL | 28 | Disable conceal |
| NOSTRIKE | 29 | Disable strikethroughs |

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
| NOFRAME | 54 | Disable frames and circles |
| NOOVERLINE | 55 | Disable overlines |
| UCOLOR | 58 | Custom underline color |
| UDEFAULT | 59 | Default underline color |
| SUPER | 73 | Superscript |
| SUB | 74 | Subscript |
| NOS | 75 | Disable superscript and subscript |