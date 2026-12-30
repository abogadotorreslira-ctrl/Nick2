---
name: "pjud-causas"
description: "Causas de primera instancia en la Oficina Judicial Virtual: ubicar la causa, leer movimientos, bajar expediente o documentos, informar audiencias y plazos. Úsala con un rol o una planilla de causas civiles (C-) o laborales."
---

# Causas en la Oficina Judicial Virtual: consulta, expediente, audiencias y plazos

Úsala cuando el usuario diga "revisa esta causa", "baja el ebook", "descarga el expediente", "descarga las sentencias", "baja los documentos del PJUD", "procesa el excel de causas", "recopila los documentos de la causa", "sub-paso A del recopilador", "qué plazo tengo", "cuándo vence", "cuándo es la audiencia", "informe de causas de", o entregue un rol o una planilla de causas civiles (C-) o laborales (T-, O-, M-, E-, S-, U-, V-, I-). Para tablas de Corte usar `pjud-tablas-corte`.

Procedencia de los datos técnicos. Probado en vivo el 2026-10-05 desde Chrome, sin sesión iniciada, sobre la causa civil C-0000-2026: búsqueda (sección 1), apertura del detalle civil (sección 2), lectura de tablas y de un documento con pdf.js (sección 3) y presencia del enlace de ebook. El flujo laboral (modal `#modalDetalleLaboral`, formulario de ebook hacia `newebooklaboral.php` y descarga desde pestaña nueva) viene de una prueba en vivo del 2026-03-29 y no se repitió después. El usuario atiende principalmente causas laborales: la primera vez que se use el flujo laboral, comprobar cada selector y proponer la corrección de esta skill al terminar. Si un selector deja de responder: screenshot, inspeccionar el elemento y proponer la corrección.

## Condiciones previas

1. Navegador del computador del usuario (Chrome con la extensión de Claude; el navegador integrado de la aplicación de escritorio no está probado con este sitio). El sitio rechaza las conexiones desde la nube: curl y un navegador sin cabeza reciben "La URL solicitada ha sido rechazada" (comprobado el 2026-10-04). Si la sesión no tiene navegador disponible, la primera línea de la respuesta es `Advierto que necesito el navegador abierto para consultar la Oficina Judicial Virtual.`; no intentar rutas alternativas y dejar preparada la lista de causas (tribunal, rol, año, libro) para ejecutarla en un paso cuando la conversación quede enlazada al computador con el navegador activo.
2. Credenciales. La Consulta Unificada es pública y funciona sin iniciar sesión (comprobado el 2026-10-05). Mis Causas exige sesión con Clave Única, que inicia siempre la persona titular en su navegador. Claude no escribe claves ni las usa si llegan por el chat; en ese caso avisa que deben cambiarse. Antes de leer Mis Causas, confirmar en pantalla de quién es la sesión abierta y avisar si no coincide con la persona pedida. Al terminar, recordar el cierre de sesión.
3. Salidas de `javascript_tool`. Devolver solo datos ya parseados, como arreglos u objetos JSON. El tool bloquea ("BLOCKED: Cookie/query string data") las salidas con direcciones que llevan parámetros, cookies o código fuente de funciones de la página, y también cadenas armadas con flechas o separadores que parecen pares de clave y valor; no usar los signos igual, et ni interrogación en el texto devuelto. Por eso nunca se arma ni se devuelve la dirección del ebook o de un documento. Para procesos largos, envolver en una función asíncrona que guarde en `window.__res` y marque `window.__done = true`, y leer el resultado en llamadas posteriores. La salida se trunca cerca de los mil caracteres: leerla por tramos.
4. Sin trámites previos. No se verifica ni se pide instalar Playwright. No se pregunta por la carpeta de destino cuando hay una carpeta conectada: los archivos van a `Causas/[ROL] [carátula]/` dentro de ella y se dice dónde quedaron. Sin carpeta conectada, los archivos quedan en Descargas del navegador y se dice así. Guardar un archivo en el disco requiere que el usuario lo haya pedido; leer un documento en memoria para informar su contenido no lo requiere.
5. Datos personales. Los RUT de litigantes se enmascaran en las salidas intermedias y aparecen en el informe solo si el usuario los pide.
6. Nada inventado. Todo lo que se informa de una causa (fechas, resoluciones, partes, montos, audiencias, estado) se lee en el expediente y se indica el folio o documento de donde sale. Lo que no se pudo leer se informa como no leído.

## 1. Ubicar la causa (Consulta Unificada)

