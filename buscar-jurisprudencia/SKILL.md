---
name: "buscar-jurisprudencia"
description: "Busca y verifica jurisprudencia chilena en el Buscador Unificado del Poder Judicial y lee los documentos de la causa en la Oficina Judicial Virtual; elige palabras clave por rondas y entrega fichas con cita."
---

# Buscar jurisprudencia chilena

Úsala cuando el usuario pida fallos, doctrina de un tribunal, "qué dice la Corte Suprema sobre…", un pronóstico basado en tribunales superiores, o cuando un escrito, informe o minuta vaya a citar una sentencia. Complementa `verificar-fuentes` (nada se cita sin abrirlo) y `verificar-leychile` (la norma que el fallo interpreta debe verificarse aparte, a la fecha del fallo y hoy).

## Regla de oro

Ningún fallo entra a un texto sin haberlo abierto y leído en su texto íntegro en la fuente primaria. Las fuentes secundarias (DerechoPedia, Diario Constitucional, blogs, resúmenes de editoriales, recuerdos del modelo) sirven solo para encontrar un rol; nunca para afirmar qué resolvió el tribunal. Si no se pudo abrir el fallo, se dice así y se etiqueta [suposición].

## Herramienta

- Usar Claude in Chrome (el Chrome del usuario), no el navegador integrado. Cargar en una sola llamada a ToolSearch: tabs_context_mcp, navigate, computer, find, read_page, form_input, get_page_text, javascript_tool, browser_batch, tabs_close_mcp.
- Si Chrome no está disponible, advertirlo en la primera línea de la respuesta para que lo abra, y no reemplazar la búsqueda con memoria.
- El Buscador Unificado es una aplicación dinámica: la vía comprobada es Chrome. WebFetch no está probado en este sitio.
- Para leer en el espacio de trabajo un archivo descargado en el computador del usuario: device_request_folder_access (carpeta Descargas, una vez por sesión) y device_stage_files.
- No importar librerías externas en las páginas ni armar descargas por código. Si el control de seguridad bloquea una acción, no buscar rodeos: usar la vía manual descrita en el Paso 6.
- Cerrar al final las pestañas abiertas.

## Paso 0. Revisar el repertorio del estudio

Antes de buscar en el Poder Judicial, revisar "Repertorio de jurisprudencia - AYN Abogados" (Google Sheets en el Drive del usuario, id ID-DE-SU-PLANILLA). Leerlo con get_values del conector de Google Sheets; si ese conector no está, con read_file_content de Google Drive, advirtiendo que esa lectura puede ser parcial.

- Un fallo con estado "leído íntegro" sirve para orientar y para la respuesta sin volver a leerlo completo. Si va a citarse en un escrito, reabrirlo y cotejar la cita textual en su considerando.
- Un fallo con estado "solo listado" o "parcial" se lee como cualquier fallo nuevo y se actualiza su fila.
- Lo que no esté en el repertorio se busca desde el Paso 1.

## Paso 1. Plantear la pregunta

Antes de buscar, escribir en una línea la cuestión de derecho y anotar: normas involucradas (ley y artículo), tribunal y sala que interesan (por ejemplo, Cuarta Sala de la Corte Suprema para laboral), tipo de recurso (unificación, nulidad, casación, protección), rango de fechas y los hechos del caso propio que permitirán comparar.

## Paso 2. Elegir las palabras clave

Las palabras se eligen antes de buscar y se corrigen con lo que devuelven los primeros fallos. Escribir un plan de tres a cinco consultas.

