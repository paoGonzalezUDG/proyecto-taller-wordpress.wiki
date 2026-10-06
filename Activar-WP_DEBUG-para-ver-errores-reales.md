## 1. Cargar proyecto en Visual Studio Code

* Abre Visual Studio Code → File → Open Folder

***

<img width="417" height="289" alt="image" src="https://github.com/user-attachments/assets/776b26c2-d76a-4fdb-8f2d-8b3143631c8e" />

***

* Ubica tu carpeta recal, en mi caso está en el path: `C:\laragon\www\recal`

***

<img width="934" height="512" alt="image" src="https://github.com/user-attachments/assets/e55010b5-2f11-4d66-a6dd-1ed3b01d06f9" />

***

## 2. Verificar si no marca errores en el Log.

* Activar `WP_DEBUG` en `wp-config.php` para ver errores reales:

***

```php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', false );
define( 'WP_MEMORY_LIMIT', '512M' );
```

***

<img width="1356" height="745" alt="image" src="https://github.com/user-attachments/assets/302e14fc-23aa-4aac-91a4-1e920d7ec1b2" />

***

* Si no marca error, dejemos el archivo `wp-config.php` en su configuración inicial:

***

```php
define( 'WP_DEBUG', false);
```

***

→ [Regresar a la sesión 2](https://github.com/paoGonzalezUDG/proyecto-taller-wordpress)