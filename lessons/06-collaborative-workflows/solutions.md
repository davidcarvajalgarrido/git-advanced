# Lección 6 — Soluciones

## Ejercicio 1: Buenas prácticas en acción

```bash
# Rebase antes del push
git switch -c feature/api
# ... 3 commits ...
git fetch origin
git rebase origin/main
git push -u origin feature/api --force-with-lease

# Merge en main (acción final en GitHub UI), luego:
git checkout main
git pull
git log --graph --oneline --decorate --all

# Cherry-pick crítico
git checkout release/x.y
git cherry-pick <hash>
git tag -a vX.Y.Z -m "Release X.Y.Z"
git push origin release/x.y vX.Y.Z
```
