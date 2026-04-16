# Test ft_printf
## What does it test?
These tests cover everything from base cases (%+(c,s,p,d,i,u,x,X,%)) to edge cases such as a percentage at the end, a null %p, and a null string.
## Instructions
### 1. Compilar la librería principal y libft:
```bash
make
```
   
### 2. Compilar el ejecutable de tests:
```bash
gcc -Wall -Wextra -Werror tests_ft_printf/test_runner.c tests_ft_printf/test_basic.c tests_ft_printf/test_edge_cases.c tests_ft_printf/test_invalid.c tests_ft_printf/test_precision.c libftprintf.a -Llibft -lft -o test_ft_printf
```
### 3. Ejecutar los tests:
```bash
./test_ft_printf
```
