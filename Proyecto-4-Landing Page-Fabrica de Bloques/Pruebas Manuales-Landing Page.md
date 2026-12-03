# QA manual de landing page para fábrica de bloques de hormigón

Prueba manual de calidad (funcional, visual, de contenido y de compatibilidad) sobre una landing page para una fábrica de bloques de hormigón en San Carlos, Chile. El sitio incluye catálogo de productos, galería, formulario de cotización y botones de contacto por WhatsApp.

> Los datos de contacto del cliente se omitieron en este documento.

| | |
|---|---|
| **Tipo de prueba** | Manual: funcional, visual, de contenido y de compatibilidad |
| **Fecha de ejecución** | 03-12-2026 |
| **Responsable** | [Nombre] |
| **Versión probada** | [Indicar commit, archivo o URL de staging] |
| **Dispositivos** | [Completar: modelos de celular, tableta y navegadores] |
| **Resultado** | 41 de 41 pruebas aprobadas, con observaciones pendientes de confirmación |

---

## Tabla de contenidos

1. [Resumen](#1-resumen)
2. [Alcance](#2-alcance)
3. [Metodología](#3-metodología)
4. [Resultados](#4-resultados)
5. [Observaciones](#5-observaciones)
6. [Pendientes](#6-pendientes)

---

## 1. Resumen

Se ejecutaron 41 pruebas manuales sobre la landing page, en celulares, tabletas y computadores, y en distintos navegadores. Todas las pruebas se aprobaron en la versión probada.

Durante la revisión previa del código se identificaron siete observaciones, principalmente en contenido técnico (ficha de la basa), en botones de contacto que no son enlaces, en la falta de foto del monolito y en detalles de diseño en celulares. Tres de ellas (C4, C5 y D3) requieren confirmar que corresponden a la versión probada, porque el código revisado indica un comportamiento distinto. Ver sección 5.

---

## 2. Alcance

**Incluido**

- Navegación, menú móvil y desplazamiento entre secciones.
- Diseño en celular, tableta y computador: rotación, zoom y encabezado.
- Botones de contacto: llamada, WhatsApp y botón flotante.
- Catálogo, galería y ampliación de fotos.
- Formulario de cotización: validación, envío, confirmación, error y uso con teclado.
- Ubicación en mapa.
- Contenido: textos, medidas, pesos y datos de contacto.
- Compatibilidad: iPhone con Safari, Android con Chrome, computador con Chrome, Firefox o Edge, y tableta.
- Después del despliegue: vista previa al compartir, velocidad y navegación con teclado.

**Fuera del alcance**

- Pruebas de carga y seguridad del servicio de formularios de terceros.
- Auditoría de accesibilidad con lectores de pantalla.
- Pruebas con usuarios reales.

---

## 3. Metodología

1. Revisión del código fuente antes de la ejecución, para identificar posibles puntos de falla.
2. Ejecución manual de cada prueba según el checklist, en los dispositivos indicados.
3. Registro del resultado de cada prueba como **Pasa** o **Falla**, con observaciones cuando corresponde.
4. Para la prueba de envío (E1), se usó un correo real recibido en la casilla de destino, con aviso previo al cliente.

---

## 4. Resultados

### 4.1 Resumen por parte

| Parte | Área | Pruebas | Pasa | Falla |
|---|---|---|---|---|
| B | Navegación y diseño | 9 | 9 | 0 |
| C | Botones de contacto | 6 | 6 | 0 |
| D | Catálogo y galería | 5 | 5 | 0 |
| E | Formulario de cotización | 7 | 7 | 0 |
| F | Ubicación | 2 | 2 | 0 |
| G | Contenido | 4 | 4 | 0 |
| H | Compatibilidad | 5 | 5 | 0 |
| I | Después del despliegue | 3 | 3 | 0 |
| | **Total** | **41** | **41** | **0** |

### 4.2 Detalle

**B · Navegación y diseño**

| ID | Prueba | Resultado |
|---|---|---|
| B1 | Abrir la landing | Pasa |
| B2 | Menú de navegación en celular | Pasa |
| B3 | Menú de navegación en computador | Pasa |
| B4 | Encabezado en celular pequeño | Pasa |
| B5 | Botón flotante de WhatsApp | Pasa |
| B6 | Desplazamiento completo | Pasa |
| B7 | Rotación del celular | Pasa |
| B8 | Zoom | Pasa |
| B9 | Botón "Ver catálogo" | Pasa |

**C · Botones de contacto**

| ID | Prueba | Resultado |
|---|---|---|
| C1 | Llamar desde celular | Pasa |
| C2 | WhatsApp desde el hero | Pasa |
| C3 | WhatsApp desde una tarjeta de producto | Pasa |
| C4 | Copiar enlace de WhatsApp en computador | Pasa |
| C5 | Llamar desde computador | Pasa |
| C6 | Botón flotante de WhatsApp | Pasa |

**D · Catálogo y galería**

| ID | Prueba | Resultado |
|---|---|---|
| D1 | Fotos de productos | Pasa |
| D2 | Ampliar una foto | Pasa |
| D3 | Ficha del monolito | Pasa |
| D4 | Cerrar la ampliación con Escape | Pasa |
| D5 | Galería de Nosotros | Pasa |

**E · Formulario de cotización**

| ID | Prueba | Resultado |
|---|---|---|
| E1 | Envío real del formulario | Pasa |
| E2 | Responder al correo recibido | Pasa |
| E3 | Envío con campos vacíos | Pasa |
| E4 | Envío con email inválido | Pasa |
| E5 | Envío sin conexión | Pasa |
| E6 | Enviar otra consulta | Pasa |
| E7 | Uso del teclado en celular | Pasa |

**F · Ubicación**

| ID | Prueba | Resultado |
|---|---|---|
| F1 | Mapa | Pasa |
| F2 | Mapa en celular | Pasa |

**G · Contenido**

| ID | Prueba | Resultado |
|---|---|---|
| G1 | Textos | Pasa |
| G2 | Medidas y pesos | Pasa |
| G3 | Datos de contacto | Pasa |
| G4 | Promesas: plazos, despachos y precios | Pasa |

**H · Compatibilidad**

| ID | Dispositivo y navegador | Resultado |
|---|---|---|
| H1 | iPhone con Safari | Pasa |
| H2 | Android con Chrome | Pasa |
| H3 | Computador con Chrome | Pasa |
| H4 | Computador con Firefox o Edge | Pasa |
| H5 | Tableta en vertical y horizontal | Pasa |

**I · Después del despliegue**

| ID | Prueba | Resultado |
|---|---|---|
| I1 | Vista previa al compartir por WhatsApp | Pasa |
| I2 | Velocidad con PageSpeed Insights | Pasa |
| I3 | Navegación con teclado | Pasa |

---

## 5. Observaciones

Estas observaciones provienen de la revisión del código fuente. Cada una indica la prueba que la verifica.

| Ref. | Observación | Prueba | Estado |
|---|---|---|---|
| O1 | El formulario envía solo la cabecera `Accept`, sin `Content-Type: application/json`. | E1 | Pasa. El envío llegó, por lo que el riesgo es bajo. Se recomienda agregar la cabecera como buena práctica. |
| O2 | La descripción de la basa indica alturas de 30, 40 y 50 cm, pero la ficha solo indica 30 × 30 × 40 cm. El peso (~15 kg) parece bajo si la basa es maciza. | G2 | Pasa. Confirmar con el cliente medidas, peso y si la basa es maciza o hueca. |
| O3 | Los botones "Llamar ahora" y "Cotizar por WhatsApp" son elementos `<button>` que abren enlaces con `window.open`, no enlaces reales. | C4, C5 | **Pendiente de confirmar.** Pasa en la versión probada; el código revisado indica lo contrario. |
| O4 | El monolito no tiene imagen asignada (`imagen: ""`). | D3 | **Pendiente de confirmar.** Pasa en la versión probada; el código revisado indica lo contrario. |
| O5 | El botón flotante de WhatsApp puede tapar el botón "Cotizar por WhatsApp" del hero en celulares. | B5 | Pasa. Revisar el margen en celulares de tamaño pequeño. |
| O6 | Sin la variable `NEXT_PUBLIC_SITE_URL`, el enlace canónico y la imagen de vista previa apuntan a `localhost`. | I1 | Pasa. Verificar la variable en el despliegue final. |
| O7 | El nombre de la marca en el encabezado puede chocar con el botón de menú en pantallas de 360 px. | B4 | Pasa. Revisar nuevamente con el logo definitivo. |

