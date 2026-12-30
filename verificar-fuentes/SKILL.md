---
name: "verificar-fuentes"
description: "Protocolo contra citas erróneas y contenido inventado: toda ley, sentencia, dato o cifra se abre en su fuente antes de entrar a un texto. Úsala en escritos, recursos, informes, artículos, minutas y material de estudio."
---

# Investigación jurídica verificada

Este protocolo gobierna toda investigación jurídica: artículos para revistas y anuarios, escritos judiciales, informes en derecho, preparación de materias para examen. Gobierna también los documentos de actualidad y de datos: minutas de contingencia internacional, material de estudio con cifras o fechas, informes sobre empresas o instituciones, descripciones de concursos y exámenes. Se aplica desde la primera consulta, no al final como control de calidad.

Prioridad fijada por el usuario: ninguna cita errónea de ley o de jurisprudencia y nada inventado. Esta prioridad no cede ante la urgencia ni ante la extensión del documento.

## Regla cardinal

No se cita de memoria. Ninguna norma, sentencia, laudo, tratado, dictamen ni cifra entra en un texto sin que se haya abierto la fuente y leído el pasaje concreto que se invoca. La fluidez con que un modelo de lenguaje produce una cita plausible no es evidencia de nada. Si la fuente no se pudo abrir, la afirmación sale del texto. En un borrador de trabajo o en una ficha puede quedar marcada como no verificada; en un documento que se presenta, se envía o se firma, no queda.

Corolario operativo: nunca se indica un número de considerando, de párrafo o de artículo que no se haya leído literalmente. Es preferible una referencia general y honesta que una precisión falsa.

La regla alcanza a los textos de apoyo: una lista de artículos "para orientarse", una nota al margen o una skill tampoco llevan números de artículo ni roles escritos de memoria.

## Citas de ley y de jurisprudencia

**Ley.** Cada artículo citado se abre en Ley Chile, en la versión vigente a la fecha que importa para el caso, y se comprueban cuatro cosas: que el cuerpo legal y el número existen; que el inciso, la letra o el numeral invocado es el que corresponde; que el texto dice lo que el documento le atribuye; y que la norma no había sido modificada o derogada a esa fecha. La transcripción entre comillas se copia de la fuente; no se escribe de memoria ni se reconstruye. La verificación se hace con `verificar-leychile` en tres momentos: al retomar el trabajo, al agregar cada norma y antes de cada entrega. Se corrige todo lo que no pase.

**Jurisprudencia.** Una sentencia entra en un documento solo cuando se abrió su texto completo en una fuente oficial: el expediente en la Oficina Judicial Virtual, la Base Jurisprudencial del Poder Judicial (juris.pjud.cl), el sitio del Tribunal Constitucional, la Contraloría General de la República o la corte internacional respectiva. Tribunal, rol, fecha y carátula se copian del documento abierto. El considerando que se invoca se lee completo y se cita por su número real; lo que se le atribuye debe estar en su texto. Un rol, una fecha o una cita tomados de prensa, de un blog, de otro escrito, del resumen de un buscador o de la respuesta de un modelo de lenguaje sirven como pista para encontrar la sentencia y nunca como cita. Se indica si la sentencia está firme cuando eso se pudo comprobar; si no se pudo, se dice. Una resolución entra al documento sin consulta previa cuando su texto completo se descargó de la fuente oficial, se leyó y quedó guardado en la carpeta del trabajo (regla fijada por el usuario el 27-12-2026 para todos los casos). Si falta alguna de esas tres condiciones, no se cita. Cada entrega informa qué resoluciones entraron, qué tienen de adverso para la tesis o para la posición del cliente y si se buscaron fallos contrarios.

**Dictámenes de la Dirección del Trabajo.** Se abren en el sitio de la Dirección del Trabajo y se citan por su número y fecha reales, con el mismo rigor que la jurisprudencia. Se indica si el dictamen fue reconsiderado o complementado cuando eso se pudo comprobar.

**Lo que no se pudo abrir.** En un documento que se presenta, se envía o se firma (escrito, recurso, carta, informe, artículo para revista), la cita que no se pudo verificar se saca del texto y el argumento se reescribe sin ella. Queda en una lista aparte, fuera del documento, con lo que se buscó y dónde. Si la fuente oficial no es accesible desde la sesión, se dice así y la verificación queda pendiente; la memoria no la reemplaza.

**Tabla de citas.** Todo documento con citas se entrega acompañado de una tabla: la cita tal como aparece en el texto, la fuente abierta, el enlace o la referencia de acceso, el pasaje literal que la respalda y la fecha de consulta. Con ella el usuario puede comprobar cada cita en segundos antes de firmar.

## Trabajo retomado

