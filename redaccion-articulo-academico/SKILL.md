---
name: "redaccion-articulo-academico"
description: "Método para construir artículos jurídicos académicos: esqueleto argumental aprobado antes de la prosa, control de tesis, objeciones, revisión adversarial y normas formales según la revista de destino."
---

# Arquitectura del artículo jurídico académico

Se aplica a todo trabajo destinado a revista, anuario, dossier o convocatoria académica. No se aplica a escritos judiciales.

## Regla de secuencia

No se escribe prosa antes de que el usuario apruebe el esqueleto. La patología de un modelo de lenguaje no es escribir mal: es escribir bien alrededor de una tesis que el autor no eligió. La fluidez encubre esa sustitución. El esqueleto se entrega y se espera respuesta; no se avanza por iniciativa propia.

## Al retomar un artículo

Cada vez que se retoma un artículo ya iniciado, en una conversación nueva o sobre un archivo adjunto, lo primero es verificar de nuevo todas las normas chilenas citadas en lo ya escrito, con `verificar-leychile`, antes de continuar la redacción. Una verificación anterior no se hereda. Las fuentes que no son normas chilenas (tratados, laudos, sentencias, doctrina) se dan por verificadas solo si el artículo llega con su tabla de citas; sin ella se abren de nuevo conforme a `verificar-fuentes`.

## Fase 1. Delimitación

Antes del esqueleto se fijan tres elementos, cada uno en una sola oración:

1. La pregunta de investigación, formulada como interrogación.
2. La tesis, formulada como afirmación refutable. Si nadie razonable podría sostener lo contrario, no es una tesis, es una descripción, y hay que volver a empezar.
3. Qué cambia en el estado de la cuestión si la tesis es correcta.

También se consulta la convocatoria antes de escribir: recuento de palabras, sistema de citas, eje temático, fecha de recepción. El recuento se trata como restricción, no como meta. En el esqueleto se reservan desde el inicio las palabras de las conclusiones, junto con las del resumen, el abstract y las referencias. Si después falta espacio, se corta el cuerpo y nunca las conclusiones.

## Fase 2. Esqueleto de siete movimientos

Cada movimiento se entrega con su función argumental, su extensión aproximada en palabras y las fuentes que exige.

1. Apertura por el problema concreto, nunca por el estado del arte ni por generalidades sobre la importancia de la materia. La introducción puede partir por el caso o el hecho fechado que motiva el trabajo. El resumen sigue otra estructura (ver "Resumen y abstract").
2. Delimitación del objeto y declaración del método, incluido el uso de fuentes primarias y, cuando corresponda, de solicitudes de acceso a la información pública.
3. Reconstrucción del marco normativo o institucional aplicable, en la medida estricta que el argumento necesita.
4. El hallazgo, la anomalía o la tensión que justifica el trabajo.
5. Desarrollo de la tesis.
6. Objeciones serias y su neutralización. Se incluye al menos la objeción que haría un lector hostil competente, formulada en su versión más fuerte y no en una versión debilitada.
7. Cierre proyectivo: qué queda abierto y qué debería seguir. No es un resumen de lo dicho. Extensión: entre el 7 y el 10 % del cuerpo, y nunca menos que el 70 % de la introducción (en un artículo de 14.000 palabras, unas 900 a 1.200). Contiene la respuesta a la pregunta en su forma más precisa; lo que estableció cada sección, con remisión a ella; el aporte propio y su límite; las consecuencias prácticas en orden de prioridad; la respuesta a la posición contraria más visible, y las preguntas que quedan abiertas con el calendario que puede cerrarlas. No introduce fuentes ni afirmaciones que el cuerpo no contenga. Unas conclusiones más cortas que ese mínimo son un hallazgo de la revisión adversarial.

## Resumen y abstract