1. Anclas. Para cada pregunta, identificar: (a) la norma y el artículo que el fallo tuvo que aplicar, para el campo Norma; (b) el término técnico con que los tribunales nombran la situación, que suele diferir del lenguaje del cliente ("despido por falta de probidad", no "lo echaron por mentir"); (c) el hecho distintivo del caso propio ("asignación de movilización", "declaración jurada", "sumario administrativo").
2. Variantes. Por cada concepto, dos a cuatro formas en que puede aparecer en una sentencia: sinónimos legales ("asistente de la educación", "no docente", "paradocente"), variantes de la misma figura ("despido injustificado", "despido indebido", "despido improcedente") y la norma escrita de distintas maneras ("19.464", "19464"). No está probado si el buscador ignora tildes o reconoce plurales: si una consulta da pocos resultados, repetirla sin tildes y en singular.
3. Vocabulario del tribunal. Abiertos los dos o tres primeros fallos pertinentes, copiar sus "Descriptores" (en el rol 24.090-2014: "Asistente de la educación", "Salud incompatible con el cargo", "Despido injustificado") y su materia en el "Índice de materias" del panel izquierdo, y usarlos en la ronda siguiente.
4. Rondas.
   - Precisión: norma y artículo, más dos o tres palabras en "Todas", en la pestaña y el período que correspondan.
   - Cobertura: la misma norma con las variantes en "Algunas o una"; o, sin norma, dos términos en "Proximidad" con distancia 6 a 10, para ideas que la Corte redacta de distintas maneras ("probidad" cerca de "proporcionalidad").
   - Cadena de citas: buscar por rol los fallos que citan los encontrados (en unificación, los fallos de contraste transcritos en los considerandos) y, ordenando por "Recientes" desde la fecha del fallo principal, los posteriores que aplican la misma norma, para saber si la doctrina se mantiene.
   - Contraria: al menos una consulta pensada para encontrar fallos que rechazan la tesis del usuario. El filtro "Resultado del recurso" del panel izquierdo separa los que acogen de los que rechazan.
5. Calibrar por cantidad. Más de cien resultados: agregar la norma, una palabra, la sala o un rango de fechas. Cero a tres: quitar una palabra, pasar a variantes, cambiar "Todas" por "Algunas o una" o quitar la norma. Entre diez y cincuenta: leer el listado completo.
6. Ruido. Usar "Excluir" para materias ajenas que se repitan (por ejemplo, "penal" o "tributario").
7. Bitácora. Anotar cada consulta (pestaña, campos y valores, número de resultados) para entregarla al final.

## Paso 3. Buscar en el Buscador Unificado del Poder Judicial

Dirección: https://juris.pjud.cl/busqueda?Corte_Suprema. No requiere clave. Pestañas: Corte Suprema, Corte de Apelaciones, Laborales, Cobranza, Penales, Familia, Civiles.

Usar el botón "Búsqueda Avanzada". Campos disponibles:

- Rol o RIT y Año: para ubicar un fallo conocido.
- Rango de fechas (desde, hasta).
- Tipo de norma (Ley, Decreto con Fuerza de Ley, Código, etc.), N° de norma y N° de artículo: busca fallos que citan esa norma. Es el filtro más preciso.
- Búsqueda en el contenido: "Todas" (todas las palabras), "Algunas o una", "Excluir", "Literal" (frase exacta) y "Proximidad" con "Distancia" (2, 4, 6, 10 o 15 palabras).
- Ordenar: Relevancia + Reciente (por defecto), Recientes, Antiguos, Rol, Relevancia. Resultados por página: 10, 20 o 50.

Lección del primer uso (22-11-2026): el texto libre con números de ley y comillas trajo fallos penales y civiles sin relación. La combinación Tipo norma = Ley, N° norma = 19464, y "Todas" = despido asistente educación trajo diez fallos pertinentes de la Cuarta Sala, entre ellos el rol 24.090-2014. Empezar siempre por la norma y unas pocas palabras en "Todas"; usar el texto libre solo para conceptos sin norma.

Cobertura. El propio buscador advierte que desde el 1° de julio de 2025 solo publica una selección de sentencias "que ofrezcan un interés jurisprudencial" y que algunas publicadas no están ejecutoriadas. Que un fallo reciente no aparezca no prueba que no exista: si se conoce el rol, buscarlo en la Oficina Judicial Virtual (Paso 6).

