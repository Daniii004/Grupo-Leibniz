# Plan para pasar el prototipo a Penpot

Entregamos el **martes 15 de diciembre a las 8:00**. Pasar a mano las 38 pantallas con todos sus estados eran unas 114 horas y no caben. Este plan ocupa unas 8 horas por persona entre el domingo 13 por la mañana y el lunes 14 por la noche.

Este documento recoge el calendario, el reparto y las reglas comunes.

**Qué habrá en Penpot el lunes a las 21:00:**

- **18 pantallas dibujadas** con componentes de una librería común, más 13 estados o diálogos importantes. Cubren 42 de los 65 casos de uso, con al menos uno de cada bloque.
- **Las otras 20 pantallas como captura** del prototipo HTML, marcadas como captura. Así los 65 casos de uso están en el archivo.
- **Cuatro recorridos** que se pueden probar haciendo clic.

El diseño no cambia: está en [prototipo_turbineh.html](prototipo_turbineh.html) y se justifica en [justificacion_diseño.md](justificacion_diseño.md). En la carpeta [capturas](capturas/) hay 67 imágenes con las 38 pantallas y los estados que hay que dibujar. Se colocan de fondo en Penpot y se dibuja encima. Los iconos, en SVG, están en [iconos](iconos/).

## 1. Calendario

Las horas de trabajo se pueden mover. Los dos controles y el cierre, no.

| Cuándo | Qué | Quién |
|---|---|---|
| Sábado por la noche, 15 minutos | Crear el equipo y entrar todos | Todos |
| Domingo 10:00 a 10:20 | Llamada: confirmar el reparto y los nombres de los tableros | Todos |
| Domingo 10:20 a 12:50 | Librería | Javier y Óscar |
| Domingo 10:20 a 11:50 | Preparación (apartado 2). Después, crear los tableros con la captura de fondo | Los demás |
| **Domingo 12:50** | **Control 1.** Librería publicada y capturas subidas | Javier avisa por el grupo |
| Domingo 13:00 a 14:00 y 16:00 a 19:30 | Dibujar pantallas. Óscar empieza los enlaces al terminar las suyas | Todos |
| **Domingo 20:30** | **Control 2**, 30 minutos. Se decide si se recorta o se amplía | Todos |
| Lunes 16:00 a 17:00 | Margen para terminar lo que falte | Quien lo necesite |
| Lunes 17:00 a 18:00 | Revisión cruzada y correcciones | Todos |
| Lunes 18:00 a 19:30 | Terminar los enlaces | Óscar |
| Lunes 20:00 | Probar los cuatro recorridos de principio a fin | Óscar y Javier |
| **Lunes 21:00** | **Cierre.** Nadie edita más. Lo que no esté terminado se queda como captura | Todos |
| Lunes 21:00 a 21:30 | Exportar, abrir los archivos para comprobarlos y entregar | Daniel |

El martes por la mañana queda libre para imprevistos.

### Si vamos tarde

En el control 2, cada persona debería tener terminadas todas sus pantallas menos una. Si no, se recorta en este orden:

1. La prueba con personas de fuera.
2. Los estados y diálogos: se usa su captura.
3. P15, P12, P31 y P05: se quedan como captura.

Lo demás no se recorta, porque forma parte de los cuatro recorridos.

### Si vamos bien

Quien termine antes del control 2 dibuja pantallas de ampliación, solo en su versión normal. Con las diez, la cobertura dibujada sube de 42 a 55 casos de uso. Cada una que se termine sustituye a su captura.

| Persona | Ampliación, por orden |
|---|---|
| Óscar | P33 Usuarios |
| Javier | P29 Incidencias |
| Miguel | P23 Factura rectificativa, P25 Periodos |
| Víctor | P10 Unir clientes duplicados, P11 Importar clientes |
| Juan Manuel | P18 Presupuestos, P17 Catálogo de conceptos |
| Daniel | P35 Parámetros globales, P32 Informes |

## 2. Reparto

Cada persona mantiene los bloques que ya especificó en los casos de uso. Las horas son una estimación sin medir.

| Persona | Librería o preparación | Pantallas | Enlaces y entrega | Común | Total |
|---|---|---|---|---|---|
| Javier | 2,5 | 3 | | 2,5 | 8 |
| Óscar | 2,5 | 1,5 | 1,5 | 2,5 | 8 |
| Miguel | 1 | 4,5 | | 2,5 | 8 |
| Víctor | 1 | 4,5 | | 2,5 | 8 |
| Juan Manuel | 1,5 | 4 | | 2,5 | 8 |
| Daniel | 1 | 4 | 0,5 | 2,5 | 8 |

