# Patrones de diseño aplicados al sistema de facturación y cobros de Turbine

Este documento justifica los patrones de diseño que usa el diseño de la Entrega 2 y explica cómo se aplican. Los patrones se toman de las sesiones 3.1 (creacionales), 3.2 (estructurales) y 3.3 (de comportamiento) de la asignatura.

Se han seleccionado **cuatro patrones**, uno o más de cada familia, que ya están presentes en los diagramas de clases:

| # | Patrón | Familia | Clases implicadas | Diagrama |
|---|---|---|---|---|
| 1 | Singleton | Creacional | `ConfiguracionSistema` | Dominio (1/2) |
| 2 | Adapter | Estructural | `PasarelaPago`, `StripeSimulado`, `ProveedorMensajeria`, `CorreoSMTP`, `WhatsAppAPI` | Servicios (2/2) |
| 3 | Facade | Estructural | `APIDeudas`, `Planificador` y servicios `<<control>>` | Servicios (2/2) |
| 4 | Strategy | De comportamiento | `ServicioComunicaciones`, `ProveedorMensajeria`, `MensajeriaSimulada` | Servicios (2/2) |

Para cada patrón se indica el problema que resuelve en Turbine, cómo encajan sus papeles en nuestras clases y qué se completa en el diagrama (fragmento PlantUML) para que la estructura del patrón quede explícita.

Diagramas de referencia:

* [DiagramaClasesDominio.puml](../Entrega%202/Diagrama%20de%20clases/DiagramaClasesDominio.puml)
* [DiagramaClasesServicios.puml](../Entrega%202/Diagrama%20de%20clases/DiagramaClasesServicios.puml)

El diseño de la Entrega 2 ya cumple el número mínimo de patrones que pide esta entrega, así que no se incorporan patrones nuevos ni se rediseñan los diagramas de clases. Este documento se centra en justificar los patrones que ya están presentes y en explicar cómo se aplican. Los fragmentos PlantUML de cada apartado no cambian el diseño: solo hacen visibles elementos del patrón que el diagrama original no mostraba, como el atributo estático del Singleton o el Adaptee del Adapter.

---

## 1. Singleton: `ConfiguracionSistema`

### Problema en Turbine

Muchos servicios necesitan los parámetros globales del sistema:

* `ServicioFacturacion` usa el plazo de pago por defecto y los umbrales que obligan a pedir aprobación.
* `ServicioDeuda` usa el día de recordatorio previo, el día de vencimiento y la cadencia de avisos de impago.
* `ServicioAutenticacion` usa los minutos de inactividad que cierran una sesión.
* `ServicioUsuarios` usa el dominio de correo permitido.

Si cada servicio creara su propio objeto de configuración, ocurriría lo que describe la sesión 3.1: cada copia tendría sus propios valores y, cuando el superadministrador cambiara un parámetro (FR31.2), el resto de servicios seguiría trabajando con los valores antiguos. En facturación esto es grave: una factura podría calcularse con un plazo de pago que ya no está vigente.

### Por qué Singleton

* El sistema tiene **una sola configuración global** y debe ser la misma para todos los módulos.
* Se necesita un **punto de acceso global** desde servicios de todos los bloques.
* Es el caso de uso que las diapositivas citan como típico: "gestores de configuración global".

### Cómo se aplica

| Papel del patrón | Clase en Turbine |
|---|---|
| Singleton | `ConfiguracionSistema` |
| Clientes | `ServicioFacturacion`, `ServicioDeuda`, `ServicioAutenticacion`, `ServicioUsuarios`, `ServicioConfiguracion` |

La clase ya lleva el estereotipo `<<singleton>>`. Para que el diagrama muestre la estructura del patrón se añaden el atributo estático, el constructor privado y el método de acceso:

```plantuml
class ConfiguracionSistema <<singleton>> {
    - {static} instancia : ConfiguracionSistema
    - plazoPagoDefectoDias : int
    - cadenciaImpagoDias : int
    - umbralImporteAlto : Decimal
    ' ... resto de parámetros
    --
    - ConfiguracionSistema()
    + {static} getInstancia() : ConfiguracionSistema
    + validar() : List<String>
}
```

Funcionamiento:

1. Ningún servicio hace `new ConfiguracionSistema()`, porque el constructor es privado.
2. Todos obtienen la configuración con `ConfiguracionSistema.getInstancia()`.
3. Cuando `ServicioConfiguracion.modificarParametros(...)` valida y guarda un cambio, todos los servicios ven el valor nuevo en su siguiente acceso, porque comparten la misma instancia.
4. Las facturas ya emitidas no se ven afectadas, porque guardan sus propios datos (plazo, importes) en el momento de la emisión (FR31.2).

