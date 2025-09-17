# 05. Submódulos e integración de proyectos

- [Introducción](#introducción)
- [Cuándo usar submódulos](#cuándo-usar-submódulos)
- [Alta, clonación y actualización](#alta-clonación-y-actualización)
- [Buenas prácticas de integración](#buenas-prácticas-de-integración)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Gestiona dependencias de código como submódulos, fija versiones y evita sorpresas al clonar y desplegar.

## Cuándo usar submódulos
Los submódulos permiten incluir otro repositorio como una carpeta fija a un commit concreto. Son útiles cuando necesitas exactitud de versiones y autonomía de ciclos. A cambio, requieren disciplina: hay que inicializarlos, actualizarlos y recordar que apuntan a SHAs, no a ramas móviles.

## Alta, clonación y actualización
Al añadir un submódulo, Git registra su URL y commit en `.gitmodules` y en el índice. Al clonar, es necesario inicializar y actualizar para traer su contenido. Para mantenerlos al día, puedes “avanzar” el puntero y confirmar el cambio en el repo padre.

```bash
git submodule add https://example.com/repo/lib utils/lib
git commit -m "chore: añade submódulo lib"

# Clonado por primera vez
git clone <url-del-repo>
git submodule update --init --recursive

# Avanzar a la última versión de su rama por única vez
cd utils/lib && git fetch && git checkout main && git pull && cd -
git add utils/lib
git commit -m "chore: actualiza lib a <hash>"
```

## Buenas prácticas de integración
Documenta en el README cómo inicializar submódulos, bloquea versiones que hayas probado y evita commits gigantes de “actualización” sin contexto. En CI, recuerda ejecutar `git submodule update --init --recursive` antes de compilar o testear para evitar fallos por carpetas vacías.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://git-scm.com/docs/git-submodule" target="_blank">git submodule</a>
- <a href="https://git-scm.com/book/en/v2/Git-Tools-Submodules" target="_blank">Pro Git: Submodules</a>
