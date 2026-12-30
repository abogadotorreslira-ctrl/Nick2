---
name: "pjud-tablas-corte"
description: "Verifica en la Programación de Salas del PJUD si causas de Corte de Apelaciones o Corte Suprema están en tabla, incluida la semana siguiente. Úsala con un rol o una planilla: \"revisa las tablas\", \"está en tabla\", \"confirma el alegato\"."
---

# Verificar tabla de Corte en PJUD (Programación de Salas)

Revisión (normalmente los viernes en la tarde) de si las causas de Corte del estudio quedaron en tabla para la semana siguiente. El formulario web de "Programación de Salas" no sirve: el dropdown **Libro/Tipo** (`#progTipoCausa`) nunca se puebla (ningún handler de la página lo llena; verificado el 2026-10-02) y `buscarRecurso()` bloquea con "Por favor seleccione el tipo de libro". Se consultan directamente los endpoints que usa la página, desde una pestaña del navegador con sesión en la OJV. La consulta es pública, pero la sesión evita problemas de origen y cookies.

## Cuándo usar

- "Revisa las tablas", "¿está en tabla para la próxima semana?", "verifica el alegato", "programación de salas", "confirma la sala y número de tabla", "la causa fue suspendida, ¿quedó en tabla nueva?".
- Cuando el usuario entrega un Excel/planilla con causas (tribunal, rol, caratulado): revisar todas las filas cuyo tribunal sea una Corte de Apelaciones o la Corte Suprema. Las de juzgados de primera instancia no van a tabla y se omiten. El rol en la planilla puede venir con anotaciones ("19355 - 2026 (civil) no", "ya tuvo", "23-09 LA ULTIMA"): extraer número, año y libro.

Para ebooks, movimientos, audiencias o plazos de primera instancia usar `pjud-causas`.

## Navegador

La consulta se hace desde el navegador del computador del usuario (probada en Chrome con la extensión de Claude). Si la sesión no tiene navegador disponible, la primera línea de la respuesta es `Advierto que necesito el navegador abierto para revisar las tablas de Corte.`, y se deja preparada la lista de causas (Corte, rol, año, libro) para ejecutarla cuando el navegador esté abierto. No se anuncia un alegato sin haber consultado.

## Flujo

1. Cargar las herramientas del navegador en un solo ToolSearch (en Chrome: `tabs_context_mcp, navigate, computer, javascript_tool`).
2. `tabs_context_mcp` con `createIfEmpty:true`, navegar a `https://oficinajudicialvirtual.pjud.cl/indexN.php` y tomar screenshot. Si aparece el login, pedir al usuario que entre con Clave Única y reintentar. Con sesión activa, el menú lateral muestra "Programación de Salas"; hacer clic ahí (no es imprescindible, pero deja cargado `ajaxProg.js` y jQuery).
3. Ejecutar el snippet de abajo con `javascript_tool` (un `fetch` por causa, todo en una sola ejecución). No imprimir el código fuente de funciones de la página ni URLs con query string: el tool bloquea esas salidas ("BLOCKED: Cookie/query string data"). Devolver solo datos parseados.
4. Filtrar las filas por el **libro** correcto: el mismo número de rol existe en Civil, Penal, Protección, Familia, Amparo, Policía Local, etc. de la misma Corte y el endpoint devuelve todos. Usar la carátula y el libro de la planilla para quedarse con la fila que corresponde.
5. Informar: Sala, N° de tabla, carátula, libro, fecha. Separar fechas futuras (lo que interesa) de la última vista pasada (sirve para confirmar "ya tuvo"). Si no hay ninguna fila del libro correcto, decir que no está en tabla.
6. Antes de concluir "no está para la próxima semana", confirmar que la tabla de la semana siguiente ya está publicada en esa Corte (ver "Comprobar publicación").

## Endpoints (verificados 2026-10-02)