Servicio interno. La página obtiene los resultados de un servicio propio (POST a /busqueda/buscar_sentencias, observado el 22-11-2026) y tiene verificación reCAPTCHA. No llamar ese servicio directamente: equivaldría a saltarse la verificación anti-robots. Se usa siempre la interfaz, encadenando acciones con browser_batch para ganar velocidad.

Si aparece un captcha u otra verificación anti-robots, detenerse y pedir al usuario que la resuelva. No intentar sortearla.

## Paso 4. Leer la lista de resultados

Antes de extraer, elegir 50 resultados por página. Extraer la lista con javascript_tool. Limpiar direcciones y signos ?&= del texto, porque la herramienta bloquea respuestas que los contienen. La respuesta se corta cerca de los mil caracteres: leer de a cuatro resultados cambiando el slice.

```js
const t = document.body.innerText.replace(/https?:\S+/g,'').replace(/[?&=]/g,' ');
const n = (t.match(/Se ha\(n\) encontrado[^\n]*/)||[''])[0];
const r = t.split(/(?=Rol: ?\d)/).slice(1).map(p => p.split('\n').filter(x => /Rol:|Fecha sentencia|Sala:|Resultado recurso|Tipo recurso/.test(x)).join(' | ').substring(0,200));
n + '\n' + r.slice(0,4).join('\n')
```

Con la lista, descartar lo impertinente por sala, recurso y caratulado. Anotar también los fallos que resuelven en contra de la tesis del usuario: si la línea está dividida, hay que decirlo.

## Paso 5. Abrir y leer cada fallo

- Ubicar el botón "Ver" del resultado con find ("botón Ver del resultado Rol N") y hacer clic.
- Leer con get_page_text: devuelve el texto íntegro, los metadatos (rol, caratulado, fecha, sala, materias, recurso, resultado, corte de origen, ministro redactor, rol de la Corte de Apelaciones, descriptores, ministros), la "Cita bibliográfica" que entrega el propio buscador y las normas relevantes.
- Para varios fallos, encadenar en un solo browser_batch, por cada uno: find del botón "Ver" del rol, clic, espera de 3 segundos, get_page_text y clic en "Volver a la página de búsqueda". Lotes de tres fallos por llamada.
- Bajo los datos de la sentencia, las pestañas "C. Suprema ▼", "Apelaciones" y "Tribunales" muestran en la misma vista la sentencia de la Corte de Apelaciones y la de primera instancia de la causa (comprobado el 22-11-2026 con el rol 41.188-2016). Leerlas cuando importen los hechos fijados o el recorrido del asunto. Después de cambiar de pestaña, comprobar que el texto leído corresponde a la instancia elegida.
- En unificación, la sentencia de reemplazo se dicta por separado. La búsqueda por rol devuelve la de unificación y la de reemplazo como resultados distintos, y el menú "C. Suprema ▼" alterna entre ellas. Leer la de reemplazo cuando interese lo que se ordenó pagar o resolver en el fondo.
- Para volver, usar "Volver a la página de búsqueda".

## Paso 6. Documentos de la causa en la Oficina Judicial Virtual

Usarlo cuando haga falta lo que el buscador no muestra: el texto del recurso (en unificación trae los fallos de contraste), escritos y resoluciones, una sentencia no publicada o la constancia de que el fallo está ejecutoriado. Para causas de primera instancia, usar `pjud-causas`.

Comprobado en vivo el 22-11-2026, sin sesión, con el rol 41.188-2016 de la Corte Suprema:

