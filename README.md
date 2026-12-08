# FotoRespuesta local · iPhone y Redmi

La version 0.2 realiza el trabajo entre el iPhone 16 Pro y la tablet Redmi Android. El iPhone fotografia, reconoce las preguntas, consulta su banco local y entrega las respuestas. La Redmi muestra unicamente el boton Foto y las respuestas en un recuadro de 80 pixeles de ancho y hasta 128 de alto, pegado al borde derecho.

**No requiere servidor ni programas en un PC durante el uso. No envia fotos a una IA de internet, no utiliza una API de pago y no guarda las fotografias.** La compilacion e instalacion son tareas de mantenimiento separadas. La firma gratuita de Apple sigue requiriendo renovacion antes de siete dias.

## Preparar el iPhone

1. Instala el nuevo IPA mediante AltStore Classic/AltServer. La version anterior 0.1 todavia dependia del servidor Windows y debe actualizarse.
2. Activa el modo desarrollador y confia unicamente en el perfil de tu propia cuenta Apple.
3. Activa Apple Intelligence y deja terminar la descarga inicial de sus modelos. La app muestra si el modelo local esta disponible; no utiliza nube como sustitucion.
4. Abre FotoRespuesta local. Pulsa Importar preguntas y respuestas y selecciona tu archivo desde Archivos.
5. Conecta iPhone y Redmi a una misma red Wi-Fi, o conecta la Redmi a Compartir Internet del iPhone. No es necesario conectar ningun ordenador.
6. En Chrome de la Redmi abre la direccion que muestra el iPhone e introduce su codigo de seis cifras. El codigo caduca y se renueva en la pantalla del iPhone; las tablets ya vinculadas mantienen su sesion.
7. Pulsa Activar camara y permite camara y red local. Deja FotoRespuesta visible.

## Capturar desde lejos

La app utiliza el teleobjetivo fisico del iPhone 16 Pro: 5x optico fijo, enfoque continuo para distancia y exposicion automatica. No hace falta ajustar el zoom entre capturas. No anade un 5x digital encima del teleobjetivo. El iPhone debe quedar fisicamente orientado al texto; el zoom no recupera detalles que no estan presentes en una imagen borrosa o demasiado pequena.

Pulsa Foto en la Redmi. El iPhone reconoce las preguntas visibles numeradas del 1 al 50, cada una con cuatro opciones A-D o 1-4. Ignora los textos que la IA local no identifica como preguntas. Las preguntas separadas y sus opciones se verifican contra tu banco: no se inventan numeros ausentes ni respuestas. La letra se calcula por el contenido real de las opciones, de modo que un cambio de orden no se confunde con la respuesta guardada. Si faltan opciones, se repite un numero, la lectura es dudosa o no hay una coincidencia segura, se indica junto al numero.

Las respuestas aparecen, por ejemplo, como numero, opcion y texto. El contenido largo se desplaza dentro del recuadro. La distancia real, tamano de letra, reflejos, columnas y rendimiento de la IA requieren pruebas con fotos reales del usuario; no se ha prometido leer 50 preguntas pequenas en una unica imagen.

## Banco del usuario

Se admite JSON (lista de objetos con pregunta y respuesta, o prompt y answer) y CSV con columnas pregunta y respuesta. El maximo de importacion es 5 MB y 50.000 preguntas. La respuesta debe ser el texto completo de la opcion correcta, no solo una letra; asi se puede verificar la opcion que realmente aparece en cada foto. Una importacion invalida conserva el banco anterior. El archivo valido se guarda atomicamente en el contenedor privado del iPhone.

No se carga automaticamente ningun banco de ejemplo. Las preguntas y respuestas reales las aporta el usuario.

## Mantener la sesion

Con la camara activa, la app desactiva el reposo. Activa Acceso guiado desde Ajustes, Accesibilidad, y configura su codigo personalmente. Inicialo con FotoRespuesta abierta para mantenerla en pantalla. El zoom y enfoque se preparan automaticamente al activar la camara. Al salir de la app o pasarla a segundo plano, la camara y la conexion se detienen; al volver, activa de nuevo la camara. La tablet deja de admitir capturas cuando no esta disponible el iPhone.

## Privacidad y conexion

Las fotos solo existen temporalmente en memoria del iPhone. Vision y SystemLanguageModel realizan el reconocimiento local; no se configura ningun proveedor de nube. El banco permanece en el iPhone. La Redmi recibe el resultado a traves de HTTP autenticado en la red local: el transporte no esta cifrado, por lo que debe utilizarse exclusivamente en una red privada de confianza y sin abrir puertos a internet. El anfitrion rechaza pares, Host y Origin ajenos y limita tamanos y conexiones.

## Desarrollo y verificacion

El motor portatil de banco, numeracion y protocolo se ejecuta en JavaScriptCore dentro del iPhone. Node se usa unicamente para sus pruebas de desarrollo; no es necesario instalarlo para utilizar FotoRespuesta. Los archivos relay/server.mjs y sus pruebas se conservan como regresiones del prototipo anterior, no forman parte del funcionamiento de la version movil autonoma.

Ejecuta npm test para las pruebas JavaScript. scripts/generate_project.py incluye el visor web y el motor como recursos del IPA. swift test --package-path Core verifica el parser HTTP y control de capturas; swift scripts/check_javascriptcore.swift verifica el motor en JavaScriptCore real. Estas comprobaciones y la compilacion con el SDK iOS se ejecutan en macOS CI.

Con SDK 27, el modelo local tambien recibe la imagen mediante Foundation Models Attachment. Con SDK 26, usa las observaciones OCR y su contexto; la pantalla del iPhone informa de la modalidad compilada. En ambos casos la IA se ejecuta localmente y nunca redacta respuestas: identifica comienzos de preguntas y la busqueda conservadora determina el resultado.

Antes de declarar validado el producto: instalar el IPA nuevo, importar el banco del usuario y probar capturas reales desde la Redmi con el PC ajeno al proceso; comprobar zoom fijo, lectura a distancia, cuatro opciones, varias preguntas y columnas, pausas, cambio de red y Acceso guiado. La prueba automatica del motor no sustituye esta comprobacion fisica.
