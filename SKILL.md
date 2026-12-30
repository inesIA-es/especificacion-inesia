---
name: especificacion_inesia
description: "Convertir una idea vaga de Jose en especificación de producto para campusIA, presupuestIA, detectIA o inesIA: problema, objetivos medibles, no-objetivos, historias de usuario, requisitos P0/P1/P2 con criterios de aceptación y preguntas abiertas, antes de programar. Usar cuando Jose proponga una función o proyecto nuevo."
---

# Especificación de producto inesIA

Skill propia creada el 2026-12-30 adaptando la idea de Write Spec de Anthropic
(knowledge-work-plugins, Apache-2.0), reescrita para los proyectos de Jose.
No se instala nada externo ni se conectan herramientas por esta vía.

## Cuándo usarla

- Jose propone una función, producto o cambio grande en campusIA, presupuestIA,
  detectIA o la web de inesIA.
- Antes de encargar código a Claude Code, Codex o Devin: la especificación es
  el encargo, no un trámite.
- Si la idea es un plan de Jose, primero pasa el formulario intenso y duro;
  la especificación recoge lo decidido, no lo sustituye.

## Procedimiento

1. **Problema en 2-3 frases**: quién lo sufre, con qué frecuencia y qué cuesta
   no resolverlo. Con evidencia si la hay (comentarios, cifras, casos reales);
   si no la hay, se declara hipótesis.
2. **Objetivos medibles (3-5)**: resultados, no salidas. «Reducir el tiempo de
   alta de un curso a la mitad», no «hacer un asistente de alta». Cada objetivo
   responde a «¿cómo sabremos que funcionó?».
3. **No-objetivos (3-5)**: lo que esta versión no hará y por qué. Es la vacuna
   contra que el alcance crezca solo; cada añadido posterior exige quitar algo
   o mover la fecha, y lo decide Jose.
4. **Historias de usuario** agrupadas por persona real del proyecto (alumno,
   taller, administrador, Jose): «Como [persona], quiero [capacidad] para
   [beneficio]». Capacidad, no botón concreto; con casos límite y errores.
5. **Requisitos por prioridad**:
   - **P0 imprescindible**: sin esto no se entrega; si se puede quitar y el
     problema sigue resuelto, no era P0.
   - **P1 mejora cercana**: se hará pronto, no es lista de deseos.
   - **P2 futuro**: fuera de esta versión, pero el diseño no debe cerrarle la
     puerta.
   Cada requisito con criterio de aceptación comprobable: dado/cuando/entonces
   o lista de verificación, incluyendo qué no debe pasar. Nada de «rápido» o
   «fácil» sin cifra.
6. **Métricas**: indicadores tempranos (adopción, tarea completada, tiempo,
   errores) e indicadores tardíos (retención, ingresos, tickets evitados), con
   objetivo, método de medición y fecha de revisión.
7. **Preguntas abiertas** con responsable (Jose, diseño, legal, datos) y marca
   de bloqueante o no. Las que se pueden responder con el contexto no se
   preguntan.
8. **Fases y dependencias**: si no cabe en una entrega, se parte y se
   especifica solo la primera fase.

## Reglas inesIA

- Español de España, lenguaje llano, siglas explicadas.
- Nada de datos inventados: métricas sin base se marcan como hipótesis.
- Gasto, instalación externa o publicación que la especificación implique
  siguen necesitando estimación y OK de Jose; especificarlo no lo autoriza.
- La especificación vive junto al proyecto y se actualiza cuando Jose decide;
  una sola versión viva que declara qué manda.
