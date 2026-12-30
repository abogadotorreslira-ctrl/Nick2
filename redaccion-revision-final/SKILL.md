---
name: "redaccion-revision-final"
description: "Revisión obligatoria antes de entregar cualquier texto redactado para el usuario o a su nombre (escritos, cartas, artículos, informes, correos, minutas): elimina los tics de redacción de IA con un script y una lista de control."
---

# Redacción sin tics de IA

El usuario dejó vedados todos los patrones de este documento. Esta revisión corre siempre antes de entregar un texto, y otra vez después de cada corrección. No se entrega un texto con hallazgos PROHIBIDO pendientes.

La revisión cambia la forma. Nunca cambia hechos, cifras, nombres, citas de ley o jurisprudencia, fechas ni la posición del texto. Si al corregir un tic hay que tocar una cita, se verifica de nuevo con `verificar-leychile` y `verificar-fuentes`.

## Procedimiento

1. Redactar el borrador completo.
2. Pasar el texto a un archivo .txt o .md. Si es .docx: `pandoc archivo.docx -t plain -o borrador.txt`. Si es .pdf: `pdftotext -layout archivo.pdf borrador.txt`.
3. Si no existe `revisar_tics.py` en el directorio de trabajo o el scratchpad, crearlo con el código del final, tal cual.
4. Correr `python3 -I revisar_tics.py borrador.txt`.
5. Corregir cada hallazgo PROHIBIDO reescribiendo la frase de forma directa. Prohibido reemplazar un tic por su equivalente más cercano (por ejemplo, cambiar "no es X, sino Y" por "X tiene poco que ver con Y"). La corrección correcta afirma Y.
6. Revisar cada hallazgo REVISAR: en lenguaje jurídico pueden ser legítimos (derechos fundamentales, enfoque de género como término técnico, garantizar un derecho). Se dejan solo si son el término técnico preciso.
7. Pasar la lista de control estructural de abajo, que el script no detecta, incluida la prueba de comprensión.
8. Correr el script otra vez hasta llegar a cero hallazgos PROHIBIDO.
9. Entregar. No informar al usuario del resultado de la revisión salvo que lo pida.

## Lista de control estructural (revisión manual)

Arquitectura:
- ¿Reformulo la pregunta o el encargo antes de responder? Eliminar.
- ¿Hay rótulos en negrita al inicio de cada párrafo en un texto corto? Eliminar.
- ¿Hay sección final de aplicación personal ("lo que esto significa para ti")? Eliminar.
- ¿Cada párrafo abre con frase tema y cierra con síntesis (párrafo sándwich)? Quitar la síntesis.
- ¿Los bloques tienen el mismo largo y la misma forma? Romper la simetría según el contenido.
- ¿Hay recapitulación, moraleja o conclusión que repite lo dicho? Eliminar.
- ¿Cubro ángulos que no se pidieron? Eliminar.
- ¿Hay viñetas donde corresponde prosa argumentativa? Pasar a prosa.
- ¿El resumen o el abstract abre con una fecha o un hecho noticioso, o repite la primera frase de la introducción? Reescribirlo con la estructura de `redaccion-articulo-academico` (problema, vacío, pregunta, método, tesis, resultado, aporte).
- ¿Termina con una oferta o una pregunta sobre qué hacer después? Eliminar; si hay un paso siguiente, decidirlo y decirlo en una línea.
- ¿La primera frase de una sección dice algo que todo lector ya sabe ("el tema ha sido objeto de debate", "reviste gran importancia")? Borrarla o cambiarla por un dato concreto (Volokh 2010, cap. XIII.C).
- ¿Dos frases dicen lo mismo con otras palabras, o aparece "en otras palabras"? Dejar una (Volokh 2010, cap. XIII.A).
- ¿Hay detalle que sigue el orden en que se investigó y no lo que el argumento necesita? Cortarlo (Volokh 2010, cap. XIII.D).
- ¿El resumen termina con una fórmula vacía ("se discuten sus implicancias", "se formulan algunas reflexiones")? La última frase dice algo con contenido (Swales y Feak 2009, pp. 22 y 23).