1. Navegar a https://oficinajudicialvirtual.pjud.cl/indexN.php y ejecutar `accesoConsultaCausas();` sin esperas dentro del mismo script, porque la página navega y corta la ejecución. Esperar 3 segundos en una acción aparte.
2. Competencia (`#competencia`): 1 Corte Suprema, 2 Corte de Apelaciones, 3 Civil, 4 Laboral, 5 Penal, 6 Cobranza, 7 Familia. En Corte de Apelaciones, `#conCorte` trae el código de cada Corte (30 = C.A. de Valparaíso; 90 = C.A. de Santiago, según `pjud-causas`). Tipo de búsqueda (`#conTipoBus`): 0 Recurso Corte Suprema, 1 Recurso Corte Apelaciones, 2 Expediente de primera instancia, 3 Caratulado. Cambiar cada desplegable con javascript_tool disparando `change` y esperar 2 segundos entre uno y otro.
3. Rol en `#conRolCausa`, año en `#conEraCausa`, clic en `#btnConConsulta`. Esperar 5 segundos y leer las filas de `table tbody tr` que contienen el rol.
4. Abrir el detalle con el enlace de esa fila (`a[href="#modalDetalleSuprema"]`) y esperar 7 segundos. El modal `#modalDetalleSuprema` tiene las pestañas Corte Suprema, Expediente Corte Apelaciones, Expediente Primera Instancia, Movimientos, Litigantes, Agregados y Observación, y arriba "Texto Recurso", "Tomo", "Documentos" y "Ebook". Cada documento de la tabla tiene un formulario con el ícono "Descargar Documento".
5. Leer la tabla de movimientos con javascript_tool devolviendo solo texto (folio, año, fecha, trámite, descripción), sin direcciones.
6. Abrir el documento con clic en su ícono "Descargar Documento" (ubicarlo con find). Se abre en una pestaña nueva con el visor de PDF de Chrome. get_page_text no lee ese visor (comprobado).
7. Leer el documento:
   - Breve (hasta unas diez páginas): capturas con computer screenshot o zoom, página por página. Comprobado legible con la sentencia de reemplazo del rol 41.188-2016 (cinco páginas). Transcribir solo los pasajes que se usarán y cotejar cada cita textual con la imagen antes de entregarla.
   - Largo, escaneado o que se quiera guardar: descargarlo con el botón de descarga del visor, solo con autorización del usuario (indicar nombre, fuente y tamaño aproximado). Pedir acceso a la carpeta Descargas con device_request_folder_access (el usuario eligió el 22-11-2026 dar ese acceso por sesión y solo cuando haya un archivo que traer; no hay carpeta fija configurada), traer el archivo con device_stage_files y leerlo en el espacio de trabajo con `pdf-reading` o, si es escaneado, con `documentos-lectura`. Este tramo no está probado de punta a punta: la primera vez, comprobarlo y corregir esta skill.
8. No leer el PDF con código inyectado en la página: el 22-11-2026 el control de seguridad bloqueó un script que traía el documento y lo leía con pdf.js cargado desde un CDN. Ante un bloqueo, usar las vías del punto 7.
9. Revisar en Movimientos si el fallo está ejecutoriado (por ejemplo, "Oficio devolución" o certificado de ejecutoria) y anotarlo en la ficha.
10. Cerrar las pestañas del visor al terminar.

## Paso 7. Ficha de cada fallo

Por cada fallo leído, registrar:

1. Tribunal y sala; rol; fecha; caratulado; tipo de recurso; resultado.
2. Ministro redactor e integración; si hubo voto de mayoría, prevención o disidencia (leerlo en el texto, no deducirlo de los metadatos).
3. Hechos relevantes del caso, para comparar con el del usuario.
4. Doctrina: el considerando que la contiene y una cita textual breve, "entre comillas y en cursiva", con el número de considerando.
5. Si es doctrina (unificación, razonamiento necesario para decidir) o un comentario de paso.
6. Norma interpretada y su versión a la fecha del fallo (verificar con `verificar-leychile` si se va a citar).
7. La cita bibliográfica del buscador y la fecha de consulta.
8. Si está ejecutoriado, según la Oficina Judicial Virtual, o "no verificado".
9. Qué se leyó y cómo: texto del buscador, capturas del PDF o archivo descargado, y qué instancias (Suprema, Apelaciones, primera instancia).

## Paso 8. Valorar

