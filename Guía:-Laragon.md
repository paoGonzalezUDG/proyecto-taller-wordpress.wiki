## 1. Descarga de Laragon Full (Versión 6)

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

https://github.com/user-attachments/assets/baa20ad3-996e-4663-9943-c2c08e849845

> Atención: Durante la primera ejecución, el Firewall de Windows solicitará permisos independientes para Apache (servidor web) y MySQL (base de datos). Debes hacer clic en "Permitir acceso" en ambas alertas; de omitir este paso, el servidor será bloqueado y el entorno no funcionará.

## 4. Configurar PHP 8.3 y Apache 2.4.62 

WordPress 7.1 recomienda **PHP 8.3 o superior**.

### Apache 2.4.62

* Descarga 2.4.62 [clic aquí](https://drive.google.com/drive/folders/1glBnEyjInXgJPgCRvFo3V7SFq7snGWz0?usp=sharing)

<img width="337" height="307" alt="image" src="https://github.com/user-attachments/assets/5c83d4c5-c915-4b18-ba5e-15e996307168" />

* En Laragon, Clic derecho en el texto "Menú" → **Apache → Versión** → Dir:

<img width="666" height="444" alt="image" src="https://github.com/user-attachments/assets/1553d262-533f-4c73-8780-66b362a23cd7" />

* Descomprime la carpeta en `C:\laragon\bin\apache` y vuelve a abrir el menú.

https://github.com/user-attachments/assets/0947a758-75b4-42e7-9300-d38a67d32ab9

### PHP 8.3

Descarga PHP 8.3 [clic aquí](https://drive.google.com/drive/folders/1wUZKQDnOiUnj3Clqk-a1KGbbPAbCRX0i?usp=sharing)

* En Laragon, Clic derecho en el texto "Menú" → **PHP → Versión** → Dir:

<img width="720" height="481" alt="image" src="https://github.com/user-attachments/assets/b64fcbfe-dd30-4823-9ada-8443c05bc2b8" />

* Descomprime la carpeta en `C:\laragon\bin\php` y vuelve a abrir el menú.

https://github.com/user-attachments/assets/5751dda7-c52d-468c-83a2-8f43f0ea0382

## 5. Ajustar `php.ini`

En Laragon, Menú → **PHP → php.ini**  → Ctrl F. Busca y ajusta estos valores (son la causa de la mayoría de errores al subir medios a WordPress):

<img width="1073" height="713" alt="image" src="https://github.com/user-attachments/assets/92c58ed4-e242-4196-83c6-5936e58dbaa5" />

```ini
memory_limit = 512M
upload_max_filesize = 2G
post_max_size = 2G
max_execution_time = 36000
max_input_vars = 1000

extension=curl
extension=gd
extension=intl
extension=mbstring
extension=mysqli
extension=openssl
extension=zip
```

Guarda cambios.

https://github.com/user-attachments/assets/f8684481-aa03-478c-9865-ba2d0c690de9

## 6. Activar mod_rewrite (URLs limpias)

Sin esto, los enlaces permanentes de WordPress dan **404 en todas las páginas menos la portada**.

* En Laragon, Menú → **Apache → httpd.conf → mod_rewrite → LoadModule rewrite_module modules/mod_rewrite.so ** (debe quedar sin el #).

<img width="670" height="445" alt="image" src="https://github.com/user-attachments/assets/2cc22397-add6-467c-a593-fe3c77de934d" />

https://github.com/user-attachments/assets/363fddec-3dc3-4134-8871-093bc270631b

## 7. Instalar herramientas

Descargar el gestor de base de datos:

* Menú → Tools → Quick add → phpmyadmin

https://github.com/user-attachments/assets/627b4a77-6865-48fe-996e-e0d5c59b782b

---

## Referencias

https://youtu.be/uoT8Sn8Ixxo?si=f3LVqsG5oQeZYDVU

***

→ [Regresar a la sesión 1](https://github.com/paoGonzalezUDG/proyecto-taller-wordpress)