Sintaxis:
- Contrastes artificiales y disfrazados: "no es X, sino Y", "no se trata de", "no solo... sino también", "más que X, es Y", "deja de ser X para", "no es que... es que", "X tiene poco que ver con", "X es otra capa", "X es una cosa; Y es otra".
- Pseudohendidas: "Lo que sí X es Y", "Lo que importa aquí es". Decir Y directamente.
- Dos puntos de revelación: "La razón es simple:", "El problema es este:".
- Preguntas retóricas que se responden solas.
- Anáfora y paralelismo: frases seguidas con la misma estructura.
- Remate simétrico: "Si A, tienes X. Si no A, no lo tienes."
- Frase lapidaria corta al final de un párrafo puesta solo para cerrar con golpe.
- Gerundio o relativo de consecuencia: ", lo que permite", ", generando".
- Tríadas por costumbre: si hay dos cosas, dos; si hay cuatro, cuatro.
- Calcar palabras de las instrucciones del usuario como andamiaje visible del texto.
- Antítesis al final de la frase: ", no X" o "; no X" ("manda reportar, no cerrar"; "es un resguardo, no una exigencia"). Se afirma lo que es; si la negación aporta, va en su propia frase con sujeto y verbo.
- Remate de tesis en frase suelta: "Este trabajo sostiene que no." Se funde con su razón.
- Anuncio numerado seguido de ordinales: "Quedan dos preguntas abiertas. La primera… La segunda…"; "Cuatro disposiciones importan."; "las consecuencias tienen un orden". Se expone directamente. Los ordinales quedan para enumeraciones que son contenido, como los grados de una escala.
- Frase corta de golpe o de valoración, de siete palabras o menos, en medio de prosa argumentativa: "Es un remedio débil."; "Otros Estados admiten más."; "En esto coincide X." Se integra en la frase vecina o se borra.
- Frase que empieza con "Y".
- Dos puntos de revelación encubiertos: "La UAF lo confirmó: …"; "El criterio da el límite: …". Más de tres por cada mil palabras es señal de tic. Los dos puntos quedan para enumeraciones y citas.
- Aforismo de cierre con punto y coma o quiasmo: "rige frente al Estado, y ahí cumple; no alcanza al mercado, donde opera el bloqueo".
- Doble negación contrastiva: "no está obligado a X, pero no queda fuera de Y".
- En inglés: "not X but Y", ", not X", "not only… but also", y el léxico delve, pivotal, underscore, landscape, navigate, crucial, robust, nuanced, intricate, multifaceted, tapestry, showcase, seamless.

Actitud:
- Validación, halagos y frases de énfasis ("y eso es importante", "no es menor").
- Cautelas encadenadas. Una cautela, una vez, y solo si hay una duda concreta que se pueda nombrar.
- Equilibrio forzado ("por un lado... por otro") cuando una posición es claramente mejor: decir cuál.
- Advertencias automáticas ("consulta a un abogado"): el usuario es abogado.
- "Suele", "tiende a", "en muchos casos" sin un dato que lo respalde.
- Empatía de formulario.
- Sobreinterpretar un dato sobre el usuario o sobre un tercero.

Ritmo y forma:
- Mezclar frases de distinto largo y variar el largo de los párrafos. Una frase corta tiene que decir algo que la frase vecina no dice.
- Negritas solo para que el lector encuentre algo, nunca para enfatizar.
- Nada de guion largo ni semilargo.
- Una frase sencilla y correcta antes que una ingeniosa.
- Sujetos que sean actores y verbos que sean acciones: "la UAF informó" antes que "la información proporcionada por la UAF". Las nominalizaciones en -ción, -miento, -idad y -ncia apiladas en una frase se deshacen en verbos (Booth y otros 2024, § 15.2; Sword 2012, cap. 5).
- Lo conocido al comienzo de la frase y lo nuevo al final; lo complejo también al final (Booth y otros 2024, §§ 15.3 y 15.5).
- Frases que abren con "Esto", "Ello" o "Eso" sin sustantivo: nombrar a qué se refieren (Sword 2012, cap. 5).