Navegar a `https://oficinajudicialvirtual.pjud.cl/indexN.php` (sin sesión redirige a la portada, donde la función también existe) y ejecutar:

```javascript
accesoConsultaCausas();
```

Esperar 4 segundos: carga el formulario en `indexN.php`.

Competencia y tipo según el prefijo del rol:

| Prefijo | Competencia | value `#competencia` | value `#conTipoCausa` |
|---------|-------------|----------------------|-----------------------|
| `C-` | Civil | 3 | "C" |
| `T-`, `O-`, `M-`, `E-`, `S-`, `U-`, `V-`, `I-` | Laboral | 4 | la letra del rol |

Los desplegables son dependientes. Se cambian siempre con `javascript_tool` y disparando `change`; `form_input` no dispara los eventos. Entre uno y otro se esperan 2 a 3 segundos. Después de cada cambio conviene devolver el texto de la opción seleccionada para confirmar que el código corresponde.

```javascript
// 1. Competencia (4 = Laboral, 3 = Civil)
var sel = document.getElementById('competencia');
sel.value = '4';
sel.dispatchEvent(new Event('change'));
```

```javascript
// 2. Corte = Todos (value 0). Con tribunal conocido, usar su código (90 = C.A. de Santiago, comprobado)
var corte = document.getElementById('conCorte');
corte.value = '0';
corte.dispatchEvent(new Event('change'));
```

```javascript
// 3. Tribunal = Todos (value 0). Con tribunal conocido, usar su código
// (271 = 13º Juzgado Civil de Santiago, comprobado el 2026-10-05)
var trib = document.getElementById('conTribunal');
trib.value = '0';
trib.dispatchEvent(new Event('change'));
```

```javascript
// 4. Tipo de causa, rol y año. Para T-0000-2025: tipo T, rol 0000, año 2025
var tipo = document.getElementById('conTipoCausa');
tipo.value = 'T';
tipo.dispatchEvent(new Event('change'));
document.getElementById('conRolCausa').value = '0000';
document.getElementById('conEraCausa').value = '2025';
```

```javascript
// 5. Buscar
document.getElementById('btnConConsulta').click();
```

Esperar 5 segundos y leer las filas de `table tbody tr`. La tabla trae filas de relleno con valores de recusación y suspensión; la fila de la causa es la que contiene el rol (columnas: rol, fecha de ingreso, caratulado, tribunal). Con un solo resultado se abre directamente. Con varios (mismo rol en distintos tribunales), se elige el que coincide con el tribunal o con el demandado esperado; si ninguno coincide, se informa y no se elige al azar.

## 2. Abrir el detalle

El detalle se abre con el enlace de la fila de la causa, nunca con el primer enlace de la página. No usar `document.querySelector('i.fa-search')` ni `document.querySelectorAll('a[href="#modalDetalleLaboral"]')[0]`: la primera lupa pertenece al formulario y no a la fila (comprobado el 2026-10-05), y el primer enlace de detalle puede ser de otra causa cuando hay varios resultados.

Civil (modal `#modalDetalleCivil`), probado el 2026-10-05:

```javascript
var fila = [...document.querySelectorAll('table tbody tr')].find(tr => /C-0000-2026/.test(tr.textContent));
fila.querySelector('a[href="#modalDetalleCivil"]').click();
```

Laboral (modal `#modalDetalleLaboral`), selector probado el 2026-03-29:

```javascript
var fila = [...document.querySelectorAll('table tbody tr')].find(tr => /T-0000-2025/.test(tr.textContent));
(fila.querySelector('a[href="#modalDetalleLaboral"]') || fila.querySelector('img[title="Detalle de la causa"]').closest('a')).click();
```

El contenido del modal carga de forma asíncrona: esperar 6 a 7 segundos antes de leer.

## 3. Leer movimientos y documentos

Estructura del modal civil comprobada el 2026-10-05. Pestañas: Historia, Litigantes, Notificaciones, Escritos por Resolver, Exhortos. Las tablas se identifican por su fila de encabezado: la historia empieza con "Folio" (Folio, Doc., Anexo, Etapa, Trámite, Desc. Trámite, Fec. Trámite, Foja, Georref.); litigantes con "Participante"; notificaciones con "ROL" y "Est. Notif."; escritos por resolver con "Doc." y "Fecha de Ingreso"; exhortos con "Rol Origen". En el modal laboral, comprobar los encabezados la primera vez y anotar las diferencias; si no hay tabla con "Folio", buscar la pestaña de movimientos o resoluciones del modal:

