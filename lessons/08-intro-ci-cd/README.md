# 08. Introducción a CI/CD con GitHub/GitLab

- [Introducción](#introducción)
- [De commits a pipelines](#de-commits-a-pipelines)
- [Workflow mínimo en GitHub Actions](#workflow-mínimo-en-github-actions)
- [Buenas prácticas de calidad continua](#buenas-prácticas-de-calidad-continua)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Conecta Git con automatización: valida, empaqueta y publica de forma repetible en cada push o Pull Request.

## De commits a pipelines
CI/CD automatiza comprobaciones y despliegues cada vez que el repositorio cambia. La idea es convertir reglas del equipo en código: si un commit entra, debe compilar, pasar pruebas y cumplir estándares. En GitHub, los workflows viven en `.github/workflows/*.yml`. En entornos similares, el concepto es análogo aunque cambie la sintaxis.

## Workflow mínimo en GitHub Actions
Un pipeline típico se dispara en `push` y `pull_request`, instala dependencias y ejecuta pruebas. Manténlo determinista y rápido: caché, matrices de versiones y pasos claros. Empieza pequeño y evoluciona.

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm test --silent
```

## Buenas prácticas de calidad continua
Mantén los checks como contrato de calidad: lo que no pasa en CI, no se fusiona. Usa matrices para soportar entornos críticos, protege ramas y configura reglas de revisión en PR. Evita flujos frágiles: las pipelines deben ser reproducibles localmente y diagnósticas ante fallos. Para CD, añade etapas separadas, gates manuales y artefactos versionados.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.github.com/en/actions/quickstart" target="_blank">GitHub Actions: Quickstart</a>
- <a href="https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions" target="_blank">GitHub Actions: Workflow syntax</a>
- <a href="https://www.atlassian.com/continuous-delivery/ci-vs-cd" target="_blank">Atlassian: What is CI/CD?</a>
- <a href="TBD" target="_blank">GitLab CI/CD (Referencia)</a>
