# 🖨️ ft_printf - Custom printf Implementation in C

A lightweight reimplementation of the standard C `printf` function, built from scratch using variadic arguments and low-level output handling.
This project focuses on format parsing, type handling, and building a reusable formatted output library.

---

## ✨ Overview

`ft_printf` is a custom implementation of the classic `printf` function from the C standard library.

Instead of relying on libc formatting, this project rebuilds formatted printing manually — handling different data types, format specifiers, and argument lists.

The goal is to better understand:

- Variadic functions
- Format string parsing
- Memory-safe output
- Modular library design

According to the project subject, the function must mimic the behavior of the original `printf` and support multiple conversions such as characters, strings, integers, pointers, and hexadecimal values .

---

## 🚀 Features

- ✅ Variadic argument handling using `va_list`
- ✅ Custom format parser
- ✅ Modular printing helpers
- ✅ Static library output (`libftprintf.a`)
- ✅ Clean separation between parsing and printing logic

### Supported Conversions

```
%c  Character
%s  String
%p  Pointer address
%d  Decimal integer
%i  Integer
%u  Unsigned integer
%x  Hexadecimal (lowercase)
%X  Hexadecimal (uppercase)
%%  Percent sign
```

These conversions match the mandatory requirements listed in the subject .

---

## 🧠 How It Works

The implementation follows a simple pipeline:

1. **Parse the format string**

   - Detect `%` tokens
   - Identify conversion specifiers

2. **Retrieve arguments**

   - Use `va_start`, `va_arg`, and `va_end`

3. **Dispatch printing**

   - Send values to helper functions
   - Convert numbers to strings or bases when needed

4. **Write output**

   - Use the `write()` system call for low-level printing

Instead of replicating libc buffering, output is written directly, keeping the implementation lightweight.

---

## 🗂️ Project Structure

```
.
├── ft_printf.c      // Core format parser
├── ft_put.c         // Printing utilities
├── ft_printf.h      // Public interface
├── Makefile
```

### Main Components

- **ft_printf.c**
  Handles parsing and variadic argument processing.

- **ft_put.c**
  Contains helper functions for printing characters, strings, numbers, and hexadecimal values.

- **ft_printf.h**
  Defines prototypes and includes required headers.

---

## ⚙️ Compilation

Build the static library:

```bash
make
```

This generates:

```
libftprintf.a
```

Clean object files:

```bash
make clean
```

Remove everything:

```bash
make fclean
```

Rebuild:

```bash
make re
```

---

## 🧪 Usage Example

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Hello %s!\n", "world");
    ft_printf("Number: %d | Hex: %x\n", 42, 42);
    return (0);
}
```

Compile with:

```bash
cc main.c -L. -lftprintf
```

---

## 🔧 Technical Highlights

### Variadic Functions

The project heavily relies on `va_list` to handle a flexible number of arguments, a core C concept introduced in this exercise .

### Format Parsing

A custom parser scans the format string and routes each conversion to the appropriate handler.

### Static Library Design

The project builds a reusable `.a` archive using `ar`, allowing integration into larger projects.

---

## 📚 Learning Outcomes

This project demonstrates:

- Writing variadic functions in C
- Designing extensible parsers
- Low-level output handling with `write()`
- Structuring reusable libraries
- Mimicking standard library behavior

---

## 📌 Why This Project Matters

Rebuilding `printf` from scratch provides deep insight into how formatted output works internally.

Beyond printing text, it teaches:

- Clean code architecture
- Modular design
- Efficient type handling
- Real-world systems programming concepts

This repository showcases a minimal yet robust implementation suitable for reuse in future C projects.

---

## 📄 License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT). You are free to use, modify, and distribute this project with proper attribution.
