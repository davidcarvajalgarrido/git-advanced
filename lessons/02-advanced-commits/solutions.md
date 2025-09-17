# Lección 2 — Soluciones

## Ejercicio 1: Soluciones detalladas

**Amend**  
```bash
echo "# v1" > CHANGELOG.md
git add CHANGELOG.md
git commit -m "docs: añade changelog"
echo "Guía rápida" > README.md
git add README.md
git commit --amend --no-edit
git show --stat --name-only
```

**Reset del índice**  
```bash
echo "a" >> a.txt && echo "b" >> b.txt
git add a.txt b.txt
git reset HEAD
git status
```

**Revert seguro en main**  
```bash
git checkout main
git log --oneline
git revert <hash>
git log --oneline --decorate
```

**Commit por partes con -p**  
```bash
sed -i '' -e 's/foo/bar/' app.js  # o edita manualmente
git add -p
git commit -m "fix: corrige foo→bar en módulo X"
git add -p
git commit -m "refactor: extrae helper Y"
git log --oneline
```
