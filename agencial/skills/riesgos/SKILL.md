---
name: riesgos
description: Contrasta hipótesis de acusación y defensa, detecta sesgos y documenta riesgos residuales del análisis penal preliminar para revisión humana.
---

# Contraste bilateral · propuesta v0.1

Depende de [FASE-1](../../FASE-1.md) y de las cuestiones y extremos de `juridica`. Base: [fuentes](../../fuentes.md), W fases 3–7 e instrumentos 2–7, V I–VII, I §6.1, T §2.2.9. Sin servicios externos. No sustituye el análisis jurídico, el TSA ni la decisión humana.

**Entrada:** unidades U, preguntas, P y F localizadas, cronología, límites de acceso, análisis jurídico y pendientes. ¿Qué conclusión sería más dañina si fuera errónea? ¿Qué dato sería esperable bajo una explicación pero no bajo las otras? Si falta una premisa esencial, identifica Q y devuelve a `juridica`; no inventes evidencia.

## Matriz y mapas

1. Numera elementos y proposiciones. Formula al menos tres hipótesis cuando haya sustento, incluida la más adversa. Explicita predicciones, dato incompatible y criterio de descarte de cada una. Si solo hay base para menos, explica la laguna. Sin acusación, rotula la versión adversa como hipótesis, no como posición fiscal real.
2. Cruza cada elemento con cada hipótesis. Separa fuentes originarias de copias. Explica si apoya, contradice, admite alternativa o no discrimina; evita contar repeticiones como refuerzo. Mantén aparte relato, rumores y contexto. Valora cualitativamente cada eslabón en registro interno; sin rangos de éxito ni puntuación TSA. No traslades juicios de credibilidad al control de suficiencia.

```text
H-__ | formulación __ | P de sustento __ | predicción __ | refutador __ | estado y motivo __
Elemento F/P-__ | H1 __ | H2 __ | H3 __ | consistencia __ | discriminante __ | vacío Q-__
Mapa acusación: F-__ testimonio/indicio → P-__ → regla __ [respaldo __; excepción __] → extremo __
Mapa defensa:   F-__ testimonio/indicio → P-__ → regla __ [respaldo __; excepción __] → extremo __
Rama __ | fuerza y razón __ | objeción más fuerte __ | réplica __ | cambio si falla __
```

3. Dibuja ambos mapas por unidad repitiendo ramas; une premisas necesarias con `Y`, alternativas independientes con `O` y marca contradicción con `↛`. Sin elemento o regla explícita marca **conjetura**. Presenta la mejor tesis de cada parte, incluso si debilita la lectura inicial. Si el mismo dato encaja en ambas, pregunta qué comprobación lícita podría diferenciarlas.

## Sesgos y revisión

Aplica a ambas lecturas los siete indicios de V: fijación temprana, alternativas internas abandonadas, profundidad asimétrica, diligencias negadas o ignoradas, corroboración circular, anomalías justificadas a posteriori y acusación que solo reproduce el acta. Si falta acusación, su comparación es `NO OBSERVABLE`; tampoco supongas silencio por falta de acceso. Separa posible sesgo cognitivo de hipótesis instrumental: el patrón no demuestra intención.

```text
Señal __ | lado __ | observada/no observada/no observable __ | fecha, folio, F originaria __
  explicación inocua __ | dato contrario __ | diligencia solicitada __ | respuesta/silencio y corte __
Riesgo R-__ | indicio F/P __ | impacto __ | incertidumbre __ | urgencia y motivo __
  mitigación lícita para valorar __ | residual __ | responsable __ | próxima fecha __
Revisión __ | versión y fecha __ | revisor __ | fracaso supuesto y causas __ | objeción __
  cambio o razón para no cambiar __ | H descartada y motivo __ | previsión y contraste posterior __
```

Pregunta al revisor adversarial: «Supón que la conclusión falló. ¿Qué pieza omitimos, qué explicación rival resistió y qué inferencia cedió?». Devuelve objeciones al análisis, registra cambios sustantivos para Dirección y no simules una revisión humana. Prioriza por urgencia, impacto e incertidumbre razonados, no por valor económico. Escala inmediatamente riesgos para libertad, vencimiento, pérdida de evidencia o confidencialidad según el protocolo común.

**Cierre:** entrega matriz, mapas, registro de señales, riesgos, revisión pendiente o documentada y Q priorizadas. Cada riesgo debe tener fuente, acción propuesta, responsable y fecha o solicitud explícita de asignación. Si persiste un vacío decisivo, bloquea la conclusión afectada. No adoptes estrategia ni decidas aceptación.