Lo común es la llamada (0,5), el control 2 (0,5), la revisión cruzada (1) y la prueba con una persona de fuera (0,5).

### Domingo por la mañana: librería y preparación

| Persona | Tarea |
|---|---|
| Javier | Colores, textos, botones, campos, selector, casilla, etiqueta de estado, aviso, diálogo y resumen de errores |
| Óscar | Iconos, menú lateral (uno por rol), cabecera, pestañas y elemento de lista. Después dibuja P21, cuya tabla copian los demás |
| Daniel | Crear el equipo y los dos archivos, y subir como tableros las pantallas que se quedan en captura |
| Miguel | Componente «Hoja de factura», que se usa en P20 y P22 |
| Víctor | Formulario con las diez preguntas del SUS y las cuatro tareas del apartado 5 |
| Juan Manuel | Portada: tabla de casos de uso, pantalla y si está dibujada o es captura. Corregir en nuestros documentos las erratas del apartado 5 de la justificación |

### Domingo por la tarde: pantallas

«Además» es lo que se dibuja aparte de la pantalla normal. De los diálogos basta con dibujar la ventana: Penpot la abre encima de la pantalla.

| Persona | Pantalla | Horas | Además | Casos de uso |
|---|---|---|---|---|
| **Javier** | P27 Conciliar cobros | 1,5 | | CU-501, 502 |
| | P28 Seguimiento de impagos | 1,5 | | CU-503, 504 |
| **Óscar** | P21 Facturas | 0,5 | | CU-403, 408 |
| | P01 Iniciar sesión | 0,5 | Aviso de sesión a punto de caducar | CU-102, 104, 105 |
| | P05 Avisos | 0,5 | | CU-603, 306 |
| **Miguel** | P19 Nueva factura | 1,5 | Descuento que exige aprobación | CU-402, 404 |
| | P20 Vista previa y emisión | 1 | Diálogo de emitir. El resultado, como captura | CU-407, 408 |
| | P22 Detalle de factura | 2 | Diálogo de disputa o pausa, que también usa P28 | CU-408, 502, 504, 505 |
| **Víctor** | P07 Clientes | 1 | Versión de administrador | CU-111, 703 |
| | P08 Nuevo cliente | 1 | Error por NIF repetido | CU-201 |
| | P09 Ficha de cliente, como administrador | 1,5 | Pestaña de contactos. Las otras tres, como captura | CU-202 a 206, 209 |
| | P12 Reparto de cartera | 1 | Diálogo de confirmar el traspaso | CU-106 a 109 |
| **Juan Manuel** | P13 Suscripciones, como administrador | 1,5 | Diálogo de dar de baja. Suscripción pendiente de activación, con su diálogo de activar | CU-301 a 305 |
| | P14 Nueva suscripción, como administrador | 1,5 | Cliente ya activo: la suscripción nace activa | CU-301, 404 |
| | P15 Revisión anual de tarifas | 1 | Dato introducido que cambia de rango | CU-307, 308, 309 |
| **Daniel** | P03 Mi día | 1 | Versión de administrador | CU-701, 109, 307 |
| | P24 Aprobaciones, como administrador | 1,5 | Diálogo de rechazar | CU-405, 406, 309, 505 |
| | P31 Panel financiero | 1,5 | Diálogo con el detalle de una cifra | CU-704, 705, 706 |

Solo como captura quedan P02, P04, P06, P16, P26, P30, P34, P36, P37 y P38, más las de ampliación que no dé tiempo a dibujar. La versión de móvil se enseña con tres capturas: P03, P22 y P27.

### Lunes: enlaces y revisión

Los cuatro recorridos que enlaza Óscar:

1. **Alta de cliente**, como administrador: P07 → P08 → error por NIF repetido → P09 (la ficha que ya existía) → P13 → P14.
2. **Factura puntual**: P21 → P19 → P20 → diálogo de emitir → factura emitida.
3. **Aprobación**, como administrador: P03 → P24 → diálogo de rechazar.
4. **Impago y cobro**: P01 → P03 → P27 → P28 → P22 → P27 → cobro conciliado.

Cuando funcionen, se enlaza el menú lateral, que da acceso al resto de pantallas y capturas.

