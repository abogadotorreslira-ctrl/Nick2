---
name: "verificar-leychile"
description: "Verifica en Ley Chile que cada norma citada exista, diga lo atribuido y esté vigente a la fecha relevante y hoy. Úsala SIEMPRE que haya una norma involucrada: escritos, consultas, plazos, borradores retomados."
---

# Verificación de citas legales y de su vigencia en Ley Chile

Prioridad fijada por el usuario: ninguna cita legal errónea ni fuera de vigencia, y cada nueva actividad sobre un trabajo ya iniciado verifica de nuevo sus normas. Esta skill comprueba cada cita contra Ley Chile (Biblioteca del Congreso Nacional) y deja evidencia que él puede revisar en segundos antes de firmar.

Reemplaza a la versión original de Christian Dresdner, cuyo archivo estaba truncado, dependía de scripts que no venían en la skill y comprobaba existencia y contenido del artículo, pero no su vigencia.

## Cuándo se ejecuta

Cada vez que haya una norma involucrada, sea en un escrito, en una consulta breve en el chat o en el cálculo de un plazo. En particular:

1. Al retomar un trabajo ya iniciado. Antes de escribir o modificar una línea de un documento que ya existe (borrador de una conversación anterior, archivo adjunto, texto pegado en el chat, versión redactada por otra persona del estudio), se listan todas las normas que ya cita y se verifican. La verificación de una sesión anterior no vale: la norma pudo cambiar, la fecha relevante pudo correrse y el documento pudo editarse fuera de la conversación.
2. Durante el trabajo. Cada norma que se agrega se verifica antes de escribirla en el documento.
3. Antes de cada entrega. Toda versión que se entrega pasa otra vez por la verificación completa y lleva su sello.

La regla cubre también las actividades que no son redacción pero dependen de una norma: calcular un plazo, responder si algo procede, preparar una minuta para un cliente, revisar el escrito de la contraparte.

Dentro de una misma sesión y un mismo día, una cita ya verificada no se vuelve a consultar, salvo que cambie el artículo, el inciso, la fecha relevante o lo que el documento le atribuye.

## Aviso de navegador

El aviso procede solo si la sesión no dispone de la herramienta `consultar_ley_chile` (ver Vía principal) ni de un navegador. Si la herramienta no está o no responde y tampoco hay un navegador disponible (Chrome con la extensión de Claude, o el navegador integrado de la aplicación de escritorio), la primera línea de la respuesta, antes de cualquier otro contenido, es:

`Advierto que necesito el navegador abierto para verificar en Ley Chile.`

El usuario puede olvidar abrirlo; el aviso va siempre, también en consultas breves. Después se responde igual, con las citas marcadas como no verificadas (ver Sello).

## Sello de verificación

Cada entrega lleva, en la primera línea de la respuesta y al comienzo de la tabla de citas:

`Normas verificadas en Ley Chile el [fecha y hora de Santiago]: [N] citas; [n] sin observaciones; [n] con observaciones resueltas; [n] retiradas; [n] no verificables por esta vía.`

El número de citas del sello se obtiene contando dos veces las referencias del documento final. Un documento sin sello de la sesión en curso se trata como no verificado, también si trae un sello anterior.

Si la verificación no puede ejecutarse (sesión sin herramienta ni navegador, servicio caído), el trabajo no se entrega como definitivo. Se entrega como borrador con esta primera línea: `NORMAS SIN VERIFICAR EN ESTA SESIÓN`, seguida de la lista de citas pendientes. En una consulta breve, cada norma mencionada lleva la marca `no verificada en Ley Chile`. Esa marca no se levanta con una verificación antigua ni con la memoria.

## Qué comprueba y qué no

Comprueba, por cada artículo citado: que la norma es la que el documento nombra; que el artículo existe en la versión vigente a la fecha relevante; su texto literal a esa fecha; desde y hasta cuándo rige esa versión; qué ley la modificó y cuándo empezó a regir la modificación; si está derogado; si el texto de hoy es distinto; y si hay un cambio futuro ya publicado con vigencia diferida.

No puede establecer por sí sola, y por eso lo deja señalado para lectura del usuario:

- La aplicación de disposiciones transitorias de la ley modificatoria a un caso concreto (juicios en tramitación, plazos ya iniciados).
- La derogación tácita que Ley Chile no haya anotado, y la prevalencia de una ley especial.
- Los efectos de sentencias del Tribunal Constitucional sobre el precepto.
- Normas que Ley Chile no contiene: autos acordados, circulares, instrucciones, dictámenes (entre ellos los de la Dirección del Trabajo). Se verifican en el sitio del órgano emisor o quedan como NO VERIFICABLE.
- Ley Chile publica textos actualizados por la Biblioteca del Congreso; la publicación oficial es la del Diario Oficial. En un punto disputado se cita el Diario Oficial.

Ningún sistema deja una cita fuera de toda duda. Lo que esta skill garantiza es que ninguna cita pasa sin haber sido leída en su versión de la fecha correcta, con su rango de vigencia a la vista, y que lo no verificado queda marcado y no pasa por verificado.

## Vía principal: consultar_ley_chile

Primero se busca la herramienta `consultar_ley_chile` (servidor local `claude-gpt` del computador del usuario; si está diferida, se carga con ToolSearch). Consulta los mismos servicios de Ley Chile sin navegador. Probada el 2026-12-18 con los siete casos del final, todos conformes.

- Se reúnen todas las citas en una sola llamada, hasta 15. Cada una lleva `norma` ('Ley 19628', un código por su nombre o 'idNorma 12345'), `articulo`, `fecha` (la relevante, DD-MM-AAAA; vacía es hoy) y, si hay una transcripción, `frase`.
- `frase` informa LITERAL, CASI LITERAL o NO APARECE. Solo LITERAL permite comillas. Reemplaza la comparación carácter por carácter de esa frase.
- Con `frase`, la herramienta puede mostrar solo el párrafo que la contiene y lo dice. Para el control de contenido del Paso 5 o para contar incisos se pide el artículo sin `frase`.
- Una cita NO VERIFICADA se repite una vez. Si persiste, se usa la vía de respaldo en Chrome (Condiciones y Paso 3).
- Si informa que la norma existe pero no tiene texto vigente a esa fecha, la norma está publicada y todavía no rige: no se cita como vigente.
- Los Pasos 1, 2, 4, 5 y 6 y el sello se aplican igual. Ante un resultado extraño o un punto disputado, se contrasta en Chrome.
- Solo se envían números de norma y fechas. En `frase` va únicamente texto atribuido a la norma, nunca datos de la causa; la comparación se hace en el computador.

## Condiciones de la vía de respaldo

1. El respaldo se ejecuta en el navegador del computador del usuario, en una pestaña abierta en `https://www.bcn.cl/leychile/`. Los servicios de Ley Chile (`nuevo.leychile.cl/servicios/`) aceptan las consultas hechas desde esa página. La consulta está probada en Chrome con la extensión de Claude; en el navegador integrado de la aplicación de escritorio no está probada, y si se usa se comprueba con la primera cita que el servicio responde antes de confiar en el resultado. Desde la nube no hay acceso: la descarga directa es rechazada y la lectura por web llega truncada en los códigos (comprobado el 2026-10-05). Sin herramienta ni navegador rigen el aviso y la marca `NORMAS SIN VERIFICAR EN ESTA SESIÓN`.
2. No usar la interfaz antigua `www.leychile.cl/Consulta/obtxml` para vigencia. Tiene límite de servicio (responde 429 tras pocas consultas), devuelve 57 MB por el Código de Procedimiento Civil, y su atributo `fechaVersion` indica la fecha de publicación de la última ley modificatoria y no el inicio de vigencia del texto (comprobado el 2026-10-05: el artículo 258 de ese código figura con 2021-11-30 y su texto nuevo rige desde 2021-12-11).
3. Una consulta fallida no prueba nada. Si el servicio no responde, el estado es NO VERIFICADA y la cita no pasa.
4. Salidas de `javascript_tool`: devolver arreglos u objetos JSON, sin direcciones ni los signos igual, et o interrogación; la salida se trunca cerca de los mil caracteres, leer por tramos. Los procesos largos se lanzan en una función asíncrona que guarda en una variable de `window` y se leen después.
5. El bloque de código se copia tal cual. Está escrito solo con caracteres básicos para que ninguna copia lo altere.

