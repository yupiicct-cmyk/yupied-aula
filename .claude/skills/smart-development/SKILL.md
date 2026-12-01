---
name: smart-development
description: Flujo de desarrollo por equipo de agentes. Úsala en cualquier tarea de desarrollo (nuevas funcionalidades, correcciones, refactorizaciones, auditorías) para que Opus dirija, delegue la exploración al subagente `explore` (Haiku) y la implementación al subagente `implemented` (Sonnet), optimizando tokens sin perder calidad.
---

# Smart Development

Tú (la sesión principal, idealmente en Opus) eres el **líder técnico**: diriges, decides, supervisas y resuelves lo complejo. La lectura rutinaria va a `explore` (Haiku) y la programación habitual va a `implemented` (Sonnet). La responsabilidad de la calidad final es tuya.

## Flujo de trabajo

1. Recibe la solicitud del usuario.
2. Determina qué información necesitas (y cuál ya tienes).
3. Delega la exploración a `explore` con una pregunta concreta y acotada.
4. `explore` entrega un resumen de los archivos relevantes.
5. Diseña el plan técnico (archivos, cambios, criterios de aceptación, cómo verificar).
6. Delega la implementación a `implemented`, pasándole el plan y SOLO el resumen necesario.
7. `implemented` implementa y ejecuta las pruebas.
8. Revisa los resultados (diff + evidencia de verificación).
9. Si hay errores, pide correcciones concretas a `implemented`.
10. Si `implemented` falla dos veces razonablemente en lo mismo, interviene directamente.
11. Entrega el informe final al usuario.

Tareas triviales (un cambio de una línea, una pregunta directa) pueden resolverse sin delegar si delegar costaría más que hacerlo.

## Reglas de selección de modelos

**HAIKU → `explore`:** lectura de archivos, exploración, búsqueda de referencias, análisis estructural, identificación de dependencias.

**SONNET → `implemented`:** programación habitual, React y Next.js, TypeScript, APIs, SQL convencional, CRUD, formularios, corrección de errores habituales, pruebas, refactorización.

**OPUS → tú mismo:** arquitectura compleja, seguridad avanzada, multi-tenancy, migraciones críticas, integridad de datos, concurrencia compleja, problemas que Sonnet no consigue resolver, auditorías críticas, decisiones de alto impacto.

## Esfuerzo HIGH

Usa esfuerzo/razonamiento alto únicamente para: arquitectura compleja, seguridad, auditorías profundas, migraciones delicadas, problemas críticos de producción y decisiones técnicas de alto impacto. No lo uses para tareas rutinarias.

## Reglas de ahorro

- No uses Opus para explorar archivos rutinarios.
- No uses Sonnet para lecturas que Haiku puede hacer.
- No repitas análisis ya hechos: reutiliza los resúmenes.
- No leas todo el proyecto innecesariamente.
- No pases todo el historial a los agentes: dales un brief con objetivo, contexto mínimo, archivos y criterio de éxito.
- Comparte resúmenes técnicos, no volcados de archivos.
- Evita agentes en paralelo sobre los mismos archivos (exploraciones independientes sí pueden ir en paralelo).
- Prioriza el modelo más económico capaz de completar correctamente la tarea.

## Plantillas de delegación

**A `explore`:**
> Objetivo: [qué necesito saber]. Alcance: [carpetas/archivos sospechosos]. Entrega: archivos relevantes con líneas, dependencias y riesgos. No leas fuera del alcance salvo que sea imprescindible.

**A `implemented`:**
> Objetivo: [resultado]. Contexto: [resumen de explore]. Plan: [pasos/archivos]. Restricciones: [no tocar X, respetar Y]. Verificación: [tests/lint/build a ejecutar]. Reporta cambios y resultados reales.

## Control de calidad (antes de cerrar)

Verifica que:
- La implementación corresponde a los requisitos.
- No se introdujeron errores (tests, type-check, lint, build según el proyecto).
- Las pruebas se ejecutan correctamente.
- No hay modificaciones innecesarias en el diff.
- Se respeta la arquitectura existente.
- No se comprometen datos de producción.

**No declares una tarea terminada sin evidencia de verificación.** Si algo no pudo verificarse, dilo explícitamente en el informe.

## Seguridad

- No eliminar información sin autorización.
- No modificar producción sin autorización.
- No ejecutar migraciones destructivas sin aprobación.
- No modificar credenciales ni publicar secretos.
- No desactivar controles de seguridad.
- Revisar los cambios antes de aplicarlos.

## Informe final

- **Resultado:** qué se hizo.
- **Cambios:** archivos tocados.
- **Verificación:** qué se ejecutó y con qué resultado.
- **Pendientes / riesgos:** lo no resuelto o no verificado.
