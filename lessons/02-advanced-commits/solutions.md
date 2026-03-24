# Lección 2 — Soluciones

## Ejercicio 1: Deshacer staging sin perder trabajo

```bash
echo "a" >> a.txt && echo "b" >> b.txt
git add a.txt b.txt
git reset HEAD
git status
```

Resultado: Los archivos siguen en el working directory pero desaparecen del staging.

## Ejercicio 2: Revertir un commit público

```bash
git checkout main
git log --oneline
git revert <hash>
git log --oneline --decorate
```

Resultado: Se crea un nuevo commit que deshace los cambios del commit indicado, manteniendo el historial completo.

## Ejercicio 3: Cherry-pick de un commit específico

```bash
git checkout -b feature-a main
git checkout -b feature-b main

# En feature-a: hacer cambios
echo "cambios en feature-a" > feature-a.txt
git add feature-a.txt
git commit -m "feat: cambios específicos en feature-a"

# En feature-b: hacer cambios diferentes
git checkout feature-b
echo "cambios en feature-b" > feature-b.txt
git add feature-b.txt
git commit -m "feat: cambios específicos en feature-b"

# Traer un commit de feature-b a feature-a
git checkout feature-a
git cherry-pick <hash-commit-feature-b>
git log --oneline
```

Resultado: El commit específico de feature-b se incorpora a feature-a con un nuevo hash.

## Ejercicio 4: Reset hard para deshacer cambios

```bash
echo "cambio temporal" > newfile.txt
echo "más cambios" >> existente.txt
git add .
git reset --hard HEAD~1
git status
```

Resultado: Vuelve al commit anterior; el working directory está limpio y todos los cambios desaparecen.

## Ejercicio 5: Corregir un commit reciente con amend

```bash
echo "# v1" > CHANGELOG.md
git add CHANGELOG.md
git commit -m "docs: añade changelog"
echo "Guía rápida" > README.md
git add README.md
git commit --amend --no-edit
git show --stat --name-only
```

Resultado: El commit anterior se modifica para incluir el nuevo archivo sin crear un nuevo hash (o creando uno diferente).
