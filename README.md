# Propuesta de arquitectura y diseño de CMS basados en Drupal mediante agentes inteligentes

Repositorio de artefactos conceptuales asociados al paper:

**Propuesta de arquitectura y diseño de CMS basados en Drupal mediante agentes inteligentes: un enfoque en la ingeniería de prompts**

**Autor:** Uscátegui Gutierrez, Melquisedec Abraham

## Objetivo

Este repositorio organiza los artefactos conceptuales de la propuesta arquitectónica planteada en el paper. Su propósito es demostrar cómo los prompts, decisiones arquitectónicas, diagramas y escenarios de uso pueden mantenerse de forma versionable y trazable mediante control de versiones.

## Alcance

La propuesta se plantea como un modelo conceptual y técnico. Este repositorio **no contiene una implementación productiva** del agente, ni integra todavía Copilot, MCP, Jira, Azure DevOps o pipelines de CI/CD.

El alcance actual incluye:

- Arquitectura conceptual del agente.
- Diagrama Mermaid.
- Prompts versionables.
- Registro de decisión arquitectónica (ADR).
- Escenario ilustrativo aplicado a un portal editorial en Drupal.
- Base documental para una futura implementación.

## Estructura

```text
drupal-agent-architecture-paper/
├── README.md
├── docs/
│   ├── arquitectura.md
│   └── arquitectura-agente.mmd
├── prompts/
│   ├── prompt-arquitectura-v1.md
│   └── prompt-validacion-v1.md
├── adr/
│   └── ADR-001-enfoque-monoagente.md
├── examples/
│   └── escenario-articulo.md
└── paper/
    └── README.md
```

## Principios de la propuesta

1. **Trazabilidad:** cada recomendación debe poder relacionarse con un requerimiento, una restricción o un criterio de calidad.
2. **Prompts versionables:** las instrucciones del agente se consideran artefactos técnicos sujetos a control de versiones.
3. **Separación entre generación y validación:** la propuesta generada por el modelo debe revisarse antes de ser aprobada.
4. **Intervención humana:** el agente apoya decisiones; no reemplaza al arquitecto.
5. **Conocimiento controlado:** la arquitectura contempla una base de conocimiento especializada en Drupal.
6. **Evolución futura:** el modelo puede evolucionar hacia esquemas multiagente e integración con MCP, Jira, Azure DevOps y CI/CD.

## Estado

Repositorio conceptual para soporte académico y futura implementación.
