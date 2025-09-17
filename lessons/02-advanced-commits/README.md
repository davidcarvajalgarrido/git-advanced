# 02. Commits avanzados: amend, reset, revert y add -p

- [Introducción](#introducción)
- [Pulir el último commit con `--amend`](#pulir-el-último-commit-con-`-amend`)
- [`reset` en sus tres sabores](#`reset`-en-sus-tres-sabores)
- [Revertir de forma segura con `git revert`](#revertir-de-forma-segura-con-`git-revert`)
- [Granularidad con `git add -p`](#granularidad-con-`git-add-p`)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Refina commits existentes, vuelve atrás con control y prepara parches granulares para mantener un historial limpio y útil.

## Pulir el último commit con `--amend`
`git commit --amend` reescribe el último commit para corregir mensaje o contenido. Úsalo antes de compartir con remoto: cambiarás el ID del commit y necesitarás push forzado si ya lo publicaste. En equipos, establece la regla: *amend solo en commits no publicados* para evitar confusión en otros clones.

```bash
# Añadir un archivo olvidado al último commit
git add README.md
git commit --amend --no-edit

# Solo corregir el mensaje
git commit --amend -m "docs: aclara instalación en Linux"
```

## `reset` en sus tres sabores
`git reset` mueve la referencia actual (HEAD) y opcionalmente ajusta el índice y el directorio de trabajo. Con `--soft`, solo cambia la referencia; con `--mixed` (por defecto), resetea el índice; con `--hard`, descarta también el trabajo no guardado. Entender estas capas evita pérdidas.

```bash
# Deshacer el último commit, dejando cambios en staging
git reset --soft HEAD~1

# Sacar cambios del staging pero mantenerlos en archivos
git reset HEAD

# Volver al estado exacto del último commit (cuidado)
git reset --hard HEAD
```

## Revertir de forma segura con `git revert`
A diferencia de `reset`, `git revert` crea un nuevo commit que “deshace” otro, preservando el historial y colaborando sin sobresaltos. Es la opción correcta en ramas compartidas.

```bash
# Revertir un commit concreto
git revert 1a2b3c4d

# Revertir una secuencia sin abrir editor
git revert --no-edit 1a2b3c4d..5e6f7a8b
```

## Granularidad con `git add -p`
Los commits pequeños y coherentes facilitan revisiones y bisect. Con `git add -p` seleccionas fragmentos (hunks) interactivos, separando cambios no relacionados. Puedes dividir hunks, editarlos y decidir qué entra ahora y qué luego.

```bash
# Modo interactivo por fragmentos
git add -p

# Editar un hunk para excluir líneas
e  # dentro del prompt de -p
```

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://git-scm.com/docs/git-commit" target="_blank">git commit</a>
- <a href="https://git-scm.com/docs/git-reset" target="_blank">git reset</a>
- <a href="https://git-scm.com/docs/git-revert" target="_blank">git revert</a>
- <a href="https://git-scm.com/docs/git-add" target="_blank">git add (patch mode)</a>