Error repetido que esta sección corrige: abrir el resumen con una fecha o un hecho noticioso ("El 9 de octubre de 2026, Estados Unidos incorporó…") y repetir en él la primera frase de la introducción. Esa apertura es periodística. Los investigadores que publican en las revistas de destino parten por el problema del campo y llegan al caso después. La estructura de abajo sale de 21 resúmenes de la Revista Tribuna Internacional (números revisados el 18-XII-2026), del perfil de 24 resúmenes de Estudios Internacionales y de las pautas trabajadas para el AGPT 2027 (situar el trabajo en el debate, decir qué agrega, nombrar las fuentes, tesis concreta). Coincide con el patrón de resumen "de síntesis" de Booth y otros (2024, consejo "Abstracts" del cap. 11), que encadena contexto, problema, método o evidencia, resultado y punto principal, y con Volokh (2010, cap. XXIII.C), para quien el resumen dice pronto qué problema resuelve el artículo y qué aporta.

Siete movimientos, en este orden, normalmente una frase cada uno:

1. Problema: la tensión o el vacío normativo, en términos jurídicos generales.
2. Vacío en la literatura, con nombre: qué estudia la doctrina reciente y qué pregunta deja abierta. Nunca "ha sido poco estudiado" u "overlooked" sin decir por quién ni en qué sentido.
3. Objeto y pregunta: "Este artículo examina…" y "pregunta qué…". El caso concreto entra aquí, subordinado al problema; la fecha va solo si importa para el argumento.
4. Método y fuentes: tipo de análisis y fuentes primarias (texto normativo, práctica, jurisprudencia, solicitudes de acceso a la información).
5. Tesis: "Sostiene que…", como afirmación refutable.
6. Resultado: "El análisis muestra…".
7. Aporte: qué cambia en el estado de la cuestión o a quién sirve el criterio.

Reglas:

- La primera frase nunca es una fecha, un hecho noticioso, una cifra ni una pregunta.
- El resumen dice la respuesta además del tema. "Examina X" sin decir qué concluye deja el resumen incompleto (Volokh 2010, cap. XXIII.C).
- Conceptos antes que nombres de casos, números de normas o autores, salvo que sean indispensables y conocidos por el lector (Volokh 2010, cap. XXIII.C).
- El vacío tiene que existir y poder mostrarse en la introducción con autores concretos. Sword (2012, cap. 7) describe los vicios del modelo de Swales: abrir con una obviedad sobre la importancia del tema, acumular citas sin dialogar con ellas, forzar un vacío que no existe e inflar la novedad del aporte.
- Las palabras que un investigador usaría para buscar el artículo van en el título y en el resumen (Booth y otros 2024, cap. 11).
- El resumen no reproduce la primera frase de la introducción.
- El abstract en inglés sigue los mismos movimientos con la sintaxis académica inglesa ("This article examines…", "It argues that…", "The analysis shows…").
- Sin tríadas por costumbre ("ni A, ni B, ni C"), sin antítesis al final de la frase (", no X") y sin anunciar partes del artículo.
- Extensión: la que fija la revista. Si no la fija, entre 150 y 200 palabras.
- Antes de redactarlo se leen 10 a 15 resúmenes publicados en la revista de destino y se anota su estructura en el Léame. Si la revista sigue otra estructura, manda la revista.
- `revisar_tics.py` marca como PROHIBIDO el resumen que abre con fecha y el que abre igual que la introducción.

### Precisiones de Swales y Feak (2009)

