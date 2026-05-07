### Índice de Documentación
* [Detalle de Historias de Usuario - Yeremy Vega](#detalle-de-historias-de-usuario---yeremy-vega)
* [Detalle de Historias de Usuario - Stefany Morales](#detalle-de-historias-de-usuario---stefany-morales)
* [Detalle de Historias de Usuario - Integrante B](#detalle-de-historias-de-usuario---integrante-b)
* [Detalle de Historias de Usuario - Juan Rincon](#detalle-de-historias-de-usuario---juan-rincon)
---

<a name="detalle-de-historias-de-usuario---yeremy-vega"></a>
### Detalle de Historias de Usuario - Yeremy Vega

<a name="hu01"></a>
| Elemento | Descripción |
| :--- | :--- |
| **Nombre** | **Visualizar catálogo de mascotas** |
| **Resumen** | Como adoptante quiero ver un listado de mascotas con estado AVAILABLE para elegir una para adoptar. |
| **Criterios de aceptación** | 1. El sistema debe listar únicamente las mascotas cuyo `PetStatus` sea `AVAILABLE`. <br> 2. Cada tarjeta de mascota debe incluir nombre, especie, edad y el nombre del refugio (`Shelter`) que la custodia. <br> 3. Se debe incluir un buscador o filtro por especie para facilitar la navegación. |
### Mockup
<img src="https://github.com/user-attachments/assets/1a7b9722-5828-4770-9588-4a90aa74ced3" width="800"> 

---

<a name="hu02"></a>
| Elemento | Descripción |
| :--- | :--- |
| **Nombre** | **Gestionar perfil y notificaciones** |
| **Resumen** | Como usuario quiero ver mis notificaciones y marcar como leídas para estar al tanto de mis solicitudes. |
| **Criterios de aceptación** | 1. El usuario debe acceder a un panel con todas sus notificaciones generadas por el sistema. <br> 2. Al seleccionar una notificación, se debe ejecutar la lógica que cambia el atributo `isRead` a `true` en el backend. <br> 3. El sistema debe permitir el filtrado entre notificaciones leídas y no leídas. |
### Mockup
<img src="https://github.com/user-attachments/assets/06814c1b-c3ea-45a3-959f-8a5bc77d3727" width="800"> 

---

<a name="hu03"></a>
| Elemento | Descripción |
| :--- | :--- |
| **Nombre** | **Registro de refugios (Shelters)** |
| **Resumen** | Como administrador quiero registrar nuevos refugios para ampliar la red de ayuda y rescate de animales. |
| **Criterios de aceptación** | 1. El formulario de registro debe validar que campos como el NIT, nombre y dirección no sean nulos. <br> 2. El sistema debe confirmar la persistencia exitosa del `ShelterEntity` en la base de datos. <br> 3. Se debe impedir el registro de un refugio con un identificador legal (NIT) ya existente. |
### Mockup
<img src="https://github.com/user-attachments/assets/d4e234e4-aa18-4763-aea6-25de4b2667c4"> 

---

<a name="hu04"></a>
| Elemento | Descripción |
| :--- | :--- |
| **Nombre** | **Consulta de veterinarios** |
| **Resumen** | Como adoptante quiero buscar veterinarios disponibles para asegurar el bienestar de mi mascota adoptada. |
| **Criterios de aceptación** | 1. La interfaz debe permitir la búsqueda de veterinarios por especialidad médica. <br> 2. Los resultados deben mostrar la información de contacto y si el veterinario está vinculado a algún refugio específico. |

### Mockup
<img src="https://github.com/user-attachments/assets/3bd3031d-f5bb-416e-910e-165377ac1bcd"> 

---

<a name="hu05"></a>
| Elemento | Descripción |
| :--- | :--- |
| **Nombre** | **Seguimiento de adopción** |
| **Resumen** | Como adoptante quiero ver el estado de mis solicitudes (PENDING, APPROVED, REJECTED) para conocer el avance del proceso. |
| **Criterios de aceptación** | 1. El usuario debe visualizar el estado actual de cada `AdoptionRequestEntity` que haya realizado. <br> 2. Si la solicitud es rechazada (`REJECTED`), el sistema debe permitir visualizar el motivo si este fue registrado. <br> 3. Las solicitudes en estado `APPROVED` deben resaltar los pasos siguientes para concretar la adopción. |

### Mockup
<img src="https://github.com/user-attachments/assets/80c9f177-e096-4705-aac3-d165784f9ba4"> 

---

<a name="hu06"></a>
| Elemento | Descripción |
| :--- | :--- |
| **Nombre** | **Suscripción a notificaciones** |
| **Resumen** | Como usuario quiero suscribirme a las actualizaciones de un refugio para recibir avisos sobre nuevas mascotas. |
| **Criterios de aceptación** | 1. La página del refugio debe tener un botón de "Seguir" que ejecute el método `attach(observer)`. <br> 2. El usuario suscrito debe recibir una notificación automática cada vez que el refugio añada una nueva mascota disponible. <br> 3. Debe existir una opción de "Dejar de seguir" que ejecute el método `detach(observer)` para dejar de recibir alertas. |
### Mockup
<img src="https://github.com/user-attachments/assets/ed7e5eba-5904-41b3-9d54-67a5a913e5ad"> 

---
<a name="detalle-de-historias-de-usuario---stefany morales"></a>
### Detalle de Historias de Usuario - Stefany Morales

| Elemento | Descripción |
| :--- | :--- |
| **HU07** | **Gestionar Catálogo de Vacunas** |
| **Resumen** | Como Administrador, quiero registrar y actualizar vacunas en el sistema, para mantener un catálogo disponible para los veterinarios. |
| **Criterios de aceptación** | 1. El sistema debe permitir ingresar nombre y descripción de la vacuna. <br> 2. No se deben permitir nombres de vacunas duplicados. <br> 3. El sistema debe permitir la edición de una vacuna existente. <br> 4. El nombre de la vacuna es obligatorio. |
### Mockup
<img width="800" height="500" alt="Captura de pantalla 2026-04-27 204325" src="https://github.com/user-attachments/assets/e4ae1b1c-56f0-4939-a11c-8396e83d43b0" />

---

| Elemento | Descripción |
| :--- | :--- |
| **HU08** | **Apertura de Historia Clínica** |
| **Resumen** | Como Veterinario, quiero crear una historia clínica para cada mascota, para centralizar toda su información médica en un solo lugar. |
| **Criterios de aceptación** | 1. Se debe validar que la mascota ('Pet') exista previamente. <br> 2. El sistema debe impedir crear una segunda historia clínica para una misma mascota. <br> 3. La historia debe generarse con un ID único. <br> 4. Debe permitir la asociación inicial con la mascota. |
### Mockup
<img width="800" height="500" alt="Captura de pantalla 2026-04-27 213818" src="https://github.com/user-attachments/assets/3a27ec1b-f7ac-4aa5-8132-28b974557efe" />


---

| Elemento | Descripción |
| :--- | :--- |
| **HU09** | **Registro de Eventos Médicos** |
| **Resumen** | Como Veterinario, quiero agregar consultas y diagnósticos a la historia clínica, para llevar un seguimiento detallado de la evolución de salud. |
| **Criterios de aceptación** | 1. Se debe ingresar fecha y descripción del evento. <br> 2. El sistema debe rechazar fechas futuras. <br> 3. El evento debe quedar vinculado a una historia clínica válida. <br> 4. La descripción del diagnóstico es obligatoria. |
### Mockup
<img width="800" height="500" alt="Captura de pantalla 2026-04-27 213826" src="https://github.com/user-attachments/assets/c3b054ca-eff7-4ba5-a0f7-2deff9658897" />


---

| Elemento | Descripción |
| :--- | :--- |
| **HU10** | **Control de Vacunación Aplicada** |
| **Resumen** | Como Veterinario, quiero registrar cada aplicación de vacuna realizada, para asegurar que la mascota cumpla con su esquema preventivo. |
| **Criterios de aceptación** | 1. Se debe seleccionar una mascota y una vacuna del catálogo. <br> 2. Se debe registrar la fecha de aplicación. <br> 3. El sistema debe validar que ambos IDs ('Mascota y Vacuna') existan. <br> 4. Al guardar, el registro debe ser inalterable para el veterinario común. |
### Mockup
<img width="800" height="500" alt="Captura de pantalla 2026-04-27 204340" src="https://github.com/user-attachments/assets/9a94fb8d-75f4-4dc7-848f-c8b017619064" />

---

| Elemento | Descripción |
| :--- | :--- |
| **HU11** | **Consulta de Historial Médico** |
| **Resumen** | Como Veterinario, quiero visualizar todos los eventos y vacunas de una mascota, para tomar decisiones informadas durante una nueva consulta. |
| **Criterios de aceptación** | 1. El sistema debe listar eventos y vacunas cronológicamente. <br> 2. Se debe poder filtrar por el ID de la mascota. <br> 3. La vista debe mostrar el diagnóstico de cada evento registrado. <br> 4. Si la mascota no tiene historial, el sistema debe mostrar un mensaje informativo. |
### Mockup
<img width="800" height="500" alt="Captura de pantalla 2026-04-27 205142" src="https://github.com/user-attachments/assets/33ab56d1-be0b-4d71-a291-0cf1f154663d" />


---

| Elemento | Descripción |
| :--- | :--- |
| **HU12** | **Modificación de Eventos Médicos** |
| **Resumen** | Como Veterinario, quiero editar la descripción de un evento médico previo, para corregir errores en el diagnóstico o añadir observaciones. |
| **Criterios de aceptación** | 1. El usuario debe poder modificar solo el campo de descripción/diagnóstico. <br> 2. El sistema debe validar que el evento a modificar exista. <br> 3. Se debe mantener la fecha original del evento a menos que se solicite cambio explícito. <br> 4. Al guardar, los cambios deben reflejarse inmediatamente. |
### Mockup
<img width="800" height="500" alt="Captura de pantalla 2026-04-27 213832" src="https://github.com/user-attachments/assets/d6a73d84-3e4d-478b-9290-6ac3c6247954" />


---

| Elemento | Descripción |
| :--- | :--- |
| **HU13** | **Eliminación de Registros Erróneos** |
| **Resumen** | Como Administrador, quiero poder eliminar registros de vacunación o eventos creados por error, para mantener la integridad de los datos. |
| **Criterios de aceptación** | 1. Solo usuarios con rol Administrador pueden realizar esta acción. <br> 2. El sistema debe pedir confirmación antes de borrar el registro. <br> 3. El borrado debe ser físico en la base de datos (o lógico según requerimiento). <br> 4. Si el registro no existe, debe lanzarse un error controlado ('404 Not Found'). |
### Mockup
<img width="800" height="500" alt="Captura de pantalla 2026-04-27 213842" src="https://github.com/user-attachments/assets/62a67ddf-db5b-4d6c-9073-5a2205d68441" />


---

| Elemento | Descripción |
| :--- | :--- |
| **HU14** | **Visualización Detallada de Vacunas** |
| **Resumen** | Como Veterinario, quiero consultar los detalles de una vacuna específica del catálogo, para conocer sus contraindicaciones o descripción. |
| **Criterios de aceptación** | 1. El sistema debe mostrar el nombre y la descripción completa de la vacuna. <br> 2. La búsqueda se realiza mediante el ID o nombre de la vacuna. <br> 3. Si la vacuna no existe en el catálogo, se informa al usuario. <br> 4. Los campos deben ser de "Solo Lectura" para el veterinario. |
### Mockup
<img width="800" height="500" alt="Captura de pantalla 2026-04-27 204350" src="https://github.com/user-attachments/assets/244f4148-8559-4df9-8f69-bcd880a7459b" />


---

| Elemento | Descripción |
| :--- | :--- |
| **HU15** | **Actualización de Historia Clínica** |
| **Resumen** | Como Veterinario, quiero actualizar la información de una historia clínica existente, para asegurar que el vínculo con la mascota sea correcto. |
| **Criterios de aceptación** | 1. El sistema debe permitir cambiar la mascota asociada en caso de error inicial. <br> 2. Se debe validar que la nueva mascota no tenga ya una historia clínica. <br> 3. Se debe registrar quién realizó la última actualización. <br> 4. El ID de la historia clínica debe permanecer invariable. |
### Mockup
<img width="800" height="500" alt="Captura de pantalla 2026-04-27 213842" src="https://github.com/user-attachments/assets/62a67ddf-db5b-4d6c-9073-5a2205d68441" />

---

<a name="detalle-de-historias-de-usuario---integrante-c"></a>
### Detalle de Historias de Usuario - Integrante C

| Elemento | Descripción |
| :--- | :--- |
| **HU10** | **<<NOMBRE_HU>>** |
| **Resumen** | Como <<ACTOR>> quiero <<ACCION>> para <<RESULTADO>>. |
| **Criterios de aceptación** | x <<CRITERIO_A>> <br> x <<CRITERIO_B>> <br> x <<CRITERIO_C>> |

---

| Elemento | Descripción |
| :--- | :--- |
| **HU11** | **<<NOMBRE_HU>>** |
| **Resumen** | Como <<ACTOR>> quiero <<ACCION>> para <<RESULTADO>>. |
| **Criterios de aceptación** | x <<CRITERIO_A>> <br> x <<CRITERIO_B>> <br> x <<CRITERIO_C>> |

---

| Elemento | Descripción |
| :--- | :--- |
| **HU12** | **<<NOMBRE_HU>>** |
| **Resumen** | Como <<ACTOR>> quiero <<ACCION>> para <<RESULTADO>>. |
| **Criterios de aceptación** | x <<CRITERIO_A>> <br> x <<CRITERIO_B>> <br> x <<CRITERIO_C>> |

---

### Detalle de Historias de Usuario - Juan Rincon

<a name="hu24"></a>

| Elemento | Descripción |
| :--- | :--- |
| **Nombre** | **Registro de adoptante** |
| **Resumen** | Como usuario quiero registrarme como adoptante para poder solicitar la adopción de mascotas disponibles. |
| **Criterios de aceptación** | 1. El formulario debe capturar los datos del usuario base (nombre, correo, teléfono, contraseña) más los datos del hogar específicos del adoptante: tipo de vivienda (`housingType`), si tiene hijos (`hasChildren`) y si tiene otras mascotas (`hasOtherPets`). Los tres campos del hogar son obligatorios. <br> 2. El sistema debe rechazar el registro si el correo electrónico ya existe en la base de datos, mostrando un mensaje de error al usuario. <br> 3. El sistema debe validar que el correo tenga formato válido y que el teléfono contenga únicamente dígitos numéricos antes de persistir el `AdopterEntity` vía `POST /adopters`. |
### Mockup
---
<a name="hu25"></a>

| Elemento | Descripción |
| :--- | :--- |
| **Nombre** | **Actualización de perfil de adoptante** |
| **Resumen** | Como adoptante quiero actualizar mis datos personales e información del hogar para mantener mi perfil vigente. |
| **Criterios de aceptación** | 1. El formulario de edición debe precargarse con los datos actuales del adoptante. Al guardar, el sistema ejecuta `PUT /adopters/{id}` y valida que los campos obligatorios no queden vacíos: nombre, correo, teléfono, contraseña, `housingType`, `hasChildren` y `hasOtherPets`. <br> 2. Si se intenta cambiar el correo a uno que ya pertenece a otro usuario en la base de datos, el sistema debe rechazar la operación con un mensaje de error explicativo. <br> 3. El sistema debe mostrar una confirmación al usuario tras la actualización exitosa y los cambios deben reflejarse de inmediato en la vista del perfil. |
### Mockup
---
