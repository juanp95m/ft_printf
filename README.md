# ft_printf
*(🇪🇸 Español | 🇬🇧 English)*

---

##  Español

`ft_printf` es un proyecto donde implementé mi propia versión de la función estándar `printf` en C. El objetivo es entender en profundidad cómo funciona internamente esta función, gestionando el formateo y la impresión de cadenas, números y otros tipos de datos sin depender de la función original de la librería estándar de C.

### 📚 Descripción
Este proyecto consiste en la creación de una función `ft_printf` que replica el comportamiento de `printf`, permitiendo imprimir texto formateado en la salida estándar. Se soportan múltiples especificadores de formato, manejo de argumentos variables y conversión de tipos.

### Especificadores soportados
- `%c`: Carácter
- `%s`: Cadena de caracteres
- `%d` o `%i`: Entero decimal con signo
- `%u`: Entero decimal sin signo
- `%x` / `%X`: Hexadecimal (minúscula/mayúscula)
- `%p`: Puntero
- `%%`: Imprime el símbolo `%` literal

### 🛠️ Compilación
Asegúrate de tener `gcc` (o `cc`) y `make` instalados.

```bash
git clone https://github.com/TU_USUARIO/ft_printf.git
cd ft_printf
make
```
Esto generará una biblioteca estática `libftprintf.a` y los archivos objeto correspondientes. *(Nota: Recuerda cambiar TU_USUARIO por tu nombre de usuario de GitHub al clonar).*

### 🚀 Uso
Incluye el archivo de cabecera en tu proyecto y enlaza la biblioteca generada:

```c
#include "ft_printf.h"
```
Compila tu código junto con `libftprintf.a`:

```bash
gcc main.c libftprintf.a -o mi_programa
```
Luego, puedes usar `ft_printf` igual que `printf`:

```c
ft_printf("Hola %s, el número es %d\n", "mundo", 42);
```

### 📝 Notas sobre la implementación
- Proyecto desarrollado en C, siguiendo buenas prácticas de manejo de memoria y modularidad.
- Manejo de argumentos variables con `<stdarg.h>`.
- Gestión propia de conversión y formateo de tipos de datos.
- El código es portable y sigue estrictamente las normas de la escuela 42 (Norminette).

### 📂 Estructura del proyecto
*(Adaptada a la estructura raíz de tu repositorio)*
- `*.c`: Archivos fuente del proyecto (ej: `ft_printchar.c`, `ft_printnbr.c`, etc.).
- `ft_printf.h`: Archivo de cabecera.
- `Makefile`: Automatiza la compilación.

---

##  English

`ft_printf` is a project where I implemented my own version of the standard C `printf` function. The goal is to deeply understand how this widely used function works internally, managing formatting and printing of strings, numbers, and other data types without relying on the original C standard library function.

### 📚 Description
This project consists of creating an `ft_printf` function that replicates the behavior of `printf`, allowing formatted text to be printed to the standard output. It supports multiple format specifiers, variable arguments handling, and type conversion.

### Supported specifiers
- `%c`: Character
- `%s`: String of characters
- `%d` or `%i`: Signed decimal integer
- `%u`: Unsigned decimal integer
- `%x` / `%X`: Hexadecimal (lowercase/uppercase)
- `%p`: Pointer
- `%%`: Prints a literal `%` symbol

### 🛠️ Compilation
Make sure you have `gcc` (or `cc`) and `make` installed.

```bash
git clone https://github.com/YOUR_USERNAME/ft_printf.git
cd ft_printf
make
```
This will generate a static library `libftprintf.a` and its corresponding object files. *(Note: Remember to replace YOUR_USERNAME with your GitHub username).*

### 🚀 Usage
Include the header file in your project and link the generated library:

```c
#include "ft_printf.h"
```
Compile your code along with `libftprintf.a`:

```bash
gcc main.c libftprintf.a -o my_program
```
Then, you can use `ft_printf` just like `printf`:

```c
ft_printf("Hello %s, the number is %d\n", "world", 42);
```

### 📝 Implementation Notes
- Project developed in C, following good practices in memory management and modularity.
- Variable arguments handled using `<stdarg.h>`.
- Custom implementation of data type conversion and formatting.
- The code is portable and strictly follows the 42 school coding standards (Norminette).

### 📂 Project Structure
*(Adapted to your repository's flat structure)*
- `*.c`: Source code files (e.g., `ft_printchar.c`, `ft_printnbr.c`, etc.).
- `ft_printf.h`: Header file.
- `Makefile`: Automates the compilation process.