## Paso 1. Listar las citas

Recorrer el documento completo y registrar cada referencia normativa: texto exacto de la cita, cuerpo legal, artículo (con inciso, letra o numeral), y qué afirma el documento que esa norma establece. Formas habituales: "Art. 544 N°8 COT", "artículo 175 b) del Código Procesal Penal", "Art. 19 N°3 inciso octavo de la Constitución", "art. 55 letras c) y d) del DS N°3 de 1984", "Ley 20.880 arts. 1° y 2°". El listado se hace dos veces y los dos conteos deben coincidir.

Fijar la fecha relevante de cada cita: la del hecho o acto que la norma rige (despido, notificación, celebración del contrato, presentación del escrito). Si el documento no permite fijarla, se verifica a la fecha de hoy y se declara en el informe. Cuando el asunto cruza una reforma, se verifican las dos fechas.

## Paso 2. Identificar la norma

Una ley se consulta por su número (`porLey: true`). Los demás cuerpos se consultan por su identificador de Ley Chile. En ambos casos el resultado trae tipo, número y título de la norma, y se confirma que corresponden al cuerpo citado antes de seguir. Un identificador nunca se da por bueno sin esa confirmación.

| Cuerpo legal | idNorma | Estado del dato |
|---|---|---|
| Código de Procedimiento Civil (Ley 1552) | 22740 | Confirmado el 2026-10-05 |
| Código Orgánico de Tribunales | 25563 | Confirmado el 2026-10-05 |
| Código del Trabajo (DFL 1, texto refundido) | 207436 | Confirmado el 2026-10-05 |
| Ley 19.628 | 141599 | Confirmado el 2026-10-05 |
| Ley 21.719 | 1209272 | Confirmado el 2026-10-05 |
| Ley 21.394 | 1168803 | Confirmado el 2026-10-05 |
| Constitución Política (texto refundido) | 242302 | Confirmado el 2026-12-18 |
| Código Procesal Penal | 176595 | Confirmado el 2026-12-18 |
| Estatuto Administrativo (DFL 29) | 236392 | Confirmado el 2026-12-18 |
| Código Civil | 172986 | Confirmado el 2026-12-18 |
| Código Penal | 1984 | Confirmado el 2026-12-18 |
| Código de Comercio | 1974 | Confirmado el 2026-12-18 |
| Código Tributario (DL 830) | 6374 | Confirmado el 2026-12-18 |
| Ley 20.880 | 1086062 | Confirmado el 2026-12-18 |
| DS N° 3 de 1984, Salud | 7281 | Confirmado el 2026-12-18 |

Para un cuerpo que no está en la tabla, buscarlo en el buscador de `www.bcn.cl/leychile` y tomar el `idNorma` de la dirección de la página de la norma. Al confirmar un identificador heredado, proponer la actualización de esta tabla.

## Paso 3. Consultar

Se usa `consultar_ley_chile`. Solo si no está disponible o no responde, se sigue el resto de este paso.

Cargar este bloque en la pestaña de Ley Chile. Probado el 2026-10-05 con los siete casos del final.

