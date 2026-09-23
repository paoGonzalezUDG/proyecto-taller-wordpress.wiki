Visual Studio Code (VS Code) es el editor de código fuente que se utilizará a lo largo del taller para la edición de HTML, CSS, JavaScript y PHP.

## 1. Descarga e instalación

* Ingresa a la página oficial: [code.visualstudio.com](https://code.visualstudio.com/) y descarga el instalador correspondiente a tu sistema operativo.

### Para usuarios de Windows:

* Ejecuta el instalador.

* En la pantalla "Seleccione las tareas adicionales", es obligatorio marcar las siguientes opciones:

 ✔ *Agregar la acción "Abrir con Code" al menú contextual del archivo*

 ✔ *Agregar la acción "Abrir con Code" al menú contextual del directorio*

 ✔ *Agregar a PATH* ← **esta es imprescindible**

Esto permite abrir cualquier carpeta directamente en el editor mediante el clic derecho. Concluye la instalación.

### Para usuarios de macOS:

* Descomprime el archivo descargado.

* Arrastra la aplicación de Visual Studio Code al directorio "Aplicaciones".

## 2. Configuración de extensiones

* Abre el editor, dirígete al panel de extensiones en la barra lateral izquierda (o presiona Ctrl+Shift+X en Windows / Cmd+Shift+X en macOS), busca e instala estrictamente las siguientes herramientas:

> Auto Close Tag: Cierra automáticamente las etiquetas HTML/XML.

> Auto Rename Tag: Renombra automáticamente la etiqueta de cierre al modificar la de apertura.

> Error Lens: Resalta errores, advertencias y problemas de sintaxis directamente sobre la línea de código.

> Live Server: Lanza un servidor de desarrollo local con recarga en vivo para páginas estáticas.

> PHP Intelephense: Proporciona autocompletado y análisis de código para PHP.

> Prettier - Code formatter: Formatea el código automáticamente para mantener un estándar de estilo.

## 3. Verificación del entorno

Para confirmar que el editor está configurado correctamente:

* Navega al directorio raíz de tu servidor local y localiza la carpeta del proyecto (C:\laragon\www\recal).

* Haz clic derecho sobre la carpeta y selecciona "Abrir con Code" (en macOS, arrastra la carpeta hacia la ventana de VS Code).

* En el panel del explorador izquierdo, haz clic en el icono "Nuevo archivo" y nómbralo index.html.

* En la primera línea del archivo, escribe un signo de exclamación (!) y presiona la tecla Tab o Enter.

El editor debe generar automáticamente la estructura básica de un documento HTML5 (funcionalidad de Emmet). Si esto ocurre, el entorno está listo para su uso.