```javascript
var t = [...document.querySelectorAll('#modalDetalleLaboral .nav-tabs a')].find(a => /Resoluc|Movimiento|Historia/i.test(a.textContent));
if (t) t.click();
t ? t.textContent.trim() : 'SIN PESTANA'
```

Se leen siempre la Historia (o Movimientos) y los Escritos por Resolver. Un escrito presentado y aún no proveído aparece solo en Escritos por Resolver y no en la Historia; informar el estado de la causa sin esa tabla lo omite.

```javascript
var md = document.querySelector('#modalDetalleCivil, #modalDetalleLaboral');
function tabla(re) { return [...md.querySelectorAll('table')].find(t => re.test(t.rows[0] ? t.rows[0].textContent : '')); }
function filas(t) { return t ? [...t.querySelectorAll('tr')].map(tr => [...tr.children].map(c => c.textContent.trim().replace(/\s+/g, ' ').replace(/\d{1,2}\.?\d{3}\.?\d{3}-[\dkK]/g, '[RUT]').slice(0, 70))) : 'SIN TABLA'; }
JSON.stringify({historia: filas(tabla(/Folio/i)), porResolver: filas(tabla(/Fecha de Ingreso/i))})
```

Cada documento trae su propio `form`, con método GET y un campo `dtaDoc`. Acciones observadas en una causa civil: `docu.php`, `docuN.php`, `docuS.php`, `docCertificadoDemanda.php`, `docCertificadoEscrito.php` y `newebookcivil.php` (el ebook). En causa laboral se observó el ebook en `newebooklaboral.php`, con el campo `dtaEbook` (2026-03-29). Los enlaces visibles no siempre entregan contenido utilizable; se trabaja con el formulario. Probado el 2026-10-05 con una fila de la historia (devolvió un PDF válido):

```javascript
async function blobDeForm(f) {
  const p = new URLSearchParams(new FormData(f));
  const esGet = (f.getAttribute('method') || 'get').toLowerCase() === 'get';
  const r = await fetch(esGet ? f.action + '?' + p : f.action,
    esGet ? {credentials: 'include'} : {method: 'POST', body: p, credentials: 'include'});
  return await r.blob();   // comprobar blob.type === 'application/pdf' y tamaño mayor a 1000 bytes
}
async function blobDe(tr) { return blobDeForm(tr.querySelector('form')); }
async function guardar(blob, nombre) {   // solo cuando el usuario pidió el archivo
  if (blob.size < 1000) return 'ERROR: ' + blob.size + ' bytes';
  const u = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = u; a.download = nombre;
  document.body.appendChild(a); a.click(); a.remove();
  URL.revokeObjectURL(u);
  return 'OK: ' + blob.size + ' bytes';
}
```

Advertencia del 22-11-2026: en la Oficina Judicial Virtual, el control de seguridad bloqueó un script que traía un documento con fetch y lo leía con pdf.js cargado desde un CDN (sentencia de la Corte Suprema, rol 41.188-2016). Si vuelve a bloquearse, no buscar rodeos: abrir el documento con su ícono "Descargar Documento", que lo muestra en una pestaña con el visor de PDF de Chrome (get_page_text no lee ese visor), y leerlo por capturas si es breve, o descargarlo con autorización del usuario y leerlo en el espacio de trabajo tras device_request_folder_access y device_stage_files.

Para leer un documento sin bajarlo al disco, extraer el texto con pdf.js. Probado el 2026-10-05. Guardar el texto en una variable y leerlo por tramos, o volcarlo en un elemento temporal y leerlo con `get_page_text`:

```javascript
const pdfjs = await import('https://cdn.jsdelivr.net/npm/pdfjs-dist@4.10.38/build/pdf.min.mjs');
pdfjs.GlobalWorkerOptions.workerSrc = 'https://cdn.jsdelivr.net/npm/pdfjs-dist@4.10.38/build/pdf.worker.min.mjs';
const doc = await pdfjs.getDocument({data: await blob.arrayBuffer()}).promise;
let t = '';
for (let i = 1; i <= doc.numPages; i++) {
  const pg = await doc.getPage(i);
  t += (await pg.getTextContent()).items.map(x => x.str).join(' ') + '\n';
}
window.__txt = t;
let el = document.getElementById('__txt') || document.body.appendChild(Object.assign(document.createElement('article'), {id: '__txt'}));
el.textContent = t;
```

Si el documento es un escaneo sin capa de texto (la extracción devuelve pocos caracteres por página), bajarlo y procesarlo con `documentos-lectura`.

## 4. Descargar el expediente completo (ebook)