```javascript
window.LC = (() => {
  const B = 'https://nuevo.leychile.cl/servicios/';
  const espera = ms => new Promise(r => setTimeout(r, ms));
  const cache = {};
  async function pedir(ruta) {
    if (cache[ruta]) return cache[ruta];
    for (let k = 0; k < 3; k++) {
      const r = await fetch(B + ruta);
      if (r.status === 200) { const d = JSON.parse(await r.text()); cache[ruta] = d; await espera(1200); return d; }
      if (r.status !== 429) throw new Error('HTTP ' + r.status);
      await espera(20000 * (k + 1));
    }
    throw new Error('LIMITE DE SERVICIO');
  }
  const norma = (id, fecha, porLey) => pedir('Navegar/get_norma_json?idNorma=' + (porLey ? '' : id) + '&idVersion=' + fecha + '&idLey=' + (porLey ? id : '') + '&tipoVersion=&cve=&agrupa_partes=1&r=');
  const versiones = (idNorma, idParte) => pedir('Consulta/get_versiones?idNorma=' + idNorma + '&formato=json&idParte=' + (idParte || '') + '&idsParte=');
  function plano(arr, acc) { for (const e of (arr || [])) { acc.push(e); if (Array.isArray(e.h)) plano(e.h, acc); } return acc; }
  function norm(s) { return String(s || '').normalize('NFD').replace(/\p{M}/gu, '').toUpperCase().replace(/[^A-Z0-9]+/g, ' ').trim(); }
  function limpio(html) {
    const d = new DOMParser().parseFromString('<div>' + String(html || '').replace(/<br\s*\/?>/gi, ' ') + '</div>', 'text/html');
    const notas = [...d.querySelectorAll('span.n')].map(n => n.textContent.replace(/\s+/g, ' ').trim());
    d.querySelectorAll('span.n, div.np').forEach(n => n.remove());
    return { texto: d.body.textContent.replace(/[^\S\n]+/g, ' ').replace(/\s*\n\s*/g, '\n').trim(), notas };
  }
  function lista(x) { return x == null ? [] : (Array.isArray(x) ? x : [x]); }
  async function verificar(c) {
    const hoy = new Date().toISOString().slice(0, 10);
    const fecha = c.fecha || hoy;
    const out = { cita: c, hoy, fecha, consultado: new Date().toISOString() };
    let nD;
    try { nD = await norma(c.id, fecha, c.porLey); } catch (e) { out.estado = 'NO VERIFICADA'; out.motivo = String(e.message); return out; }
    if (!nD || !nD.metadatos || !nD.estructura) { out.estado = 'NORMA NO ENCONTRADA O SIN TEXTO A ESA FECHA'; return out; }
    const m = nD.metadatos; const idNorma = m.id_norma; const tn = lista(m.tipos_numeros)[0] || {};
    out.norma = { idNorma, tipo: tn.descripcion || tn.tipo, numero: tn.numero, titulo: m.titulo_norma, publicacion: m.fecha_publicacion, derogada: m.derogado, derogacionTacita: lista(m.derogacion_tacita).length, versionALaFecha: m.vigencia, tipoVersion: m.tipo_version_s, alertas: lista(nD.alertas).map(a => a.texto + ': ' + a.mensaje) };
    const buscado = norm('ARTICULO ' + c.articulo);
    const est = plano(nD.estructura, []);
    const halla = est.filter(e => norm(e.n) === buscado);
    if (!halla.length) { out.estado = 'ARTICULO NO EXISTE EN LA VERSION DE ESA FECHA'; out.parecidos = est.filter(e => norm(e.n).startsWith(buscado)).map(e => e.n).slice(0, 6); return out; }
    const nH = fecha === hoy ? nD : await norma(idNorma, hoy, false);
    const pD = plano(nD.html, []); const pH = plano(nH.html, []);
    out.partes = [];
    for (const e of halla) {
      const a = pD.find(p => String(p.i) === String(e.i));
      const b = pH.find(p => String(p.i) === String(e.i));
      const tD = a ? limpio(a.t) : null; const tH = b ? limpio(b.t) : null;
      const v = await versiones(idNorma, e.i);
      const vs = lista(v && v.Versiones && v.Versiones.Version).map(x => ({ tipo: x['@tipoVersion'], desde: x['@vigenteDesde'], hasta: x['@vigenteHasta'] || null, modificatorias: lista(x.Modificatorias && x.Modificatorias.Modificatoria).map(q => ({ norma: q['@tipoNorma'] + ' ' + q['@nroNorma'], publicacion: q['@fechaPublicacion'], inicioVigencia: q['@inicioVigencia'] })) }));
      const cubre = f => vs.find(x => x.desde <= f && (!x.hasta || f <= x.hasta)) || null;
      const vD = cubre(fecha), vH = cubre(hoy);
      const futuras = vs.filter(x => x.desde > hoy);
      const derogado = !!tD && tD.texto.length < 120 && /derogad[oa]\.?\s*$/i.test(tD.texto);
      const banderas = [];
      if (m.derogado) banderas.push('NORMA DEROGADA');
      if (derogado) banderas.push('ARTICULO DEROGADO');
      if (!tH) banderas.push('NO EXISTE HOY'); else if (tD && tH.texto !== tD.texto) banderas.push('TEXTO DISTINTO HOY');
      if (futuras.length) banderas.push('CAMBIO FUTURO PROGRAMADO');
      if (lista(m.derogacion_tacita).length) banderas.push('DEROGACION TACITA ANOTADA');
      if (halla.length > 1) banderas.push('NUMERACION REPETIDA');
      if (!vD) banderas.push('SIN VERSION QUE CUBRA LA FECHA');
      out.partes.push({ nombre: e.n, idParte: e.i, textoALaFecha: tD ? tD.texto : null, notas: tD ? tD.notas : [], textoHoy: tH && tD && tH.texto !== tD.texto ? tH.texto : null, versionALaFecha: vD, versionHoy: vH, futuras, nVersiones: vs.length, banderas });
    }
    const todas = out.partes.flatMap(p => p.banderas);
    out.estado = todas.some(b => /DEROGAD/.test(b)) ? 'DEROGADO' : (todas.length ? 'VIGENTE A LA FECHA, CON OBSERVACIONES' : 'VIGENTE A LA FECHA Y HOY, SIN CAMBIOS PROGRAMADOS');
    return out;
  }
  return { verificar, norma, versiones, limpio, norm };
})();
```