Comprensión (todo texto que se entrega, también las respuestas en el chat). Se lee cada frase como la leería un abogado que no conoce el caso; si obliga a volver atrás, se reescribe:
- ¿Alguna frase se lee como paradoja aunque sea correcta ("protegen sus fondos frente a los Estados que los conceden")? Decir quién queda obligado, frente a quién y por qué vía.
- ¿Cada "su", "lo", "la", "ese" o "esa" tiene un solo antecedente posible, en la misma frase o en la anterior? Si no, repetir el sustantivo ("Esa protección", "La conducta del Banco del Estado").
- ¿Hay elipsis nominal ("la del sobrecumplimiento", "las obligatorias", "el chileno")? Repetir el sustantivo.
- ¿Hay metáforas que el lector debe descifrar ("ese piso", "vaciarse", "por silencio")? Decir lo literal.
- ¿Hay jerga de nicho que el lector de destino podría no conocer ("norma primaria")? Explicarla en la misma frase o decir la idea sin el término.
- ¿Una frase pasa de 45 palabras o encadena varias subordinadas? Dividirla, salvo que tenga una sola afirmación o esté atada a una cita literal.
- ¿Una enumeración mezcla sujetos o tiempos (lo que hizo la Unión Europea y lo que podría hacer Chile)? Separarlos.
- ¿Una negación obliga a pensar dos veces ("reprochándole que no lo haga")? Decirlo en positivo ("reprochándole que siga operando").
- Al corregir, revisar que la corrección no cree una ambigüedad nueva: un "esas listas" puede quedar más cerca de otras listas que de las que se quería nombrar.

Pregunta final: ¿hay alguna frase que se pueda borrar sin perder información? Se borra.

Nota sobre los manuales: Fajans y Falk (2017, cap. 9.C) admiten, usados con medida, varios recursos de esta lista (frases breves de énfasis, preguntas, simetrías y antítesis). En los textos del usuario siguen vedados porque lo que delata la escritura asistida es su frecuencia, y el modelo los produce por defecto. Si uno parece indispensable, se consulta con él antes de dejarlo.

Fuentes de esta lista, en la carpeta "Academy": Booth, Colomb, Williams, Bizup y FitzGerald (2024), *The Craft of Research*, 5.ª ed., The University of Chicago Press; Volokh (2010), *Academic Legal Writing*, 4.ª ed., Foundation Press; Fajans y Falk (2017), *Scholarly Writing for Law Students*, 5.ª ed., West Academic; Sword (2012), *Stylish Academic Writing*, Harvard University Press. Referencias completas en `redaccion-articulo-academico`.

## Script

