# Lección 5 — Soluciones

## Ejercicio 1: Procedimientos recomendados

```bash
git submodule add <url> vendor/lib
git commit -m "chore: añade vendor/lib"
git clone <url> tmp && cd tmp && git submodule update --init --recursive

cd vendor/lib
git checkout v1.2.3
cd -
git add vendor/lib
git commit -m "chore: vendor/lib -> v1.2.3"

# Eliminación
git rm -f vendor/lib
git config -f .gitmodules --remove-section submodule.vendor/lib
git rm --cached vendor/lib
rm -rf .git/modules/vendor/lib
git commit -m "chore: elimina submódulo vendor/lib"
```
