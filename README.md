# FotoRespuesta local: iPhone y tablet Redmi

El iPhone fotografía las preguntas del monitor, lee el texto con Vision, busca la pregunta en el banco guardado y entrega la respuesta a la Redmi. El botón Foto y los resultados aparecen en un recuadro pequeño en el borde derecho de la tablet.

Durante el uso trabajan únicamente el iPhone y la Redmi. El PC se utiliza para preparar e instalar actualizaciones y, en las pruebas, para mostrar las preguntas. No hay un servidor de la app en el PC ni se envían fotografías a un servicio de IA.

## Reconocimiento de frases

La versión de desarrollo 11 incorpora un modelo de frases completo dentro de la instalación: `sentence-transformers/distiluse-base-multilingual-cased-v2`, convertido a Core ML, con licencia Apache 2.0 y revisión fijada en el código de conversión. No necesita que Apple Intelligence esté disponible ni que termine una descarga de sus modelos.

Vision transcribe las líneas visibles. La numeración y la posición separan los enunciados y sus cuatro opciones. La búsqueda compara el significado del enunciado completo y, después, la respuesta guardada con las opciones visibles. Así puede aceptar reformulaciones sin añadir manualmente una lista de palabras para cada pregunta. La respuesta procede del banco; el modelo no inventa una solución.

La similitud por sí sola no acredita equivalencia. Se conservan números, negaciones, condiciones, unidades, siglas, índices y variables de fórmulas. Por ejemplo, `mW` y `MW`, `Pa` y `pA`, o `H₂O` y `H₂O₂` no se intercambian. Se admiten normalizaciones de formato comprobadas, como `5mW`/`5 mW` y `H2O`/`H₂O`. No se da por equivalente una transformación matemática o de unidades que el sistema no pueda verificar. Se comprueban también números escritos, cuantificadores explícitos incompatibles y negaciones combinadas. Si hay varias opciones plausibles, incluso cuando una coincide literalmente, la respuesta falta o la coincidencia no es clara, se deja sin respuesta. Una variante importada tampoco puede cambiar los datos decisivos de su respuesta principal.

Este reconocimiento es probabilístico. Las pruebas de desarrollo y una fotografía real del banco del usuario son comprobaciones distintas; no se promete reconocer cualquier frase con exactitud total.

## Uso

1. Importa tu banco en el iPhone mediante un archivo JSON o CSV.
2. Conecta la Redmi a la misma Wi-Fi o a Compartir Internet del iPhone.
3. En Chrome de la Redmi abre la dirección que muestra FotoRespuesta e introduce su código de vinculación.
4. Activa la cámara del iPhone, oriéntala al monitor y pulsa Foto desde la Redmi.

La cámara utiliza la cámara principal del iPhone 16 Pro con zoom fijo de 2×, enfoque continuo y exposición automática. Las preguntas pueden ser enunciados sin interrogación. Deben estar numeradas del 1 al 50 y tener cuatro opciones A–D o 1–4. El encuadre debe permitir leer el texto completo; el modelo no recupera detalles ausentes en una foto borrosa.

Con la cámara activa se impide el reposo. Acceso guiado permite mantener la app en pantalla. Al pasar a segundo plano se detienen la cámara y la conexión; al regresar se vuelve a activar la cámara. Acceso guiado y las condiciones reales de distancia, luz y red requieren comprobarse en el dispositivo.

## Banco y privacidad

JSON admite una lista de objetos con `pregunta` y `respuesta`, o `prompt` y `answer`. CSV admite las columnas `pregunta` y `respuesta`. La respuesta debe incluir el texto completo, no únicamente la letra. Las letras se calculan a partir del contenido que aparece en cada foto. `answerAliases` es opcional; las reformulaciones normales no requieren declararlas una por una.

El límite de importación es 5 MB y 50.000 preguntas. Una importación inválida conserva el banco anterior. No se carga automáticamente un banco de ejemplo. Las cinco preguntas utilizadas en las pruebas son datos de demostración autorizados, separados del banco real que aportará el usuario. El rendimiento con bancos grandes debe medirse; este límite de archivo no es una garantía de latencia.

Las fotografías se procesan temporalmente en memoria. El banco permanece en el contenedor privado del iPhone. El diagnóstico conserva únicamente la última transcripción, geometría y estado de lectura, sin guardar la foto ni publicar un acceso al banco. La conexión HTTP de la tablet requiere un token y una red privada de confianza; no debe exponerse a internet.

## Compilación y comprobación

`npm test` comprueba la búsqueda, los datos decisivos, la separación de preguntas y el protocolo. `swift test --package-path Core` comprueba el parser HTTP y el control de capturas. `scripts/check_javascriptcore.swift` ejecuta el puente nativo. `scripts/check_semantic.swift` utiliza el modelo Core ML real y registra las respuestas correctas, abstenciones y errores de un conjunto de reformulaciones y cambios de significado.

`scripts/generate_project.py` incluye los recursos web y el motor en el proyecto Xcode. `scripts/export_semantic_model.py` descarga exclusivamente el modelo público fijado durante la compilación, comprueba la conversión y empaqueta el modelo, vocabulario, licencia y manifiesto de integridad. Las dependencias de conversión están fijadas en `scripts/requirements-semantic.txt`. No se instalan ni se necesitan en el iPhone o en la Redmi.

La instalación gratuita utilizada requiere renovar periódicamente la firma de Apple. Renovar la firma e instalar una actualización son tareas de mantenimiento separadas del funcionamiento autónomo de la app. Una compilación preparada no significa que ya esté instalada o probada con la cámara del iPhone.