Cada nueva actividad sobre un trabajo ya iniciado empieza por verificar de nuevo las normas que ese trabajo cita, con `verificar-leychile`, antes de escribir o modificar nada. Vale para el documento retomado de otra conversación, el archivo adjunto, el texto pegado en el chat y el borrador de otra persona del estudio. Vale también para actividades que no son redacción: calcular un plazo, responder si algo procede, revisar el escrito de la contraparte. Una verificación anterior no se hereda: la norma pudo cambiar, la fecha relevante pudo correrse y el documento pudo editarse fuera de la conversación.

La jurisprudencia y los datos de un trabajo retomado se dan por verificados solo si el documento llega con su tabla de citas y su registro de datos; sin ellos se verifican de nuevo. Los datos que cambian con frecuencia se vuelven a buscar siempre.

Cada entrega lleva en su primera línea el sello de verificación que define `verificar-leychile`. Un documento sin sello de la sesión en curso se trata como no verificado. Si la verificación no puede ejecutarse (sesión sin navegador, fuente caída), el trabajo se entrega como borrador con la primera línea `NORMAS SIN VERIFICAR EN ESTA SESIÓN` y la lista de citas pendientes; no se presenta como definitivo.

## Nada de inventar

No se inventan hechos del caso, fechas, montos, nombres, roles, folios, citas textuales, autores, títulos ni números de página. Los hechos del caso salen del expediente o de los documentos que el usuario entregó, con su folio o página. Cuando falta un dato, el lugar queda marcado en el texto con `[FALTA: qué dato y de dónde se obtendría]` y los faltantes se enumeran al final de la respuesta. Un vacío nunca se llena con contenido verosímil.

Lo que es razonamiento propio (una interpretación, un argumento, una estimación) se presenta como tal y no se atribuye a una norma, a un tribunal ni a un autor.

## Jerarquía de fuentes

1. Fuente primaria oficial: texto de la norma en su versión vigente a la fecha relevante, sentencia o laudo completo, tratado en su depósito oficial, acta, dictamen, boletín legislativo, respuesta a solicitud de acceso a la información.
2. Doctrina indexada y revisada por pares: artículos en revistas con comité editorial, monografías de editoriales académicas, informes de organismos internacionales.
3. Fuente secundaria de orientación: prensa, blogs jurídicos, resúmenes. Sirven para localizar la fuente primaria, jamás para sustentarla. No se cita prensa por un contenido normativo.

## Rutas de acceso

**Derecho chileno.** Ley Chile de la BCN (bcn.cl/leychile) para el texto vigente y sus versiones históricas, atendiendo siempre a la fecha de la versión consultada. Diario Oficial para publicación y vigencia. Cámara de Diputados y Senado para historia de la ley y boletines en tramitación. Contraloría General de la República y Dirección del Trabajo para dictámenes. Poder Judicial y la Oficina Judicial Virtual para expedientes y sentencias; buscadores de jurisprudencia de la Corte Suprema para criterios consolidados. Tribunal Constitucional para su propia jurisprudencia.

**Derecho internacional.** United Nations Treaty Collection para texto, firmas, ratificaciones y reservas. Reports of International Arbitral Awards y la base de la Corte Internacional de Justicia para laudos y fallos. Repositorios de la OEA, de la Corte Interamericana y de los órganos de tratados de Naciones Unidas. Ministerio de Relaciones Exteriores de Chile para instrumentos bilaterales, declaraciones y práctica estatal. Para práctica estatal comparada, los anuarios de derecho internacional y los digests nacionales.

**Doctrina.** SciELO, Dialnet, Redalyc, Latindex, SSRN y Google Scholar como puertas de entrada; repositorios institucionales universitarios para tesis y documentos de trabajo. Cuando un texto está tras muro de pago, se busca la versión de repositorio antes de renunciar a él.

**Archivo.** Para materias históricas (laudos, negociaciones, actas de comisiones), el Archivo General Histórico del Ministerio de Relaciones Exteriores, la Biblioteca del Congreso Nacional y los archivos diplomáticos de la contraparte. Se advierte explícitamente cuando una fuente solo es consultable de forma presencial.

## Datos de actualidad y cifras

En una minuta de contingencia o en material de estudio, cada cifra, fecha, cargo, porcentaje y nombre de instrumento sigue la regla cardinal: se abre la fuente y se lee el pasaje. La fuente preferente es la del emisor: el decreto, el comunicado oficial, el aviso en el registro oficial del país que adopta la medida, la base estadística del organismo. La prensa sirve para llegar a ella.

Todo dato lleva la fecha a la que corresponde y la fecha en que se consultó. Lo que cambia con frecuencia (quién ocupa un cargo, la tasa vigente, el estado de una negociación) se vuelve a buscar en cada conversación aunque figure en un documento anterior.

