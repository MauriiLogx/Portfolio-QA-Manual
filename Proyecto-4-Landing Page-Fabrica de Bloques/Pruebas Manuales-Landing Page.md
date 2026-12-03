# Checklist de QA manual — Landing fábrica de bloques

**Cómo usarlo:** recorre cada prueba con tu celular y tu computador, marca **Pasa / Falla** y anota lo que veas. Donde falle, anota el modelo del dispositivo y el navegador.

---

## Parte A · Ya revisado a mano (lectura del código)

Estas pruebas las revisé leyendo el código fuente, sin ejecutar el sitio. Tú puedes confirmarlas en la web.

| ID | Qué revisé | Resultado en el código | Cómo confirmarlo tú |
|---|---|---|---|
| A1 | Envío del formulario: cabeceras de la petición | **Falla.** `Contact.tsx` (línea 43) solo envía `Accept`, sin `Content-Type: application/json`. | Prueba E1. |
| A2 | Datos de la Basa | **Falla.** La descripción dice "alturas de 30, 40 y 50 cm", pero la ficha dice "30 × 30 × 40 cm". El peso es "~15 kg" (una basa maciza de esas medidas pesaría cerca de 86 kg). | Revisa con el dueño. |
| A3 | Botones "Llamar ahora" y "Cotizar por WhatsApp" | **Falla.** Son `<button>` con `window.open`, no enlaces. Solo el botón flotante es un `<a href>`. | Prueba C4. |
| A4 | Monolito sin foto | **Falla.** `imagen: ""` en `data/products.ts`, con un TODO. | Prueba D3. |
| A5 | Enlaces del menú y del pie | **Pasa.** Todas las anclas (`#inicio`, `#nosotros`, `#productos`, `#ubicacion`, `#contacto`) existen en el código. | Prueba B2. |
| A6 | Número de contacto | **Pasa.** `+56 9 5195 1217` en `lib/utils.ts`, usado en todos los botones. | Prueba C1. |

---

## Parte B · Pruebas que debes hacer tú

### B · Navegación y diseño

| ID | Prueba | Pasos | Resultado esperado | Pasa / Falla | Notas |
|---|---|---|---|---|---|
| B1 | Abrir la landing | Abre la URL en celular y en computador. | Carga en menos de 3 s, sin pantallas en blanco. | | |
| B2 | Menú de navegación (celular) | Toca el ícono de menú, luego cada enlace. | El menú abre, cada enlace lleva a su sección y el menú se cierra solo. | | |
| B3 | Menú de navegación (computador) | Haz clic en cada enlace de la barra superior. | Desplaza hasta la sección correcta. | | |
| B4 | Encabezado en celular pequeño | Mira la barra superior en un celular de 360 a 390 px. | El nombre de la marca no choca con el botón de menú. | | Revisa con el logo final. |
| B5 | Botón flotante de WhatsApp | En celular, mira la primera pantalla. | El botón flotante no tapa el botón "Cotizar por WhatsApp" del hero. | | Hallazgo B1. |
| B6 | Desplazamiento completo | Baja por toda la página. | Todo se ve bien, sin texto cortado ni espacios vacíos raros. | | |
| B7 | Rotar el celular | Pon el celular horizontal y vuelve a vertical. | El diseño se adapta sin cortarse. | | |
| B8 | Zoom | Haz zoom con dos dedos. | Se puede leer todo y no aparece scroll lateral. | | |
| B9 | Botón "Ver catálogo" | Toca el botón del hero. | Baja hasta la sección de productos. | | |

### C · Botones de contacto

| ID | Prueba | Pasos | Resultado esperado | Pasa / Falla | Notas |
|---|---|---|---|---|---|
| C1 | Llamar (celular) | Toca "Llamar ahora" en la sección de contacto. | Se abre la app de teléfono con el número `+56 9 5195 1217`. | | |
| C2 | WhatsApp desde el hero | Toca "Cotizar por WhatsApp" del hero. | Se abre WhatsApp con un mensaje precargado. | | Hazlo en Android y en iPhone. |
| C3 | WhatsApp desde una tarjeta de producto | Toca "Cotizar este producto" en Bloque y en Basa. | WhatsApp se abre con el nombre del producto en el mensaje. | | |
| C4 | Copiar enlace de WhatsApp (computador) | Haz clic derecho en "Cotizar por WhatsApp" y busca "Copiar enlace". | Debería aparecer la opción. | | Hallazgo A3: hoy no aparece. |
| C5 | Llamar desde computador | En un computador, haz clic en "Llamar ahora". | Debería pasar algo visible, como abrir Skype o mostrar un aviso. | | Hallazgo A3: hoy no pasa nada. |
| C6 | Botón flotante | Toca el botón flotante de WhatsApp. | Abre WhatsApp con mensaje. | | |

### D · Catálogo y galería

