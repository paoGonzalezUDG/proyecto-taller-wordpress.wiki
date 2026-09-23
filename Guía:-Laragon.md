Laragon es un entorno de desarrollo para Windows que instala y configura los componentes de un servidor local en un solo proceso.

## 1. Descarga de Laragon Full (Versión 6)
Se utilizará la versión Full, ya que incluye PHP, MySQL, Node, Composer y Git.

* Ve a mi drive personal: [Drive](https://drive.google.com/drive/folders/1pZoI1g5kGxijgxSbm6ehFh6m7-N8a_tR?usp=sharing)

* Localiza el directorio "Laragon" y descarga el archivo ejecutable.

## 2. Proceso de instalación

* Ejecuta el archivo .exe descargado.

Ruta de instalación: Mantén la ruta predeterminada (C:\laragon). Es imperativo no instalar el software en directorios que contengan espacios en su nombre.

Preferencias: En la ventana de opciones, es obligatorio marcar la casilla "Auto virtual hosts" para garantizar la creación automática de URLs locales. La opción "Run Laragon when Windows starts" es a discreción del usuario.

* Haz clic en "Install" y espera la finalización del proceso.

## 3. Ejecución y permisos de red

* Abre la aplicación Laragon.

* Haz clic en el botón "Start All".

Atención: Durante la primera ejecución, el Firewall de Windows solicitará permisos independientes para Apache (servidor web) y MySQL (base de datos). Debes hacer clic en "Permitir acceso" en ambas alertas; de omitir este paso, el servidor será bloqueado y el entorno no funcionará.

## 4. Verificación del entorno

* En la interfaz principal de Laragon, haz clic en el botón "Root". Esto abrirá el directorio raíz del servidor (C:\laragon\www).

* Todo proyecto web debe alojarse dentro de este directorio. Crea una nueva carpeta llamada recal.

* Corre los servicios.

* Abre un navegador web e ingresa la dirección [http://recal.test](http://recal.test).

Si visualizas una página en blanco o un índice de directorio, la instalación y configuración del servidor local fueron exitosas.

## 5. Terminal integrada

Laragon incorpora una consola preconfigurada (Cmder). Al seleccionar el botón "Terminal" en la interfaz, se abrirá un entorno de línea de comandos con acceso directo a herramientas como php, npm, git y composer, sin necesidad de configurar variables de entorno en el sistema operativo.