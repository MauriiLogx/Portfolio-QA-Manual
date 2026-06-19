# Reporte de Bugs - Sistema de Gestion de Inventario

Este documento registra los bugs encontrados durante las pruebas manuales del sistema. Cada bug incluye severidad, pasos para reproducir, resultado esperado y resultado actual.

---

## BUG-01: La app se cierra al buscar si un dispositivo no tiene usuario asignado

**Severidad:** Critica
**Modulo:** Pantalla de Dispositivos
**Tipo:** Crash

### Descripcion
Cuando existe un dispositivo sin usuario asignado y se intenta usar la barra de busqueda, la aplicacion se cierra de forma abrupta.

### Pasos para reproducir
1. Tener al menos un dispositivo sin usuario asignado en la base de datos.
2. Ir a la pantalla "Lista de Dispositivos".
3. Escribir cualquier texto en la barra de busqueda.

### Resultado esperado
La busqueda filtra los resultados con normalidad, mostrando el campo de usuario vacio para ese dispositivo.

### Resultado actual
La aplicacion se cierra con un error de tipo TypeError.

### Entorno
- Plataforma: React Native
- Modulo afectado: DispositivosScreen

---

## BUG-02: El formulario de dispositivo tiene dos campos de Estado que se pisan entre si

**Severidad:** Critica
**Modulo:** Pantalla de Dispositivos
**Tipo:** Funcional

### Descripcion
El formulario de agregar/editar dispositivo tiene un selector (Picker) de Estado y, ademas, un campo de texto libre que guarda el mismo dato. Dependiendo del orden en que se interactue con ambos campos, el valor seleccionado en el Picker puede ser sobrescrito por el campo de texto.

### Pasos para reproducir
1. Ir a "Lista de Dispositivos" y presionar "Anadir Dispositivo".
2. Seleccionar "Activo" en el Picker de Estado.
3. Hacer scroll hacia abajo hasta el campo de texto "Estado (Activo/Inactivo)".
4. Observar que el campo de texto esta vacio aunque ya se selecciono un valor arriba.
5. Presionar "Guardar Dispositivo" sin escribir en ese campo de texto.

### Resultado esperado
El sistema guarda el estado seleccionado en el Picker de forma correcta.

### Resultado actual
El formulario puede guardar un estado vacio o inconsistente segun el orden de interaccion entre los dos campos.

### Entorno
- Plataforma: React Native
- Modulo afectado: DispositivosScreen

---

## BUG-03: No se puede editar un mantenimiento si el campo Comentarios esta vacio

**Severidad:** Critica
**Modulo:** Pantalla de Mantenimiento
**Tipo:** Funcional

### Descripcion
Al crear un mantenimiento, el campo "Comentarios" es opcional. Sin embargo, al intentar editar ese mismo mantenimiento sin completar comentarios, el sistema rechaza el guardado exigiendo ese campo como obligatorio.

### Pasos para reproducir
1. Crear un mantenimiento dejando el campo "Comentarios" vacio.
2. Verificar que el mantenimiento se creo correctamente.
3. Presionar "Editar" sobre ese mantenimiento.
4. Sin modificar el campo de comentarios, presionar "Guardar Mantenimiento".

### Resultado esperado
El mantenimiento se actualiza correctamente, ya que el campo Comentarios es opcional.

### Resultado actual
El sistema responde con un error indicando que todos los campos son obligatorios, y no permite guardar los cambios.

### Entorno
- Plataforma: React Native / Node.js
- Modulo afectado: MantenimientoScreen, endpoint PUT de mantenimientos

---

## BUG-04: Al crear un mantenimiento, el dispositivo seleccionado no queda asociado

**Severidad:** Critica
**Modulo:** Pantalla de Mantenimiento
**Tipo:** Funcional

### Descripcion
La lista de dispositivos que se muestra en el selector no incluye correctamente el identificador interno de cada dispositivo. Al elegir un dispositivo y guardar el mantenimiento, ese dispositivo no queda vinculado o la operacion falla.

### Pasos para reproducir
1. Ir a "Lista de Mantenimientos" y presionar "Anadir Mantenimiento".
2. Completar todos los campos del formulario.
3. Seleccionar un dispositivo desde el Picker.
4. Presionar "Guardar Mantenimiento".