```javascript
var ebookLink = document.querySelector('a[title="Descargar Ebook"]');
ebookLink !== null  // false: la causa no tiene ebook; seguir con documentos sueltos (sección 3)
```

Primera opción, sin abrir pestaña y no probada todavía: tratar el formulario del ebook como cualquier otro documento.

```javascript
var f = document.querySelector('a[title="Descargar Ebook"]').closest('form');
// blobDeForm(f) y, si es un PDF válido, guardar(blob, nombre)
```

Segunda opción, la verificada el 2026-03-29 en causa laboral: enviar el formulario, que abre una pestaña nueva con el PDF, y descargar desde ella.

```javascript
var form = document.querySelector('a[title="Descargar Ebook"]').closest('form');
form.submit();
```

Esperar 3 a 5 segundos, cambiar a la pestaña nueva (`tabs_context_mcp` para obtener su identificador) y ejecutar en ella:

```javascript
(async () => {
  const response = await fetch(window.location.href, {credentials: 'include'});
  if (!response.ok) return 'ERROR: ' + response.status;
  const blob = await response.blob();
  if (blob.size < 1000) return 'ERROR: blob muy pequeño (' + blob.size + ' bytes)';
  const objectUrl = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = objectUrl;
  a.download = 'EBOOK_T-0000-2025.pdf';  // nombre real según la regla de abajo
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(objectUrl);
  return 'OK: ' + blob.size + ' bytes descargados';
})();
```

Un ebook normal pesa entre 1 y 10 MB. No devolver la dirección del ebook como salida: lleva parámetros y el tool la bloquea.

Nombre del archivo: `{nombre corto del tribunal} {letra}-{rol} {año}.pdf` (por ejemplo `JLT Concepción T-0000 2025.pdf`, `13 JC Santiago C-0000 2026.pdf`). El archivo cae en Descargas del computador; se mueve a la carpeta de la causa si hay carpeta conectada.

Descargado el ebook, si el usuario pidió preparar la causa, se lee y se extraen: hechos y pretensiones del demandante, montos demandados, defensas ya planteadas, últimas resoluciones y audiencias fijadas, cada dato con su folio o página. Para un análisis completo de la causa se usa `analisis-causa`.

## 5. Causas de una persona (Mis Causas)

Con la sesión de la persona titular abierta, recorrer las pestañas de competencia (Corte Suprema, Corte Apelaciones, Civil, Laboral, Penal, Cobranza, Familia, Disciplinario) con los selectores `.nav-tabs a`, y leer las filas `tbody tr` del panel correspondiente. Si existe el enlace "Siguiente", avanzar hasta que no haya más páginas. El recorrido completo excede el tiempo de una ejecución síncrona: usar el patrón `window.__res` / `window.__done`.

Para cada causa vigente, abrir el detalle (sección 2) y aplicar las secciones 3, 6 y 7. Contar las causas dos veces antes de escribir el total en el informe.

## 6. Audiencias fijadas

En causas laborales la audiencia preparatoria y la de juicio suelen pesar más que un plazo escrito. Cada vez que se abre una causa, buscar en la Historia o Movimientos la última resolución que fija, reprograma o suspende una audiencia, y leer en el documento su tipo, fecha, hora y modalidad (presencial o remota, con enlace si lo hay). Si la audiencia cae dentro de los cinco días hábiles siguientes, va en la primera línea de la respuesta. Si el usuario lo pide, se crea el evento en su calendario con el folio de la resolución en la descripción, previa confirmación.

## 7. Control de plazos

Se ejecuta cada vez que se abre una causa, aunque el usuario no lo pida. La revisión de un escrito, la descarga de un expediente y el informe de causas terminan con el estado de los plazos.