- Los cinco movimientos clásicos son antecedentes, propósito, método, resultados y conclusión. Resultados y propósito casi nunca faltan; la conclusión es el movimiento más omitido, y por eso es el que distingue a un buen resumen (pp. 5 y 20).
- Tipos de primera frase: A, un fenómeno o una práctica establecida; B, el propósito; C, lo que hace el autor; D, un problema o una incertidumbre (p. 10). Para el usuario valen A, formulada en términos generales, y D. El hecho fechado es una variante de A que él vetó para los resúmenes.
- Enlace entre la primera y la segunda frase: el sujeto de la segunda retoma lo nuevo de la primera (sujeto "capturado") o mantiene el mismo sujeto. Un sujeto nuevo supone un lector que conoce bien el campo (pp. 11 y 12).
- El método cabe en una frase, salvo que el método sea el aporte, como ocurre con las solicitudes de acceso a la información (p. 14).
- Resultados de lo general a lo particular, con el dato preciso cuando lo hay (pp. 16 y 17). La fórmula "El análisis muestra que…", con sujeto inanimado, destaca el hallazgo, y el verbo fija su fuerza: "demuestra" para lo probado, "muestra" para lo establecido, "sugiere" para lo probable (p. 18).
- Tiempos verbales: presente para el problema, el propósito, la tesis y las consecuencias; pretérito para lo que se hizo y se encontró (p. 24).
- La última frase es lo último que lee el evaluador y tiene que decir algo con contenido. "Se discuten sus implicancias" y fórmulas semejantes quedan vedadas (pp. 22 y 23); `revisar_tics.py` las marca.
- El abstract en inglés de un artículo en castellano no se traduce palabra por palabra: se quitan los detalles que solo interesan al lector local, se parten las frases largas y "este trabajo" pasa a "this article" (Apéndice, p. 81).
- Palabras clave: entre cuatro y ocho, informativas, revisando si la revista tiene lista propia y si conviene repetir palabras del título (pp. 79 y 80).
- Control final, adaptado de la p. 24: límite de palabras; movimientos completos; problema planteado o descartado a conciencia; método breve; hallazgos destacados; conclusión con contenido; siglas explicadas.

### Resúmenes para congresos (AGPT, ESIL, UNESCO y semejantes)

Son otro género: se leen solos, llevan título propio y deben convencer a un comité que dispone de poco tiempo (Swales y Feak 2009, p. 43).

- Seis movimientos: presentar y problematizar el campo; justificar este trabajo; método; hallazgos; destacar el resultado; consecuencias, límites o desarrollos (p. 45). El texto se estrecha hasta el hallazgo y se abre en la última frase (p. 47).
- Los mejor evaluados tratan un tema vivo para la comunidad, definen el problema con claridad, lo abordan de un modo nuevo, usan la terminología actual del debate y dialogan con la literatura (p. 51, con datos de Berkenkotter y Huckin).
- La versión que un investigador experimentado reescribió en el ejemplo del libro sitúa el trabajo en el debate amplio del campo y en las discusiones institucionales en curso, en lugar de describirlo desde el laboratorio, y termina con su alcance (pp. 53 y 54).
- Si la investigación no está terminada, se evita el tono de promesa ("investigaré", "mostraré"): se dice lo que ya está hecho y lo que se presentará como resultado (pp. 55 y 56).
- Título: admite dos partes, una llamativa y otra descriptiva, o una pregunta que el trabajo responde (p. 57).

## Introducción y conclusiones

- Estructura de la introducción: contexto compartido, problema (lo que falta saber y lo que cuesta no saberlo) y respuesta. La tesis va al final de la introducción; reservarla para las conclusiones obliga al lector a confiar a ciegas (Booth y otros 2024, §§ 14.1 a 14.4).
- La introducción puede abrir con un hecho, una cita o un caso concreto, también fechado, siempre que lleve al problema en pocas frases (Booth y otros 2024, § 14.6; Volokh 2010, cap. III.F; Sword 2012, cap. 7). Lo que delata la fórmula es repetirla: Greenblatt dejó de abrir sus ensayos con una anécdota fechada cuando se le volvió marca (Sword 2012, cap. 7). Entre los artículos del usuario se alterna el tipo de apertura, y se revisa contra los demás artículos en curso antes de fijarla.
- Aperturas vedadas: definición de diccionario, generalidad histórica ("Desde siempre…", "En la sociedad actual…"), arranque grandilocuente y la frase sobre lo controvertido o importante del tema, que todo lector ya sabe (Booth y otros 2024, § 14.6; Volokh 2010, cap. XIII.C).
- Conclusión: el punto principal primero, más completo que en la introducción y con otras palabras; después una consecuencia o aplicación nueva; al final, lo que queda por investigar (Booth y otros 2024, § 14.7). Es el orden inverso de la introducción y se combina con el contenido mínimo del movimiento 7.

