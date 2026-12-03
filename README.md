# PrototipoRoofBot

**Tecnológico de Software — Fundamentos de Computación**  
**Equipo 4**

- Abraham Josué Pérez Segovia (†)
- Eduardo José Espadas Cauich
- Pablo Antonio Duarte Erales

## Introducción

PrototipoRoofBot es un proyecto académico de aplicación web responsiva orientado a mejorar la gestión de pedidos del RoofBot, establecimiento de alimentos del complejo escolar y laboral. La propuesta integra el análisis, diseño y planificación realizados en las actividades 9, 11 y 12, con el propósito de centralizar las solicitudes y facilitar su seguimiento mediante herramientas de desarrollo de software y trabajo colaborativo.

## Descripción de la problemática

Actualmente, los pedidos se gestionan mediante un grupo de WhatsApp y los cobros se registran manualmente. Esto dificulta la organización de las solicitudes, la confirmación de su recepción y el seguimiento de su preparación y entrega. También puede ocasionar errores en los cobros, demoras e incertidumbre entre los clientes.

## Objetivo del proyecto

Desarrollar una aplicación que permita consultar el menú del día, realizar pedidos, calcular su costo total y conocer su estado hasta la entrega. Asimismo, proporcionar al personal del RoofBot una herramienta para recibir, organizar y actualizar las solicitudes, reduciendo errores y mejorando la atención.

## Identificación de usuarios y necesidades

| Usuario | Necesidades |
| --- | --- |
| Estudiantes y trabajadores del complejo | Consultar productos y precios, realizar pedidos fácilmente, conocer el tiempo de espera y recibir avisos cuando estén listos. |
| Personal del RoofBot | Centralizar pedidos, actualizar el menú, asignar tiempos de espera, gestionar estados y consultar registros de pedidos. |

## Requerimientos funcionales

| ID | Requerimiento | Descripción |
| --- | --- | --- |
| RF-01 | Registro de clientes | Ingresar mediante el nombre y asociar las órdenes a un identificador de sesión. |
| RF-02 | Consulta del menú | Mostrar productos disponibles, descripción y precio unitario. |
| RF-03 | Creación y cálculo de la orden | Seleccionar productos, calcular el total y mostrar un resumen. |
| RF-04 | Confirmación o cancelación | Confirmar o cancelar la orden antes de enviarla al personal. |
| RF-05 | Tiempo y seguimiento | Asignar tiempo estimado y actualizar los estados recibido, en preparación y listo para recoger. |
| RF-06 | Notificación | Mostrar una alerta visual o sonora cuando el pedido esté listo. |
| RF-07 | Gestión del menú | Permitir al personal agregar, editar, desactivar o eliminar productos. |
| RF-08 | Autenticación administrativa | Permitir el acceso del personal mediante credenciales. |
| RF-09 | Historial de pedidos | Almacenar y consultar pedidos confirmados y sus montos. |

Los requerimientos RF-01 a RF-07 provienen de la Actividad 11. RF-08 y RF-09 se explicitan en el diseño de la Actividad 12.

## Requerimientos no funcionales

| ID | Requerimiento | Criterio propuesto |
| --- | --- | --- |
| RNF-01 | Rendimiento | Calcular y registrar pedidos en menos de 2 segundos bajo condiciones normales de conexión. |
| RNF-02 | Usabilidad | Completar un pedido en un máximo de cuatro pasos. |
| RNF-03 | Disponibilidad | Mantener una disponibilidad objetivo del 99 % durante el horario de servicio. |
| RNF-04 | Compatibilidad | Adaptarse a dispositivos Android, iOS y navegadores modernos. |
| RNF-05 | Seguridad e integridad | Restringir la administración al personal autorizado e impedir cambios de precios o estados por clientes. |
| RNF-06 | Mantenibilidad | Organizar y documentar el código de forma modular. |

Estos criterios son objetivos de diseño y requieren verificación mediante pruebas.

## Alcance y limitaciones

### Alcance propuesto

- Registro de clientes por nombre.
- Consulta del menú y cálculo automático del total.
- Confirmación, cancelación y seguimiento de pedidos.
- Asignación de tiempos y notificaciones.
- Panel administrativo para pedidos y menú.
- Historial de pedidos confirmados.

### Exclusiones

- Pagos electrónicos: el pago se realiza presencialmente al recoger el pedido.
- Entrega a domicilio o a salones.
- Gestión avanzada de inventario de materias primas.

### Limitaciones

El sistema requiere conexión a internet para las actualizaciones en tiempo real. El calendario académico, el equipo de tres integrantes y el uso previsto de recursos gratuitos limitan el tiempo de desarrollo y la capacidad de usuarios simultáneos.

## Descripción general de la solución

Se propone una aplicación web responsiva, accesible desde dispositivos móviles y computadoras sin instalación nativa, organizada en cinco módulos:

1. **Acceso y sesiones:** ingreso por nombre para clientes y autenticación administrativa.
2. **Catálogo y menú:** consulta de productos y administración de su disponibilidad.
3. **Orden y cálculo:** carrito, cálculo automático, confirmación y cancelación.
4. **Seguimiento:** cola de pedidos, tiempos estimados, estados y alertas.
5. **Historial y persistencia:** almacenamiento de pedidos, cliente, fecha, productos y monto total.

