---
name: "documentos-lectura"
description: "Extrae texto trazable y citable de documentos de clientes o contraparte (PDF escaneado, fotos, HEIC, DOCX) con confianza por página y datos críticos. Úsala cuando haya que leer, transcribir o citar documentos que no están en texto plano."
---

# Lectura de documentos para citar en escritos

Sirve para los papeles que llegan en cualquier estado (fotos de WhatsApp, escaneos de multifuncional, PDF del expediente, DOCX) y que terminan citados en una demanda, contestación o recurso laboral. Un monto o una fecha mal leídos desarman el escrito, por eso cada página queda con su método de lectura, su confianza y sus datos críticos a la vista.

Se activa también sin que el usuario diga "OCR": basta con que pida leer, transcribir, pasar a texto o preparar para citar una liquidación, finiquito, contrato, carta de despido, amonestación, licencia médica, comprobante de cotizaciones o acta.

El entregable es texto plano trazable, no un PDF con capa OCR.

## Herramientas

Se usa lo que esté instalado en la sesión; nada se instala sin permiso del usuario. Comprobar al comenzar, en una sola llamada:

```bash
which pdftotext pdftoppm tesseract pandoc heif-convert; tesseract --list-langs 2>/dev/null | grep -x spa; python3 -c "import pdfplumber, cv2, pytesseract, PIL; print('py ok')"
```

- PDF con capa de texto: `pdfplumber` o `pdftotext -layout`.
- DOCX: `pandoc archivo.docx -t plain` o `python-docx`.
- PDF escaneado: `pdftoppm -r 300 -png` y OCR por página.
- Fotos: preprocesamiento con OpenCV y OCR.
- HEIC: `pillow-heif` o `heif-convert`; si no hay ninguno, pedir al usuario que reenvíe la foto como JPG.
- OCR: `tesseract -l spa`. Si el paquete de idioma español no está, se usa `eng` y la confianza de esas páginas se informa como reducida.
- Lectura visual: la herramienta Read abre la imagen de la página y Claude la lee directamente. Es el respaldo final y el control de los datos críticos.

Si falta algo indispensable y la red de la sesión no permite instalar, se sigue con lo disponible (en último caso, lectura visual página por página) y se dice qué faltó en una línea.

## Procedimiento

1. Copiar los archivos de entrada a una carpeta de trabajo; los originales no se tocan.
2. Clasificar cada página:
   - `texto_nativo`: la extracción devuelve más de 50 caracteres útiles.
   - `escaneo`: imagen de documento recto y con buen contraste.
   - `foto`: perspectiva torcida, fondo visible, iluminación desigual.
3. Leer cada página con el método más simple que dé confianza alta: texto nativo antes que OCR, OCR simple antes que preprocesamiento.
4. Medir la confianza de cada página: 100 para texto nativo; para OCR, el promedio de confianza por palabra de Tesseract.
5. Si una página queda bajo 85, segunda pasada: 600 dpi y preprocesamiento más fuerte. Si sigue bajo 70, se lee visualmente con Read.
6. Extraer los datos críticos de cada página: montos, fechas, RUT, remuneraciones, causales, cláusulas, firmas y timbres.
7. Control de datos críticos: todo monto, fecha y RUT se confirma mirando la imagen de su página con Read, cualquiera sea la confianza del OCR. Si la imagen y el OCR no coinciden, vale la imagen y se anota la discrepancia.
8. Escribir las salidas y el reporte.

Preprocesamiento de fotos (OpenCV), punto de partida que se ajusta según el resultado:

```python
import cv2, numpy as np, pytesseract
def preparar(ruta):
    img = cv2.imread(ruta)
    g = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    g = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8, 8)).apply(g)
    g = cv2.fastNlMeansDenoising(g, h=10)
    coords = np.column_stack(np.where(g < 128))
    if len(coords) > 100:
        ang = cv2.minAreaRect(coords)[-1]
        ang = -(90 + ang) if ang < -45 else -ang
        if abs(ang) > 0.5:
            h, w = g.shape
            M = cv2.getRotationMatrix2D((w // 2, h // 2), ang, 1.0)
            g = cv2.warpAffine(g, M, (w, h), flags=cv2.INTER_CUBIC, borderMode=cv2.BORDER_REPLICATE)
    return cv2.adaptiveThreshold(g, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 31, 15)
def ocr(img, lang='spa'):
    d = pytesseract.image_to_data(img, lang=lang, config='--psm 6', output_type=pytesseract.Output.DICT)
    confs = [float(c) for c, t in zip(d['conf'], d['text']) if t.strip() and float(c) >= 0]
    texto = pytesseract.image_to_string(img, lang=lang, config='--psm 6')
    return texto, round(sum(confs) / len(confs)) if confs else 0
```

Cuando la foto muestra el documento sobre un fondo (mesa, cama), recortar antes al contorno del papel con detección de bordes y transformación de perspectiva.

## Salidas

Por cada documento, en la carpeta de salida:

- `[nombre].txt`: texto completo, con un encabezado por página: `=== Página N | método | confianza NN | datos: ... ===`.
- `[nombre].meta.json`: por página, método, confianza y datos críticos con su valor tal como se leyó.
- `revision/`: imágenes de las páginas con confianza baja o con discrepancias, para que el usuario las mire.

Con varios documentos, una planilla de datos críticos (documento, página, tipo de dato, valor) cuando el usuario la pida.

## Reporte en el chat

Breve y en este orden:

1. Páginas que no se deben citar sin mirar el original (confianza baja o discrepancia en un dato crítico), con documento y página.
2. Datos críticos por documento: montos, fechas y RUT, cada uno con su página.
3. Confianza global y cuántas páginas quedaron en alta (más de 90), media (70 a 90) y baja (menos de 70).
4. Lo que no se pudo leer y por qué.

La confianza se informa tal como salió. Un OCR malo reportado como malo sirve; reportado como bueno, arruina un escrito.

## Reglas

- No se completa ni se corrige un dato por deducción. Si un monto está ilegible, queda `[ILEGIBLE]` y se informa la página.
- Los RUT se transcriben solo cuando el encargo los necesita; en el reporte se pueden abreviar.
- Lotes grandes (más de 100 páginas): informar antes cantidad de archivos, páginas y tiempo estimado, y seguir salvo que el usuario diga otra cosa.
- El texto extraído que vaya a citarse en un escrito pasa además por `verificar-fuentes`: las citas textuales se copian del texto confirmado, nunca de memoria.
- Las grabaciones de audiencias o entrevistas con clientes se transcriben con el conector WhisperAI cuando está disponible, y la transcripción se trata igual: minuto exacto por cada cita y control del audio en los pasajes críticos.