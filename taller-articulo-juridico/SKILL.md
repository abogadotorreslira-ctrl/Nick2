---
name: "taller-articulo-juridico"
description: "Producción de un artículo jurídico para revista: carpeta del proyecto, texto por secciones en .txt, scripts que arman el .docx y la tabla de citas, versionado, rutas a fuentes oficiales y control de coherencia entre versiones. Úsala al iniciar o retomar un artículo, junto con redaccion-articulo-academico."
---

# Taller del artículo jurídico

Esta skill es la parte operativa. No reemplaza a las otras: `redaccion-articulo-academico` gobierna la tesis y el esqueleto; `verificar-fuentes` y `verificar-leychile`, las citas; `redaccion-revision-final`, los tics. Aquí está lo que ahorra tiempo: cómo se organiza el trabajo, cómo se construyen los archivos y qué errores ya se cometieron una vez.

## 1. Antes de escribir: tres definiciones que evitan reescrituras

Las reescrituras más caras del artículo BBNJ (seis versiones en un día) vinieron de no fijar esto al comienzo. Se pregunta al usuario y se anota en el Léame:

1. **Qué tipo de artículo es.** Disciplina y problema en una frase ("derecho administrativo y derecho del mar; qué órgano evalúa y con qué habilitación"). Lo que no es el problema (historia legislativa, facultades presidenciales, iniciativa de ley) queda fuera o como apoyo. Si un párrafo suena a minuta de política pública o a informe al Ejecutivo, se saca.
2. **Qué línea toma cada tesis discutible: fuerte o defensa plena.** Nunca el término medio "puede hacerse hoy, pero convendría una ley porque alguien podría objetarlo". Si el texto cita doctrina exigente (la competencia solo la da la ley), la tesis debe ser coherente con ella.
3. **Diagnóstico de la revista.** Antes del primer borrador se leen las normas editoriales vigentes y los resúmenes de 15 a 20 artículos de números recientes, y se anota: extensión, límite del resumen, número de palabras clave, sistema de citas, listas separadas de jurisprudencia y normas, anonimato, y cómo formulan sus tesis los artículos publicados (problema, tesis, conclusión; sin recomendaciones al gobierno). Si el sitio de la revista bloquea con verificación anti-bot, no se elude: se usa el repositorio revistaschilenas.uchile.cl. En el Chrome del usuario, la verificación automática (Anubis) se resuelve sola al cargar la página; ninguna verificación que pida intervención se elude.

Además del texto vigente de las normas:
- Se revisa su historia en las copias del Wayback Machine (la API `web.archive.org/cdx/search/cdx?url=<página de envíos>` lista las fechas). Las normas cambian: la Revista Tribuna Internacional bajó en marzo de 2026 el límite de los artículos de 8.000 a 9.000 palabras a 5.000 a 6.000. Los textos publicados después de un cambio pueden haberse enviado con la norma anterior, así que su extensión no autoriza a exceder la vigente.
- Se mide la extensión de cinco artículos recientes sobre su PDF (en los sitios OJS, `pdfjsLib` del visor permite contar palabras página por página) y se lee cómo formulan sus resúmenes.
- El resumen y el abstract se cuentan por separado contra su límite antes de cada entrega. En "Inmunidad de papel" el resumen pasó varias versiones con 222 palabras sobre un máximo de 200 porque solo se contaba el total.
- Se anota el formato exacto de la cita en el texto según el ejemplo de la revista (por ejemplo, los dos apellidos de los autores hispanos: "(Llanos Mansilla 2021, 87)").

## 2. Carpeta del proyecto (en el computador del usuario)

Regla permanente del usuario para artículos y demás trabajos académicos: en la carpeta madre queda solo lo que se entrega, en su última versión. Todo lo demás va en las subcarpetas.

```
<Nombre del proyecto>/
  Artículo <tema> (vN, anónimo).docx      ← lo que se sube a la revista, solo la versión vigente
  Datos de autoría (se envía aparte).docx ← completo, sin campos por confirmar
  1. Borradores anteriores/
  2. Fuentes/        (subcarpetas por tipo: Doctrina, Jurisprudencia, Normas, Práctica comparada…)
  3. Notas de investigación/   (Registro de fuentes; Cambios editoriales; Revisión adversarial y su respuesta)
  4. Archivo/        (Versiones anteriores del artículo; Tablas de citas anteriores; Controles de cambios anteriores; Fuentes reemplazadas)
  5. Respaldo de la versión vigente/   (Artículo con autor (vN).docx; Tabla de citas del artículo (vN).pdf; Control de cambios (vN-1 a vN).docx; Léame.md)
```

