# Justificación del diseño de la interfaz

El prototipo ([prototipo_turbine.html](prototipo_turbine.html)) sigue **WCAG 2.2 nivel AA** como norma principal y los **siete principios de Nielsen y Norman** como criterio de interacción. Tiene 38 pantallas y en ellas aparecen los 65 casos de uso de la Entrega 1.

Es un prototipo visual: los datos son ficticios, no se guarda nada y no se envía ningún correo. Se abre con doble clic en el navegador. La barra negra de arriba no forma parte de la aplicación y sirve para:

- cambiar de rol;
- saltar a cualquier pantalla (P01 a P38) o abrir el mapa con todas;
- ver, en «Casos de uso y criterios», qué casos cubre la pantalla abierta y qué criterios aplica;
- simular el cierre de sesión por inactividad.

## 1. Por qué WCAG 2.2 AA

1. **Lo exige nuestro proyecto.** RNF-02 pide contraste adecuado, etiquetas de formulario, navegación por teclado y zoom. Son criterios de WCAG escritos con otras palabras.
2. **Se puede comprobar.** Cada criterio se cumple o no se cumple. Así la revisión entre seis personas no depende del gusto de cada una.
3. **Varios casos de uso ya son criterios de WCAG**, como muestra esta tabla.

| Caso de uso | Criterio de WCAG 2.2 | Cómo se ve en el prototipo |
|---|---|---|
| CU-105 Cerrar sesión por inactividad | 2.2.1 Tiempo ajustable | Avisa un minuto antes y deja seguir trabajando |
| CU-102 Restablecer contraseña | 3.3.8 Autenticación accesible | Se puede pegar y mostrar la contraseña; no hay captcha |
| CU-401 Presupuestos | 3.3.7 Entrada redundante | El presupuesto aceptado pasa a factura sin volver a escribirlo |
| CU-407 Validar y previsualizar | 3.3.4 Prevención de errores legales y financieros | La factura se revisa y se confirma antes de emitirla |

WCAG no dice cómo organizar una tarea para que sea rápida. Para eso usamos los principios de Nielsen y Norman, que responden a RNF-01 (tareas frecuentes en menos de un minuto) y RNF-14 (consistencia).

### Estándares de la Sesión 2.0 que no son la norma principal

| Estándar | Qué papel tiene |
|---|---|
| ISO 9241-210 | Describe un proceso con usuarios reales, no cómo debe ser una pantalla. Guía la fase de evaluación |
| REST, JSON y contratos de interfaz | Son para interfaces entre sistemas. Se aplican en P37, que documenta la API de deudas con entradas, salidas, precondiciones, postcondiciones y errores |
| Cuestionario SUS | Mide la usabilidad de algo ya diseñado. Se pasará con este prototipo HTML, que permite escribir en los campos |

## 2. Cómo se aplica

### Decisiones visuales

| Decisión | Motivo |
|---|---|
| **Verde** para confirmar, **rojo** para rechazar, anular o dar de baja, **azul** para avanzar | Es la regla de color de la sesión (verde = confirmar, rojo = cancelar) |
| Cada estado lleva icono y palabra, además del color | Criterio 1.4.1: quien no distingue los colores entiende lo mismo |
| Letra Atkinson Hyperlegible | Está pensada para baja visión y distingue bien 0 y O, o 1, l e I. Importa en un NIF o un número de factura |
| Foco del teclado con borde negro y halo amarillo | Se ve sobre blanco y sobre azul. Está inspirado en GOV.UK, uno de los ejemplos de la sesión |
| Fondo blanco, pocas cajas y un solo botón principal en la mayoría de pantallas | Principio de diseño estético y minimalista |
| «Mi día» como pantalla de inicio, en lugar de gráficos | El usuario entra a resolver tareas. Las cifras globales están en Dirección |

### Principios de Nielsen y Norman

| Principio | Ejemplo en el prototipo |
|---|---|
| Consistencia y estándares | «Pausar» tiene siempre el mismo icono y la misma palabra; el estado aparece junto al título |
| Visibilidad del estado | El calendario de P28 enseña qué avisos han salido, cuáles han fallado y cuáles vienen |
| Prevención de errores | P19 avisa de que un descuento del 25 % necesitará aprobación mientras se escribe, no al final |
| Eficiencia | P27 propone la factura más probable y explica por qué |
| Feedback inmediato | Cada acción muestra un mensaje y, si es reversible, ofrece «Deshacer» |
| Diseño estético y minimalista | El panel (P31) se limita a cuatro cifras, un gráfico y los clientes que más deben |
| Ayuda y documentación accesible | «Ayuda» explica la pantalla abierta. Un botón no disponible dice el motivo |

### Criterios de WCAG

| Criterio | Dónde se ve mejor |
|---|---|
| 1.1.1 Contenido no textual | P28 (símbolos con texto), P31 (gráfico con tabla) |
| 1.3.1 Información y relaciones | Tablas y formularios de todas las pantallas |
| 1.4.3 y 1.4.11 Contraste | Todas. El texto supera 4,5:1; los bordes de campo y las barras del gráfico, 3:1 |
| 1.4.10 Reajuste | P07 y P21: en el móvil cada fila pasa a ser una ficha |
| 2.1.1 Teclado | Todas. Las pestañas también se recorren con las flechas |
| 2.5.7 Movimientos de arrastre | P11, P12 y P27: nada obliga a arrastrar |
| 2.5.8 Tamaño del objetivo | Todas. Mínimo de 24 × 24 px |
| 3.3.1 y 3.3.3 Errores y sugerencias | P08: resumen con enlaces a cada campo y cómo corregirlo |
| 3.3.4 Prevención de errores legales y financieros | P13, P20, P23, P25 y P35: consecuencias antes de confirmar |
| 4.1.3 Mensajes de estado | P14, P19 y P23: el cálculo cambia mientras se escribe y se anuncia |

