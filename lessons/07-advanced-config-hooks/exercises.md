# Lección 7 — Ejercicios

## Ejercicio 1: Crear y compartir alias útiles

1. Define `lg`, `unstage` y `fix` en tu `~/.gitconfig`.
2. Ejecuta `git lg` para visualizar el grafo.
3. Documenta los alias en el README del proyecto.

## Ejercicio 2: Pre-commit que impide formateo incorrecto

1. Crea `.git/hooks/pre-commit` con un linter o formatter.
2. Hazlo ejecutable y prueba un commit que viole la regla.
3. Ajusta el script para mostrar mensajes de ayuda.

## Ejercicio 3: Config por proyecto

1. En un repo, cambia `pull.rebase` localmente y comprueba su efecto.
2. Define un `.editorconfig` (opcional) y explica su relación con diffs limpios.
3. Verifica variables efectivas con `git config --list --show-origin`.

## Ejercicio 4: Hook pre-push con tests rápidos

1. Crea `.git/hooks/pre-push` que ejecute `npm test -q`.
2. Intenta `git push` con una prueba fallando y observa el bloqueo.
3. Corrige las pruebas y vuelve a empujar.