Lanzar todas las citas en una sola ejecución y leer después:

```javascript
window.__r = null;
(async () => {
  const citas = [
    { id: '22740', articulo: '258', fecha: '2026-09-09' },   // código o decreto: idNorma
    { id: '19628', porLey: true, articulo: '2' }             // ley: su número; sin fecha se usa hoy
  ];
  const res = [];
  for (const c of citas) { try { res.push(await window.LC.verificar(c)); } catch (e) { res.push({ cita: c, estado: 'NO VERIFICADA', motivo: String(e).slice(0, 160) }); } }
  window.__r = res;
})();
```

El artículo se escribe como figura en el índice de la norma: `'258'`, `'3 bis'`, `'77 bis'`. Las consultas se guardan en memoria de la página, de modo que varias citas del mismo cuerpo y fecha cuestan una sola descarga. Un código completo tarda unos seis segundos. El campo `consultado` trae la hora de la consulta en tiempo universal; en el sello y en la tabla se convierte a hora de Santiago.

## Paso 4. Leer el resultado

Primero se confirma `norma.tipo`, `norma.numero` y `norma.titulo` contra el cuerpo citado. Después, por estado:

| Estado | Qué significa | Qué se hace |
|---|---|---|
| VIGENTE A LA FECHA Y HOY, SIN CAMBIOS PROGRAMADOS | El artículo existe, su versión cubre la fecha y es la misma de hoy | Pasa al control de contenido |
| VIGENTE A LA FECHA, CON OBSERVACIONES | Ver las banderas | Se resuelve cada bandera antes de usar la cita |
| DEROGADO | Artículo o norma derogados a la fecha | La cita sale del documento, salvo que se invoque precisamente como norma derogada aplicable por la fecha de los hechos, y entonces se dice |
| ARTICULO NO EXISTE EN LA VERSION DE ESA FECHA | El número no figura en el índice de esa versión | Revisar `parecidos`; si no aparece, la cita está mal |
| NORMA NO ENCONTRADA O SIN TEXTO A ESA FECHA | Identificador erróneo o norma posterior a la fecha | Corregir el identificador o la fecha |
| NO VERIFICADA | El servicio no respondió | Reintentar más tarde; la cita no pasa |

Banderas:

- TEXTO DISTINTO HOY: el artículo cambió después de la fecha relevante. Se citan el texto de la fecha y su rango de vigencia, y se revisa si la ley modificatoria trae reglas transitorias que alcancen al caso.
- CAMBIO FUTURO PROGRAMADO: hay una versión publicada que empezará a regir después de hoy. Se informa la fecha y se compara el texto futuro, consultando con esa fecha.
- NO EXISTE HOY: el artículo fue suprimido o renumerado después de la fecha relevante.
- NUMERACION REPETIDA: la norma tiene más de un artículo con ese número (permanentes y transitorios, o un texto aprobado dentro de otro). Se elige por el contenido y se dice cuál.
- DEROGACION TACITA ANOTADA: Ley Chile registra una derogación tácita de la norma. Se lee la anotación antes de citar.
- SIN VERSION QUE CUBRA LA FECHA: la fecha es anterior al primer registro del artículo. Se verifica a la vista en la página de la norma.

Siempre que `versionALaFecha.desde` caiga dentro de los dos años anteriores a la fecha relevante, se abre la ley modificatoria (por su número, con `porLey`) y se leen sus disposiciones transitorias.

## Paso 5. Control de contenido

Con el texto literal a la vista, comparar lo que el documento afirma con lo que el artículo dice. Clasificación:

- CORRECTO: el artículo dice lo que el documento le atribuye, en el inciso, letra o numeral citado.
- OBSERVACIÓN: la regla está en el artículo pero la cita es imprecisa (otro inciso, paráfrasis presentada como transcripción, numeración de incisos cambiada por una reforma).
- ADVERTENCIA: el artículo no dice eso, o dice algo distinto en lo sustancial.
- NO VERIFICABLE: la norma no está en Ley Chile.

Los incisos se cuentan sobre el texto literal, párrafo por párrafo, y el conteo se muestra. Una transcripción entre comillas en el documento se compara carácter por carácter con el texto obtenido; nunca se corrige de memoria.

## Paso 6. Entrega

La primera línea de la respuesta es el sello de verificación (o el aviso de navegador, si no hubo navegador). Después va la tabla de citas, en PDF cuando acompaña a un documento, encabezada por el mismo sello y con una fila por cita:

- cita tal como aparece en el documento;
- norma (tipo, número, título) y artículo;
- fecha relevante usada y por qué;
- estado de vigencia y banderas;
- vigente desde y hasta, y ley modificatoria con su fecha de publicación y de inicio de vigencia;
- clasificación de contenido;
- texto literal del artículo a la fecha relevante;
- enlace de comprobación, con la forma `https://www.bcn.cl/leychile/navegar?idNorma=[idNorma]&idParte=[idParte]&idVersion=[fecha]`, que abre el artículo en la versión de esa fecha e indica en el encabezado si esa versión está vigente;
- fecha y hora de la consulta.

En una consulta breve en el chat no se arma tabla en PDF: basta indicar, junto a cada norma, su estado de vigencia y el enlace de comprobación.

Una cita pasa solo con estado de vigencia sin banderas pendientes y contenido CORRECTO. Todo lo demás se corrige en el documento o se saca de él, conforme a `verificar-fuentes`, y queda listado aparte con su motivo. La pestaña abierta para la consulta se cierra al terminar.

## Prueba del 2026-10-05

| Consulta | Resultado obtenido |
|---|---|
| Código de Procedimiento Civil, art. 258, al 2021-12-01 | Vigente a la fecha con TEXTO DISTINTO HOY: regía "quince días" (versión 1989-01-18 a 2021-12-10); modificado por Ley 21.394, publicada el 30-11-2021, con inicio de vigencia el 2021-12-11 |
| Mismo artículo, a hoy | Vigente sin observaciones: "dieciocho días", versión desde 2021-12-11 |
| Código de Procedimiento Civil, art. 215 | DEROGADO |
| Ley 19.628, art. 2, a hoy | CAMBIO FUTURO PROGRAMADO: versión con vigencia diferida desde 2026-12-01, por Ley 21.719. Al 2026-12-18 la fecha es 2027-10-15, por la postergación de la Ley 21.855 |
| Código de Procedimiento Civil, art. 9999 | ARTICULO NO EXISTE EN LA VERSION DE ESA FECHA |
| Código de Procedimiento Civil, art. 3 bis, a hoy | Vigente sin observaciones, versión desde 2021-12-11 |
| Código de Procedimiento Civil, art. 77 bis, a hoy | Vigente sin observaciones, versión desde 2021-12-11 |