En la revisión cruzada, cada persona comprueba las pantallas de otra con la lista del apartado 4: Juan Manuel revisa a Víctor, Miguel a Juan Manuel, Javier a Miguel, Óscar a Javier, Daniel a Óscar y Víctor a Daniel.

## 3. Cómo trabajamos en Penpot

Un equipo llamado «TurbineH» en [design.penpot.app](https://design.penpot.app) con dos archivos. El plan gratuito admite [hasta 8 miembros](https://penpot.app/pricing).

- **«TurbineH · Librería»**: se publica como librería compartida. Solo la modifican Javier y Óscar; los demás piden los cambios con un comentario.
- **«TurbineH · Prototipo»**: 00 Portada, 01 Pantallas y 02 Evaluación. Todas las pantallas y capturas van en la página 01, porque Penpot [no enlaza tableros de páginas distintas](https://community.penpot.app/t/navigate-to-board-on-another-page-prototyping/10076).

**Nombres de los tableros**, siempre con esta forma: `P22 · Factura`, `P22 · Diálogo disputa` y `P16 · Tarifas por rangos · Captura`.

**Valores para la librería**, los mismos que usa el prototipo:

| Elemento | Valor |
|---|---|
| Letra | Atkinson Hyperlegible, normal y negrita. Ya viene en Penpot |
| Tamaños | Título 32, apartado 21, texto 16, notas 15 |
| Texto | `#15181E` principal, `#4A5160` secundario |
| Azul: menú, enlaces y avanzar | `#1F35B5`, oscuro `#16268A`, claro `#E9ECFB` |
| Verde: confirmar | `#0A6B3D`, oscuro `#07502D`, claro `#DDF3E6` |
| Rojo: rechazar o anular | `#B0231B`, oscuro `#861812`, claro `#FBE4E1` |
| Ámbar: pendiente o atención | `#754A00`, claro `#FFEEC7` |
| Líneas y fondos | Línea `#D3D6DE`, borde de campo `#6F7787` de 2 px, fondo `#F4F4F6` |
| Medidas | Menú de 240 px, botones y campos de 44 px de alto, esquinas de 6 px |

## 4. Cuándo está terminada una pantalla

- [ ] Los colores, textos y componentes vienen de la librería.
- [ ] Se parece a su captura y no falta ningún dato ni botón.
- [ ] Está dibujado lo que pide la columna «Además».
- [ ] Cada campo tiene su etiqueta visible y cada error dice cómo arreglarlo.
- [ ] Ningún estado se distingue solo por el color: lleva siempre su nombre y su icono.
- [ ] Los botones miden al menos 24 × 24 px.
- [ ] Los estados se llaman igual que en `DiagramaClasesDominio.puml`, por ejemplo «Parcialmente conciliada».
- [ ] Se puede llegar a ella y salir de ella haciendo clic.

El contraste ya está medido en el prototipo. Solo hay que volver a comprobarlo si alguien combina los colores de otra forma.

## 5. Evaluación

La revisión cruzada del lunes sirve como evaluación heurística: cada persona anota en la página 02 los problemas que encuentre y el principio de Nielsen que incumplen.

Además, cada persona pide a alguien de fuera del grupo que haga estas tareas y conteste el SUS, unos 25 minutos, entre el domingo y el lunes a mediodía. Se usa el **prototipo HTML**, que ya funciona y permite escribir en los campos:

| Tarea | Rol | Objetivo que se comprueba |
|---|---|---|
| 1. Dar de alta un cliente y crear su suscripción | Administrador | Lo consigue con ayuda mínima (RNF-14). El alta del cliente, en menos de 1 minuto (RNF-01) |
| 2. Crear una factura puntual y emitirla | Usuario | Menos de 1 minuto (RNF-01) |
| 3. Encontrar la factura F-2026-0131 | Usuario | Unos pocos segundos (RNF-14) |
| 4. Conciliar el cobro de 713,90 € que ha llegado sin referencia | Usuario | Menos de 1 minuto (RN-03) |

Se cronometra cada tarea. Los objetivos salen de nuestros requisitos, que recogen lo que pidió el cliente.

Víctor calcula la puntuación media de 0 a 100. Con seis respuestas el resultado es orientativo y hay que decirlo así.

## 6. Qué se entrega

- Enlace al prototipo de Penpot, abierto antes en una ventana privada para comprobar que funciona sin iniciar sesión.
- PDF con las pantallas. El menú Archivo [exporta todos los tableros de una página](https://help.penpot.app/user-guide/export-import/exporting-layers/) en un solo PDF.
- Archivo `.penpot` exportado con sus librerías, como copia de seguridad.
- El prototipo HTML y la justificación del diseño.

Comprobad en el enunciado si piden otro formato.

## Anexo. Estados que piden los casos de uso

Es la lista completa de cada pantalla. No se dibujan todos: en Penpot entran los del apartado 2.

| Pantalla | Estados |
|---|---|
| P01 Iniciar sesión | Datos incorrectos; sesión caducada; aviso de que la sesión va a caducar |
| P02 Restablecer contraseña | Mensaje genérico de envío; enlace caducado; contraseña que no cumple las reglas |
| P03 Mi día | Error al cargar las tareas; día sin tareas |
| P04 Buscar | Sin resultados; criterio con formato incorrecto; guardar filtro |
| P05 Avisos | Bandeja vacía; preferencias guardadas |
| P06 Sin permiso | Ninguno |
| P07 Clientes | Sin clientes asignados; selección múltiple con resumen y confirmación |
| P08 Nuevo cliente | Faltan campos; NIF que ya existe; cliente extranjero sin provincia |
| P09 Ficha de cliente | Una por pestaña; edición con conflicto; aviso de único contacto de facturación; consecuencias de cambiar el estado; historial sin resultados |
| P10 Unir clientes duplicados | Dos suscripciones activas; confirmación |
| P11 Importar clientes | Archivo no válido; filas con NIF repetido; informe final |
| P12 Reparto de cartera | Transferir con resumen; ceder con fechas no válidas; cliente sin responsable |
| P13 Suscripciones | Diálogos de modificar, pausar, reanudar, activar y dar de baja; suscripción pendiente de activación que se activa antes de la fecha prevista; baja con facturas pendientes; intento de cambiar la tarifa |
| P14 Nueva suscripción | Inicio a mitad de mes con prorrateo; fecha futura; fecha futura con el cliente ya activo; faltan datos fiscales; promoción |
| P15 Revisión anual de tarifas | Dato no disponible; el rango no cambia; propuesta pendiente; aprobación bloqueada por ser quien puso el dato |
| P16 Tarifas por rangos | Rangos que se solapan; versión anterior |
| P17 Catálogo de conceptos | Falta un dato obligatorio |
| P18 Presupuestos | Aceptado sin evidencia; rechazado; convertido en factura |
| P19 Nueva factura | Error en una línea; faltan datos fiscales; descuento que exige aprobación; borrador guardado |
| P20 Vista previa y emisión | Importe fuera de lo habitual; emisión bloqueada; factura emitida con su número |
| P21 Facturas | Lista vacía; filtro sin resultados |
| P22 Detalle de factura | Emitida, vencida, en disputa, parcialmente conciliada y pagada; diálogos de disputa, incobrable y anular conciliación |
| P23 Factura rectificativa | Supera el umbral y pasa a aprobación; periodo cerrado |
| P24 Aprobaciones | Bandeja vacía; solicitud propia bloqueada; descuento que solo aprueba el superadministrador; rechazo con motivo; reasignar |
| P25 Periodos | Confirmar cierre; reabrir con motivo; sin permiso para reabrir |
| P26 Importar facturas antiguas | Faltan datos; archivo dañado |
| P27 Conciliar cobros | Cobro sin referencia con facturas candidatas; importe distinto (parcialmente conciliada); evento duplicado descartado; diálogo de anular con motivo |
| P28 Seguimiento de impagos | Correo rebotado; aviso aplazado por festivo; seguimiento pausado con fecha de revisión; pausa vencida |
| P29 Incidencias | Nueva incidencia que afecta al cobro; cierre sin resolución; nota solo para administradores |
| P30 Plantillas de mensajes | Falta una variable obligatoria; simulación con calendario de envíos |
| P31 Panel financiero | Filtro sin datos; detalle de una métrica; configurar objetivos |
| P32 Informes | Periodo sin datos; destinatario sin permiso; paquete generado |
| P33 Usuarios | Correo fuera del dominio; cuenta ya existente; desactivar a alguien con clientes; único superadministrador |
| P34 Datos de TurbineH | Campo no válido; guardado |
| P35 Parámetros globales | Valor no válido; consecuencias antes de confirmar |
| P36 Estado del sistema | Proceso en curso; proceso completado con errores |
| P37 API de deudas | Credenciales no válidas (401); límite superado (429) |
| P38 Auditoría | Filtro sin resultados |

Información de Penpot consultada el 12 de diciembre de 2026.
