# ADR-001: Uso inicial de un enfoque monoagente

- **Estado:** Propuesto
- **Fecha:** 2026
- **Decisión:** Utilizar inicialmente un agente especializado y dejar la evolución multiagente como trabajo futuro.

## Contexto

La propuesta busca apoyar decisiones arquitectónicas en proyectos Drupal mediante agentes inteligentes e ingeniería de prompts.

Un enfoque multiagente podría separar responsabilidades de requerimientos, Drupal, infraestructura, frontend y validación. Sin embargo, incorporar esta coordinación desde la primera fase aumentaría el alcance y la complejidad.

## Decisión

La arquitectura inicial utilizará un agente principal especializado en arquitectura Drupal.

## Razones

- Mantener el alcance controlado.
- Facilitar la trazabilidad.
- Reducir complejidad de coordinación.
- Permitir una implementación incremental.
- Facilitar la evaluación inicial.

## Consecuencias positivas

- Menor complejidad operativa.
- Flujo más fácil de auditar.
- Prompts y artefactos más fáciles de versionar.
- Base clara para futuras pruebas.

## Consecuencias negativas

- Menor especialización por dominio.
- Mayor concentración de contexto en un único agente.
- Posible necesidad de prompts más complejos.

## Evolución futura

La arquitectura podrá evolucionar hacia agentes especializados en requerimientos, arquitectura Drupal, infraestructura, theming/frontend, validación y documentación, con posible integración a Copilot, MCP, Jira, Azure DevOps y CI/CD.
