<div align="center">

# 🖨️ ft_printf

**A re-implementation of the C `printf` function using variadic arguments.**

![Language](https://img.shields.io/badge/language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![School](https://img.shields.io/badge/school-1337%20%7C%2042-000000?style=for-the-badge&logo=42&logoColor=white)
![Bonus](https://img.shields.io/badge/bonus-flags%20%23%20%2B%20space-blueviolet?style=for-the-badge)

</div>

---

## 📖 About

`ft_printf` recreates the behavior of `printf` from `<stdio.h>`. The project teaches how **variadic functions** work in C (`va_start`, `va_arg`, `va_end`) and how to build a clean, extensible format parser. The result is a static library, `libftprintf.a`.

`ft_printf` returns the number of characters printed, just like the original.

## ✨ Supported conversions

| Specifier | Output |
|:---:|---|
| `%c` | A single character |
| `%s` | A string (`(null)` for `NULL`) |
| `%p` | A pointer address in hexadecimal (`0x...`) |
| `%d` / `%i` | A signed decimal integer |
| `%u` | An unsigned decimal integer |
| `%x` | Hexadecimal, lowercase |
| `%X` | Hexadecimal, uppercase |
| `%%` | A literal percent sign |

### ⭐ Bonus flags

| Flag | Effect |
|:---:|---|
| `#` | Prefix `0x` / `0X` for `%x` / `%X` |
| `+` | Always show the sign for `%d` / `%i` |
| ` ` (space) | Leading space for positive `%d` / `%i` |

## 📂 Structure

```
ft_printf/
├── ft_printf.c        # format parser & dispatcher
├── ft_putchar.c       # %c
├── ft_putstr.c        # %s
├── ft_put_pointer.c   # %p
├── ft_putnbr.c        # %d %i
├── ft_put_unsigned.c  # %u
├── ft_put_hex.c       # %x %X
├── bonus/             # version with # + space flags
└── exam/              # standalone exam-style version
```

## 🛠️ Build & use

```bash
git clone https://github.com/mgarouj/ft_printf.git
cd ft_printf
make          # mandatory part -> libftprintf.a
make bonus    # with flags
```

```c
#include "ft_printf.h"

int main(void)
{
    int n = ft_printf("Hello %s! %d in hex is %#x\n", "42", 255, 255);
    ft_printf("printed %d chars\n", n);
}
```

```bash
cc main.c libftprintf.a -o demo && ./demo
```

---

<div align="center">Made with ☕ by <a href="https://github.com/mgarouj">mgarouj</a> at 1337 / 42 Network</div>
