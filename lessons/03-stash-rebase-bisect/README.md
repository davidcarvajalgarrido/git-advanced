# 03. Stash, rebase (incl. interactivo) y bisect

- [Introducción](#introducción)
- [Aparcar cambios con `git stash`](#aparcar-cambios-con-`git-stash`)
- [Reescritura con `rebase` e interactivo](#reescritura-con-`rebase`-e-interactivo)
- [Encontrar el commit culpable con `bisect`](#encontrar-el-commit-culpable-con-`bisect`)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Aprende a aparcar trabajo temporalmente, reescribir historias de forma segura y detectar el commit que introdujo un fallo con precisión quirúrgica.

## Aparcar cambios con `git stash`
`git stash` guarda el estado del directorio de trabajo y el índice para liberar tu rama. Es ideal cuando necesitas cambiar de contexto sin contaminar la historia. Puedes nombrar stashes, aplicar sin borrar, o extraer solo el índice o el trabajo.

```bash
# Guardar con mensaje
git stash push -m "wip: refactor parser"

# Listar y aplicar
git stash list
git stash apply stash@{0}
# Mover y eliminar en una operación
git stash pop
```

## Reescritura con `rebase` e interactivo
Rebase reubica commits sobre una nueva base, generando IDs nuevos y un historial lineal. En local mejora la lectura; en ramas compartidas, coordina antes de reescribir. El modo interactivo (`-i`) permite reordenar, squash, fixup y editar commits para agrupar cambios y pulir mensajes.

```bash
# Reaplicar tu trabajo encima de main
git fetch origin
git rebase origin/main

# Interactivo sobre los últimos 5 commits
git rebase -i HEAD~5
# En el editor: reordena, 'squash' y 'fixup' según convenga
```

## Encontrar el commit culpable con `bisect`
`git bisect` hace búsqueda binaria entre un commit “bueno” y uno “malo” para aislar el que introdujo un fallo. Automatizar con un script de salida 0/1 acelera el proceso y evita sesgos manuales.

```bash
git bisect start
git bisect bad     # estado actual tiene el bug
git bisect good v1.2.0
# compila/prueba; marca good/bad y repite hasta aislar
git bisect reset
```

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://git-scm.com/docs/git-stash" target="_blank">git stash</a>
- <a href="https://git-scm.com/docs/git-rebase" target="_blank">git rebase</a>
- <a href="https://git-scm.com/docs/git-bisect" target="_blank">git bisect</a>
