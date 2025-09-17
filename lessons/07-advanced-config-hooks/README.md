# 07. Configuración avanzada y personalización

- [Introducción](#introducción)
- [Perfiles y niveles de configuración](#perfiles-y-niveles-de-configuración)
- [Alias que ahorran tiempo](#alias-que-ahorran-tiempo)
- [Hooks para calidad](#hooks-para-calidad)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Afina tu `.gitconfig`, crea alias productivos y automatiza comprobaciones con hooks para elevar la calidad del código.

## Perfiles y niveles de configuración
Git carga configuración por niveles: sistema, global y local. Entender la precedencia evita sorpresas. Centraliza opciones globales en `~/.gitconfig` y sobreescribe localmente cuando el proyecto lo requiera. Variables como `pull.rebase`, `init.defaultBranch` o `core.autocrlf` influyen en hábitos y portabilidad.
```bash
git config --global init.defaultBranch main
git config --global pull.rebase false
git config --local  core.autocrlf input
```

## Alias que ahorran tiempo
Alias bien pensados reducen fricción. Empieza por inspección del historial y resolución de conflictos. Documenta tus alias en el repo para alinear al equipo.

```bash
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.unstage "reset HEAD --"
git config --global alias.fix "commit --fixup"
```

## Hooks para calidad
Los hooks son scripts que se ejecutan en eventos del ciclo de vida. Un `pre-commit` puede bloquear código sin formato; `pre-push` puede impedir subir tests que no pasan. Mantenlos idempotentes, rápidos y con mensajes claros. Considera herramientas como linters, pero no supongas que todos los colaboradores comparten el entorno: ofrece alternativas en CI.

```bash
# .git/hooks/pre-commit (ejemplo simple)
#!/usr/bin/env bash
set -e
echo "Ejecutando verificación rápida..."
npm run lint
```

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://git-scm.com/docs/git-config" target="_blank">git config</a>
- <a href="https://git-scm.com/docs/githooks" target="_blank">githooks</a>
- <a href="https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration" target="_blank">Pro Git: Customizing Git</a>
