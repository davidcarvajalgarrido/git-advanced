# Lección 4 — Soluciones

## Ejercicio 1: Comandos de referencia

```bash
git tag -a v1.1.0 -m "Release 1.1.0"
git push origin v1.1.0

git format-patch -2 -o patches/
git am patches/*.patch

git branch -D tmp/experimento
git reflog
git branch tmp/experimento <hash-encontrado>
```
