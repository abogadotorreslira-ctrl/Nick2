---
name: "analisis-causa"
description: "Analiza varios documentos y argumentos jurídicos de una causa o asunto: inventario, cronología con cita exacta, hechos controvertidos, mapa de argumentos propio y contrario, prueba faltante y revisión adversarial. Úsala antes de redactar o contestar."
---

# Análisis de causa con varios documentos y argumentos

Úsala cuando el usuario entregue varios documentos de un mismo asunto (expediente, demanda, contestación, contrato, liquidaciones, cartas, correos, sentencias, dictámenes, el escrito de la contraparte) y pida analizarlos, ordenarlos, preparar una contestación, una réplica, un recurso, una audiencia o una opinión al cliente; también cuando diga "analiza la causa", "qué tenemos", "dónde está débil", "qué nos falta probar", "revisa lo que dice la contraparte".

El análisis precede a la redacción. No se redacta el escrito en el mismo paso: se entrega el análisis, el usuario fija la estrategia y recién entonces se redacta.

## Principio

Un análisis que mezcla en un solo resumen lo que dice cada documento pierde la trazabilidad, y ahí se cuelan los errores: un monto de un documento atribuido a otro, una afirmación de la contraparte tratada como hecho probado. Por eso cada documento se lee por separado y deja una ficha con citas exactas, y la síntesis se arma solo con las fichas. Toda afirmación del análisis lleva su referencia: `[D3, p. 4]` o `[D7, folio 22]`.

Cada afirmación del análisis se califica: **certeza** (consta en un documento o en una norma verificada), **probable** (inferencia fuerte desde lo que consta), **suposición** (relleno de un vacío, que se dice como tal).

## Paso 1. Inventario

Asignar a cada documento un identificador estable (D1, D2...) y registrar: tipo, fecha, autor o parte que lo emite, folio o páginas, origen (expediente, cliente, contraparte), estado de lectura. Los documentos escaneados o fotografiados pasan antes por `documentos-lectura`; los del expediente se obtienen con `pjud-causas`.

El inventario se cuenta dos veces. Un documento ilegible o incompleto se anota como tal y no se suple.

## Paso 2. Ficha por documento

Por cada documento, una ficha con:

- de qué trata, en dos líneas;
- hechos que afirma, cada uno con página o folio y cita textual breve cuando el texto exacto importa;
- cifras y fechas, con página;
- normas o fallos que invoca, tal como los cita (se verifican después, no se corrigen aquí);
- quién afirma cada cosa: no es lo mismo lo que dice la demanda que lo que prueba una liquidación.

Con más de cinco documentos o más de cien páginas, las fichas se reparten entre subagentes que leen un documento cada uno y devuelven la ficha con sus citas; la síntesis la hace el agente principal solo con las fichas, y vuelve al documento cuando una ficha no basta.

## Paso 3. Cronología

Una sola línea de tiempo con todos los hechos de todas las fichas, cada uno con su referencia. Cuando dos documentos dan versiones distintas de un mismo hecho (fecha de inicio de la relación, remuneración, fecha y forma del despido), se muestran juntas y se marca la contradicción. Las contradicciones son con frecuencia el material más valioso del análisis.

## Paso 4. Hechos controvertidos y prueba

Una tabla con cada hecho relevante:

| Hecho | Lo afirma | Lo niega o calla | Prueba disponible | Prueba faltante | Quién soporta la carga |

La carga de la prueba y cualquier regla especial de prueba (por ejemplo, la de indicios en el procedimiento de tutela) se toman de la norma verificada en Ley Chile con `verificar-leychile`, nunca de memoria. Si no se pudo verificar, la columna queda como suposición.

## Paso 5. Mapa de argumentos

Por cada pretensión, excepción o alegación, de ambas partes, un bloque con:

1. Tesis: qué se pide o se sostiene.
2. Fundamento normativo: la norma y sus requisitos, verificados.
3. Requisito por requisito: qué hecho lo satisface y con qué prueba `[Dn, p.]`, o si no está cubierto.
4. Mejor objeción de la contraparte, en su versión más fuerte.
5. Réplica disponible y su respaldo.
6. Evaluación: sólido, discutible o débil, con la razón en una línea y su calificación de confianza.

Para el escrito de la contraparte se agregan: afirmaciones sin respaldo documental, contradicciones internas, citas legales o de jurisprudencia que deben verificarse (se verifican con `verificar-leychile` y `verificar-fuentes`), y lo que no contesta.

## Paso 6. Revisión adversarial

Terminado el mapa, un subagente que no participó en el análisis recibe solo los documentos y el mapa, con el encargo de actuar como abogado de la contraparte y como juez escéptico: busca el argumento propio más débil, el hecho que se dio por probado sin prueba, la objeción no tratada y la cita que no dice lo que se le atribuye. Su informe se incorpora sin suavizar.

## Entrega

Primera línea: lo que el usuario menos querría leer, si existe (el punto débil decisivo, la prueba que falta, el plazo que corre). Si hay un plazo o una audiencia dentro de cinco días hábiles, eso va primero.

Después, en este orden:

1. Diagnóstico en no más de diez líneas: dónde se gana, dónde se pierde, qué decide el caso.
2. Hechos controvertidos y prueba (tabla del paso 4).
3. Mapa de argumentos (paso 5), primero los decisivos.
4. Cronología con contradicciones marcadas.
5. Prueba que conviene obtener y cómo (oficios, exhibición de documentos, testigos, absolución de posiciones), solo con base verificada.
6. Informe adversarial.
7. Inventario y fichas, como anexo.

El análisis completo se entrega como documento (tipo Docs cuando esté disponible), con las tablas grandes en una hoja de cálculo cuando superen veinte filas. En el chat, solo la primera línea y el diagnóstico.

## Reglas

- Nada sin referencia. Lo que no tiene `[Dn, p.]` o una norma verificada no entra como hecho.
- Lo que afirma una parte se escribe como afirmación de esa parte, no como hecho.
- No se cita jurisprudencia sin abrirla y sin aprobación expresa del usuario (`verificar-fuentes`).
- Las normas, plazos y reglas de prueba se verifican con `verificar-leychile`; sin navegador, la primera línea es `Advierto que necesito el navegador abierto para verificar en Ley Chile.` y esas partes quedan como no verificadas.
- Si el análisis lleva a un escrito, la redacción posterior pasa por `redaccion-revision-final`.