Todos POST `application/x-www-form-urlencoded` con header `X-Requested-With: XMLHttpRequest`, rutas relativas al origen de la OJV. Responden HTML; los buscadores devuelven `<tr>` sueltos: envolver en `<table>` antes de parsear con DOMParser, si no las filas se pierden.

**Corte de Apelaciones, búsqueda por causa**
`/programacionSalas/apelaciones/resultadoBuscarRecursosApelaciones.php`
Campos: `progCorte` (código Corte), `progTipoCausa` (dejar **vacío**: devuelve todos los libros con ese rol-año; con código específico responde vacío), `progRolCausa`, `progEraCausa`, `progTipoLibro` (vacío).
Columnas: Sala | N° | Carátula | "rol-año Libro" | Fecha (dd/mm/aaaa). Incluye fechas pasadas y futuras, sin orden.

**Corte Suprema, búsqueda por causa**
`/programacionSalas/suprema/resultadoBuscarRecursosSuprema.php`
Campos: `progRolCausa`, `progEraCausa`, `progTipoTabla` (vacío). Mismas columnas; la Sala viene como "Primera, CIVIL", "Segunda, PENAL", etc.

**Comprobar publicación de la semana siguiente** (constitución de una sala en una fecha)
`/programacionSalas/apelaciones/modal/constitucionSala.php` con `numSala`, `codCorte`, `tipoTabla` (3 = ordinaria), `fechaInicio` (dd/mm/aaaa), `nombreSala`, `nombreCorte` (los dos últimos pueden ir vacíos). Devuelve integrantes y luego filas `N° | Causa | Ingreso | Naturaleza`. Si para el lunes siguiente la sala 1 devuelve causas, la tabla ya está publicada. Para Suprema: `/programacionSalas/suprema/modal/constitucionSalaSuprema.php` con `codCorte:'0'`.

**Listados auxiliares**
- Tipos de tabla por Corte: `/programacionSalas/json/comboCorte.php` con `accion:'progTipoTabla', codCorte`. Suprema: `/programacionSalas/json/comboSuprema.php`.
- Libros por Corte (lo que debería poblar el dropdown roto): `comboCorte.php` con `accion:'progTipoLibro', codCorte`.
- Tabla de la semana en curso por tipo: `/programacionSalas/apelaciones/listadoTipoApelaciones.php` con `codCorte, tipoTabla` (solo muestra la semana actual, no la siguiente; por eso no sirve para confirmar publicación).

## Códigos

Cortes (`progCorte`): Arica 10, Iquique 11, Antofagasta 15, Copiapó 20, La Serena 25, Valparaíso 30, Rancagua 35, Talca 40, Chillán 45, Concepción 46, Temuco 50, Valdivia 55, Puerto Montt 56, Coyhaique 60, Punta Arenas 61, Santiago 90, San Miguel 91. Suprema usa su propio endpoint.

Libros (`progTipoLibro`, informativo): Civil 1, Criminal 2, Trabajo-menores-p.local 3, Reforma procesal penal 8, Familia 11, De cobranza 13, Reforma Laboral 18, Protección 19, Amparo 20, Tributario y Aduanero 24, Traspaso Corte Marcial 25, Ambiental 26. Etiquetas que aparecen en la columna de libro de los resultados: "Civil", "Penal", "Protección", "Amparo", "Familia", "Policia Local", "Laboral - Cobranza", "Reforma Laboral".

Tipos de tabla Santiago (`progTipoTabla`): ordinaria 3, agregada 1, radicada 2, ordinaria especial 14:30 4, extra. especial 5, ordinaria penal 12, extraordinaria penal 14, extra crimen 22, familia 30, cobranza 41, agregada extraordinaria 49, alegatos pendientes 53.

## Snippet para `javascript_tool` (revisión de planilla)

