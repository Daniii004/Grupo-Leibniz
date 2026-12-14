# Manual de usuario de TurbineH Finanzas

Versión 1, 14 de diciembre de 2026

En TurbineH Finanzas se llevan los clientes, las suscripciones, las facturas y los cobros de TurbineH. No hace falta leer este manual entero: busca tu tarea en la tabla y ve a ese apartado.

Las capturas son del prototipo y sus datos son inventados.

## Busca tu tarea

| Quiero… | Apartado | Quién puede |
|---|---|---|
| Entrar o cambiar la contraseña | [1. Entrar y orientarte](#1-entrar-y-orientarte) | Todos |
| Ver qué tengo pendiente o buscar algo | [2. Empezar el día](#2-empezar-el-día) | Todos |
| Dar de alta un cliente o repartir clientes | [3. Clientes](#3-clientes) | Administrador |
| Crear, pausar o dar de baja una suscripción | [4. Suscripciones](#4-suscripciones) | Todos |
| Emitir o corregir una factura | [5. Facturas](#5-facturas) | Todos |
| Responder a una solicitud | [6. Aprobar o rechazar](#6-aprobar-o-rechazar) | Administrador |
| Conciliar un cobro o parar los avisos | [7. Cobros e impagos](#7-cobros-e-impagos) | Todos |
| Cerrar el mes o sacar un informe | [8. Cierre de mes e informes](#8-cierre-de-mes-e-informes) | Administrador |
| Gestionar usuarios y ajustes | [9. Administrar la aplicación](#9-administrar-la-aplicación) | Administrador |
| Saber qué significa un estado | [10. Qué significa cada estado](#10-qué-significa-cada-estado) | Todos |
| Resolver un problema | [11. Si algo no sale como esperabas](#11-si-algo-no-sale-como-esperabas) | Todos |

Un superadministrador puede hacer todo lo que hace un administrador.

## 1. Entrar y orientarte

### Entrar

1. Escribe tu correo de empresa, que termina en @turbine, y tu contraseña.
2. Pulsa «Entrar».

**Si no tienes cuenta,** pídesela a un administrador. Te llegará una invitación por correo que dura 48 horas.

**Si has olvidado la contraseña,** pulsa «He olvidado mi contraseña». Te llegará un enlace que dura 30 minutos. La contraseña nueva necesita al menos 12 caracteres, un número, mayúsculas y minúsculas.

**Si dejas de usar la aplicación,** la sesión se cierra a los 30 minutos. Un minuto antes te pregunta si sigues ahí: pulsa «Seguir trabajando». Si se cierra, tu borrador queda guardado.

### Orientarte

- El menú de la izquierda solo muestra lo que tu rol puede usar. En el móvil se abre con el botón «Menú».
- «Ayuda», al final del menú, explica la pantalla que tienes abierta.
- Después de casi cualquier cambio aparece un mensaje con el botón «Deshacer».
- Si un botón no se puede usar, la pantalla dice por qué.

### Qué puede hacer cada rol

| Rol | Qué clientes ve | Qué puede hacer |
|---|---|---|
| Usuario / Lector | Los que tiene asignados | Llevar sus suscripciones, facturas, cobros e incidencias |
| Administrador | Todos | Además, dar de alta y repartir clientes, aprobar solicitudes, cerrar periodos, sacar informes y gestionar usuarios |
| Superadministrador | Todos | Además, aprobar los descuentos más altos, cambiar tarifas y parámetros, y consultar la auditoría |

## 2. Empezar el día

«Mi día» es la primera pantalla. Reúne tus tareas pendientes, ordenadas por urgencia. Cada una tiene un botón que te lleva al sitio donde se resuelve.

![Pantalla Mi día con cinco tareas pendientes y los próximos días](https://raw.githubusercontent.com/Daniii004/Grupo-Leibniz/main/Entrega%203/Prototipo%20de%20interfaz/capturas/P03_inicio.png)

*«Mi día»: las tareas a la izquierda y lo que viene a la derecha.*

- **Buscar** encuentra clientes y facturas por nombre, NIF, contacto o número. Si repites una búsqueda, guárdala con «Guardar esta búsqueda».
- **Avisos** recoge lo que ha pasado en tus clientes y facturas. Pulsa «Atendido» cuando el asunto esté resuelto. En «Cómo recibirlos» eliges qué te llega por correo al momento y qué en el resumen de las 8:00.

## 3. Clientes

### Dar de alta un cliente

Solo administradores.

1. En «Clientes», pulsa «Nuevo cliente».
2. Rellena los datos comerciales y fiscales. Todo es obligatorio salvo lo que dice «opcional».
3. Elige quién lo lleva o deja «Decidir más tarde».
4. Pulsa «Crear el cliente».
5. Pulsa «Añadir un contacto de facturación». Es la persona que recibirá las facturas.
6. Si ya hay acuerdo, pulsa «Crear la suscripción» y sigue en el [apartado 4](#4-suscripciones).

**Si el NIF ya existe,** la aplicación no crea la ficha y te dice de qué cliente es. Si es la misma empresa, usa la ficha que ya hay. Si tiene dos fichas, únelas con «Unir duplicados».

Para cargar muchos clientes de una vez, usa «Importar desde CSV». No se guarda nada hasta el último paso.

### Cambiar los datos o los contactos

Abre la ficha desde «Clientes». Los datos se cambian con «Editar los datos» y las personas, en la pestaña «Contactos». Las facturas ya emitidas no cambian.

Solo un administrador puede desactivar un contacto o cambiar el estado del cliente.

### Repartir clientes o cubrir unas vacaciones

Solo administradores.

1. En «Clientes», abre la pestaña «Reparto de cartera».
2. Elige qué quieres hacer:
   - «Asignar»: da acceso a quien todavía no lo tiene.
   - «Traspasar»: cambia de responsable para siempre.
   - «Ceder por un tiempo»: cubre unas vacaciones o una baja. Al terminar, el cliente vuelve solo a su responsable.
3. Marca los clientes y elige a quién. Si es una cesión, pon también las fechas.
4. Pulsa «Revisar el cambio» y confirma.

## 4. Suscripciones

Una suscripción es el acuerdo mensual con un cliente. Sus facturas se generan solas el día 1 de cada mes.

### Crear una suscripción

1. En «Suscripciones», pulsa «Nueva suscripción».
2. Elige el cliente y el plan según lo que factura al año. La cuota se propone sola.
3. Pon la fecha de inicio, el plazo de pago y, si la hay, la condición especial.
4. Lee «Lo que va a pasar». Ahí ves cuánto se cobrará en la primera factura y en la siguiente.
5. Pulsa «Crear la suscripción».

![Formulario de nueva suscripción con el resumen de lo que va a pasar](https://raw.githubusercontent.com/Daniii004/Grupo-Leibniz/main/Entrega%203/Prototipo%20de%20interfaz/capturas/P14_suscripcion-alta_admin.png)

*«Nueva suscripción»: el recuadro de la derecha cambia mientras escribes.*

Si empieza a mitad de mes, el primer mes solo se cobra la parte que toca. Si empieza más adelante, queda «Pendiente de activación» hasta ese día. Si el cliente ya está activo, la suscripción nace activa.

### Pausarla, reanudarla o darla de baja

Elige la suscripción en la lista. Solo verás los botones que se pueden usar en su estado.

| Botón | Qué ocurre |
|---|---|
| Pausar | No se generan mensualidades. Las facturas pendientes se siguen reclamando |
| Reanudar | Vuelve a estar activa hoy. Una pausa no termina sola: hay que confirmarlo |
| Alargar la pausa | Cambia la fecha prevista para reanudarla |
| Activar ahora | Empieza hoy, sin esperar a la fecha prevista |
| Modificar | Cambia el plazo de pago o el responsable. La cuota no se cambia aquí |
| Dar de baja | No habrá más mensualidades. Las facturas pendientes se siguen reclamando |

### Revisar la cuota cada año

1. En «Suscripciones», abre la pestaña «Revisión anual».
2. Elige un cliente y escribe su facturación anual, la fecha del dato y de dónde sale.
3. Pulsa «Guardar el dato».

Si el cliente cambia de rango, la cuota nueva queda pendiente de aprobación.

## 5. Facturas

### Emitir una factura

1. En «Facturación», pulsa «Nueva factura».
2. Elige el cliente y el vencimiento, y rellena las líneas. «Añadir línea» trae un concepto del catálogo con su precio y su IVA.
3. Mira «Comprobaciones». Avisa si falta algún dato o si hará falta aprobación.
4. Pulsa «Ver la factura antes de emitir» y revísala.
5. Pulsa «Emitir la factura» y confirma.

La factura recibe su número, se guarda en PDF y se envía al contacto de facturación.

**Una factura emitida no se puede editar, borrar ni deshacer.** Si todavía tienes dudas, pulsa «Guardar el borrador»: no gasta número.

![Vista previa de una factura antes de emitirla](https://raw.githubusercontent.com/Daniii004/Grupo-Leibniz/main/Entrega%203/Prototipo%20de%20interfaz/capturas/P20_factura-previa.png)

*Vista previa: así la recibirá el cliente.*

### Cuándo hace falta aprobación

| Caso | Quién aprueba |
|---|---|
| Descuento de hasta el 15 % | Administrador |
| Descuento de más del 15 % | Superadministrador |
| Vencimiento distinto del habitual | Administrador |
| Rectificativa que cambia más de 500 € | Administrador |
| Cuota nueva tras la revisión anual | Administrador |
| Deuda incobrable | Administrador |

Si es por el descuento o el vencimiento, en la vista previa verás «Enviar a aprobación» en lugar de «Emitir la factura»:

1. Púlsalo y explica el motivo.
2. Sigue la respuesta en «Mis solicitudes». Si eres administrador, ese apartado se llama «Aprobaciones».
3. Si la aprueban, abre la solicitud y pulsa «Emitir la factura». Si la rechazan, pulsa «Corregir el borrador».

En los demás casos, la solicitud se envía sola cuando confirmas el cambio.

### Corregir una factura ya emitida

1. Abre la factura y pulsa «Rectificar».
2. Cambia la cantidad o el precio y escribe el motivo.
3. Comprueba la diferencia en «Resultado» y pulsa «Emitir la rectificativa».

La factura original no se borra: queda como «Rectificada» y enlazada con la nueva. Si su mes está cerrado, no se puede rectificar.

### Convertir un presupuesto en factura

1. En «Facturación», abre la pestaña «Presupuestos» y elige uno.
2. Cuando el cliente lo acepte, pulsa «El cliente ha aceptado» y adjunta la prueba. Vale un correo, un PDF o una orden de pedido.
3. Pulsa «Convertir en factura». Se crea un borrador con los mismos datos.

## 6. Aprobar o rechazar

Solo administradores.

1. En «Aprobaciones», elige una solicitud pendiente.
2. Lee por qué necesita aprobación y la explicación de quien la pide.
3. Pulsa «Aprobar» o «Rechazar». Para rechazarla hay que escribir el motivo: di qué tendría que cambiar.

Nadie puede aprobar su propia solicitud. Si no te corresponde decidir, usa «Pasar a otra persona».

## 7. Cobros e impagos

### Conciliar un cobro

Conciliar es unir un ingreso con la factura que paga. Los que coinciden en importe y referencia se concilian solos. En «Cobros» solo quedan los dudosos.

1. En «Cobros», elige un ingreso.
2. Comprueba la factura marcada como «Más probable». Si no es esa, elige otra.
3. Pulsa «Conciliar».

![Pantalla de conciliar cobros con la factura más probable ya elegida](https://raw.githubusercontent.com/Daniii004/Grupo-Leibniz/main/Entrega%203/Prototipo%20de%20interfaz/capturas/P27_cobros.png)

*«Conciliar cobros»: debajo de cada factura se explica en qué coincide.*

- **Si el importe no coincide,** verás cuánto sobra o falta. Si confirmas, la factura queda «Parcialmente conciliada».
- **Si no corresponde a ninguna factura,** pulsa «No es de ninguna» y abre una incidencia.
- **Si te has equivocado,** abre la factura y pulsa «Anular este cobro». El ingreso vuelve a «Por conciliar».

### Qué avisos recibe el cliente

Los avisos salen solos hasta que se cobra la factura o alguien los para. En una mensualidad normal:

| Cuándo | Qué recibe |
|---|---|
| Día 1 | La factura |
| Día 3 | Un recordatorio |
| Día 5 | El aviso de vencimiento, si no ha pagado |
| Después, cada 3 días laborables | Un aviso de impago |

Si un aviso cae en fin de semana o festivo, sale el siguiente día laborable. En «Cobros», la pestaña «Seguimiento de impagos» enseña los que han salido y los que vienen.

![Calendario de avisos de cada cliente durante el mes](https://raw.githubusercontent.com/Daniii004/Grupo-Leibniz/main/Entrega%203/Prototipo%20de%20interfaz/capturas/P28_seguimiento.png)

*«Seguimiento de impagos»: los círculos discontinuos son avisos previstos.*

### Parar los avisos

1. En «Seguimiento de impagos», pulsa «Parar» junto al cliente.
2. Elige «En disputa» si el cliente reclama algo, o «Seguimiento en pausa» si habéis acordado esperar.
3. Escribe el motivo y la fecha en que quieres revisarlo.
4. Pulsa «Dejar de enviar avisos».

La factura sigue pendiente de cobro. Para volver a avisar al cliente, pulsa «Reanudar».

### Si un correo no ha llegado

En «Seguimiento de impagos», los envíos que fallan salen como «Fallido». Pulsa «Enviar a otra persona» y elige otro contacto: es la misma factura, no se crea otra. Después, corrige el correo en la ficha del cliente.

### Dar una deuda por incobrable

La factura tiene que estar vencida o en disputa. Ábrela, pulsa «Pedir que se declare incobrable» y explica qué se ha intentado. Decide otra persona y, mientras tanto, la factura sigue igual.

### Registrar un problema

1. En «Incidencias», pulsa «Nueva incidencia».
2. Explica qué ocurre y elige el cliente, la prioridad y el responsable.
3. Marca «Afecta al cobro» si quieres parar los recordatorios hasta que se cierre.
4. Añade comentarios según avance. Escribe @ y un nombre para avisar a alguien.
5. Cuando esté resuelto, pulsa «Cerrar la incidencia» y explica cómo.

## 8. Cierre de mes e informes

Solo administradores.

### Cerrar un periodo

1. En «Facturación», abre la pestaña «Periodos» y elige un mes o un trimestre que ya haya terminado.
2. Lee los avisos sobre cobros sin conciliar y facturas en disputa.
3. Pulsa «Cerrar el periodo» y confirma.

Desde ese momento nadie puede editar ni rectificar sus facturas. Para reabrirlo hacen falta un motivo y un permiso que tienen los superadministradores y las personas a quienes se lo hayan dado.

### Sacar un informe

1. En «Dirección», abre la pestaña «Informes».
2. Elige el informe, el periodo y el formato.
3. Pulsa «Generar» y descárgalo en «Informes generados».

Si lo necesitas a menudo, «Programar un envío» lo manda cada semana, mes o trimestre. Para ver las cifras del momento, abre «Panel financiero».

## 9. Administrar la aplicación

| Qué necesitas | Dónde | Quién puede |
|---|---|---|
| Invitar a alguien, cambiar sus permisos o desactivar su cuenta | Administración, «Usuarios» | Administrador |
| Cambiar los datos fiscales de TurbineH | Administración, «Datos de TurbineH» | Administrador |
| Cambiar el texto de los correos | Administración, «Plantillas» | Administrador |
| Comprobar los procesos automáticos y la copia de seguridad | Administración, «Estado del sistema» | Administrador |
| Dar acceso a otro programa | Administración, «API de deudas» | Administrador |
| Cambiar plazos, límites y automatismos | Administración, «Parámetros globales» | Superadministrador |
| Ver quién ha cambiado qué | Administración, «Auditoría» | Superadministrador |
| Cambiar las cuotas de cada rango | Suscripciones, «Tarifas por rangos» | Superadministrador |

**Antes de desactivar una cuenta,** elige quién se queda con sus clientes. La persona pierde el acceso al momento y todo lo que hizo se conserva a su nombre.

## 10. Qué significa cada estado

### Facturas

| Estado | Qué significa |
|---|---|
| Borrador | No tiene número. Se puede editar o eliminar |
| Pendiente de aprobación | Espera la respuesta de otra persona |
| Aprobada | Ya se puede emitir |
| Enviada | Está emitida y todavía no ha vencido |
| Vencida | Ha pasado la fecha de pago y falta dinero por cobrar |
| En disputa | El cliente reclama algo. No se le envían avisos |
| Parcialmente conciliada | Ha llegado un cobro, pero no por el importe exacto |
| Pagada | Está cobrada por completo |
| Rectificada | Se corrigió con otra factura |
| Incobrable | Se ha dado por perdida. No se envían más avisos |

### Clientes y suscripciones

| Estado | Qué significa |
|---|---|
| Pendiente de activación | La suscripción todavía no ha empezado |
| Activo | Se generan las mensualidades y los recordatorios |
| Pausado | No se generan mensualidades. Lo pendiente se sigue reclamando |
| Baja solicitada | No habrá más mensualidades. Sigue así hasta que pague lo pendiente |
| Baja | La relación ha terminado. El historial se conserva |
| Bloqueado (solo clientes) | No se le puede facturar ni enviar nada |

## 11. Si algo no sale como esperabas

| Qué ocurre | Qué puedes hacer |
|---|---|
| No encuentras un cliente | Puede que no lo tengas asignado. Pídeselo a un administrador |
| «No tienes permiso para abrir…» | Esa pantalla es de otro rol. El mensaje dice con quién hablar |
| No puedes emitir una factura | Completa el domicilio fiscal del cliente o el importe |
| No puedes rectificar una factura | Su periodo está cerrado. Pide que lo reabran |
| No funciona el enlace de la contraseña | Ha caducado o ya se usó. Pide uno nuevo |
| Falta la factura mensual de un cliente | Un administrador puede ver el motivo en «Estado del sistema», corregirlo y pulsar «Reintentar la que falta» |
| Has cambiado algo por error | Pulsa «Deshacer» en el mensaje que aparece. Si la factura ya está emitida, rectifícala |

**¿Sigues con dudas?** Pulsa «Ayuda» o escribe a administracion@turbine.
