### Índice de Documentación
* [Detalle de Historias de Usuario - Yeremy Vega](#detalle-de-historias-de-usuario---yeremy-vega)
* [Detalle de Historias de Usuario - Stefany Morales](#detalle-de-historias-de-usuario---stefany-morales)
* [Detalle de Historias de Usuario - Integrante B](#detalle-de-historias-de-usuario---integrante-b)
* [Detalle de Historias de Usuario - Integrante C](#detalle-de-historias-de-usuario---integrante-c)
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

---

| Elemento | Descripción |
| :--- | :--- |
| **HU08** | **<<NOMBRE_HU>>** |
| **Resumen** | Como <<ACTOR>> quiero <<ACCION>> para <<RESULTADO>>. |
| **Criterios de aceptación** | - <<CRITERIO_1>> <br> - <<CRITERIO_2>> <br> - <<CRITERIO_3>> |

---

| Elemento | Descripción |
| :--- | :--- |
| **HU09** | **<<NOMBRE_HU>>** |
| **Resumen** | Como <<ACTOR>> quiero <<ACCION>> para <<RESULTADO>>. |
| **Criterios de aceptación** | - <<CRITERIO_1>> <br> - <<CRITERIO_2>> <br> - <<CRITERIO_3>> |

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

<a name="detalle-de-historias-de-usuario---integrante-d"></a>
### Detalle de Historias de Usuario - Integrante D

| Elemento | Descripción |
| :--- | :--- |
| **HU13** | **<<NOMBRE_HU>>** |
| **Resumen** | Como <<ACTOR>> quiero <<ACCION>> para <<RESULTADO>>. |
| **Criterios de aceptación** | * <<REQUISITO>> <br> * <<REQUISITO>> <br> * <<REQUISITO>> |

---

| Elemento | Descripción |
| :--- | :--- |
| **HU14** | **<<NOMBRE_HU>>** |
| **Resumen** | Como <<ACTOR>> quiero <<ACCION>> para <<RESULTADO>>. |
| **Criterios de aceptación** | * <<REQUISITO>> <br> * <<REQUISITO>> <br> * <<REQUISITO>> |

---

| Elemento | Descripción |
| :--- | :--- |
| **HU15** | **<<NOMBRE_HU>>** |
| **Resumen** | Como <<ACTOR>> quiero <<ACCION>> para <<RESULTADO>>. |
| **Criterios de aceptación** | * <<REQUISITO>> <br> * <<REQUISITO>> <br> * <<REQUISITO>> |