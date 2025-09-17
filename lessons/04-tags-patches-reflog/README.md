# 04. Etiquetas anotadas, parches y reflog

- [Introducción](#introducción)
- [Etiquetas ligeras vs anotadas](#etiquetas-ligeras-vs-anotadas)
- [Intercambio por parches](#intercambio-por-parches)
- [Recuperación con reflog](#recuperación-con-reflog)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Marca hitos con etiquetas ricas, comparte cambios como parches y recupera trabajo aparentemente perdido con reflog.

## Etiquetas ligeras vs anotadas
Las etiquetas marcan puntos relevantes: versiones, entregas, hitos. Las ligeras son punteros simples; las anotadas incluyen autor, fecha y mensaje, y pueden firmarse. Para releases y auditoría, prefiere anotadas.

```bash
# Etiqueta anotada
git tag -a v2.0.0 -m "Release 2.0.0"

# Publicar tags
git push origin v2.0.0
git push --tags  # todas (úsalo con criterio)
```

## Intercambio por parches
`git format-patch` genera archivos de correo/parche a partir de commits; `git am` los aplica preservando autoría y metadatos. Esto es útil cuando no hay acceso directo al remoto o se necesita revisión por correo.

```bash
# Generar parches para los últimos 3 commits
git format-patch -3 -o out/patches

# Aplicarlos en otra copia/ramo
git am out/patches/0001-*.patch
```

## Recuperación con reflog
`git reflog` registra movimientos de HEAD y referencias locales. Aunque pierdas una rama o resetees duro, el reflog conserva “saltos” durante un tiempo configurable. Con el hash encontrado, puedes recrear ramas o restaurar trabajo.

```bash
git reflog
# Restaurar una rama borrada
git branch restore/feature 1a2b3c4d
```

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://git-scm.com/docs/git-tag" target="_blank">git tag</a>
- <a href="https://git-scm.com/docs/git-format-patch" target="_blank">git format-patch</a>
- <a href="https://git-scm.com/docs/git-am" target="_blank">git am</a>
- <a href="https://git-scm.com/docs/git-reflog" target="_blank">git reflog</a>
