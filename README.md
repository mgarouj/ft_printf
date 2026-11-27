<div align="center">

# ft_printf

**A clean re-implementation of the C `printf` function — built from scratch with variadic functions.**

[![Language](https://img.shields.io/badge/language-C-00599C?style=for-the-badge&logo=c&logoColor=white)](https://en.wikipedia.org/wiki/C_(programming_language))
[![School](https://img.shields.io/badge/school-1337%20%7C%2042-000000?style=for-the-badge&logo=42&logoColor=white)](https://1337.ma)
[![Build](https://img.shields.io/badge/build-Wall%20-Wextra%20-Werror-brightgreen?style=for-the-badge)](Makefile)
[![Bonus](https://img.shields.io/badge/bonus-flags%20%23%20%2B%20space-blueviolet?style=for-the-badge)](#bonus-flags)

*No `stdio.h` `printf`. No `malloc`. Just `write(1, …)`, `stdarg.h`, and a format parser.*

[Overview](#overview) • [Features](#features) • [Supported Conversions](#supported-conversions) • [Bonus Flags](#bonus-flags) • [Installation](#installation) • [Usage](#usage) • [How It Works](#how-it-works) • [Project Structure](#project-structure) • [API Reference](#api-reference) • [Testing](#testing) • [Limitations](#limitations)

</div>

---

## Overview

`ft_printf` is a 42 / 1337 Coding School project that recreates the behaviour of the standard C `printf` function from `<stdio.h>`.

It parses a format string, reads a variable number of arguments with `va_start` / `va_arg` / `va_end`, converts each argument to text, writes it to standard output with `write(1, …)`, and returns the number of characters printed — exactly like the original.

The result is a static library, **`libftprintf.a`**, that you can link into any C program.

> **Author:** Mohammed Ali Garouj ([@mgarouj](https://github.com/mgarouj)) — `mgarouj@student.42.fr`
> **School:** 1337 Coding School, 42 Network
> **Language:** C
> **Created:** December 2024

---

## Features

- ✅ Re-implements `printf` for the 9 conversions required by the 42 subject
- ✅ Returns the number of characters printed, like the real `printf`
- ✅ Handles `NULL` strings safely — prints `(null)` instead of crashing
- ✅ Handles `NULL` pointers safely — prints `0x0`
- ✅ Handles `INT_MIN` correctly (via `long` in `ft_putnbr`)
- ✅ Recursive number conversion — no buffers, no `malloc`
- ✅ Bonus: `#`, `+`, and space flags, including repeated flags (`%##x`, `%++d`)
- ✅ Strict build: `cc -Wall -Wextra -Werror`
- ✅ Clean, one-file-per-conversion layout — easy to read, test, and extend

---

## Supported Conversions

| Specifier | Argument type | Output | Example | Result |
| :---: | :--- | :--- | :--- | :--- |
| `%c` | `int` | A single character | `ft_printf("%c", 'A')` | `A` |
| `%s` | `char *` | A string | `ft_printf("%s", "42")` | `42` |
| `%s` | `NULL` | `(null)` | `ft_printf("%s", NULL)` | `(null)` |
| `%p` | `void *` | A pointer address in lowercase hex, prefixed with `0x` | `ft_printf("%p", ptr)` | `0x7ffeee…` |
| `%p` | `NULL` | `0x0` | `ft_printf("%p", NULL)` | `0x0` |
| `%d` / `%i` | `int` | A signed decimal integer | `ft_printf("%d", -42)` | `-42` |
| `%u` | `unsigned int` | An unsigned decimal integer | `ft_printf("%u", 4294967295)` | `4294967295` |
| `%x` | `unsigned int` | Hexadecimal, lowercase | `ft_printf("%x", 255)` | `ff` |
| `%X` | `unsigned int` | Hexadecimal, uppercase | `ft_printf("%X", 255)` | `FF` |
| `%%` | — | A literal percent sign | `ft_printf("100%%")` | `100%` |

### Return value

```c
int ft_printf(const char *format, ...);
```

Returns the total number of characters written to stdout — the same contract as `printf`.

```c
int n = ft_printf("Hello %s!\n", "42");
// prints: Hello 42!
// n == 10
```

---

## Bonus Flags

Build with `make bonus` to enable the bonus version in `bonus/`.

| Flag | Applies to | Effect | Example | Result |
| :---: | :--- | :--- | :--- | :--- |
| `#` | `%x`, `%X` | Prefix `0x` / `0X`, only if the value is non-zero | `ft_printf("%#x", 255)` | `0xff` |
| `#` | `%x`, `%X` | Prefix `0x` / `0X`, only if the value is non-zero | `ft_printf("%#X", 255)` | `0XFF` |
| `+` | `%d`, `%i` | Always show the sign, even for positive numbers | `ft_printf("%+d", 42)` | `+42` |
| ` ` (space) | `%d`, `%i` | A leading space for positive numbers, `-` for negative | `ft_printf("% d", 42)` | ` 42` |

Repeated flags are skipped and treated as one, e.g. `%##x` behaves like `%#x`, and `%++d` behaves like `%+d`.

> In the bonus build, the flag is consumed with a copy of the `va_list` (`va_copy`), so the flag handler and the value printer each read the argument correctly.

---

## Installation

### Requirements

- A C compiler: `cc` / `gcc` / `clang`
- `make`
- `ar` (for creating the static library)
- Linux or macOS — no external dependencies

### Clone

```bash
git clone https://github.com/mgarouj/ft_printf.git
cd ft_printf
```

### Build

```bash
make          # mandatory part  -> libftprintf.a
make bonus    # bonus part, with # + space flags -> libftprintf.a
```

| Target | What it does |
| :--- | :--- |
| `make` / `make all` | Compile the mandatory sources and create `libftprintf.a` |
| `make bonus` | Compile the `bonus/` sources and create `libftprintf.a` with flag support |
| `make clean` | Remove all `.o` object files |
| `make fclean` | Remove object files and `libftprintf.a` |
| `make re` | `fclean` + `all` — a full rebuild from scratch |

> **Note:** `make bonus` replaces the library with the bonus build. Run `make re` if you want to go back to the mandatory build.

---

## Usage

### 1. Include the header

```c
#include "ft_printf.h"
```

For the bonus build, include `bonus/ft_printf_bonus.h` instead — the function prototype is identical:

```c
int ft_printf(const char *format, ...);
```

### 2. Link the library

```bash
cc main.c libftprintf.a -o demo
./demo
```

Or compile the sources directly:

```bash
cc -Wall -Wextra -Werror main.c ft_printf.c ft_putchar.c ft_putstr.c \
   ft_putnbr.c ft_put_unsigned.c ft_put_hex.c ft_put_pointer.c -o demo
```

### 3. Example program

```c
#include "ft_printf.h"

int main(void)
{
    int n;

    n = ft_printf("Hello %s! %d in hex is %#x\n", "42", 255, 255);
    ft_printf("printed %d chars\n", n);
    ft_printf("char: %c | string: %s | null: %s\n", 'A', "hello", NULL);
    ft_printf("pointer: %p | unsigned: %u | HEX: %X\n", (void *)0, 42, 255);
    ft_printf("percent: %% | plus: %+d | space: % d\n", 42, 42);
    return (0);
}
```

**Expected output** (bonus build — `%#x`, `%+d`, and `% d` need `make bonus`):

```text
Hello 42! 255 in hex is 0xff
printed 29 chars
char: A | string: hello | null: (null)
pointer: 0x0 | unsigned: 42 | HEX: FF
percent: % | plus: +42 | space:  42
```

---

## How It Works

```
ft_printf("Hello %s, %d\n", "42", 42)
        │
        ▼
  Scan the format string character by character
        │
        ├─ ordinary char ──► ft_putchar() ──► write(1, &c, 1)
        │
        └─ '%' found ──► read the next char as a conversion
                          │
                          ├─ 'c' ──► ft_putchar(va_arg(args, int))
                          ├─ 's' ──► ft_putstr(va_arg(args, char *))
                          ├─ 'p' ──► ft_put_pointer(va_arg(args, void *))
                          ├─ 'd'/'i' ──► ft_putnbr(va_arg(args, int))
                          ├─ 'u' ──► ft_put_unsigned(va_arg(args, unsigned int))
                          ├─ 'x'/'X' ──► ft_put_hex(va_arg(args, unsigned int), upper)
                          └─ '%' ──► ft_putchar('%')
        │
        ▼
  Add up every write() return value
        │
        ▼
  Return the total character count
```

Key implementation details:

- **Variadic arguments:** `va_start` / `va_arg` / `va_end` from `<stdarg.h>` read each argument in the exact type its conversion expects.
- **No buffering, no `malloc`:** every helper writes directly with `write(1, …)` and returns how many bytes it wrote, so the total is a simple sum.
- **Recursion for numbers:** `ft_putnbr`, `ft_put_unsigned`, and `ft_put_hex` print the most significant digit first by recursing on `n / 10` (or `n / 16`), then printing `n % 10` (or `n % 16`).
- **Safe `INT_MIN`:** `ft_putnbr` converts the `int` to a `long` before negating it, so `-2147483648` prints correctly.
- **Bonus flags:** `bonus/ft_printf_bonus.c` first checks for `#`, `+`, or space, skips repeated flags, prints the flag output with a `va_copy` of the argument list, then prints the value itself.

---

## Project Structure

```text
ft_printf/
├── ft_printf.c            # format parser & dispatcher (mandatory)
├── ft_printf.h            # public API: ft_printf + all helpers
├── ft_putchar.c           # %c
├── ft_putstr.c            # %s — prints "(null)" for NULL
├── ft_put_pointer.c       # %p — prints "0x..." / "0x0" for NULL
├── ft_putnbr.c            # %d, %i — signed decimal, INT_MIN safe
├── ft_put_unsigned.c      # %u — unsigned decimal
├── ft_put_hex.c           # %x, %X — lowercase / uppercase hex
├── Makefile               # make / make bonus / clean / fclean / re
├── README.md              # this file
├── bonus/                 # bonus version with # + space flags
│   ├── ft_printf_bonus.c  # flag parser (handle_flags, va_copy)
│   ├── ft_printf_bonus.h  # same public API as ft_printf.h
│   ├── ft_putchar_bonus.c
│   ├── ft_putstr_bonus.c
│   ├── ft_put_pointer_bonus.c
│   ├── ft_putnbr_bonus.c
│   ├── ft_put_unsigned_bonus.c
│   └── ft_put_hex_bonus.c
└── exam/                  # standalone exam-style version
    ├── ft_printf.c        # simplified ft_printf — only %c, %s, %d
    └── a.out              # compiled test binary (not part of the library)
```

### API Reference

Declared in `ft_printf.h` (and `bonus/ft_printf_bonus.h`):

```c
int ft_printf(const char *format, ...);
int ft_putchar(int c);
int ft_putstr(char *s);
int ft_put_hex(unsigned long n, int upper);
int ft_putnbr(int n);
int ft_put_pointer(void *p);
int ft_put_unsigned(unsigned int num);
```

All helpers return the number of characters they wrote.

---

## Testing

A quick manual smoke test — build, run, and compare with the real `printf`:

```bash
make re

cat > main.c <<'EOF'
#include <stdio.h>
#include "ft_printf.h"

int main(void)
{
    int a, b;

    a = ft_printf("ft: %c %s %d %i %u %x %X %p %%\n",
                  'A', "hi", -42, 42, 42u, 255, 255, (void *)0);
    b = printf("rl: %c %s %d %i %u %x %X %p %%\n",
               'A', "hi", -42, 42, 42u, 255, 255, (void *)0);
    ft_printf("ft_printf returned %d, printf returned %d\n", a, b);
    ft_printf("null string: %s | null pointer: %p\n", NULL, NULL);
    return (0);
}
EOF

cc -Wall -Wextra -Werror main.c libftprintf.a -o test_ft_printf
./test_ft_printf
```

Test the bonus flags the same way, after `make bonus`:

```bash
make bonus
cc -Wall -Wextra -Werror main.c libftprintf.a -o test_bonus
./test_bonus
# try: %#x, %#X, %+d, %+i, % d, % i, %##x, %++d
```

There is also a minimal exam-style version in `exam/ft_printf.c` — a single-file `ft_printf` supporting only `%c`, `%s`, and `%d`, with its own `main()` for a quick check. It is a learning / exam exercise, not the library.

---

## Limitations

This is a learning re-implementation, not a full `printf`. It intentionally does **not** support:

- Field width (`%5d`, `%-10s`), precision (`%.3f`, `%.5s`), or `*` width / precision
- The `-` and `0` flags, or length modifiers (`l`, `ll`, `h`, `z`, …)
- Floating point (`%f`, `%e`, `%g`) or `%n`
- Behaviour for a trailing lone `%` at the end of the format string: the parser stops and does not print it
- An unknown conversion in the mandatory version prints the character itself (e.g. `%q` prints `q`)

If you need any of those, they are natural next extensions — the dispatcher in `ft_printf.c` is the place to add them.

---

## Contributing

Contributions are welcome — especially tests and edge-case fixes.

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-idea`
3. Keep the build strict: `cc -Wall -Wextra -Werror` must pass with no warnings
4. Test against the real `printf` and compare both output **and** return values
5. Open a pull request with a short description of the change

---

## License

No license file is included in this repository yet. All rights reserved to the author unless a license is added.

---

<div align="center">

Made by **Mohammed Ali Garouj** — [@mgarouj](https://github.com/mgarouj) — at 1337 / 42 Network

If this helped you, ⭐ the repo — and if you spot a bug, open an issue.

</div>
