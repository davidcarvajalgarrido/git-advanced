# Lección 6 — Ejercicios

## Ejercicio 1: Rebase antes de publicar

1. Crea `feature/api` con 3 commits.
2. Rebásala sobre `origin/main` y resuelve conflictos si aparecen.
3. Empuja con `--force-with-lease` para actualizar la rama remota.

## Ejercicio 2: Merge limpio en main

1. Abre un PR desde `feature/api` hacia `main` en GitHub (interfaz web).
2. Tras la revisión, realiza un merge sin squash para preservar la historia de integración.
3. Verifica el grafo con `git log --graph --oneline --decorate`.

## Ejercicio 3: Cherry-pick de un fix crítico

1. Desde `release/x.y`, aplica `git cherry-pick <hash-del-fix>`.
2. Si hay conflicto, resuélvelo y continúa con `git cherry-pick --continue`.
3. Etiqueta la release y empuja tag y rama.

## Ejercicio 4: PR pequeño y descriptivo

1. Sube una rama con un cambio mínimo (1–3 commits).
2. Crea un PR con título claro y checklist de riesgos.
3. Marca como Draft hasta que pasen las pruebas.