- Distinguir la doctrina de unificación (artículos 483 y siguientes del Código del Trabajo) de la nulidad o la casación, y la Corte Suprema de las Cortes de Apelaciones.
- Comparar los hechos: un fallo sobre vacancia por salud incompatible no resuelve un despido disciplinario; puede servir por analogía y así se dice.
- Indicar si la línea jurisprudencial es estable, si cambió y desde cuándo, y si hay fallos recientes en contra.
- Etiquetar cada afirmación: [certeza] leído en el fallo; [probable] inferencia de varios fallos; [suposición] sin fallo leído.

## Paso 9. Entrega

Control antes de entregar: cada fallo citado se abrió y se leyó; cada cita textual se cotejó con el texto o la imagen; se hizo al menos una consulta en busca de fallos contrarios; los hechos de cada fallo se compararon con los del caso; la norma se verificó en Ley Chile si se va a citar. Si algo falta, se dice en la entrega.

- Respuesta breve con lo esencial primero y la tabla de fallos (rol, fecha, sala, resultado, doctrina en una línea, a favor o en contra).
- Al final, la bitácora de consultas (Paso 2, punto 7), para que el usuario vea qué se buscó y qué quedó sin buscar.
- Agregar al repertorio (Paso 0) una fila por cada fallo leído, o actualizar la existente, con las columnas que ya tiene. Antes de escribir, leer la skill `google-workspace`; escribir con el conector de Google Sheets, sin tocar las demás filas, y volver a leer para comprobar. Si el conector no está, no crear otro archivo: entregar las filas listas para pegar y avisar que falta el conector.
- Fichas completas como anexo cuando sean más de tres fallos o vayan a un escrito.
- Si se buscó y no se encontró, decirlo, con los términos usados, y no rellenar con memoria.
- Cuando la búsqueda sea para una causa con proyecto de Claude, guardar la tabla en el proyecto.

## Alertas programadas

Existe la tarea programada "Alertas de jurisprudencia laboral" (viernes a las 16:36, hora de Santiago, en el computador del usuario con Chrome abierto). Desde el 23-11-2026 es general y no está ligada a causas determinadas: revisa los fallos de la Cuarta Sala de la Corte Suprema de los últimos 14 días, compara los roles con el repertorio, lee hasta diez fallos nuevos (primero unificación de jurisprudencia; luego despido, tutela, indemnizaciones, acoso, funcionarios municipales, educación, accidentes del trabajo, subcontratación y libertad sindical) y envía un informe. Sus consultas están en el texto de la tarea y aún no se han probado: cuando una funcione bien en una búsqueda manual, proponer ajustarla en la tarea. Las búsquedas para una causa concreta se hacen a pedido, no en la alerta.

## Glosario de consultas que funcionaron

Consultar antes del Paso 2. Después de cada uso, agregar aquí las consultas que dieron buen resultado y las que fracasaron (fecha, pestaña, campos, número de resultados), y proponer la actualización de esta skill.

- Asistentes de la educación municipal y Ley N° 18.883 (22-11-2026). Funcionó: Corte Suprema, Tipo norma Ley, N° 19464, "Todas" = despido asistente educación: diez fallos pertinentes de la Cuarta Sala (entre ellos 24.090-2014, 41.188-2016, 42.638-2017, 244.181-2023). Fracasó: texto libre "asistente de la educación" 19.464 18.883 despido (fallos penales y civiles). Descriptores observados: "Asistente de la educación", "Asistentes de la educación", "Estatuto administrativo para funcionarios municipales", "Funcionario municipal", "Salud incompatible con el cargo", "Declaración de vacancia del cargo", "Despido injustificado", "Despido indebido", "Despido improcedente", "Terminación del contrato de trabajo".

## Otras fuentes (aún no probadas; probar en el primer uso y actualizar esta skill)

- Contraloría General de la República: buscador de dictámenes, en contraloria.cl.
- Dirección del Trabajo: dictámenes y ordinarios, en dt.gob.cl.
- Tribunal Constitucional: sentencias, en tribunalconstitucional.cl.
- Bases pagadas: el usuario no tiene suscripciones (22-11-2026). Si eso cambia, probarlas con su sesión iniciada en Chrome. Nunca escribir contraseñas.