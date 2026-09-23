Figma es la herramienta de diseño de interfaces requerida para el desarrollo del taller. La inscripción a través del programa Figma Education otorga acceso gratuito al plan Profesional, lo que habilita el uso de Dev Mode para la inspección y extracción de código CSS, además de permitir la colaboración sin restricciones en el espacio de trabajo del equipo.

## 1. Creación de cuenta institucional

* Ingresa a [figma.com](https://www.figma.com/) y selecciona "Get started".

* Regístrate utilizando estrictamente tu correo electrónico institucional (con dominio @alumnos.udg.mx). El uso de este dominio automatiza y acelera el proceso de validación en la plataforma.

## 2. Solicitud del plan educativo

Una vez creada la cuenta: 

* Accede a la ruta [figma.com/education](https://www.figma.com/education/).

* Selecciona el botón "Get verified" e inicia sesión con las credenciales que acabas de generar.

## 3. Llenado del formulario de verificación

Completa el cuestionario requerido con los siguientes parámetros:

> Student or Educator?: Student.

> Institution Type: Higher Education.

> Why are you applying for a free Figma Education plan?: "Para el desarrollo de prácticas en el taller de diseño de interfaces y desarrollo web de la universidad."

> School Name: Universidad de Guadalajara (o Centro Universitario de Tonalá).

> Primary field of study: Selecciona el área correspondiente a tu carrera.

> Expected graduation date: Ingresa la fecha estimada de finalización de tus estudios.

## 4. Proceso de validación documental

El sistema procesará la solicitud bajo uno de estos dos flujos:

* Aprobación automática: Si Figma reconoce el dominio de la institución, el plan se activará inmediatamente.

* Revisión manual: El sistema solicitará la carga de un documento probatorio que acredite tu estatus de estudiante activo. Es válido utilizar una fotografía de tu credencial vigente, el kardex impreso desde SIIAU o tu horario oficial del semestre en curso. Este proceso de revisión requiere hasta 48 horas, por lo que debe realizarse con antelación a la sesión de diseño.

## 5. Abrir el archivo del proyecto [No edites el archivo original compartido]

Diseño de RECAL (LIMPIEZA DE CALZADO):

* [Clic para ver proyecto en FIgma](https://www.figma.com/design/CN0BiZIyyV8NqCcH5saT3T/LIMPIEZA-DE-CALZADO--copia-?m=auto&t=hfweHPnkQDWpOczt-1)

<img width="400" height="500" alt="WhatsApp Image 2026-09-23 at 11 01 31 AM" src="https://github.com/user-attachments/assets/8fb607e0-7695-4616-9c80-0b7ecfdaab4a" />

Duplicalo:

* Ábrelo y pulsa **Duplicate to your drafts** para tener tu propia copia editable.

* **No edites el archivo original compartido.** Es la referencia común de todo el grupo.

* Si el enlace te pide acceso, avisa en clase: hay que darte permiso de lectura.

<img width="378" height="546" alt="image" src="https://github.com/user-attachments/assets/447bbd94-746a-49f4-8bae-6499247b667a" />

## 6. Dev Mode: leer el diseño como desarrollador

Activa **Dev Mode** con el interruptor de la esquina superior derecha (o `Shift + D`).

<img width="549" height="106" alt="image" src="https://github.com/user-attachments/assets/305867ba-16ee-40f0-8907-1743ccab5963" />

Con un elemento seleccionado, el panel derecho te da:

| Pestaña | Qué te sirve |
|---|---|
| **Inspect** | Medidas exactas, colores, tipografía, espaciados |
| **Code** | CSS aproximado del elemento |
| **Export** | Descargar el asset en el formato que elijas |

> El CSS que genera Figma es **una referencia, no un entregable**. Suele traer posicionamiento absoluto y medidas en píxeles fijos. Tú escribes CSS mantenible: flexbox, grid, `rem` y variables.

<img width="1598" height="906" alt="image" src="https://github.com/user-attachments/assets/19e24133-1c74-442b-8900-2aae32f69d52" />

## 7. Extraer los tokens de diseño

Antes de tocar Elementor, llena la tabla de [`Clic aquí`](https://github.com/paoGonzalezUDG/proyecto-taller-wordpress/blob/main/recursos/tokens-de-diseno.md) con:

### Colores
Selecciona cada elemento y anota el HEX. Clasifícalos por función, no por nombre del color:

```
--color-primario
--color-primario-oscuro
--color-secundario
--color-texto
--color-texto-suave
--color-fondo
--color-borde
```

### Tipografía
Para cada nivel anota: familia, peso, tamaño, `line-height` y `letter-spacing`.

```
H1  ·  Inter  ·  700  ·  48px / 1.2
H2  ·  Inter  ·  700  ·  36px / 1.25
Body ·  Inter  ·  400  ·  16px / 1.6
```

### Espaciados
Identifica la escala que usó el diseño (normalmente múltiplos de 4 u 8): `4, 8, 16, 24, 32, 48, 64`.

### Breakpoints
Anota los anchos de los frames: escritorio (1440), tablet (768), móvil (375).

---

## 8. Exportar assets correctamente

| Tipo de asset | Formato | Por qué |
|---|---|---|
| Logotipos e iconos | **SVG** | Escalan sin perder calidad y pesan poco |
| Fotografías | **WebP** (o JPG al 80%) | Mucho menor peso con calidad similar |
| Imágenes con transparencia | **PNG** o WebP | Soportan canal alfa |
| Retina / pantallas densas | Exporta a **2x** | Evita el efecto borroso |

Cómo: selecciona el elemento → panel **Export** → `+` → elige formato y escala → *Export*.

Guarda todo en una carpeta `assets/` de tu proyecto, con nombres en minúsculas y guiones: `logo-recal.svg`, `hero-calzado-epi.webp`.

> Antes de subir cualquier imagen a WordPress, pásala por un optimizador (<https://squoosh.app/>). Una foto de 4 MB en el hero destruye el rendimiento del sitio.

---

## 9. Del diseño a Elementor

Antes de arrastrar un solo widget, escribe en papel o en un comentario:

1. ¿Cuántas secciones tiene la página?
2. ¿Cuáles se repiten en otras páginas? → esas serán **plantillas globales**.
3. ¿Qué es texto y qué es imagen? (Muchos "diseños de texto" en Figma son imágenes; en web deben ser texto real, por SEO y accesibilidad.)
4. ¿Cómo se reordena cada sección en móvil?

Ese análisis es el 70% del trabajo. Construir es lo rápido.

---

## 10. Atajos útiles de Figma

| Atajo | Acción |
|---|---|
| `Shift + D` | Entrar/salir de Dev Mode |
| `Ctrl/Cmd + \` | Ocultar interfaz |
| `Alt` + pasar el cursor | Ver distancias entre elementos |
| `Ctrl/Cmd + G` | Agrupar |
| `Shift + A` | Añadir auto layout |
| `Ctrl/Cmd + Shift + E` | Exportar |
| `Z` | Zoom a la selección |