### Ventajas e inconvenientes en nuestro caso

* **Ventaja:** se evitan configuraciones inconsistentes entre módulos y hay un único sitio donde validar y auditar los cambios.
* **Inconveniente:** dificulta las pruebas unitarias, como señalan las diapositivas. Para mitigarlo, los servicios pueden recibir la instancia en el constructor en lugar de llamar a `getInstancia()` en cada método, de modo que en las pruebas se les puede pasar una configuración de prueba.

---

## 2. Adapter: pasarelas de pago y proveedores de mensajería

### Problema en Turbine

El sistema depende de servicios externos con interfaces que no controlamos:

* **Cobros:** Stripe (simulado en el proyecto) informa de los pagos con sus propios eventos y formatos.
* **Mensajería:** el envío de facturas y avisos se hace por correo SMTP o por la API de WhatsApp, cada uno con su librería y sus métodos.

Si `ServicioConciliacion` o `ServicioComunicaciones` llamaran directamente a esas librerías, quedarían acoplados a ellas: cambiar de proveedor, o añadir uno (por ejemplo Revolut como pasarela), obligaría a modificar los servicios. Esto incumple el principio abierto/cerrado y el requisito de mantenibilidad RNF-11.

### Por qué Adapter

* Hay que hacer que **clases con interfaces incompatibles** (las librerías externas) trabajen con la interfaz que esperan nuestros servicios.
* Es la situación que las diapositivas describen: "conectar librerías de terceros con tu propio sistema".
* El código externo se reutiliza **sin modificarlo**.

### Cómo se aplica

**Pasarelas de pago:**

| Papel del patrón | Clase en Turbine |
|---|---|
| Client | `ServicioConciliacion` |
| Target | `PasarelaPago` (`obtenerEventos(desde) : List<Cobro>`) |
| Adapter | `StripeSimulado` |
| Adaptee | `ClienteStripe` (API externa; devuelve eventos en el formato de Stripe) |

**Proveedores de mensajería:**

| Papel del patrón | Clase en Turbine |
|---|---|
| Client | `ServicioComunicaciones`, `ServicioNotificaciones` |
| Target | `ProveedorMensajeria` (`enviar(e : Envio) : boolean`) |
| Adapter | `CorreoSMTP`, `WhatsAppAPI` |
| Adaptee | `LibreriaSMTP`, `ClienteWhatsAppCloud` (librerías externas) |

En el diagrama de servicios ya están el Target y los Adapter. Para que se vea el patrón completo se añade el Adaptee, que es la clase externa con la interfaz incompatible:

```plantuml
interface PasarelaPago {
    + obtenerEventos(desde : DateTime) : List<Cobro>
}
class StripeSimulado <<boundary>> {
    - cliente : ClienteStripe
    + obtenerEventos(desde : DateTime) : List<Cobro>
}
class ClienteStripe <<external>> {
    + listEvents(createdGte : long) : List<StripeEvent>
}
PasarelaPago <|.. StripeSimulado
StripeSimulado --> ClienteStripe : adapta >

interface ProveedorMensajeria {
    + enviar(e : Envio) : boolean
}
class CorreoSMTP <<boundary>> {
    - smtp : LibreriaSMTP
    + enviar(e : Envio) : boolean
}
class LibreriaSMTP <<external>> {
    + sendMail(from : String, to : String, subject : String, body : String) : void
}
ProveedorMensajeria <|.. CorreoSMTP
CorreoSMTP --> LibreriaSMTP : adapta >
```

Funcionamiento con la pasarela de pago:

1. El `Planificador` lanza la conciliación y `ServicioConciliacion` llama a `pasarela.obtenerEventos(desde)`.
2. `StripeSimulado` traduce la llamada a `ClienteStripe.listEvents(...)`.
3. `StripeSimulado` convierte cada `StripeEvent` en un `Cobro` del dominio: rellena `idExterno`, importe, fecha valor y `origen = STRIPE`.
4. `ServicioConciliacion` recibe objetos `Cobro` y no sabe nada del formato de Stripe.

Para añadir una pasarela nueva basta con crear otro adaptador que implemente `PasarelaPago` (por ejemplo `RevolutAdapter`). No hay que tocar `ServicioConciliacion`.

### Ventajas e inconvenientes en nuestro caso