1. Identificar la última resolución que abre un plazo para la parte que representa el estudio (traslado, citación, recepción de la causa a prueba, sentencia, apercibimiento, citación a audiencia), y la forma y la fecha de su notificación leídas en el expediente: estampe del receptor, certificado de envío, estado diario, pestaña Notificaciones. La fecha se toma del documento y no de la fecha en que aparece subido. Revisar también Escritos por Resolver: un escrito propio ya ingresado puede haber cumplido el plazo, y uno de la contraparte anticipa un traslado.
2. Revisar la regularidad de la notificación antes de contar. Los requisitos de la forma de notificación usada se leen en el artículo que la regula, abierto en Ley Chile, y se comprueba en el expediente que cada uno conste (en la notificación personal subsidiaria, por ejemplo, las búsquedas certificadas y la resolución que la ordena). Si falta alguno, anotarlo como posible incidente de nulidad, con sus ventajas y costos frente a contestar derechamente, y dejar la decisión al usuario.
3. Ubicar en el texto oficial del código o de la ley aplicable, en Ley Chile y en la versión vigente a la fecha de la notificación, el artículo que fija el plazo y el que regula su cómputo, y leerlos (`verificar-leychile`, `verificar-fuentes`). En causas laborales, el plazo y su cómputo se toman del Código del Trabajo y, solo en lo que este remita, de las normas supletorias, leídas igual en Ley Chile. Cuando la nube no alcanza Ley Chile, se abre desde el navegador. El número del artículo, el plazo y la regla de cómputo se toman del texto leído. Ninguno se escribe de memoria, tampoco como orientación. Si Ley Chile no es accesible desde la sesión, se avisa en la primera línea que se necesita el navegador, que hay un plazo corriendo y desde qué fecha, y el cómputo queda pendiente de verificación; no se entrega una fecha de vencimiento calculada de memoria.
4. Contar día por día y mostrar el cómputo: fecha de notificación, primer día del plazo, días excluidos con su motivo según la regla leída (feriados legales del período, días inhábiles, suspensiones) y fecha de vencimiento. Los feriados del período se comprueban en una fuente oficial del año en curso.
5. Declarar los supuestos del cómputo (lugar de la notificación, aumentos de plazo, pluralidad de demandados, suspensión por incidente) y qué pieza del expediente confirmaría cada uno.
6. Si el vencimiento cae dentro de los cinco días hábiles siguientes, va en la primera línea de la respuesta, antes de cualquier otro contenido.

El cómputo se entrega con el artículo citado, su texto literal y el enlace a Ley Chile, para que el usuario lo compruebe. Es una propuesta para su revisión y no se presenta como plazo cierto mientras quede un supuesto sin confirmar. Si el usuario lo pide, el vencimiento se agenda en su calendario con aviso anticipado, previa confirmación.

## 8. Planilla de causas

La planilla trae tribunal, rol (formato X-NNN-AAAA, a veces con anotaciones), carátula y fecha opcional. Se procesa fila por fila con las secciones 1 a 4 y se lleva un registro por causa: encontrada o no, ebook descargado y tamaño, documentos sueltos, último movimiento, escritos por resolver, audiencia próxima, plazo pendiente. Una causa que falla no detiene el lote; queda anotada con el motivo. Las filas de Corte de Apelaciones o Corte Suprema se derivan a `pjud-tablas-corte`.

## Errores

| Situación | Acción |
|-----------|--------|
| "No se han encontrado resultados" | Anotar "no encontrada" y revisar que el rol sea el del tribunal de origen y no el de la Corte |
| Varios resultados y ninguno coincide con tribunal o demandado | Anotar y no elegir |
| Sin enlace de ebook | Documentos sueltos (sección 3) |
| Blob menor a 1000 bytes o de tipo distinto a PDF | Sesión caída o documento no disponible: volver a navegar al sitio y reintentar una vez |
| El modal no carga | Esperar 5 segundos más y tomar screenshot; si sigue vacío, continuar con la causa siguiente |
| El fetch devuelve la página de inicio de sesión | Pedir a la persona titular que vuelva a entrar |
| Salida "BLOCKED" | Devolver arreglos JSON sin direcciones ni signos igual, et o interrogación |

## Entrega

Respuesta en prosa breve: primero las audiencias y vencimientos próximos, después el estado de la causa con el folio de cada dato, lo descargado y dónde quedó, y al final lo que falló o no se leyó. Los informes para clientes o para el estudio van en PDF, con una página por causa (tribunal, rol, carátula, estado, último movimiento, escritos por resolver, audiencia próxima, plazo pendiente y su cómputo). Las pestañas abiertas para el trabajo se cierran al terminar.

## Compatibilidad con el agente Recopilador de Procurador X

Esta skill cubre el Sub-paso A del Recopilador. Cuando se use dentro de ese flujo, el archivo va a `[RIT]_[CARATULADO]/Expediente_PJUD/EBOOK_[RIT].pdf` y se registra en `MANIFIESTO_RONDA.json`:

```json
"recopilacion": {
  "ebook_pjud": true,
  "ruta_ebook": "[RIT]_[CARATULADO]/Expediente_PJUD/EBOOK_[RIT].pdf",
  "tamano_bytes": 4300000,
  "resoluciones_pjud": 0
}
```

Sin ebook: `"ebook_pjud": false` con una nota del motivo. El contenido extraído del ebook (sección 4) alimenta `CONTEXTO_CAUSA.md` (Sub-paso D).