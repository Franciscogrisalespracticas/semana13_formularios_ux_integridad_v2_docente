# Matriz de pruebas manuales

Completa esta tabla mientras pruebas el formulario.

| ID | Caso de prueba | Datos usados | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| P01 | Enviar formulario vacio | Todos los campos vacios | El sistema muestra errores y no guarda registro | | |
| P02 | Nombre muy corto | Nombre: A | El sistema indica que el nombre debe tener minimo 3 caracteres | | |
| P03 | Nombre con numeros | Nombre: Juan123 | El sistema rechaza numeros en el nombre | | |
| P04 | Edad menor a la permitida | Edad: 12 | El sistema indica edad minima | | |
| P05 | Edad demasiado alta | Edad: 120 | El sistema pide revisar la edad | | |
| P06 | Celular con letras | Celular: 300ABC4567 | El sistema indica que solo se permiten numeros | | |
| P07 | Celular incompleto | Celular: 300123 | El sistema indica que debe tener 10 digitos | | |
| P08 | Correo incorrecto | correo.com | El sistema pide formato valido | | |
| P09 | Taller sin seleccionar | Taller vacio | El sistema solicita seleccionar taller | | |
| P10 | Terminos sin aceptar | Casilla desmarcada | El sistema solicita confirmacion | | |
| P11 | Datos correctos | Todos los datos validos | El sistema guarda el registro y muestra exito | | |
| P12 | Limpiar formulario | Clic en limpiar | El formulario queda vacio y sin errores visuales | | |
| P13 | Cargar ejemplo | Clic en cargar ejemplo | El formulario se llena con datos validos | | |
| P14 | Exportar JSON | Clic en exportar | Se descarga archivo con registros locales | | |
| P15 | Borrar registros | Clic en borrar registros | La tabla queda vacia despues de confirmar | | |

## Preguntas despues de probar

1. Cual fue el error mas facil de detectar?
2. Cual fue el error mas dificil de entender?
3. Que mensaje de error cambiarias?
4. Que dato consideras mas importante para la integridad del registro?
5. Como se podria mejorar el formulario para personas con poca experiencia digital?
