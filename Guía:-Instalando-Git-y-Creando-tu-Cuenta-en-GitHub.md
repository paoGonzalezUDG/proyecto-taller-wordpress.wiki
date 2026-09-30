## 1. Crear cuenta en GitHub

* Ve a [github.com](https://github.com/) y haz clic en "Sign up" (Registrarse).

* Proporciona tu correo electrónico personal. Después te sugiero agregar como correo adicional tu correo institucional para tener la posibilidad de acceder al **GitHub Student Developer Pack**, el cual otorga licencias de herramientas profesionales.

* Define una contraseña y un nombre de usuario profesional (utiliza variaciones de tu nombre y apellido; evita apodos).

* Completa la verificación de seguridad y confirma tu cuenta con el código enviado a tu correo.

## 2. Instalar Git localmente

### Para usuarios de Windows (sin Laragon):

* Ve a [git-scm.com/download/win](https://git-scm.com/download/win) y descarga el instalador "64-bit Git for Windows Setup".

<img width="904" height="492" alt="image" src="https://github.com/user-attachments/assets/c37cfc05-ab07-44d3-823a-ecfd1c9be94a" />


* Ejecuta el archivo. Mantén la configuración predeterminada y selecciona "Next" en todas las ventanas hasta finalizar el proceso.

### Para usuarios de macOS:

* Abre la aplicación Terminal.

* Ejecuta el comando

      git --version.

Si no cuentas con el software, el sistema desplegará un cuadro de diálogo sugiriendo la instalación de las "Command Line Tools". Acepta y sigue las instrucciones en pantalla.

## 3. Configuración de credenciales

Abre tu línea de comandos (Git Bash en Windows; Terminal en macOS) y ejecuta los siguientes comandos, reemplazando el texto entre comillas con tu información:

Bash

    git config --global user.name "Tu Nombre y Apellido"

    git config --global user.email "elcorreo@queusasteengithub.com"

(**Ojo:** Es vital usar exactamente el mismo correo con el que te registraste en GitHub en el paso 1).

El correo configurado aquí debe coincidir exactamente con el utilizado en el registro de la cuenta de GitHub.


https://github.com/user-attachments/assets/27f670d1-03c1-40e4-a6b4-d291d3a212f0



## 4. Verificación final

En la misma línea de comandos, ejecuta:

    git config --list

Revisa la salida de texto. Si tu nombre y correo electrónico aparecen en la lista, la configuración de Git y GitHub concluyó correctamente. Tu entorno está preparado para operar con repositorios.


https://github.com/user-attachments/assets/98227837-4b00-4974-b316-3e9ee1fe9400



## Tutorial (Solo si no sabes instalar Git)

https://www.youtube.com/watch?v=jdXKwLNUfmg

***

**Paso 5:** Instalar el entorno local.
      → [Guía: Laragon(Windows)](https://github.com/paoGonzalezUDG/proyecto-taller-wordpress/wiki/Gu%C3%ADa:-Laragon)
