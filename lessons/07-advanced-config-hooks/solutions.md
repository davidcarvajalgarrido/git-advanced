# Lección 7 — Soluciones

## Ejercicio 1: Configuraciones y hooks de ejemplo

```bash
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.unstage "reset HEAD --"
git config --global alias.fix "commit --fixup"
git lg

# pre-commit
cat > .git/hooks/pre-commit <<'EOF'
#!/usr/bin/env bash
set -e
echo "[pre-commit] Lint en curso..."
npm run lint
EOF
chmod +x .git/hooks/pre-commit

# pre-push
cat > .git/hooks/pre-push <<'EOF'
#!/usr/bin/env bash
set -e
echo "[pre-push] Ejecutando tests..."
npm test -q
EOF
chmod +x .git/hooks/pre-push

git config --local pull.rebase true
git config --list --show-origin | grep pull.rebase
```