```python
#!/usr/bin/env python3
"""Revisor de tics de redacción de IA en español. Uso: python3 revisar_tics.py ARCHIVO"""
import re, sys, statistics

PROHIBIDO = {
 "contraste artificial": [r"\bno es\b[^.;\n]{1,80}?,?\s*sino\b", r"\bno se trata de\b", r"\bno solo\b", r"\bno solamente\b",
   r"\bdeja de ser\b", r"\bno deja de ser\b", r"\bno es que\b", r"\bno tanto\b[^.]{1,60}\bcomo\b", r"\bno porque\b[^.]{1,80}\bsino\b",
   r"\btiene poco que ver con\b", r"\bes otra capa\b", r"\bno es simplemente\b", r"\bno es un[ao]? \w+( \w+)?\.\s+Es\b"],
 "validación / marketing": [r"\by eso es importante\b", r"\baquí está la clave\b", r"\bla clave (está|es)\b", r"\beso cambia\b",
   r"\bjuega a tu favor\b", r"\bno es menor\b", r"\bmarca(r)? la diferencia\b", r"\bdice (mucho|bastante) de\b",
   r"\besto (demuestra|revela|confirma) que\b", r"\blo (interesante|verdaderamente importante|realmente importante) (aquí )?es\b",
   r"\bahí está (la diferencia|el punto|precisamente)\b", r"\beste es el punto central\b", r"\bbuena pregunta\b",
   r"\btienes (toda la )?razón\b", r"\bvas por (muy )?buen camino\b"],
 "cierre / recapitulación": [r"\ben (resumen|definitiva|síntesis|conclusión)\b", r"\bal final,? todo se reduce\b",
   r"\bahí es donde todo encaja\b", r"\blo que esto significa para ti\b", r"\bsi quieres,? puedo\b", r"¿te gustaría\b",
   r"¿quieres que\b", r"\bno dudes en\b"],
 "conector de manual": [r"\basimismo\b", r"\bno obstante\b", r"\ben este sentido\b", r"\bpor otro lado\b", r"\bpor un lado\b",
   r"\bcabe (señalar|destacar|mencionar|recordar)\b", r"\bes importante (señalar|mencionar|destacar|notar|recordar)\b",
   r"\ben última instancia\b", r"\bdicho esto\b", r"\ba fin de cuentas\b", r"\bal final del día\b"],
 "comodín léxico": [r"\bclave\b", r"\bcrucial(es)?\b", r"\brobust[oa]s?\b", r"\bmatices?\b", r"\bpanorama\b", r"\babanico\b",
   r"\bhoja de ruta\b", r"\bcaja de herramientas\b", r"\bbrújula\b", r"\bpiedra angular\b", r"\becosistema\b",
   r"\bpropuesta de valor\b", r"\bperfil sólido\b", r"\bdar el salto\b", r"\bsiguiente nivel\b", r"\bponer en valor\b"],
 "verbo genérico / corporativo": [r"\babord(ar|a|an|amos|ado|ada|e|en)\b", r"\babarc(ar|a|an)\b", r"\bpotenci(ar|a|an)\b",
   r"\bfoment(ar|a|an)\b", r"\bcapitaliz(ar|a)\b", r"\bapalanc(ar|a)\b", r"\bnaveg(ar|a)\b", r"\bgenerar impacto\b",
   r"\bjuga?r? un (rol|papel)\b", r"\bjuega un (rol|papel)\b", r"\bpermite (entender|ver|comprender|identificar|apreciar)\b"],
 "resulta + adjetivo": [r"\bresulta (fundamental|clave|crucial|relevante|llamativo|interesante|esencial|importante|evidente)\b"],
 "locución de relleno": [r"\ba la hora de\b", r"\bde cara a\b", r"\ben lo que respecta a\b", r"\ben términos de\b",
   r"\ba nivel de\b", r"\bel hecho de que\b", r"\bla realización de\b"],
 "calco del inglés": [r"\bhace sentido\b", r"\bhonestamente\b", r"\bpara ser clar[oa]\b", r"\ben el fondo\b"],
 "intensificador vacío": [r"\brealmente\b", r"\bverdaderamente\b", r"\bde verdad\b", r"\bprecisamente\b", r"\bexactamente\b"],
 "dos puntos de revelación": [r"\b(la razón|el problema|la respuesta|el punto|la cuestión|lo importante) es (simple|sencill[ao]|est[ae]|clar[oa])\s*:"],
 "pregunta retórica": [r"¿[^?\n]{3,70}\?\s+(Porque|Simple|Sencillo)\b"],
 "consecuencia encadenada": [r",\s*lo (que|cual) (permite|refleja|demuestra|evidencia|genera|implica|supone)\b",
   r",\s*(generando|permitiendo|reflejando|evidenciando|posicionando)\b"],
 "pseudohendida": [r"(^|[.!?]\s+)Lo que [^.,;:]{1,40}? (es|son) "],
 "cautela encadenada": [r"\b(podría|puede|pudiera)\b[^.]{0,30}\b(posiblemente|quizás|tal vez|probablemente|eventualmente)\b"],
 "empatía de formulario": [r"\bentiendo que (esto|puede)\b", r"\bes (totalmente )?comprensible\b"],
 "guion largo": [r"—", r"–"],
 "antítesis al final de la frase": [r",\s+no\s+(?:un|una|unos|unas|el|la|los|las|lo|al|a|de|del|como|en|por|para|su|sus|solo)\b[^.;:,]{0,60}[.;]",
   r";\s+no\s+(?:es|son|alcanza|rige|obliga|basta|un|una|el|la|los|las)\b"],
 "remate de tesis": [r"(^|[.!?]\s+)(Este|El presente) (trabajo|artículo|estudio) (sostiene|responde|concluye|cree) que (no|sí)\s*[.:]"],
 "anuncio numerado": [r"(^|[.!?]\s+)(Quedan|Hay|Caben|Existen|Importan|Surgen) (dos|tres|cuatro|cinco) [^.]{0,40}\.",
   r"(^|[.!?]\s+)(Dos|Tres|Cuatro|Cinco) [^.]{1,30} (importan|destacan|merecen atención|interesan)\.",
   r"\btienen un orden\b"],
 "frase que empieza con Y": [r"(^|[.!?]\s+)Y\s"],
 "cierre vacío": [r"\bse (discuten|analizan|abordan|formulan|presentan|exponen) (sus |las |los |algunas |algunos )?(implicancias|implicaciones|consecuencias|reflexiones|conclusiones|perspectivas)\b",
   r"\b(implications|consequences|conclusions) (are|will be) (discussed|presented|drawn)\b"],
 "tic en inglés": [r"\bnot (only|just|merely|simply)\b", r"\bit is not\b[^.]{1,60}\bbut\b", r",\s+not\s+(?:a|an|the|to|by|of|as|in)\b[^.;:,]{0,60}[.;]",
   r"\b(delve|delves|pivotal|tapestry|intricate|multifaceted|underscores?|landscape|navigat(e|es|ing)|crucial|robust|nuanced|showcases?|seamless(ly)?)\b"],
}
REVISAR = {  # legítimos en lenguaje jurídico; revisar uso
 "posible uso legítimo": [r"(?<!derechos )(?<!derecho )\bfundamental(es)?\b", r"\bintegral(es)?\b", r"\benfoque\b", r"\bdimensión\b",
   r"(?<!derecho )(?<!derechos )\breal(es)?\b", r"\bconviene\b", r"\btiene sentido\b", r"\bsuele[n]?\b", r"\btiende[n]? a\b",
   r"\bmás que\b", r"\bgarantiz(ar|a|an)\b", r"\bfacilit(ar|a|an)\b", r"\bgestion(ar|a|an)\b", r"\bdesafíos?\b", r"\boportunidad(es)?\b"],
 "tríada negativa": [r"\bni\b[^.]{1,60},\s*ni\b[^.]{1,60},?\s*ni\b"],
 "enumeración ordinal (anunciada)": [r"(^|[.!?]\s+)(La|El) (primer[ao]?|segund[ao]|tercer[ao]?|cuart[ao]) (es|son|consiste)\b"],
 "demostrativo sin sustantivo": [r"(^|[.!?]\s+)(Eso|Esto|Ello|Aquello)\b"],
 "elipsis nominal (repetir el sustantivo)": [r"\b(la|las|los) del\b", r"\b(la|las|los) de (la|las|los)\b"],
}

MESES = r"(enero|febrero|marzo|abril|mayo|junio|julio|agosto|septiembre|setiembre|octubre|noviembre|diciembre|january|february|march|april|may|june|july|august|september|october|november|december)"
FECHA = re.compile(r"(El|On|In|En|A partir del?|Desde el|Desde)\s+(\d{1,2}\s+(de\s+)?" + MESES + r"|" + MESES + r"(\s+de)?\s+\d{1,4}|\d{4}\b)", re.IGNORECASE)

def frases(t):
    return [f.strip() for f in re.split(r"(?<=[.!?])\s+", t) if len(f.split()) >= 3]

def main(ruta):
    texto = open(ruta, encoding="utf-8").read()
    lineas = texto.splitlines()
    total = 0
    for nivel, tabla in (("PROHIBIDO", PROHIBIDO), ("REVISAR", REVISAR)):
        for cat, pats in tabla.items():
            for p in pats:
                for i, l in enumerate(lineas, 1):
                    for m in re.finditer(p, l, re.IGNORECASE):
                        a, b = max(0, m.start()-35), min(len(l), m.end()+35)
                        print(f"[{nivel}] {cat} | línea {i}: …{l[a:b]}…")
                        total += nivel == "PROHIBIDO"
    fs = frases(texto)
    for x, y in zip(fs, fs[1:]):
        wx, wy = x.lower().split()[:2], y.lower().split()[:2]
        if wx == wy:
            print(f"[PROHIBIDO] anáfora | «{x[:50]}…» / «{y[:50]}…»"); total += 1
    for n, par in enumerate([p for p in re.split(r"\n\s*\n", texto) if p.strip()], 1):
        ls = [len(f.split()) for f in frases(par)]
        if len(ls) >= 4 and statistics.mean(ls) > 0 and statistics.pstdev(ls)/statistics.mean(ls) < 0.3:
            print(f"[REVISAR] ritmo uniforme | párrafo {n}: largos {ls}")
    pars = [len(p.split()) for p in re.split(r"\n\s*\n", texto) if len(p.split()) > 15]
    if len(pars) >= 4 and statistics.pstdev(pars)/statistics.mean(pars) < 0.2:
        print(f"[REVISAR] párrafos de tamaño parejo: {pars}")
    # Frases cortas de golpe o de anuncio dentro de párrafos de prosa
    for n, par in enumerate([p for p in re.split(r"\n\s*\n", texto) if p.strip()], 1):
        fp = frases(par)
        if len(fp) < 2:
            continue
        for f in fp:
            if len(f.split()) <= 7 and f.endswith(".") and f[:1].isupper():
                print(f"[REVISAR] frase corta de golpe | párrafo {n}: «{f}»")
    # Comprensión: frases largas, sin contar las citas entre paréntesis
    for par in [p for p in re.split(r"\n\s*\n", texto) if p.strip() and not p.lstrip().startswith("#")]:
      for f in frases(par):
        limpia = re.sub(r"\([^()]*\d{4}[^()]*\)", "", f)
        if len(limpia.split()) > 45:
            print(f"[REVISAR] frase larga ({len(limpia.split())} palabras) | «{f[:70]}…»")
    # Densidad de dos puntos (fuera de títulos y referencias)
    cuerpo = re.split(r"\n#+\s*(Referencias|Bibliografía)\b", texto)[0]
    dp = len(re.findall(r":\s", cuerpo)); pal = max(1, len(cuerpo.split()))
    if dp * 1000 / pal > 3:
        print(f"[REVISAR] {dp} dos puntos en {pal} palabras ({dp*1000/pal:.1f} por mil): convertir los de revelación en subordinadas")
    # Resumen o abstract que abre con una fecha o un hecho noticioso, o con la misma apertura de la introducción
    bloques = [b.strip() for b in re.split(r"\n\s*\n", texto) if b.strip()]
    aperturas = {}
    for k, b in enumerate(bloques[:-1]):
        tit = re.sub(r"^#+\s*", "", b).strip().lower()
        if tit in ("resumen", "abstract", "introducción", "introduccion", "introduction"):
            sig = bloques[k + 1]
            aperturas[tit] = " ".join(sig.split()[:6]).lower()
            if tit in ("resumen", "abstract") and FECHA.match(sig):
                print(f"[PROHIBIDO] resumen que abre con fecha o hecho | «{sig[:70]}…»"); total += 1
    if "resumen" in aperturas and aperturas.get("resumen") == aperturas.get("introducción"):
        print("[PROHIBIDO] resumen e introducción abren igual"); total += 1
    if not aperturas and bloques and FECHA.match(bloques[0]):
        print(f"[REVISAR] el texto abre con una fecha; si es un resumen o un abstract, reescribirlo | «{bloques[0][:70]}…»")
    negr = len(re.findall(r"\*\*[^*]+\*\*", texto))
    if negr > 6:
        print(f"[REVISAR] {negr} negritas")
    print(f"\nTotal de hallazgos prohibidos: {total}")
    sys.exit(1 if total else 0)

if __name__ == "__main__":
    main(sys.argv[1])
```