Si la revista pide otra cosa (por ejemplo, el artículo con autor), lo que se entrega es lo que la revista pide, y solo eso va en la carpeta madre.

Reglas: nombres sin guiones bajos; toda fuente descargada queda respaldada en `2. Fuentes`; ningún archivo suelto en la carpeta madre fuera de lo que se entrega (una fuente que el usuario deje ahí se mueve a `2. Fuentes`); cada versión nueva reemplaza a la anterior en la carpeta madre y en `5. Respaldo de la versión vigente`, y la anterior pasa con `mv` a la subcarpeta que corresponde de `4. Archivo` (no se borra nada); el Léame (en `5.`) y el registro de cambios se actualizan en la misma entrega. Los datos de autoría (nombre, filiación, ORCID) se confirman en orcid.org antes de escribirlos: no se asume de quién es un ORCID.

## 3. El texto vive en archivos .txt por sección

En el directorio de trabajo: `resumen.txt`, `abstract.txt`, `intro.txt`, `s1.txt` … `sN.txt`, `biblio.txt`, `juris.txt`, `normas.txt`, `tabla.tsv`. Primera línea de cada sección = título; subtítulos como `3.1. Título`; párrafos separados por línea en blanco.

Convenciones del texto fuente:
- Comillas ASCII `"…"` para citas: el script las convierte a «» alternando. Por eso una cita dentro de otra usa “ ” y nunca `"`.
- `*texto*` = cursiva.
- Cero rayas.

Para editar: reemplazos con Python que **afirman** que el texto antiguo existe (`assert a in t`), nunca reescribir un archivo de memoria. Si un archivo fue modificado desde bash, la herramienta Write falla: usar heredoc o Python.

Una versión nueva = copiar el directorio (`cp -r v5 v6`), editar ahí, reconstruir.

## 4. Scripts

`build.js` (ajustar título, palabras clave, lista de secciones y tipografía a la revista; el ejemplo es Times New Roman 12, justificado, interlineado simple, A4, propiedades del documento vacías para el anonimato):

```javascript
const fs=require('fs');
const {Document,Packer,Paragraph,TextRun,HeadingLevel,AlignmentType}=require('docx');
const F="Times New Roman";
const R=(t,o={})=>new TextRun({text:t,font:F,size:24,...o});
function guill(s){let open=true;return s.replace(/"/g,()=>{const r=open?'«':'»';open=!open;return r;});}
function runs(s){const out=[];for(const p of s.split(/(\*[^*]+\*)/)){if(!p)continue;if(p.startsWith('*')&&p.endsWith('*'))out.push(R(p.slice(1,-1),{italics:true}));else out.push(R(p));}return out;}
const P=(s,o={})=>new Paragraph({alignment:AlignmentType.JUSTIFIED,spacing:{after:240,line:240},...o,children:runs(s)});
const H1=(t)=>new Paragraph({heading:HeadingLevel.HEADING_1,children:[R(t,{bold:true})]});
const H2=(t)=>new Paragraph({heading:HeadingLevel.HEADING_2,children:[R(t,{bold:true})]});
const TITULO="…", TITLE="…", CLAVE="Palabras clave: …", KEYS="Keywords: …", SECS=['intro','s1','s2','s3','s4','s5','s6','s7'];
const c=[];
c.push(new Paragraph({alignment:AlignmentType.CENTER,spacing:{after:240},children:[R(TITULO,{bold:true})]}));
c.push(new Paragraph({alignment:AlignmentType.CENTER,spacing:{after:360},children:[R(TITLE,{bold:true})]}));
c.push(new Paragraph({spacing:{after:120},children:[R("Resumen",{bold:true})]}));
c.push(P(guill(fs.readFileSync('resumen.txt','utf8').trim()))); c.push(P(CLAVE));
c.push(new Paragraph({spacing:{after:120},children:[R("Abstract",{bold:true})]}));
c.push(P(fs.readFileSync('abstract.txt','utf8').trim())); c.push(P(KEYS));
for(const f of SECS){
  fs.readFileSync(f+'.txt','utf8').split(/\n\s*\n/).map(x=>x.trim()).filter(Boolean).forEach((b,i)=>{
    if(i===0) c.push(H1(b)); else if(/^\d+\.\d+\. /.test(b)&&b.length<160) c.push(H2(b)); else c.push(P(guill(b)));
  });
}
const lista=(f)=>{for(const l of fs.readFileSync(f,'utf8').split('\n').filter(Boolean)) c.push(P(l,{indent:{left:567,hanging:567}}));};
c.push(H1("Bibliografía")); lista('biblio.txt');
c.push(H2("Jurisprudencia y dictámenes citados")); lista('juris.txt');
c.push(H2("Normas citadas")); lista('normas.txt');
const h={run:{font:F,size:24,bold:true,color:"000000"},paragraph:{spacing:{before:240,after:240},keepNext:true}};
const doc=new Document({creator:"",title:"",description:"",lastModifiedBy:"",subject:"",keywords:"",
 styles:{default:{document:{run:{font:F,size:24}},heading1:h,heading2:h}},
 sections:[{properties:{page:{size:{width:11906,height:16838},margin:{top:1440,bottom:1440,left:1440,right:1440}}},children:c}]});
Packer.toBuffer(doc).then(b=>fs.writeFileSync(process.argv[2],b));
```

