# Lección 4 — Ejercicios

## Ejercicio 1: Crear y publicar una etiqueta firmada

1. Configura tu GPG si lo tienes disponible (opcional).
2. Crea `git tag -a v1.1.0 -m "Release 1.1.0"`.
3. Publica la etiqueta con `git push origin v1.1.0`.

## Ejercicio 2: Generar y aplicar un parche

1. En una rama, crea 2 commits y ejecuta `git format-patch -2 -o patches/`.
2. En otra copia del repo, aplica con `git am patches/*.patch`.
3. Verifica autoría y mensajes con `git log`.

## Ejercicio 3: Recuperar una rama borrada

1. Borra una rama local con `git branch -D tmp/experimento`.
2. Encuentra el commit con `git reflog`.
3. Recréala apuntando al hash con `git branch tmp/experimento <hash>`.
