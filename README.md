# Taller 4: formulario web con validación

Formulario de registro de usuario que valida los datos en el navegador antes de enviarlos. Taller de la asignatura Aplicaciones para el Cliente Web (ULEAM).

## Reglas de validación

| Campo | Regla |
| --- | --- |
| Nombre completo | Solo letras (con tildes y ñ) y espacios |
| Correo electrónico | Formato válido, por ejemplo `usuario@correo.com` |
| Contraseña | Mínimo 8 caracteres, con una mayúscula, una minúscula y un número |

Si algún campo falla, se muestra un mensaje de error debajo de él. Si todo es correcto, aparece una confirmación y el formulario se reinicia.

## Qué se practicó
- Formularios HTML con `novalidate` para controlar la validación por código.
- Evento `submit` y `preventDefault()`.
- Expresiones regulares con `test()` y búsquedas anticipadas (`(?=...)`).
- Mostrar y limpiar mensajes de error en el DOM.

## Archivos

| Archivo | Qué contiene |
| --- | --- |
| `index.html` | Formulario de registro |
| `script.js` | Validaciones con expresiones regulares |
| `style.css` | Estilos del formulario |

## Cómo usarlo
Descarga o clona el repositorio y abre `index.html` en el navegador.

## Tecnologías
HTML5 · CSS3 · JavaScript
