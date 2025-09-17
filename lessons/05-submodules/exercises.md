# Lección 5 — Ejercicios

## Ejercicio 1: Añadir y fijar un submódulo

1. Crea o usa un repo externo como submódulo apuntándolo a `vendor/lib`.
2. Confirma los cambios, verifica `.gitmodules` y el SHA fijado.
3. Clona el repo en otro directorio y ejecuta `git submodule update --init --recursive`.

## Ejercicio 2: Actualizar el submódulo a una versión concreta

1. Entra en `vendor/lib` y muévete a un tag concreto.
2. Vuelve al repo padre, añade el cambio y crea un commit con el nuevo SHA.
3. Comprueba en `git diff` que solo cambia el puntero.

## Ejercicio 3: Eliminar un submódulo correctamente

1. Edita `.gitmodules` y el índice para eliminar la entrada.
2. Elimina la carpeta y confirma los cambios.
3. Verifica que ya no aparece en `git submodule status`.
