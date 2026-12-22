# OverTheWire Bandit — Level 4 → Level 5

## Objetivo

Encontrar cuál de los archivos dentro de `~/inhere` contiene texto legible para obtener la contraseña de `bandit5`.

## Conexión

```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
```

## Resolución paso a paso

1. **Entrar al directorio `inhere` y listar los archivos**

   ```bash
   cd ~/inhere
   ls
   ```

   Se encuentran diez archivos cuyos nombres empiezan con guion: `-file00` hasta `-file09`.

2. **Identificar el archivo de texto con `file ./-file*`**

   Como los nombres empiezan con `-`, usar `./` evita que el shell o `file` los confundan con opciones. El comodín `*` revisa todos los archivos `-file*` de una sola vez:

   ```bash
   file ./-file*
   ```

   Entre los resultados (la mayoría datos binarios o `data`), `./-file07` destaca como texto legible (`ASCII text`).

3. **Leer la contraseña con `cat -- -file07`**

   Si encadenas comandos como `cat -- -file06; cat -- -file07` y `-file06` no termina con salto de línea o trae caracteres binarios, la salida puede verse pegada en la misma línea. Leer solo el archivo correcto con `--` (para cortar opciones) deja la contraseña limpia:

   ```bash
   cat -- -file07
   ```

   Contraseña obtenida (`bandit5`): `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG`

## Siguiente paso

Sal de la sesión (`exit`) y conéctate como `bandit5` en el puerto `2220` usando la contraseña obtenida.