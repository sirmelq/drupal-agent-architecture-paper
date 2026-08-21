# Arquitectura conceptual del agente

La arquitectura propuesta organiza el uso de un agente inteligente como apoyo a decisiones arquitectónicas en proyectos Drupal.

El flujo parte del contexto suministrado por el arquitecto o equipo técnico. La información se normaliza, se relaciona con un repositorio de prompts versionables y una base de conocimiento especializada, y luego es procesada por un agente basado en LLM. Antes de considerar una recomendación como válida, la propuesta pasa por una etapa de validación técnica.

El resultado no es una única respuesta automática, sino un conjunto de artefactos revisables: arquitectura Drupal, modelo de contenido, módulos o capacidades, alternativas de infraestructura, criterios de rendimiento y escalabilidad, y recomendaciones de theming y sistema de diseño.

La revisión humana permanece como parte obligatoria del proceso.

## Diagrama Mermaid

```mermaid
flowchart LR

    U[Arquitecto / Equipo Drupal]

    subgraph INPUT["Entrada de contexto"]
        R1[Requerimientos funcionales]
        R2[Requerimientos no funcionales]
        R3[Restricciones de infraestructura]
        R4[Theming y sistema de diseño]
    end

    subgraph AGENT["Agente inteligente de arquitectura"]
        N[Normalizador de requerimientos]
        P[Orquestador de prompts]
        L[Agente basado en LLM]
        V[Validador técnico]
    end

    subgraph KNOWLEDGE["Conocimiento y trazabilidad"]
        KB[Base de conocimiento Drupal]
        PR[Repositorio de prompts versionables]
        ADR[Decisiones arquitectónicas / ADR]
    end

    subgraph OUTPUT["Propuesta arquitectónica"]
        A1[Arquitectura Drupal]
        A2[Modelo de contenido y módulos]
        A3[Cloud / Bare Metal / Híbrido]
        A4[Performance y escalabilidad]
        A5[Theming / SDC / Design System]
    end

    U --> R1
    U --> R2
    U --> R3
    U --> R4

    R1 --> N
    R2 --> N
    R3 --> N
    R4 --> N

    N --> P
    P --> L
    PR --> P
    KB --> L

    L --> V
    V --> ADR

    V --> A1
    V --> A2
    V --> A3
    V --> A4
    V --> A5

    A1 --> U
    A2 --> U
    A3 --> U
    A4 --> U
    A5 --> U

```

## Componentes principales

| Componente | Responsabilidad |
|---|---|
| Interfaz de entrada | Recoge objetivos, alcance, restricciones, tráfico, integración, seguridad, equipo y sistema de diseño. |
| Normalizador de requerimientos | Convierte lenguaje libre en requerimientos funcionales y no funcionales estructurados. |
| Repositorio de prompts | Mantiene plantillas versionadas por tipo de decisión. |
| Base de conocimiento | Conserva documentación oficial, convenciones, ADR y reglas del proyecto. |
| Agente LLM | Relaciona requerimientos con conocimiento y propone alternativas justificadas. |
| Validador técnico | Detecta contradicciones, supuestos no verificados y requisitos no cubiertos. |
| Generador de artefactos | Produce diagramas, ADR, matrices y recomendaciones. |
| Revisión humana | Aprueba, modifica o rechaza la propuesta. |
