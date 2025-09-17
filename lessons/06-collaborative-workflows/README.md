# 06. Flujos de trabajo colaborativos

- [Introducción](#introducción)
- [Merge vs Rebase en equipos](#merge-vs-rebase-en-equipos)
- [Cherry-pick con criterio](#cherry-pick-con-criterio)
- [Pull Requests en GitHub (y MRs análogos)](#pull-requests-en-github-y-mrs-análogos)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Compara merge vs rebase, usa cherry-pick de forma responsable y coordina Pull Requests en GitHub (y su equivalente MR en otras plataformas).

## Merge vs Rebase en equipos
Merge preserva la historia tal y como ocurrió, creando commits de fusión que muestran convergencias. Rebase reescribe para lograr una línea recta. A nivel de colaboración, una estrategia mixta funciona bien: rebase en ramas privadas antes de publicar; merge en la rama compartida para conservar el contexto de integración.

## Cherry-pick con criterio
`git cherry-pick` copia uno o varios commits sobre tu rama actual. Es útil para “calentar” un arreglo crítico en una release sin traer todo un feature branch. Evita abusarlo: puede duplicar cambios o introducir divergencias si no se coordina.

```bash
# Aplicar un commit concreto en release
git checkout release/2.1
git cherry-pick <hash>
```

## Pull Requests en GitHub (y MRs análogos)
Los Pull Requests (PR) centralizan revisión, discusión y comprobaciones automáticas. Un buen PR es pequeño, tiene descripción clara, checklist de impactos y enlaza issues. Para crear uno, sube una rama y abre comparación contra la base. Aprovecha `Draft PRs` cuando aún faltan pruebas o documentación.

En plataformas con Merge Requests (MR) el concepto es equivalente, aunque la terminología cambie. Lo importante es la disciplina de revisión y CI.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows" target="_blank">Pro Git: Branching</a>
- <a href="https://git-scm.com/docs/git-cherry-pick" target="_blank">git cherry-pick</a>
- <a href="https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests" target="_blank">GitHub: About pull requests</a>
- <a href="https://www.atlassian.com/git/tutorials/merging-vs-rebasing" target="_blank">Atlassian: Merge vs Rebase</a>
