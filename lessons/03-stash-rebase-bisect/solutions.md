# Lección 3 — Soluciones

## Ejercicio 1: Soluciones y estado final esperado

**Stash básico**
```bash
echo "a" >> src/a.js && echo "b" >> src/b.js
git stash push -m "wip: prueba"
git switch -c hotfix/y
git switch -
git stash pop
git status  # working tree limpio si no hubo conflictos
```

**Rebase lineal**
```bash
git switch -c feature/x
# ... crea 3 commits ...
git fetch origin
git rebase origin/main
# Si conflicto:
git status
# edita archivos, luego:
git add .
git rebase --continue
git log --oneline --decorate --graph
```

**Squash/fixup**
```bash
git rebase -i HEAD~3
# En el editor: 'pick' para el principal, 'fixup' para los ruidosos
git log --oneline -n 2  # ahora un único commit limpio
```

**Bisect manual**
```bash
git bisect start
git bisect bad
git bisect good v1.0.0
# Itera hasta que imprime: "<hash> is the first bad commit"
git bisect reset
```

**Bisect automático**
```bash
cat > test.sh <<'EOF'
#!/usr/bin/env bash
set -e
npm test >/dev/null 2>&1 && exit 0 || exit 1
EOF
chmod +x test.sh
git bisect start
git bisect bad
git bisect good v1.0.0
git bisect run ./test.sh
git bisect reset
```

**Aplicación parcial de stash**
```bash
git stash list
git checkout -p stash@{0} -- src/a.js
git diff  # muestra solo parte aplicada
```
