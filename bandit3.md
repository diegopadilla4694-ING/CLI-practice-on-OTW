# OverTheWire Bandit — Level 3 

## Objetivo

Encontrar y leer un archivo oculto dentro del directorio `~/inhere` de `bandit3` para obtener la contraseña de `bandit4`.


## Resolución del problema

1. Primero hice lo mas sencillo entrar al directorio `inhere`.

   ```bash
   cd ~/inhere
   ```

2. Despues revele los archivos ocultos con `ls -la` dentro del directorio `inhere`.

   Un `ls` normal no basta cuando buscas archivos ocultos; `ls -la` muestra todos los archivos inclusive los ocultos a detalle. Ahí aparece `...Hiding-From-You`.

   ```bash
   ls -la
   ```

3. Al final pude revelar lo que hay dentro del archivo oculto con `cat -A`.

   `cat -A` La bandera -A permite mostrar los caracteres especiales haciendo visibles los caracteres de control y finales de la línea.

   ```bash
   cat -A ...Hiding-From-You
   ```


   ## Conclusion

   - El `$` al final es solo el marcador visual de fin de línea de `cat -A`.
   - Un `cat` normal tambien puede mostrarme el contenido `...Hiding-From-You`.