## Fase 3. Redacción

Se redacta movimiento por movimiento, entregando cada uno para revisión, no el artículo completo de una vez. Reglas de escritura:

- Cero rayas.
- La doctrina y la jurisprudencia se integran dentro del razonamiento, no en bloques de cita paralela ni en catálogos de autores.
- Ninguna afirmación normativa entra sin verificación previa en fuente primaria, conforme a `verificar-fuentes`.
- Cada movimiento que cite normas chilenas se entrega con el sello de verificación de `verificar-leychile`; sin acceso a la fuente, se entrega marcado `NORMAS SIN VERIFICAR EN ESTA SESIÓN`.
- La jurisprudencia entra sin consulta previa si su texto completo se descargó, se leyó y quedó guardado en el proyecto; si falta alguna de esas condiciones, no se cita. Cada entrega informa cuáles entraron y qué tienen de adverso para la tesis.
- Toda traducción propia se advierte como tal.
- No se amplía el objeto para llenar el recuento de palabras. Si sobran palabras, se profundiza; no se agrega materia.
- Cada movimiento pasa por `redaccion-revision-final` antes de entregarse.
- Antes de cada entrega de una versión completa se cuentan las palabras de la introducción y de las conclusiones (`wc -w`) y se comparan con el mínimo del movimiento 7. Si el texto excede el límite de la revista, salen desvíos completos: párrafos o pasajes que no responden la pregunta de investigación. Las frases no se comprimen para ganar palabras, y las conclusiones no se tocan. En "Inmunidad de papel", los recortes por compresión dejaron frases sin sentido ("cuando un tercer Estado designa a la Corte…") y obligaron a reestructurar el artículo entero.
- Si el texto se descompone por recortes sucesivos, se vuelve a la pregunta: cada sección debe responder qué debe hacer el sujeto del caso, y lo que no la responde sale. Se propone al usuario la pregunta, la tesis y el esqueleto nuevos antes de reescribir.
- Todo término técnico o propio del caso se define en su primer uso. La versión 33 de "Inmunidad de papel" usó "designación" 21 veces sin definirla.
- Se afirma solo lo demostrado: "las normas chilenas examinadas no ordenan desconocer esa inmunidad" en vez de "Chile cumple". Se distinguen las situaciones jurídicas que producen efectos distintos (no contratar, terminar una relación, retener fondos) en lugar de agruparlas bajo un mismo verbo.

## Voz y personalidad

La personalidad de un artículo es la de su autor. Los artículos académicos los firma el usuario, y su forma de escribir sin asistencia está en un texto escrito enteramente por él hace cinco años, que sirve como muestra de su forma y no como modelo de calidad: su seminario de licenciatura, *Recuperación del Bosque Nativo y la Prohibición de su Sustitución. Comentarios al Dictamen Nº6271-2020 de CGR y a Proyectos de Ley que buscan proteger el bosque nativo ante la amenaza de incendios forestales* (Universidad de Chile, Facultad de Derecho, 2021; profesora guía Dominique Hervé Espejo). El modelo no inventa una voz propia: escribe con esos rasgos, corrige los defectos de oficio de ese texto y aplica las técnicas de abajo. El perfil `my-writing-style` describe los correos de la cuenta del estudio y no sirve de modelo para artículos.

Rasgos del autor que se conservan (seminario de 2021):

