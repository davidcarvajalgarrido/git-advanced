# Lección 2 — Ejercicios

## Ejercicio 1: Corregir un commit reciente con amend

1. Crea un commit con un archivo `CHANGELOG.md` pero olvida añadir `README.md`.
2. Añade `README.md` y usa `git commit --amend --no-edit` para incorporarlo.
3. Verifica el nuevo hash con `git show --stat`.

## Ejercicio 2: Deshacer staging sin perder trabajo

1. Modifica dos archivos y añádelos al staging.
2. Ejecuta `git reset HEAD` para sacarlos del índice.
3. Comprueba con `git status` que siguen en el working directory.

## Ejercicio 3: Revertir un commit público

1. Identifica un commit previo en `main` con `git log --oneline`.
2. Ejecuta `git revert <hash>` y verifica el nuevo commit generado.
3. Comprueba que el historial conserva ambos puntos.

## Ejercicio 4: Crear un commit granular con add -p

1. Realiza cambios no relacionados en el mismo archivo.
2. Usa `git add -p` para seleccionar solo la parte A.
3. Crea el commit y repite para la parte B.