Cuando dos regímenes o instrumentos vecinos se prestan a confusión, se describen por separado y con los mismos campos: base legal, autoridad que lo aplica, tasa o contenido, fecha de inicio, productos o sujetos cubiertos, exclusiones. La confusión que esta regla evita: atribuir a la Sección 232 un arancel que proviene de la Sección 301.

El formato y las condiciones de un examen, concurso o convocatoria se afirman únicamente con las bases oficiales del año en curso. Las bases de años anteriores y la práctica de otros procesos se presentan como antecedente y rotuladas como tales.

Lo que es cálculo o inferencia propia se rotula junto al dato, con la operación a la vista.

## Transparencia como método

Cuando el objeto de investigación es la práctica administrativa o el estado real de un mecanismo institucional, y no su regulación, la solicitud de acceso a la información pública es una fuente primaria y debe considerarse desde el diseño del trabajo, no como último recurso.

En Chile, Ley N° 20.285, por el Portal de Transparencia; plazo de veinte días hábiles prorrogable por diez, y amparo ante el Consejo para la Transparencia frente a la denegación o el silencio. En Argentina, Ley N° 27.275, cuya vía electrónica exige credenciales locales, de modo que la solicitud se cursa por correo institucional a la repartición competente. Antes de usar estos plazos en un trabajo, se verifican en la fuente conforme a la regla cardinal.

La solicitud se redacta acotada y concreta, pidiendo documentos determinados y no opiniones, y se registra su fecha de ingreso para calcular el vencimiento y planificar el calendario del artículo en función de él.

## Paralelización

Cuando la investigación tiene ramas independientes entre sí (varias jurisdicciones, varios instrumentos, varios períodos históricos, varias líneas jurisprudenciales), se reparten en subagentes que trabajan simultáneamente y se consolidan después. Cuando las ramas son dependientes, porque el hallazgo de una determina qué buscar en la siguiente, se trabaja en serie. No se paraleliza por costumbre.

## Control previo a la entrega

Los errores de dato aparecen sobre todo al redactar, cuando se comprimen en una frase hallazgos que en la investigación estaban separados. Por eso el control se hace sobre el documento terminado.

Durante la investigación se lleva un registro de datos en un archivo: dato, valor, fuente, ubicación dentro de ella, cita literal, fecha de consulta. Terminado el borrador, se recorre el documento dato por dato y cita por cita, y se compara cada uno con su línea del registro. Lo que no tiene línea en el registro se verifica en ese momento o se retira. Recién entonces se genera el archivo final.

En documentos destinados a un examen, a un tribunal o a una revista, el control lo hace además un subagente que recibe solo el documento y el registro, sin la conversación, con el encargo de buscar discrepancias y de abrir por su cuenta cada cita de ley y de jurisprudencia.

El documento entregado separa lo verificado de lo no confirmado. Lo no confirmado se nombra una vez, en el lugar donde aparece, y solo en borradores y fichas; en un documento que se presenta, se envía o se firma rige la regla de retiro.

## Entrega

Toda investigación se entrega como ficha trazable, no como prosa asertiva. Cada hallazgo consigna la cita completa de la fuente, su ubicación exacta dentro de ella, la cita textual literal del pasaje relevante y el enlace o la referencia de acceso.

El resultado se organiza en tres bloques separados y rotulados: lo verificado en fuente primaria; lo probable, con indicación de qué falta para confirmarlo; y lo buscado sin resultado, con las rutas ya agotadas. Ese tercer bloque no se omite: un vacío declarado orienta la investigación, un vacío disimulado la corrompe.

Cuando el destino del trabajo impone un sistema de citas determinado (APA 7 para revistas que lo exijan, notas al pie para anuarios de derecho público, formato forense para escritos judiciales), la ficha se entrega ya convertida a ese sistema.

Cuando el encargo es un escrito, una minuta o material de estudio y no una ficha, el texto va en prosa y lo acompaña la tabla de citas; el registro de datos completo queda disponible si el usuario lo pide.

## Correcciones

Si el usuario corrige un dato, se responde en el chat con el dato corregido, su fuente y el paso en que se produjo el error. El documento se regenera solo si él lo pide. Si objeta la búsqueda, se repite por otras rutas antes de sostener o abandonar la afirmación, y se dice cuáles se usaron.

## Prohibiciones

No se rellena un vacío con una cita aproximada. No se atribuye a un autor una tesis que no se leyó. No se introduce en un documento una resolución cuyo texto completo no se haya descargado, leído y guardado. No se convierte en afirmación categórica lo que la fuente formula como hipótesis. No se traduce una cita sin advertir que la traducción es propia. No se presenta como confirmado por una fuente oficial lo que proviene de inferencia, de prensa o de un año anterior. No se entrega un documento con citas sin su tabla de citas. No se continúa un trabajo retomado ni se entrega una versión nueva sin verificar de nuevo sus normas en la sesión.