- El autor está presente por lo que afirma, por las preguntas que se hace y por lo que le llamó la atención del problema. La persona gramatical se decide al comienzo de cada artículo contando la primera persona en 15 a 20 artículos de números recientes de la revista, y la elección se mantiene en todo el texto (Sword 2012, cap. 4). En revistas jurídicas en castellano la regla por defecto es la voz impersonal ("este artículo sostiene", "se toma como caso", "no se discute aquí"): en Tribuna Internacional (2022 a 2026), la primera persona singular aparece en 1 de 17 artículos en castellano, y el plural de modestia en 8. La primera persona singular se usa solo si el corpus de la revista la usa. El seminario de 2021 decía "creo" y mezclaba singular y plural; eso se corrige.
- La pregunta de investigación aparece como preguntas explícitas, de la general a la concreta, y la respuesta se anticipa en la misma introducción.
- Un par de conceptos sostiene el trabajo y aparece en el título, en cada capítulo y en la conclusión (allí, "recuperación" y "sustitución"). La oposición entre ambos se enuncia una vez, con todas sus letras, porque es la tesis. Fuera de ese par no se usan antítesis.
- El análisis parte de la palabra de la ley: qué significa el término en su sentido natural y si ese significado sirve al objeto que la propia ley declara.
- Postura valorativa clara: califica las medidas ("insuficiente", "insólita", "retrocede"), nombra a los actores y sus intereses y juzga el derecho por sus consecuencias. La calificación va siempre después de la razón que la sostiene.
- Imágenes tomadas del lenguaje común, pocas y exactas: "punto ciego", "resabio", "volver en sí", una institución con "dos espíritus opuestos".
- Una cifra concreta dimensiona el problema (allí, las 22 mil hectáreas).
- El cierre proyecta el argumento hacia la institucionalidad (allí, la nueva Constitución y la doctrina del *public trust*).
- Epígrafe literario cuando la revista lo admite.

Rasgos del seminario que se corrigen:

- Muletillas de transición: "Cabe preguntarnos", "Vale mencionar además que", "Es pertinente mencionar", "Dicho aquello".
- Guiones como paréntesis, hoy vedados, y frases largas encadenadas con punto y coma.
- Anuncio extenso del plan del trabajo.
- Prensa como fuente de cifras o de afirmaciones normativas (rige `verificar-fuentes`).
- Mayúsculas en conceptos comunes y comillas simples repetidas: las comillas marcan el concepto la primera vez que aparece.

Técnicas:

- Postura: tomar partido y graduarlo. El verbo de reporte fija la fuerza ("demuestra", "muestra", "sugiere") y la cautela va una sola vez, donde hay una duda que se puede nombrar (Swales y Feak 2009, p. 18).
- Autoridad por la elección de verbos, sustantivos y adjetivos precisos, también cuando el artículo no usa primera persona (Sword 2012, cap. 4).
- Interlocutores con nombre: se discute con autores concretos, se reconstruye su posición en su versión más fuerte y se dice exactamente dónde se separa el artículo. Sin citas de cortesía acumuladas (Sword 2012, cap. 7) y sin crítica caricaturizada o personal (Volokh 2010, cap. XV). La tesis contraria se formula con doctrina revisada por pares cuando existe; un blog sirve para el debate de las últimas semanas, y si el argumento de un blog tiene versión académica, se cita esta. Una objeción que el texto despacha en una línea es la primera que ataca un árbitro: se responde con la fuente que mejor la sostiene, y si de esa respuesta sale una concesión, se dice y se lleva a las conclusiones.
- Lo concreto: cada idea abstracta lleva un ancla visible, sea un caso, una cifra, una norma o una institución (Booth y otros 2024, § 15.2.6; Sword 2012, cap. 5). "La sucursal chilena de un banco estadounidense que retiene fondos de la Corte" dice más que "la ejecución extraterritorial de sanciones".
- El título como hilo: si el título tiene una imagen ("Inmunidad de papel"), la imagen reaparece en la introducción y en las conclusiones con un significado preciso, y en ningún otro lugar.
- La personalidad no sale de los adornos. Aforismos de cierre, preguntas retóricas, remates y antítesis reflejas son los tics vedados en `redaccion-revision-final`. Las preguntas de investigación y el par conceptual de la tesis son otra cosa y se conservan. Un texto tiene voz por la precisión de sus afirmaciones y por la elección de sus ejemplos.
- Control: leer el párrafo junto a un párrafo del seminario de 2021 y preguntarse si el usuario lo escribiría así hoy, con más oficio. Si suena a informe burocrático o a nota de prensa, se reescribe; la voz impersonal gramatical no es ese defecto.
- Ninguna técnica reemplaza la lectura de un experto del área: en el ejemplo de Swales y Feak, el resumen reescrito por el director del laboratorio quedó tercero entre 64 aceptados (2009, pp. 53 y 54). Antes de enviar un artículo, conviene que un académico del área lea el resumen y la introducción.