| ID | Prueba | Pasos | Resultado esperado | Pasa / Falla | Notas |
|---|---|---|---|---|---|
| D1 | Fotos de productos | Mira cada tarjeta. | Cada producto muestra su foto. | | |
| D2 | Ampliar una foto | Toca la foto de Bloque. Usa las flechas y cierra con la X. | La foto se amplía, navega y cierra bien. | | |
| D3 | Monolito | Toca la tarjeta del Monolito. | Debería mostrar su foto. | | Hallazgo A4: hoy queda vacío. |
| D4 | Cerrar con teclado | Abre una foto en computador y presiona Escape. | Se cierra. | | |
| D5 | Galería de Nosotros | Desliza las fotos de la sección Nosotros. | Todas cargan. | | |

### E · Formulario de cotización (prueba de envío)

> **Antes de empezar:** la prueba E1 envía un correo real a la casilla del dueño. Avísale primero, o pídele que te dé un correo de prueba para cambiarlo solo en tu copia local.

| ID | Prueba | Pasos | Resultado esperado | Pasa / Falla | Notas |
|---|---|---|---|---|---|
| E1 | **Envío real** | Completa el formulario con datos de prueba y envíalo desde el celular. | Aparece "Solicitud enviada". El correo llega a la casilla del dueño con los datos. | | **Esta es la prueba clave.** Revisa también la carpeta de spam. |
| E2 | Correo de respuesta | En el correo recibido, usa "Responder". | La respuesta va a la dirección que escribiste en el formulario. | | |
| E3 | Campos vacíos | Envía el formulario sin completar nada. | El navegador marca los campos obligatorios y no envía. | | |
| E4 | Email inválido | Escribe "correo-malo" en el email y envía. | No se envía y muestra un aviso. | | |
| E5 | Error de conexión | Activa modo avión, completa el formulario y envíalo. | Aparece el mensaje de error y los datos escritos siguen en el formulario. | | Prueba sin riesgo: no envía nada. |
| E6 | Reenviar después del éxito | Tras el mensaje de éxito, toca "Enviar otra consulta". | El formulario queda vacío y listo para otra consulta. | | |
| E7 | Teclado en celular | Usa el teclado virtual para pasar de un campo a otro. | Los campos se llenan bien, y el teclado no tapa el botón de envío. | | |

### F · Ubicación y mapa

| ID | Prueba | Pasos | Resultado esperado | Pasa / Falla | Notas |
|---|---|---|---|---|---|
| F1 | Mapa | Ve a la sección de ubicación. | El mapa carga y el marcador cae sobre la planta en San Carlos. | | |
| F2 | Mapa en celular | Toca el mapa. | Se puede mover y acercar sin problemas. | | |

### G · Contenido

| ID | Prueba | Pasos | Resultado esperado | Pasa / Falla | Notas |
|---|---|---|---|---|---|
| G1 | Textos | Lee toda la página. | Sin errores de ortografía ni frases cortadas. | | |
| G2 | Medidas y pesos | Compara las fichas técnicas con lo que sabe el dueño. | Coinciden con la fábrica. | | Hallazgo A2: basa. |
| G3 | Datos de contacto | Compara el teléfono, el correo y la dirección con los reales. | Son correctos. | | |
| G4 | Fechas, precios o promesas | Revisa si hay promesas (plazos, despachos, precios). | Todo lo que se promete es real. | | |

### H · Compatibilidad

| ID | Prueba | Dispositivo / navegador | Pasa / Falla | Notas |
|---|---|---|---|---|
| H1 | Carga y navegación | iPhone con Safari | | |
| H2 | Carga y navegación | Android con Chrome | | |
| H3 | Carga y navegación | Computador con Chrome | | |
| H4 | Carga y navegación | Computador con Firefox o Edge | | |
| H5 | Tableta | iPad o Android en vertical y horizontal | | |

### I · Después del despliegue

| ID | Prueba | Cómo hacerla | Resultado esperado | Pasa / Falla | Notas |
|---|---|---|---|---|---|
| I1 | Vista previa al compartir | Envía el enlace por WhatsApp a ti mismo. | Aparecen título, descripción e imagen. | | Hallazgo B2. |
| I2 | Velocidad | Usa PageSpeed Insights (web) con la URL. | Puntaje móvil aceptable. | | |
| I3 | Teclado | Presiona Tab desde el inicio de la página. | Cada elemento muestra un borde visible al recibir el foco. | | |

---

## Resumen de hallazgos a confirmar

| ID | Hallazgo | Prueba que lo confirma |
|---|---|---|
| A1 | Formulario sin `Content-Type` | E1 (y revisar si el correo llega) |
| A2 | Datos de la basa | G2 |
| A3 | Botones no son enlaces | C4, C5 |
| A4 | Monolito sin foto | D3 |
| B1 | Flotante tapa el CTA | B5 |
| B2 | Metadatos con localhost | I1 |
| R1 | Encabezado en 360 px | B4 |