* **Ventaja:** los servicios no dependen de ninguna librería externa y se puede cambiar de proveedor sin modificarlos.
* **Inconveniente:** aparece una clase más por proveedor. Es un coste asumible porque el número de proveedores es pequeño.

---

## 3. Facade: `APIDeudas`, `Planificador` y la capa de servicios

### Problema en Turbine

Algunas operaciones necesitan coordinar varios subsistemas internos. Un caso claro es la consulta externa de deuda (FR33), que hace la API pública:

1. Validar la credencial de la llamada (`CredencialAPI`).
2. Calcular la deuda del cliente (`ServicioDeuda`).
3. Registrar la llamada en la auditoría (`ServicioAuditoria`).

Si el sistema externo tuviera que hablar con cada una de esas clases, conocería la estructura interna de Turbine y cualquier cambio interno rompería a los consumidores de la API.

### Por qué Facade

* Hay que ofrecer una **interfaz unificada y sencilla** sobre un subsistema complejo.
* Así se **reduce el acoplamiento** entre los clientes y las clases internas.
* Las diapositivas citan como usos típicos "frameworks, librerías y APIs" y "subsistemas de lógica de negocio", que son justo nuestros casos.

### Cómo se aplica

**`APIDeudas` como fachada de la API externa:**

| Papel del patrón | Clase en Turbine |
|---|---|
| Client | Sistema externo que consulta deudas |
| Facade | `APIDeudas` (`consultarDeuda(idCliente, clave) : EstadoDeuda`) |
| Subsistemas | `CredencialAPI`, `ServicioDeuda`, `ServicioAuditoria` |

```plantuml
class APIDeudas <<boundary>> {
    + consultarDeuda(idCliente : Long, clave : String) : EstadoDeuda
}
APIDeudas ..> CredencialAPI : 1. validar(clave)
APIDeudas ..> ServicioDeuda : 2. calcularDeuda(c)
APIDeudas ..> ServicioAuditoria : 3. registrar(...)
```

El cliente externo hace una sola llamada y recibe un `EstadoDeuda` (un DTO). No ve la validación de credenciales ni la auditoría, que ocurren dentro de la fachada.

**`Planificador` como fachada de los procesos automáticos.** El actor Temporizador de los casos de uso no conoce los servicios: llama a operaciones sencillas del `Planificador` (`ejecutarGeneracionMensual()`, `ejecutarRecordatorios()`, ...). Cada una delega en el servicio correspondiente y registra la `EjecucionProceso`.

**Los servicios `<<control>>` como fachadas del dominio.** Por ejemplo, `ServicioFacturacion.emitir(actor, f)` coordina `ServicioAutorizacion`, `Factura`, `SerieFacturacion`, `PeriodoAdministrativo`, `ServicioAprobaciones` y `ServicioComunicaciones`. La interfaz de usuario solo hace una llamada.

Como indica la diapositiva, la fachada no impide acceder a las clases internas, pero fomenta un único punto de entrada.

### Ventajas e inconvenientes en nuestro caso

* **Ventaja:** la API externa es estable aunque cambien las clases internas, y la lógica de seguridad y auditoría no se puede saltar.
* **Inconveniente:** la fachada puede crecer demasiado y volverse monolítica. Por eso `APIDeudas` se limita a la consulta de deuda y no expone el resto de operaciones.

---

## 4. Strategy: selección del canal de envío en `ServicioComunicaciones`

### Problema en Turbine

Una comunicación al cliente (envío de factura, recordatorio previo, aviso de vencimiento, aviso de impago) puede entregarse de varias formas:

* Por **correo electrónico** o por **WhatsApp**, según el canal preferido de la persona de contacto (`CanalComunicacion`).
* En **modo prueba** (FR25.4), donde el envío se simula y no se manda nada al cliente.

Sin un patrón, `ServicioComunicaciones` acabaría con condicionales en cada método:

```java
if (modoPrueba) { /* simular */ }
else if (canal == EMAIL) { /* SMTP */ }
else if (canal == WHATSAPP) { /* WhatsApp */ }
```

Cada canal nuevo obligaría a modificar el servicio.

### Por qué Strategy

* Hay una **familia de algoritmos intercambiables** (formas de entregar un mensaje) con la misma interfaz.
* La forma de envío **se elige en tiempo de ejecución**: depende del contacto y de si el modo prueba está activo.
* El patrón **elimina los condicionales**, como explica la sesión 3.3.

### Diferencia con el Adapter del punto 2

Las clases son en parte las mismas, pero cada patrón resuelve un problema distinto:

* **Adapter** resuelve la incompatibilidad entre cada librería externa y nuestra interfaz (`CorreoSMTP` adapta `LibreriaSMTP`).
* **Strategy** resuelve cómo `ServicioComunicaciones` elige y cambia entre esas implementaciones en tiempo de ejecución, sin conocerlas. La prueba es `MensajeriaSimulada`: no adapta ninguna librería externa y existe solo como estrategia alternativa para el modo prueba.

### Cómo se aplica

| Papel del patrón | Clase en Turbine |
|---|---|
| Context | `ServicioComunicaciones` |
| Strategy | `ProveedorMensajeria` |
| ConcreteStrategy | `CorreoSMTP`, `WhatsAppAPI`, `MensajeriaSimulada` |

Hoy el diagrama solo muestra una dependencia `<<use>>` hacia `ProveedorMensajeria`. Para que se vea la estructura de Strategy, el Context debe tener la estrategia como atributo intercambiable:

```plantuml
class ServicioComunicaciones <<control>> {
    - proveedor : ProveedorMensajeria
    --
    + setProveedor(p : ProveedorMensajeria) : void
    + enviarFactura(f : Factura) : Envio
    + enviarAviso(f : Factura, tipo : TipoPlantilla) : Envio
    + simularEnvio(actor : Usuario, f : Factura, tipo : TipoPlantilla) : Envio
}
interface ProveedorMensajeria {
    + enviar(e : Envio) : boolean
}
class CorreoSMTP <<boundary>>
class WhatsAppAPI <<boundary>>
class MensajeriaSimulada <<boundary>>

ServicioComunicaciones o-- ProveedorMensajeria : proveedor
ProveedorMensajeria <|.. CorreoSMTP
ProveedorMensajeria <|.. WhatsAppAPI
ProveedorMensajeria <|.. MensajeriaSimulada
```

Funcionamiento en el envío de un aviso de impago:

1. `ServicioDeuda.enviarAvisosImpago(fecha)` pide a `ServicioComunicaciones` que envíe el aviso de una factura vencida.
2. `ServicioComunicaciones` rellena la plantilla y crea el `Envio`.
3. Elige la estrategia:
   * Si el envío es una simulación (`simularEnvio`), usa `MensajeriaSimulada`.
   * Si no, usa `CorreoSMTP` o `WhatsAppAPI` según el canal del contacto.
4. Llama a `proveedor.enviar(envio)` sin saber qué implementación hay detrás.
5. Si el envío falla y hay contacto alternativo, `reintentar(...)` puede usar otra estrategia (por ejemplo, pasar de WhatsApp a correo).

Para añadir un canal nuevo (por ejemplo SMS) basta con crear otra clase que implemente `ProveedorMensajeria`.

### Ventajas e inconvenientes en nuestro caso

* **Ventajas:**
  * El modo prueba no duplica lógica: es la misma secuencia de envío con otra estrategia.
  * Se pueden añadir canales sin modificar `ServicioComunicaciones`.
* **Inconveniente:** el servicio tiene que saber qué estrategia elegir en cada caso. Esa decisión se concentra en un único punto: el canal del contacto o el modo prueba.

---

## Patrones considerados y no seleccionados

Se revisaron también los demás patrones de las sesiones. Estos son los que tenían algún candidato en el diseño y por qué no se han elegido:

| Patrón | Candidato en el diseño | Motivo para no seleccionarlo |
|---|---|---|
| Factory Method | `Suscripcion.generarFacturaMensual()`, `Factura.rectificar()` | Son métodos de creación simples. No hay una jerarquía de creadores que redefina el método de fábrica. |
| State | `EstadoFactura`, `EstadoSuscripcion` | Sería aplicable (las facturas son una máquina de estados), pero obligaría a crear una clase por cada uno de los 12 estados de la factura. Se mantiene el `enum` por simplicidad. Es el primer candidato si en el futuro las reglas por estado se complican. |
| Command | `AccionMasiva`, `SolicitudAprobacion` | Encapsulan operaciones, pero no hacen falta historial de deshacer ni colas de comandos genéricas. |
| Observer | Notificaciones internas | Los servicios llaman directamente a `ServicioNotificaciones`. Basta para el número de eventos actual. |
| Composite | `Rol heredaDe Rol` | La herencia de roles es una cadena lineal, no un árbol parte-todo. |
| Template Method | `DocumentoComercial` | Presupuesto y factura calculan los totales igual: no hay pasos que redefinir. |
| Proxy | `ServicioAutorizacion` | No sustituye al objeto protegido ni implementa su interfaz: los servicios lo consultan. |
