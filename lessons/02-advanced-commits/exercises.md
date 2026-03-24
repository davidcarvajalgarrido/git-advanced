# Lección 2 — Ejercicios

## Ejercicio 1: Deshacer staging sin perder trabajo

1. Modifica dos archivos y añádelos al staging.
2. Ejecuta `git reset HEAD` para sacarlos del índice.
3. Comprueba con `git status` que siguen en el working directory.

## Ejercicio 2: Revertir un commit público

1. Identifica un commit previo en `main` con `git log --oneline`.
2. Ejecuta `git revert <hash>` y verifica el nuevo commit generado.
3. Comprueba que el historial conserva ambos puntos.

## Ejercicio 3: Cherry-pick de un commit específico

1. Crea dos ramas (`feature-a` y `feature-b`) a partir de `main`.
2. Realiza commits diferentes en cada rama.
3. Usa `git cherry-pick <hash>` para traer un commit concreto de `feature-b` a `feature-a`.
4. Verifica con `git log` que el commit se incorporó correctamente.

## Ejercicio 4: Reset hard para deshacer cambios

1. Realiza varios cambios en archivos y crea uno nuevo.
2. Ejecuta `git reset --hard HEAD~1` para volver al commit anterior.
3. Comprueba con `git status` que el working directory está limpio y los cambios desaparecieron.

## Ejercicio 5: Corregir un commit reciente con amend

1. Crea un commit con un archivo `CHANGELOG.md` pero olvida añadir `README.md`.
2. Añade `README.md` y usa `git commit --amend --no-edit` para incorporarlo.
3. Verifica el nuevo hash con `git show --stat`.