El cliente selecciona los productos, verifica el total y confirma su pedido. El personal recibe la solicitud, asigna un tiempo estimado y actualiza su estado hasta que esté lista para recoger. El pago se realiza en el mostrador.

## Organización de actividades y responsabilidades

La siguiente planificación corresponde a la Actividad 12; las fechas son estimadas y no representan evidencia de ejecución.

| Actividad | Responsable | Prioridad | Fecha prevista |
| --- | --- | --- | --- |
| Configuración del repositorio y estructura modular | Josué | Alta | 25–26/11/2026 |
| Diseño e implementación de base de datos | Josué | Alta | 27–28/11/2026 |
| Autenticación administrativa y CRUD del menú | Pablo | Alta | 29/11–01/12/2026 |
| Interfaz responsiva del cliente | Eduardo | Alta | 01–03/12/2026 |
| Cola de pedidos, tiempos, estados y alertas | Josué | Alta | 04–06/12/2026 |
| Historial de pedidos | Pablo | Media | 07–08/12/2026 |
| Pruebas funcionales, usabilidad y rendimiento | Eduardo | Media | 09–10/12/2026 |
| Documentación técnica | Pablo | Baja | 11/12/2026 |

## Tecnologías y herramientas

| Tecnología | Uso y estado |
| --- | --- |
| HTML | Utilizado en la estructura inicial de la interfaz del cliente. |
| CSS | Previsto; diseño visual y adaptación a pantallas pendientes en la interfaz del cliente. |
| JavaScript | Previsto; interactividad del cliente pendiente. |
| Java | Lógica del backend, según la propuesta inicial. |
| Base de datos | Persistencia de productos, pedidos y usuarios administrativos. Motor por confirmar. |
| Git | Control de versiones. |
| GitHub | Repositorio y colaboración mediante ramas, commits y Pull Requests. |
| Markdown | Documentación del proyecto. |

La selección definitiva de tecnologías debe contrastarse con el código desarrollado.

## Control de versiones y trabajo colaborativo

Repositorio: [PrototipoRoofBot](https://github.com/JosuePerez-S/PrototipoRoofBot).

El flujo de trabajo previsto consiste en realizar cambios desde ramas individuales, registrar aportaciones mediante commits propios y utilizar Pull Requests para integrar los cambios revisados a la rama principal `main`.

## Estado de implementación

Eduardo José Espadas Cauich desarrolló la estructura inicial de la interfaz del cliente mediante HTML, en el archivo `frontend/index.html`. La aportación se registró mediante un commit en la rama `feature/lalo` y se integró mediante Pull Request a `main`, según el avance reportado por el equipo.

| Módulo | Estado de implementación |
| --- | --- |
| Acceso y sesiones | Estructura HTML del campo de nombre y botón de ingreso; lógica de sesión pendiente. |
| Catálogo y menú | Menú estático con productos y precios de ejemplo. |
| Orden y cálculo | Estructura del carrito, total y botones de confirmación y cancelación; cálculo y acciones pendientes. |
| Seguimiento y alertas | Apartado visual de estado y tiempo estimado; actualización y alertas pendientes. |
| Panel administrativo | Avance por confirmar. |
| Historial y persistencia | Avance por confirmar. |

La interfaz actual es un prototipo estático. No incorpora CSS ni JavaScript, por lo que los botones no ejecutan acciones y no se procesan pedidos reales. La conexión con el backend y la base de datos queda pendiente de verificar.

## Pruebas del proyecto

Los siguientes casos constituyen un plan de pruebas. Los resultados deberán registrarse después de ejecutar el software.

| Prueba | Resultado esperado | Resultado obtenido |
| --- | --- | --- |
| Ingreso del cliente | Permite ingresar con un nombre válido. | Campo HTML disponible; ingreso funcional pendiente. |
| Consulta del menú | Muestra productos y precios disponibles. | Menú estático definido en HTML; prueba en navegador pendiente de documentar. |
| Cálculo del total | Suma correctamente los productos seleccionados. | Por verificar |
| Confirmación y cancelación | Registra únicamente las órdenes confirmadas. | Por verificar |
| Actualización de estados | Refleja los cambios realizados por el personal. | Por verificar |
| Notificación | Avisa cuando la orden está lista. | Por verificar |
| Acceso administrativo | Restringe el acceso a usuarios autorizados. | Por verificar |
| Historial | Permite consultar pedidos almacenados. | Por verificar |
| Compatibilidad y rendimiento | Cumple los criterios RNF-01 a RNF-04 aplicables. | Por verificar |

## Conclusión

PrototipoRoofBot plantea una solución a las dificultades de organización, seguimiento y cobro de los pedidos del establecimiento. Las etapas de análisis y diseño permitieron identificar las necesidades de los usuarios, definir los requerimientos y distribuir las responsabilidades del equipo. El desarrollo del proyecto busca aplicar los conocimientos adquiridos durante el cuatrimestre sobre programación, diseño de software y control de versiones. Como primer avance se desarrolló la estructura HTML de la interfaz del cliente y se aplicó el flujo de trabajo con ramas y commits. Quedan pendientes la interactividad, el diseño visual y la verificación de los demás módulos y de las pruebas funcionales.