`tabla_build.js` lee `tabla.tsv` (cuatro columnas separadas por tabulador: cita en el artículo con sus secciones; fuente y ubicación; pasaje literal comprobado; estado y fecha de consulta) y arma una tabla apaisada con el sello como primera línea:

```javascript
const fs=require('fs');
const {Document,Packer,Paragraph,TextRun,Table,TableRow,TableCell,WidthType,PageOrientation,ShadingType}=require('docx');
const F="Times New Roman";
const P=(t,o={})=>new Paragraph({spacing:{after:60},children:[new TextRun({text:t,font:F,size:o.size||18,bold:o.bold})]});
const rows=fs.readFileSync('tabla.tsv','utf8').split('\n').filter(Boolean).map(l=>l.split('\t'));
const W=[500,2700,2600,5600,2300], TOT=W.reduce((a,b)=>a+b,0);
const cell=(t,w,h)=>new TableCell({width:{size:w,type:WidthType.DXA},shading:h?{type:ShadingType.CLEAR,fill:"D9D9D9",color:"auto"}:undefined,margins:{top:60,bottom:60,left:80,right:80},children:[P(t,{bold:h})]});
const head=new TableRow({tableHeader:true,children:['N°','Cita en el artículo (sección)','Fuente y ubicación','Pasaje literal o contenido comprobado','Estado y consulta'].map((t,i)=>cell(t,W[i],true))});
const body=rows.map((r,k)=>new TableRow({children:[String(k+1),...r].map((t,i)=>cell(t||'',W[i],false))}));
const doc=new Document({creator:"",title:"",styles:{default:{document:{run:{font:F,size:18}}}},
 sections:[{properties:{page:{size:{width:11906,height:16838,orientation:PageOrientation.LANDSCAPE},margin:{top:851,bottom:851,left:851,right:851}}},
 children:[P(process.argv[3],{bold:true,size:20}),P(process.argv[4]||'Tabla de citas. Documento de trabajo; no se envía a la revista.',{size:20}),
 new Table({width:{size:TOT,type:WidthType.DXA},columnWidths:W,rows:[head,...body]})]}]});
Packer.toBuffer(doc).then(b=>fs.writeFileSync(process.argv[2],b));
```

Construcción y control (una sola pasada):

```bash
cat resumen.txt intro.txt s*.txt > cuerpo.txt
python3 -I revisar_tics.py cuerpo.txt | grep -v '^\[REVISAR\]'      # debe dar 0 prohibidos en el cuerpo
wc -w resumen.txt abstract.txt                                      # límite de la revista
NODE_PATH=$(npm root -g) node build.js "Artículo X (vN, anónimo).docx" && zip -d "Artículo X (vN, anónimo).docx" '*/'
NODE_PATH=$(npm root -g) node tabla_build.js "Tabla de citas del artículo (vN).docx" "<sello>" "Tabla de citas, versión N (fecha)…"
soffice --headless --convert-to pdf *.docx
pdftotext "Artículo X (vN, anónimo).pdf" - | wc -w                  # extensión total con bibliografía
```

Entrega: copiar a `/mnt/user-data/outputs`; con `device_commit_files`, el artículo anónimo y los datos de autoría van a la carpeta madre, y la versión con autor, la tabla de citas (.pdf), el control de cambios y el Léame van a `5. Respaldo de la versión vigente`; mover la versión anterior a `4. Archivo`, y enviar los archivos al chat si el usuario los pide.

## 5. Control de coherencia en cada cambio de tesis

Un cambio en una sección casi nunca es local. Después de tocar una afirmación central:

