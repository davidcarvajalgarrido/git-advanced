# 01. Inspección avanzada del historial y referencias

- [Introducción](#introducción)
- [Referencias y `rev-parse`](#referencias-y-`rev-parse`)
- [Búsqueda inteligente en el historial](#búsqueda-inteligente-en-el-historial)
- [Diffs avanzados para tomar decisiones](#diffs-avanzados-para-tomar-decisiones)
- [Buenas prácticas y errores comunes](#buenas-prácticas-y-errores-comunes)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Aprende a moverte con precisión por el DAG de Git: referencias simbólicas, búsqueda en logs y comparaciones detalladas para entender no solo qué cambió, sino por qué y cuándo.

## Referencias y `rev-parse`
Antes de hacer búsquedas complejas, conviene entender cómo Git nombra los puntos del historial. HEAD es una referencia simbólica al commit actual, y los nombres como `main`, `feature/x` o `v1.2.0` apuntan a objetos concretos. `git rev-parse` es el “intérprete” de estas referencias: traduce alias humanos a SHA-1/2 y permite componer expresiones. Cuando escribes `HEAD~2`, estás navegando por padres en el grafo; cuando usas `^` seleccionas padres específicos en merges.

`rev-parse` no solo resuelve hashes; también valida y normaliza rutas y muestra exactamente qué está entendiendo Git. Esto evita errores sutiles cuando encadenamos comandos en scripts o cuando queremos fijar un commit concreto en documentos o pipelines.

Ejemplos comentados:
```bash
# Hash abreviado del commit actual
git rev-parse --short HEAD

# Segundo padre de un merge (útil para comparar ramas integradas)
git rev-parse HEAD^2

# SHA completo de una etiqueta anotada (desreferenciando)
git rev-parse v1.0.0^{commit}
```

## Búsqueda inteligente en el historial
Leer el historial no es solo listar commits: es responder preguntas. ¿Cuándo se introdujo una línea? ¿Quién cambió un archivo y por qué? `git log` ofrece filtros por autor, fecha, mensaje y rutas, además de formatos personalizados que ayudan a auditar cambios y a preparar releasings.

Podemos combinar filtros para acotar resultados y usar `-S` y `-G` para localizar adiciones o coincidencias de regex en el contenido. El formato `--pretty` permite integrar el resultado en herramientas externas o reportes.

Ejemplos:
```bash
# Commits que modificaron la constante TIMEOUT
git log -S 'TIMEOUT' -- source/config.js

# Mensajes compactos con fecha relativa y autor
git log --oneline --decorate --graph --date=relative --pretty="format:%C(auto)%h %d %s (%cr) <%an>"

# Commits desde una fecha y de un autor concreto
git log --since="2024-01-01" --author="A. García"
```

## Diffs avanzados para tomar decisiones
`git diff` compara árboles en casi cualquier combinación: tu directorio de trabajo con el índice, el índice con el último commit, o dos commits arbitrarios. Cuando decides si fusionar, rebasear o revertir, la granularidad del diff es clave. Opciones como `--word-diff` ayudan en archivos de texto largos; `--ignore-space-at-eol` evita ruido; y los contextos `-U` ajustan cuánto “alrededor” vemos de cada cambio.

También podemos limitar el diff a rutas o tipos de archivo, y activar algoritmos como `--patience` para obtener parches más legibles en refactorizaciones.

Ejemplos:
```bash
# Cambios no indexados (working vs index)
git diff

# Cambios preparados para commit (index vs HEAD)
git diff --cached

# Comparar dos referencias con más contexto
git diff -U5 main...feature/login

# Mostrar diferencias por palabras, ignorando espacios al final
git diff --word-diff --ignore-space-at-eol HEAD~1 HEAD
```

## Buenas prácticas y errores comunes
Cuando el historial crece, la claridad gana. Prefiere mensajes descriptivos, anota decisiones en el cuerpo del commit y usa etiquetas para marcar hitos. Evita depender de hashes abreviados en documentación externa; fija referencias simbólicas o hashes completos cuando sea crítico. Y recuerda: buscar primero, cambiar después. Una buena inspección reduce retrabajo y conflictos.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://git-scm.com/docs/git-rev-parse" target="_blank">git rev-parse</a>
- <a href="https://git-scm.com/docs/git-log" target="_blank">git log</a>
- <a href="https://git-scm.com/docs/git-diff" target="_blank">git diff</a>
- <a href="https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History" target="_blank">Pro Git: Git Basics / Viewing History</a>
