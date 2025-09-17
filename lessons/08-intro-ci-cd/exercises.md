# Lección 8 — Ejercicios

## Ejercicio 1: Crear un workflow de tests

1. Añade `.github/workflows/ci.yml` con trabajo de tests similar al ejemplo.
2. Abre un PR y verifica que el check se ejecuta y pasa.
3. Protege `main` para requerir el check antes de merge (GitHub Settings).

## Ejercicio 2: Añadir caché de dependencias

1. Extiende el workflow incorporando `actions/cache` para `~/.npm`.
2. Abre un segundo PR y observa la mejora de tiempos.
3. Documenta en el README cómo correr las pruebas localmente.

## Ejercicio 3: Pipeline de build y artefactos

1. Añade un job `build` que compile y suba artefactos (por ejemplo, `dist/`).
2. Configura que `build` dependa de `test`.
3. Verifica que los artefactos quedan disponibles en la UI del run.
