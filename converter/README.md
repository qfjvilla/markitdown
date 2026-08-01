# jvilla MarkItDown XP

© **jvilla** — Conversor a Markdown 100% offline, un solo archivo HTML.

Abre `converter/index.html` directamente en Chrome/Edge — no requiere instalación,
servidor ni conexión a Internet.

## Formatos soportados offline

| Categoría | Extensiones |
|---|---|
| Texto | `.txt` `.md` `.log` `.ini` `.cfg` `.py` `.js` `.ts` `.java` `.c` `.cpp` `.h` `.css` `.sh` `.yml` `.yaml` |
| Datos | `.csv` `.tsv` `.json` `.xml` |
| Web | `.html` `.htm` |
| Word | `.docx` `.dotx` |
| PowerPoint | `.pptx` |
| Excel | `.xlsx` |
| Libros | `.epub` |
| Contenedores | `.zip` (iteración recursiva) |
| Imágenes | `.jpg` `.jpeg` `.png` `.gif` `.bmp` `.webp` (metadatos EXIF, sin OCR offline) |
| Audio | `.mp3` `.wav` `.m4a` `.ogg` `.flac` (ID3/RIFF, sin transcripción offline) |
| YouTube | URL (requiere Internet para transcripción; offline solo guarda la URL) |

## Salida generada

Al terminar, la app produce **como máximo 10 documentos Markdown consolidados**
(uno por tema) más **un informe** `00_INFORME_jvilla.md`:

| # | Documento | Contenido |
|---|---|---|
| 01 | `01_Documentos_Word.md` | `.docx` `.dotx` |
| 02 | `02_Presentaciones.md` | `.pptx` |
| 03 | `03_Hojas_de_Calculo.md` | `.xlsx` |
| 04 | `04_Libros_EPUB.md` | `.epub` |
| 05 | `05_Paginas_Web.md` | `.html` `.htm` |
| 06 | `06_Datos_Estructurados.md` | `.json` `.xml` `.csv` `.tsv` |
| 07 | `07_Texto_y_Codigo.md` | `.txt` `.md` `.log` y código fuente |
| 08 | `08_Imagenes.md` | metadatos EXIF |
| 09 | `09_Audio.md` | metadatos ID3/RIFF |
| 10 | `10_Otros.md` | ZIP, URLs de YouTube, sin clasificar |

Cada documento consolidado incluye:
- **Tabla de contenido** al inicio con el nombre de cada archivo original y la página donde inicia.
- Los archivos separados por una **línea horizontal continua** (`---`) y su encabezado.
- Convención de paginación: **40 líneas ≈ 1 página**.

El informe (`00_INFORME_jvilla.md`) lista los documentos generados, cuántos
archivos contiene cada uno y las páginas de inicio/fin de cada archivo dentro
de su documento consolidado.

## Cómo se usa

1. Doble clic sobre `index.html`.
2. Pulsa **Carpeta origen…** y elige la carpeta con los archivos originales.
3. Pulsa **Carpeta destino…** y elige la carpeta donde se escribirán los `.md`.
   - Si tu navegador no soporta `showDirectoryPicker`, verás un aviso y al terminar
     se descargará un `.zip` con todos los Markdown convertidos.
4. Pulsa **Iniciar conversión**. Verás el archivo volar del icono de origen al de destino, estilo Windows XP.

## Auditoría de ciberseguridad aplicada

- **CSP** estricta (`default-src 'none'`, sin `connect-src`) — imposible filtrar datos.
- **Zip-Slip / path traversal** bloqueado en ZIP/DOCX/PPTX/XLSX/EPUB.
- **Zip-bomb** limitado: 256 MiB por entrada, 1 GiB total, ratio ≤ 500×, recursión ≤ 4.
- **XXE** neutralizado por uso de `DOMParser` nativo.
- **XSS** imposible: todo texto extraído se inserta como texto plano.
- **Prototype pollution** bloqueado en `JSON.parse` mediante reviver.
- **Macros VBA** (DOCM/PPTM/XLSM) detectadas y marcadas — nunca ejecutadas.
- **SSRF** imposible: no hay `fetch`, `XHR` ni `WebSocket` en el código.
- **Cadena de suministro** = 0: un solo HTML, sin dependencias externas.
- **Sanitización de nombres de salida** a `[A-Za-z0-9._-]`, truncado a 180 chars.

---

© jvilla · jvilla MarkItDown XP
