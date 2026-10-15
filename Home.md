<html>
<body>
<!--StartFragment--><html><head></head><body><h1>C Wiki</h1>
<p>A personal reference for the C concepts I've learned while building the projects in this repo. Every page links back to the projects where the concept showed up, so the notes stay tied to real code.</p>
<h2>Pages</h2>

Page | What's in it | Seen in
-- | -- | --
Basics-and-IO | printf, scanf, fgets, format specifiers, newline handling | Shopping-Cart-Program, Mad-Libs-Game, Compound-Interest-Calculator
Control-Flow | if/else, switch, for, while, do-while, logical operators | Weight-Converter-Program, Basic-Calculator-Program, Number-Guessing-Game
Functions | Prototypes, parameters, return values, updating shared state | Rock-Paper-Scissors, Banking-Program
Arrays-and-Strings | Arrays, 2D arrays, parallel arrays, sizeof, string functions | Quiz-Game, Mad-Libs-Game
Math-and-Random | math.h, -lm, rand()/srand(), range formula | Circle-Calculator-Program, Number-Guessing-Game
Structs | struct, typedef, arrays of structs | Time-Utility-Program
Time-and-Dates | time_t, struct tm, localtime vs gmtime, elapsed time | Digital-Clock, Time-Utility-Program
Pointers | Addresses, dereferencing, pointers as parameters | Digital-Clock, Time-Utility-Program
Platform-Notes | windows.h, conio.h, system("cls"), portability | Banking-Program, Digital-Clock
Common-Gotchas | Bugs I actually hit, and the fix for each | Across the repo


<h2>Coming next</h2>
<p>File I/O, dynamic memory (<code>malloc</code>/<code>free</code>), and basic data structures. Pages get added as I learn them.</p>
<h2>Conventions</h2>
<ul>
<li>Code samples are short and self-contained, and meant to compile as-is.</li>
<li>Compile with: <code>gcc file.c -o file</code> (add <code>-lm</code> if the file uses <code>math.h</code> functions like <code>pow()</code>).</li>
<li>Notes marked <strong>Gotcha</strong> come from mistakes I made myself.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># C Wiki

A personal reference for the C concepts I've learned while building the projects in this repo. Every page links back to the projects where the concept showed up, so the notes stay tied to real code.

## Pages

| Page | What's in it | Seen in |
|------|--------------|---------|
| [[Basics-and-IO](https://claude.ai/chat/Basics-and-IO.md)](./Basics-and-IO.md) | `printf`, `scanf`, `fgets`, format specifiers, newline handling | Shopping-Cart-Program, Mad-Libs-Game, Compound-Interest-Calculator |
| [[Control-Flow](https://claude.ai/chat/Control-Flow.md)](./Control-Flow.md) | `if`/`else`, `switch`, `for`, `while`, `do-while`, logical operators | Weight-Converter-Program, Basic-Calculator-Program, Number-Guessing-Game |
| [[Functions](https://claude.ai/chat/Functions.md)](./Functions.md) | Prototypes, parameters, return values, updating shared state | Rock-Paper-Scissors, Banking-Program |
| [[Arrays-and-Strings](https://claude.ai/chat/Arrays-and-Strings.md)](./Arrays-and-Strings.md) | Arrays, 2D arrays, parallel arrays, `sizeof`, string functions | Quiz-Game, Mad-Libs-Game |
| [[Math-and-Random](https://claude.ai/chat/Math-and-Random.md)](./Math-and-Random.md) | `math.h`, `-lm`, `rand()`/`srand()`, range formula | Circle-Calculator-Program, Number-Guessing-Game |
| [[Structs](https://claude.ai/chat/Structs.md)](./Structs.md) | `struct`, `typedef`, arrays of structs | Time-Utility-Program |
| [[Time-and-Dates](https://claude.ai/chat/Time-and-Dates.md)](./Time-and-Dates.md) | `time_t`, `struct tm`, `localtime` vs `gmtime`, elapsed time | Digital-Clock, Time-Utility-Program |
| [[Pointers](https://claude.ai/chat/Pointers.md)](./Pointers.md) | Addresses, dereferencing, pointers as parameters | Digital-Clock, Time-Utility-Program |
| [[Platform-Notes](https://claude.ai/chat/Platform-Notes.md)](./Platform-Notes.md) | `windows.h`, `conio.h`, `system("cls")`, portability | Banking-Program, Digital-Clock |
| [[Common-Gotchas](https://claude.ai/chat/Common-Gotchas.md)](./Common-Gotchas.md) | Bugs I actually hit, and the fix for each | Across the repo |

## Coming next

File I/O, dynamic memory (`malloc`/`free`), and basic data structures. Pages get added as I learn them.

## Conventions

- Code samples are short and self-contained, and meant to compile as-is.
- Compile with: `gcc file.c -o file` (add `-lm` if the file uses `math.h` functions like `pow()`).
- Notes marked **Gotcha** come from mistakes I made myself.