1. `grep` de la frase antigua y de sus variantes en **resumen, abstract, introducción, conclusiones y objeciones**. El abstract en inglés se olvida siempre.
2. Revisar las remisiones internas ("sección 3.2") si se renumeró o retituló algo.
3. Preguntarse si el cambio deja una pregunta sin respuesta (ejemplo real: decir que el ministerio no tiene competencia para adoptar la determinación obliga a decir quién la adopta, o que nadie).
4. Verificar que dos párrafos cercanos no apliquen calificaciones incompatibles al mismo acto (ejemplo real: tratarlo como política exterior ajena a la Ley 19.880 y, dos párrafos después, aplicarle esa ley).
5. Si se agregan o quitan normas, actualizar `normas.txt`, `tabla.tsv` (columna de secciones incluida) y el conteo del sello.
6. Toda limitación metodológica declarada ("no se revisó X") se cierra verificando X si el caso de estudio la vuelve relevante; si no se puede, se acota la tesis a "las normas revisadas".

## 6. Rutas a fuentes que ya funcionan (en el Chrome del usuario)

- **Ley Chile**: bloque `window.LC` de `verificar-leychile` en una pestaña de bcn.cl/leychile. Para encontrar un idNorma: `fetch('https://nuevo.leychile.cl/servicios/Consulta/listaresultadosimple?cadena=<texto>&exacta=0&tipoviene=1&npagina=1&itemsporpagina=8&orden=2&tipoNormaBA=&seleccionado=0&filtros=')` devuelve IDNORMA, NORMA, TITULO_NORMA. Para revisar un cuerpo completo: `LC.norma(id, hoy, false)` y recorrer `html` con `LC.limpio`; guardar en una variable de `window` y leer por tramos (la salida se corta cerca de 1.000 caracteres; nada de `?`, `&`, `=` en la salida). Las citas textuales se comprueban con `texto.includes(cita)`, no a ojo. Algunos decretos tienen doble articulado ("Artículo 104 (DEL ART. PRIMERO)").
- **Tribunal Constitucional**: `https://tramitacion.tcchile.cl/tc/buscador` → buscar el número de rol → abrir la causa (ej. `146-92-CDS`) → trámite "Sentencia y notificación" → `span[title="Descargar Documento"]`. Para obtener la dirección sin abrir pestaña, interceptar `window.open`; luego `fetch('/tc/download/<n>')` y descargar con un blob y `<a download>` con nombre descriptivo. Las sentencias antiguas son escaneos: OCR con `pdftoppm -r 150 -gray -png` + `tesseract -l spa` en paralelo, y **cada pasaje que se va a citar se confirma mirando la imagen de la página**. La fecha de la sentencia se toma de su primera línea, no del oficio de remisión.
- **Descargas**: una por pestaña (la segunda se bloquea); caen en Descargas y se copian con `device_bash` a `2. Fuentes`. Para leerlas en la nube: `device_stage_files`.
- **Libros en PDF**: anotar el desfase entre página impresa y página del PDF de cada libro en el registro de fuentes y citar siempre la impresa.
- Fuentes en inglés: la traducción propia se advierte una vez en la introducción.

## 7. Jurisprudencia y revisión

- Buscar, descargar de la fuente oficial, leer completa y guardar en `2. Fuentes`. Cumplido eso, entra al texto sin consulta previa (regla del usuario, 27-12-2026). En la tabla de citas va con rol, fecha, considerando literal, si está firme y la advertencia de qué no dice (ej.: "trata de prohibiciones, no de autorización previa"). Cada entrega informa cuáles entraron, qué tienen de adverso para la tesis y si se buscaron fallos contrarios.
- Revisión adversarial por un agente que no redactó, antes del envío y después de cada cambio de tesis; su informe se guarda en `3. Notas de investigación`.
- Cuando el usuario trae un informe externo: contrastar cada punto con la versión vigente antes de aceptarlo (puede haber leído otra versión), separar lo que no corresponde, lo correcto y lo discutible, y preguntar de una vez las decisiones que son de él (línea de la tesis, verificaciones nuevas, jurisprudencia, arquitectura).

## 8. Forma de cada entrega al usuario

1. Primera línea: sello de `verificar-leychile`.
2. Segunda: "Advierto que…" con lo incómodo, si lo hay.
3. Cambios principales, errores propios corregidos, desacuerdos con estructura ("no estoy de acuerdo porque…; haría en cambio…"), cada afirmación con **certeza / probable / suposición**.
4. Lo pendiente de su decisión y el paso siguiente en una línea.

## 9. Pendientes que se anotan en el Léame desde el primer día

Plazos de solicitudes de transparencia en curso; decisiones externas que pueden cambiar el texto (conferencias de las partes, entrada en vigor de leyes extranjeras, reglamentos por dictarse); segunda revisión adversarial; y nueva verificación completa en Ley Chile el día del envío.