# Escenario ilustrativo: portal editorial Drupal

## Contexto

Se requiere un portal editorial basado en Drupal que publique artículos y soporte un flujo de revisión editorial.

## Requerimientos

- Publicar artículos.
- Gestionar categorías.
- Identificar autores.
- Incorporar imagen destacada.
- Manejar fecha de publicación.
- Tener estados de borrador, revisión y publicación.
- Exponer contenido mediante API.
- Utilizar componentes alineados con un sistema de diseño.
- Considerar mantenibilidad, seguridad, escalabilidad y despliegue.

## Prompt

> Actúa como arquitecto de software especializado en Drupal. Diseña una propuesta para un portal editorial que publique artículos con título, resumen, cuerpo, autor, categoría, imagen destacada y fecha de publicación. Debe existir un flujo de borrador, revisión y publicación; la información debe poder consumirse por API; y la interfaz debe reutilizar componentes del sistema de diseño. Considera mantenibilidad, seguridad, escalabilidad y despliegue. No inventes módulos ni capacidades: marca todo supuesto que requiera verificación. Entrega: modelo de contenido, módulos o capacidades, permisos, estrategia de theming, alternativas de infraestructura, riesgos y decisiones pendientes.

## Salida arquitectónica esperada

### Modelo de contenido
Tipo de contenido **Artículo** con campos para título, resumen, cuerpo, autor, categoría, imagen destacada y fecha.

### Flujo editorial
Estados de borrador, revisión y publicación con roles diferenciados.

### Integración
Exposición controlada mediante API.

### Presentación
Componentes reutilizables y alineación con sistema de diseño mediante SDC.

### Infraestructura
Evaluar despliegue administrado escalable o infraestructura propia según carga y restricciones.

### Gobierno
Configuración versionada, ADR, revisión técnica y pipeline de validación.

## Propósito del escenario

Este escenario no constituye una validación experimental. Su función es mostrar cómo la arquitectura propuesta organiza entradas, prompts, conocimiento, validación y resultados.