## Fase 4. Revisión adversarial

Cerrado el borrador, la revisión la hace un agente que no participó en la redacción, con encargo explícito de atacar y no de mejorar. Busca: conclusiones por debajo de la extensión del movimiento 7 o que solo resumen; tesis que se demuestra a sí misma; afirmación más fuerte que la fuente que la respalda; fuente que el argumento exige y que no está; objeción evidente no tratada; párrafo que no hace avanzar el argumento; sección que existe solo por simetría formal.

El informe adversarial se entrega al usuario sin suavizar.

## Normas formales por destino

Se adopta el sistema de citas que exige la publicación y se aplica desde el primer borrador, no en la conversión final: APA 7 donde se exija, notas al pie donde el anuario lo requiera. Los datos de filiación del autor se toman de los que el usuario emplea en sus publicaciones académicas, incluido su ORCID; si no se conocen, se piden.

## Biblioteca de método

Carpeta "Academy" en el escritorio del usuario (el libro de Swales y Feak se subió al chat el 18-XII-2026 y no está en esa carpeta). Lo esencial de cada libro ya está en esta skill y en `redaccion-revision-final`; se vuelve a ellos solo para una duda concreta, por capítulo, y nunca se copian pasajes en los textos.

- Booth, Wayne C.; Colomb, Gregory G.; Williams, Joseph M.; Bizup, Joseph y FitzGerald, William T. (2024). *The Craft of Research*, 5.ª ed. Chicago: The University of Chicago Press. Caps. 14 (introducciones y conclusiones), 15 (estilo) y consejo "Abstracts" del cap. 11.
- Volokh, Eugene (2010). *Academic Legal Writing: Law Review Articles, Student Notes, Seminar Papers, and Getting on Law Review*, 4.ª ed. Nueva York: Foundation Press. Caps. III (introducción), XIII y XIV (frase y palabra) y XXIII.C (resumen).
- Fajans, Elizabeth y Falk, Mary R. (2017). *Scholarly Writing for Law Students: Seminar Papers, Law Review Notes and Law Review Competition Papers*, 5.ª ed. St. Paul: West Academic. Cap. 9 (introducciones, conclusiones y sintaxis).
- Sword, Helen (2012). *Stylish Academic Writing*. Cambridge (Massachusetts): Harvard University Press. Caps. 5 (la frase) y 7 (aperturas).

- Swales, John M. y Feak, Christine B. (2009). *Abstracts and the Writing of Abstracts*. Ann Arbor: University of Michigan Press. Resúmenes de artículos (pp. 1 a 34), de congresos (pp. 43 a 62), palabras clave (pp. 79 y 80) y diferencias entre lenguas (Apéndice).

Booth y otros, Volokh, Fajans y Falk y Sword escriben para revistas estadounidenses, que en derecho casi no usan resumen. Swales y Feak tratan el resumen a fondo, con ejemplos sobre todo de ciencias. Para las convenciones en castellano manda el corpus de la revista de destino.