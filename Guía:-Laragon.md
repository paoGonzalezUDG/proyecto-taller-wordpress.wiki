Laragon es un entorno de desarrollo para Windows que instala y configura los componentes de un servidor local en un solo proceso.

## 1. Descarga de Laragon Full (Versión 6)
Se utilizará la versión Full, ya que incluye PHP, MySQL, Node, Composer y Git.

* Ve a mi Drive personal: [Clic aquí](https://drive.google.com/drive/folders/1pZoI1g5kGxijgxSbm6ehFh6m7-N8a_tR?usp=sharing)

* Localiza el directorio "Laragon" y descarga el archivo ejecutable.

<img width="379" height="216" alt="image" src="https://github.com/user-attachments/assets/bcd503e9-43c9-4045-9679-698282057302" />

## 2. Proceso de instalación

* Ejecuta el archivo .exe descargado.

Ruta de instalación: Mantén la ruta predeterminada (C:\laragon). Es imperativo no instalar el software en directorios que contengan espacios en su nombre.

* En las opciones marca:
   - ✔ *Enable Laragon on Windows startup* (opcional)
   - ✔ *Auto virtual hosts*
   - Hostname format: `Automatic` (genera `carpeta.test`)

<img width="413" height="407" alt="image" src="https://github.com/user-attachments/assets/a0d6325e-c2a0-49bd-95fc-129191e1563e" />

* Haz clic en "Install" y espera la finalización del proceso.

## 3. Ejecución y permisos de red

* Abre la aplicación Laragon.

* Haz clic en el botón "Start All". Los indicadores de **Apache** y **MySQL** no deben marcar error.

> Atención: Durante la primera ejecución, el Firewall de Windows solicitará permisos independientes para Apache (servidor web) y MySQL (base de datos). Debes hacer clic en "Permitir acceso" en ambas alertas; de omitir este paso, el servidor será bloqueado y el entorno no funcionará.

## 4. Verificación del entorno

En la interfaz principal de Laragon:

* Haz clic en el botón "Stop". Después, clic en "Root". Esto abrirá el directorio raíz del servidor (C:\laragon\www).

* Todo proyecto web debe alojarse dentro de este directorio. Crea una nueva carpeta llamada **recal**.

* Clic en el botón "Start All".

* Abre un navegador web e ingresa la dirección [http://recal.test](http://recal.test).

<img width="658" height="441" alt="image" src="https://github.com/user-attachments/assets/87a60c07-a3f8-47b1-8d77-377f780fffa9" />

Si visualizas una página en blanco o un índice de directorio, la instalación y configuración del servidor local fueron exitosas.

## 5. Configurar PHP 8.3 y Apache 2.4.62 

WordPress 7.1 recomienda **PHP 8.3 o superior**.

* Haz clic en el botón "Stop".
* Clic derecho en el texto "Menú" → **PHP → Versión**".
* Descarga PHP 8.3 [clic aquí](https://drive.google.com/drive/folders/1pZoI1g5kGxijgxSbm6ehFh6m7-N8a_tR?usp=sharing) , descomprímela en `C:\laragon\bin\php\php-8.3.x` y vuelve a abrir el menú.
* Clic derecho en el texto "Menú" → **PHP → Versión**.
* Selecciona la versión y pulsa **Reload / Restart All**.

<img width="668" height="447" alt="image" src="https://github.com/user-attachments/assets/8c3fb10b-7536-4d8c-985e-92fb06adaa69" />

> La terminal de Laragon (**Menu → Terminal**, o `Ctrl + Alt + T`) ya trae PHP, MySQL, Git y Composer en el PATH.

---

## Referencias

https://youtu.be/uoT8Sn8Ixxo?si=f3LVqsG5oQeZYDVU