# Lección 3 — Ejercicios

## Ejercicio 1: Guardar y recuperar trabajo con stash

1. Crea cambios en dos archivos sin commitear.
2. Guárdalos con `git stash push -m "wip: prueba"`.
3. Cambia de rama, vuelve y aplica con `git stash pop`.

## Ejercicio 2: Rebase sobre main para linearizar

1. Crea una rama `feature/x` con 3 commits.
2. Actualiza `main` desde remoto y ejecuta `git rebase origin/main`.
3. Resuelve un conflicto (si aparece) y continúa con `git rebase --continue`.

## Ejercicio 3: Squash de commits ruidosos

1. En `feature/x`, lanza `git rebase -i HEAD~3`.
2. Convierte dos commits menores en `fixup` respecto al principal.
3. Verifica el resultado con `git log --oneline`.

## Ejercicio 4: Bisect manual

1. Identifica una versión buena (tag `v1.0.0`) y marca otra mala (HEAD).
2. Ejecuta `git bisect start`, `git bisect bad`, `git bisect good v1.0.0`.
3. Compila/prueba en cada paso marcando `good` o `bad` hasta aislar el commit.

## Ejercicio 5: Bisect automatizado

1. Escribe un script `test.sh` que devuelva 0 si la prueba pasa y 1 si falla.
2. Ejecuta `git bisect run ./test.sh`.
3. Anota el commit reportado como culpable.

## Ejercicio 6: Aplicar parcialmente un stash

1. Crea un stash con cambios múltiples.
2. Aplica solo el índice con `git checkout -p stash@{0} -- <ruta>` para un archivo.
3. Comprueba diferencias con `git diff`.