### Resultado esperado
El mantenimiento se guarda con el dispositivo seleccionado correctamente vinculado.

### Resultado actual
La operacion falla o el mantenimiento queda guardado sin el dispositivo asociado.

### Entorno
- Plataforma: React Native / Node.js
- Modulo afectado: MantenimientoScreen, listado de dispositivos

---

## BUG-05: Eliminar una unidad o marca en uso muestra un error generico

**Severidad:** Media
**Modulo:** Pantalla de Usuarios / Unidades / Marcas
**Tipo:** Funcional / Usabilidad

### Descripcion
Al intentar eliminar una Unidad que tiene usuarios asignados, o una Marca que tiene dispositivos asociados, el sistema responde con un error generico de servidor en lugar de explicar el motivo real al usuario.

### Pasos para reproducir
1. Crear un usuario y asignarlo a la unidad "Soporte TI".
2. Ir a la pantalla de Unidades.
3. Intentar eliminar la unidad "Soporte TI".

### Resultado esperado
El sistema muestra un mensaje claro indicando que no se puede eliminar la unidad porque existen usuarios asociados a ella.

### Resultado actual
Aparece un mensaje de error generico de servidor (500), sin ninguna explicacion util para el usuario.

### Entorno
- Plataforma: Node.js / MySQL
- Modulo afectado: Endpoints DELETE de unidades y marcas

---

## BUG-06: Se puede registrar un usuario con email o RUN con formato invalido

**Severidad:** Media
**Modulo:** Pantalla de Usuarios
**Tipo:** Validacion de datos

### Descripcion
El formulario de usuario acepta cualquier texto en los campos Email y RUN, sin validar que cumplan con un formato correcto. Es posible guardar, por ejemplo, un email sin arroba o un RUN sin digito verificador.

### Pasos para reproducir
1. Ir a "Lista de Usuarios" y presionar "Anadir Usuario".
2. Ingresar como Email: "estonoesuncorreo".
3. Ingresar como RUN: "1234".
4. Completar el resto de los campos y presionar guardar.

### Resultado esperado
El sistema muestra un mensaje de error indicando que el email o el RUN no tienen un formato valido, y no permite guardar.

### Resultado actual
El usuario se guarda en la base de datos con los datos invalidos, sin ninguna advertencia.

### Entorno
- Plataforma: React Native / Node.js
- Modulo afectado: UsuariosScreen, endpoint POST de usuarios

---

## BUG-07: Editar un mantenimiento puede mostrar los campos de Encargado y Dispositivo vacios

**Severidad:** Baja
**Modulo:** Pantalla de Mantenimiento
**Tipo:** Funcional

### Descripcion
Si se presiona "Editar" en un mantenimiento antes de que termine de cargar la lista de usuarios y dispositivos, el formulario se abre con los campos "Encargado" y "Dispositivo" vacios, aunque el mantenimiento si tenga esos datos guardados.

### Pasos para reproducir
1. Abrir la pantalla de Mantenimientos con conexion lenta, o justo al iniciar la aplicacion.
2. Presionar "Editar" en cualquier mantenimiento de inmediato, antes de que la lista termine de cargar.
3. Observar los campos "Encargado" y "Dispositivo" en el formulario.

### Resultado esperado
El formulario siempre muestra el encargado y el dispositivo correctamente precargados.

### Resultado actual
Esos campos aparecen vacios. Si el usuario guarda en ese estado, se pierde la informacion original.

### Entorno
- Plataforma: React Native
- Modulo afectado: MantenimientoScreen

---

## Resumen

| ID | Modulo | Severidad | Estado |
|----|--------|-----------|--------|
| BUG-01 | Dispositivos | Critica | Abierto |
| BUG-02 | Dispositivos | Critica | Abierto |
| BUG-03 | Mantenimiento | Critica | Abierto |
| BUG-04 | Mantenimiento | Critica | Abierto |
| BUG-05 | Usuarios / Unidades / Marcas | Media | Abierto |
| BUG-06 | Usuarios | Media | Abierto |
| BUG-07 | Mantenimiento | Baja | Abierto |