```js
const H={'Content-Type':'application/x-www-form-urlencoded; charset=UTF-8','X-Requested-With':'XMLHttpRequest'};
function parse(h){const d=new DOMParser().parseFromString('<table>'+h+'</table>','text/html');return [...d.querySelectorAll('tr')].map(tr=>[...tr.querySelectorAll('td')].map(c=>c.textContent.trim().replace(/\s+/g,' '))).filter(r=>r.length)}
async function ica(corte,rol,era){const r=await fetch('/programacionSalas/apelaciones/resultadoBuscarRecursosApelaciones.php',{method:'POST',headers:H,body:new URLSearchParams({progCorte:corte,progTipoCausa:'',progRolCausa:rol,progEraCausa:era,progTipoLibro:''})});return parse(await r.text())}
async function cs(rol,era){const r=await fetch('/programacionSalas/suprema/resultadoBuscarRecursosSuprema.php',{method:'POST',headers:H,body:new URLSearchParams({progRolCausa:rol,progEraCausa:era,progTipoTabla:''})});return parse(await r.text())}
// list: [corte ('CS' o código), rol, año, regex del libro esperado]
const list=[['90','1589','2026','familia'],['CS','43282','2026','civil']];
function dt(s){const [d,m,y]=s.split('/');return new Date(+y,+m-1,+d)}
const today=new Date(); today.setHours(0,0,0,0);
const out=[];
for(const [c,rol,era,lib] of list){const rows=c==='CS'?await cs(rol,era):await ica(c,rol,era);const m=rows.filter(x=>new RegExp(lib,'i').test(x[3]));const fut=m.filter(x=>dt(x[4])>=today);const past=m.filter(x=>dt(x[4])<today).sort((a,b)=>dt(b[4])-dt(a[4]));out.push({rol:rol+'-'+era,corte:c,futuras:fut.map(x=>x[0]+' N°'+x[1]+' '+x[2]+' '+x[4]),ultima:past[0]?past[0][0]+' N°'+past[0][1]+' '+past[0][4]:null,otrosLibros:rows.length-m.length})}
window.__tabla=out; JSON.stringify(out)
```

Si la salida se trunca, leer `window.__tabla` por tramos (`JSON.stringify(window.__tabla.slice(10))`).

Comprobar publicación (una llamada por Corte, con la fecha del lunes siguiente):

```js
const r=await fetch('/programacionSalas/apelaciones/modal/constitucionSala.php',{method:'POST',headers:H,body:new URLSearchParams({numSala:'1',codCorte:'90',tipoTabla:'3',fechaInicio:'05/10/2026',nombreSala:'',nombreCorte:''})});
const d=new DOMParser().parseFromString(await r.text(),'text/html');
[...d.querySelectorAll('tr')].filter(tr=>tr.querySelectorAll('td').length===4).length // >0 = publicada
```

## Interpretación

- `futuras` vacío y publicación de la semana siguiente confirmada: la causa no está en tabla la próxima semana.
- `ultima` con fecha pasada reciente: la causa ya se vio (coincide con las marcas "ya tuvo" / "la última" de la planilla). Si en Movimientos figura "Suspendida", la Programación todavía no refleja la reprogramación: avisar antes de anunciar alegato.
- `otrosLibros` > 0 solo indica homónimos de rol en otros libros; no es un hallazgo.
- Respuesta vacía en todas las causas: revisar que la sesión siga activa (el fetch devuelve un HTML de login) y que el rol sea el de la Corte, no el del tribunal de origen.

## Verificación cruzada

Cuando el resultado sea crítico (anuncio de alegato, videoconferencia, solicitud de suspensión), revisar además los Movimientos de la causa en Consulta Unificada (última resolución de "Tabla", "Suspendida", "Radicada" o "Autos en relación"). Si el endpoint y la fuente interna dan fechas distintas, no anunciar alegato sobre una fecha no publicada.

## Entrega

Responder en prosa breve: primero las causas con fecha futura (Corte, rol, carátula, sala, N°, fecha), después las que ya se vieron, y una línea con el resto ("sin tabla"). No pedir al usuario que llene el formulario web ni ofrecerle hacerlo él.