# FotoRespuesta

Botón de captura en la tablet → cámara del iPhone → búsqueda en un banco local del PC → respuesta en la tablet.

El usuario aporta sus preguntas y respuestas. El banco se importa en el PC; los ejemplos son artificiales y no se cargan automáticamente. Las fotos se procesan en memoria en el iPhone y solo se envía el texto reconocido.

## Descargar la app del iPhone

En **Actions → Compilar FotoRespuesta**, comprueba que la ejecución haya terminado correctamente y descarga el artefacto **FotoRespuesta-iPhone**. El IPA sin firmar se instala desde Windows con AltStore Classic y una cuenta Apple gratuita; debe renovarse antes de siete días. La compilación no sustituye la prueba en los dispositivos reales.

## Obtener las fuentes y el servidor Windows

`FotoRespuesta-source.b64` contiene el ZIP de las fuentes codificado en base64. Descarga ese archivo y extráelo con Python 3:

```text
python -c "import base64,io,pathlib,zipfile; zipfile.ZipFile(io.BytesIO(base64.b64decode(pathlib.Path('FotoRespuesta-source.b64').read_text()))).extractall('FotoRespuesta')"
```

Dentro de la carpeta FotoRespuesta encontrarás la guía completa y `Iniciar-FotoRespuesta.cmd`. El servidor necesita Node.js 22 o posterior, sin dependencias npm. Abre `http://localhost:8765/admin` en el PC, importa tu banco y vincula iPhone y tablet con el código temporal.

La cámara del iPhone debe permanecer abierta. Usa Acceso guiado para fijar la app. El PC debe permanecer encendido y los equipos en la misma red privada. Esta primera versión usa HTTP local sin cifrado: no expongas el puerto del servidor a Internet.

Los archivos del banco y las credenciales se excluyen del código publicado. Si la lectura es dudosa o no hay coincidencia segura, se pide repetir en lugar de devolver una respuesta.