## 3. Cobertura de los casos de uso

De los 65 casos, 15 los ejecuta, del todo o en parte, el sistema, una tarea programada u otro programa (CU-104, 105, 109, 110, 112, 205, 306, 307, 403, 404, 408, 501, 503, 711 y 713). De ellos se ve el resultado, dentro de la pantalla a la que afectan.

| Bloque | Caso de uso → pantalla |
|---|---|
| 1. Usuarios y roles | 101 → P33 · 102 → P01, P02 · 103 → P33 · 104 → P01, P33 · 105 → P01 · 106, 107, 108 → P12 · 109 → P03, P12 · 110 → P06 · 111 → P07 · 112 → P06, P38 · 113 → P35 |
| 2. Clientes | 201 → P08 · 202 a 206 → P09 · 207 → P10 · 208 → P11 · 209 → P09 |
| 3. Suscripciones y tarifas | 301 → P14 · 302 a 305 → P13 · 306 → P05, P36 · 307 → P03, P15, P36 · 308 → P15 · 309 → P15, P24 · 310 → P16 · 311 → P17 |
| 4. Facturación | 401 → P18 · 402 → P19 · 403 → P21, P36 · 404 → P14, P19 · 405, 406 → P24 · 407 → P20 · 408 → P20, P21, P22 · 409 → P23 · 410 → P25 · 411 → P26 |
| 5. Cobros e impagos | 501 → P27 · 502 → P22, P27 · 503 → P28 · 504 → P22, P28 · 505 → P22, P24 |
| 6. Comunicaciones | 601 → P29 · 602 → P30 · 603 → P05 |
| 7. Dirección y sistema | 701 → P03 · 702 → P04 · 703 → P07 · 704, 705, 706 → P31 · 707, 708 → P32 · 709 → P34 · 710 → P35 · 711 → P37 · 712, 713 → P36 |

«Cubierto» significa que el caso tiene su pantalla y se puede recorrer el escenario principal o ver su resultado. No están dibujadas todas las extensiones: la lista completa de estados está en el anexo del [plan para Penpot](plan_penpot.md).

## 4. Qué cambia respecto al HTML anterior

| Antes | Ahora | Por qué |
|---|---|---|
| El Lector no podía rectificar ni pedir que se declare incobrable una deuda | Puede hacerlo; si hace falta, pasa a aprobación | CU-409 y CU-505 |
| El Lector no veía Suscripciones ni Aprobaciones | Gestiona las de sus clientes y ve cómo van sus solicitudes | CU-301 a 305 y CU-406 |
| Una factura pendiente de aprobación ya tenía número definitivo | Es «Borrador 318» hasta que se emite | FR18.2 |
| Plazo de pago de 30 días y avisos cada 7 | Recordatorio el día 3, vencimiento el día 5 y avisos cada 3 días laborables | Especificación de la Entrega 1 |
| La explicación de los roles ocupaba parte de la aplicación | Está en la barra del prototipo, separada del producto | El usuario final no la necesita |
| «TurbineH» | «Turbine» | Es el nombre que usan todos nuestros documentos |

## 5. Incoherencias encontradas en nuestra documentación

Conviene corregirlas antes de la entrega. El prototipo ya sigue la opción marcada.

| Qué ocurre | Qué usa el prototipo |
|---|---|
| CU-411 aparece como «CU-11» en `EspecificacionesCasos4.md` | CU-411 |
| `EspecificacionesCasos5.md` dice «Parcialmente pagada» y el diagrama de clases, «Parcialmente conciliada» | «Parcialmente conciliada» |
| Los casos de uso hablan de seguimiento pausado, que no es un estado de la factura en el diagrama de clases | La factura conserva su estado y se muestra un aviso de pausa |

## 6. Qué se ha comprobado y qué falta

Comprobado el 12 de diciembre de 2026 con Chrome:

- **Accesibilidad automática** con axe-core 4.10.3: ninguna incidencia de nivel A o AA en las 38 pantallas y el mapa, con los tres roles, a 1280 y 390 px de ancho.
- **Adaptación**: ninguna pantalla se desborda a lo ancho a 320, 400, 700, 900 y 1100 px. El calendario de P28 se desplaza dentro de su recuadro.
- **Recorridos**: emitir una factura, enviarla a aprobación y aprobarla, conciliar, rectificar, pausar una suscripción, dar de alta un cliente y restablecer la contraseña, entre otros.

Falta:

- **Probarlo con personas.** Una herramienta automática solo detecta parte de los problemas. Hay que recorrerlo con un lector de pantalla y hacer la evaluación heurística y el SUS descritos en el [plan](plan_penpot.md).
- **Medir los tiempos de RNF-01.** El objetivo de «menos de un minuto» todavía no está medido.
- **Lo que es simulado.** No funcionan de verdad el guardado automático, los archivos adjuntos, las descargas ni los filtros del panel. Los importes de enero a noviembre del gráfico son inventados.
