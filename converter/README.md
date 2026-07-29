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
