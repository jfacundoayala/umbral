# Auditoría de UMBRAL sobre Stellar · 3 de diciembre de 2026

Revisión completa del proyecto después de pasar al sistema nuevo de la red de pruebas. Cubre los dos contratos Soroban, la web, el servidor y la base de datos. También junta lo que conviene sumar del ecosistema Stellar antes de la red principal.

## Resumen

**Lo central funciona y está bien atado.**
- No encontramos ninguna forma de publicar una huella sin pagarla ni de cambiar su contenido después de firmarla.
- El reparto suma exacto: el redondeo va a UMBRAL y nunca se le cobra al visitante más que el precio.
- Cada camino que mueve fondos pide la firma correcta.
- El administrador no puede tocar el saldo de un artista sin pasar por un cambio de código anunciado con plazo.

**Antes de la red principal hay que resolver 4 cosas:**
1. La llave del administrador (A-1). El script ya la deja multifirma; falta elegir quiénes firman.
2. Los archivos que se pueden subir sin pagar (W-1). **Arreglado el 3/12.**
3. No borrar nunca un borrador ya pagado (W-2). **Arreglado el 3/12.**
4. La gestión del contrato de monedas (M-1). **Arreglado el 3/12.**

Ninguna de las cuatro pone en riesgo la demo actual, que es de prueba.

| Severidad | Contratos | Web y servidor | Total |
|---|---|---|---|
| Alta | 1 | 2 | 3 |
| Media | 2 | 3 | 5 |
| Baja | 4 | 5 | 9 |
| Informativa | 7 | 2 | 9 |

## Alcance

| Parte | Qué se revisó |
|---|---|
| Contrato principal | `contrato/contracts/umbral/src/lib.rs`, desplegado en [`CBKBVDVM…ORHC`](https://stellar.expert/explorer/testnet/contract/CBKBVDVMXACPUJ6RTAY5YUBAD34Y6GQOLVVEKN235HPRKAUXXSR4ORHC) |
| Contrato de monedas "Estuve ahí" | `contrato/contracts/sellos/src/lib.rs`, desplegado en [`CAV7E3EV…LOQH`](https://stellar.expert/explorer/testnet/contract/CAV7E3EVUUQ74JHFDRQOSUV57WRKJJC5QPSJ4IDGLM3TO57Q5WFILOQH) |
| Web | `app/` (React 19, Vite, TypeScript, Stellar Wallets Kit 2.8) |
| Servidor | `supabase/functions/publicar`, `retirar` y `favoritos` |
| Base de datos y archivos | `supabase/esquema.sql`, reglas de acceso y tareas programadas |
| Despliegue | `vercel.json`, `contrato/mainnet.sh`, flujos de GitHub |

Las auditorías anteriores del [28/11](2026-11-28-stellar-raven.md) se tomaron como punto de partida. Aquí se confirma qué quedó arreglado y no se repiten esos hallazgos.

## Método

- **Stellar Raven.** Se consultaron sus guías de seguridad Soroban, sus servicios de documentación y de investigación del ecosistema, y su directorio de proyectos financiados.
- **Skills de Stellar.** `smart-contracts` con su guía de seguridad, desarrollo y pruebas. `dapp`, `data`, `assets` y `standards` para la web y los pagos.
- **Documentación oficial de Stellar** por su servicio de búsqueda: comisiones, retención de eventos, proveedores de RPC, patrocinio de comisiones, passkeys y SEP-50.
- **Lectura completa del código**, línea por línea, de los dos contratos y del flujo firmar → pagar → publicar.
- **Lecturas en la red de pruebas**, sin enviar transacciones, para confirmar administrador, tesoro, precios, plazo de aviso, encuentros y monedas.
- **Pruebas:** tipos (`tsc`), 150 pruebas de la web, 27 recorridos en el navegador y `npm audit`.
- **Cada hallazgo** se confirmó leyendo el código. Lo que no se pudo confirmar dice "posible".

**Pruebas.** Después de los arreglos, las 121 pruebas de los contratos (103 del principal y 18 del de monedas) pasan en un contenedor Linux. El flujo de GitHub `ci.yml` las corre en cada cambio.

## Estado en la red de pruebas

| Dato | Valor leído del contrato |
|---|---|
| Administrador y tesoro | `GBLYQUHK…PH6B` (la misma cuenta) |
| Parte del artista fuera de una exposición | 8000 (80%) |
| Plazo de aviso para cambios sensibles | 86.400 segundos (1 día) |
| Precio de exponer y de dejar una huella | 2 USD (20.000.000 unidades) o 20 de saldo de prueba |
| Colección | 29 obras y 88 huellas publicadas |
| Encuentros y monedas | 7 encuentros habilitados y 29 monedas entregadas |

## Hallazgos en los contratos

| Id | Severidad | Dónde | Qué pasa | Escenario | Arreglo |
|---|---|---|---|---|---|
| A-1 | **Alta** | umbral `lib.rs:498-505`, `1227-1243` | Una sola llave es administrador, tesoro y administrador del contrato de monedas. | Si alguien la roba, propone un código nuevo y lo aplica pasado el plazo. Con ese código puede vaciar saldos y fondos. El plazo solo protege si alguien está mirando. | **Arreglado en el script (3/12).** `mainnet.sh` deja el administrador como multifirma: suma las cuentas de `FIRMANTES` y pide `FIRMAS_NECESARIAS` firmas, y avisa si se corre sin ellas. Falta elegir las 3 personas y la alerta automática ante cada `CambioPropuesto`. |
| M-1 | Media | sellos `lib.rs:118-149` | El contrato de monedas no puede cambiar de administrador ni de código, y `habilitar` puede renombrar un encuentro que ya entregó monedas. | Si se pierde o se roba la llave, no hay forma de rotarla. Quien la tenga puede abrir una sala propia y entregar monedas "oficiales". | **Arreglado (3/12).** El contrato de monedas cambia de administrador y de código en dos pasos, con el plazo de aviso del contrato principal; el admin nuevo también firma al aplicar. Un encuentro con monedas ya no cambia de nombre ni de tema. |
| M-2 | Media | sellos `lib.rs:166` y `app/src/codigo-encuentro.ts:37-43` | `emitir` exige una invitación sin usar, pero la persona ya recibió su enlace y puede usarla antes de que el museo firme la entrega. | La persona deja su huella con el fondo del museo, `emitir` falla y el museo la vuelve a invitar. Eso le regala una segunda huella. | **Arreglado (3/12).** El contrato principal recuerda a quién registró cada sala (`registrada`), aunque ya haya usado la invitación. `emitir` mira eso y no la invitación sin usar. |
| B-1 | Baja | sellos `lib.rs:139-141`, `216-218`, `241-243` | La lista de encuentros es un solo dato que crece sin tope. | Cerca de 1.600 encuentros llega al límite de 64 KiB por dato y `habilitar` deja de funcionar. | **Arreglado (3/12).** Índice numerado con contador: `cantidad_encuentros` y `encuentros(desde, cuantos)`, de a 100. |
| B-2 | Baja | sellos `lib.rs:152-203` | `emitir` no tiene ventana de tiempo. | El museo puede entregar "Estuve ahí" meses después o a quien no fue. | **Arreglado (3/12).** Cada encuentro tiene `desde` y `hasta` (hasta 366 días) y `emitir` falla fuera de fecha. Los términos dicen que el museo da fe con su firma. |
| B-3 | Baja | sellos `lib.rs:27`, `288-310` | El enlace de cada moneda tiene grabado `umbralmuseo.vercel.app` y apunta a una página, no a datos. Faltan funciones del estándar SEP-50. | Con un dominio propio, las monedas viejas apuntan al dominio anterior. Las billeteras y los exploradores no leen la imagen ni los datos. | **Arreglado (3/12).** El inicio del enlace se guarda en el contrato y lo cambia el administrador (`fijar_uri_base`). `/api/sello/N` devuelve los datos de la moneda en JSON. Las funciones de SEP-50 que mueven monedas responden que no se transfiere. |
| B-4 | Baja | umbral `lib.rs:1325-1330` | Moderar una huella intermedia no bloquea las respuestas a esa huella. | Una huella moderada sigue recibiendo continuaciones a través de sus respuestas. | **Arreglado (3/12).** Al dejar una huella se revisa toda la cadena de obras madre (hasta 64 niveles): si alguna está moderada, no se puede seguir. |
| B-5 | Info | umbral `lib.rs:1541-1557` | No se verifica que lo que entra al contrato sea menor o igual que el pago. Con las constantes de hoy no pasa. | Una actualización que suba el tope de la sala por encima del 40% podría cobrar más que el precio. | **Arreglado (3/12).** Si lo que entra al contrato supera el pago, la acción falla con `Desborde`. |
| B-6 | Info | umbral `lib.rs:731-809` | El fondo de patrocinio es del museo en la práctica. | El museo puede invitarse a sí mismo y convertir el fondo en su parte. No saca nada que no pueda retirar igual. | **Arreglado en los documentos (3/12).** `docs/contrato.md` dice que el fondo queda, en la práctica, en manos del museo. |
| I-1 | Info | umbral `lib.rs:51`, `453-486` | El plazo de aviso puede ser de 1 hora y después no cambia. Moderar, quitar una moneda y fijar precios no esperan plazo. | Ninguno mueve fondos ajenos. El precio máximo protege a quien paga. | **Arreglado en el script (3/12).** `mainnet.sh` usa 7 días por defecto en la red principal y avisa si el plazo es menor. |
| I-2 | Info | umbral `lib.rs:120-159` | Los datos guardados no tienen número de versión. | Una actualización que cambie su forma dejaría de leer los datos viejos. | **Arreglado (3/12).** El contrato guarda la versión de sus datos y la dice con `version()` (hoy 2). |
| I-3 | Info | `contrato/mainnet.sh:143` | El texto dice "70% para el artista" y se despliega con 80%. Por defecto el tesoro es el administrador. | Confunde a quien lo corre. | **Arreglado (3/12).** El texto sale de la parte configurada y el script avisa si el tesoro es el admin en la red principal. |
| I-4 | Info | `test_snapshots` de sellos | Tres archivos de pruebas con nombres que ya no existen. | Ruido en el repositorio. | **Arreglado (3/12).** Se borraron y se generaron de nuevo con las pruebas actuales. |
| I-5 | Posible | umbral `lib.rs:1063` | Quien ve el envío de una huella puede registrar el mismo código de contenido con su cuenta. | La autoría es de quien llega primero a la red. No se probó. | Si la autoría importa, firmar primero un compromiso y revelarlo después. |

**Hallazgos del 28/11.** Del 2 al 10 y el 12 están arreglados en el código. El 3 está arreglado para la obra principal y queda el detalle B-4. El 1 sigue abierto como A-1.

## Hallazgos en la web y el servidor

| Id | Severidad | Dónde | Qué pasa | Escenario | Arreglo |
|---|---|---|---|---|---|
| W-1 | **Alta** | `supabase/esquema.sql:503-530` | La regla de archivos acepta cualquier foto o audio con nombre válido dentro de la carpeta de un borrador, aunque no sea el del borrador. Al borrar el borrador no se borran sus archivos. | Alguien sube cientos de archivos por hora sin pagar y quedan servidos para siempre desde el proyecto. | **Arreglado (3/12).** Solo se acepta el archivo que anotó el borrador, con ese nombre exacto. La función `limpiar` borra los archivos con el borrador y, cada hora, los que no usa ninguna huella. |
| W-2 | **Alta (posible)** | `esquema.sql:503-507`, `799-852` | La tarea programada borra a los 7 días cualquier borrador pendiente, aunque ya esté pagado. El reintento toma 80 por vuelta. | Si el RPC se cae varios días, o hay muchos borradores falsos, una huella pagada se borra y el pago queda sin contenido. | **Arreglado (3/12).** La función `limpiar` consulta el contrato antes de borrar: si está pagada la publica, y si la red no responde no toca nada. |
| W-3 | Media | `supabase/functions/publicar/index.ts` | No hay límite de pedidos y cada llamada puede bajar hasta 10 MB. | Llamadas en bucle disparan el gasto del servidor. | **Arreglado (3/12).** `publicar` consulta el contrato antes de bajar archivos y además limita a 30 pedidos por minuto por IP (guardada como SHA-256). El propio servidor y el reintento de la base no cuentan. |
| W-4 | Media | `app/src/umbral.ts:420-458`, `Coleccion.tsx` | Las lecturas a la red van de a una y sin caché. La colección puede hacer hasta 300 consultas por visita. | Con tráfico, el RPC público corta los pedidos y la colección aparece vacía. En la red principal, cada consulta se paga. | **Arreglado (3/12).** Las monedas y los encuentros se leen en lote (`getLedgerEntries`, de a 200) y se guardan 60 segundos. |
| W-5 | Media (posible) | `publicar/index.ts:105-111` | La moneda con la que se pagó la escribe el navegador y no se compara con la red. | La ficha podría mostrar una moneda distinta de la pagada. | **Arreglado (3/12).** `publicar` toma la moneda del movimiento de la transacción y corrige la que mandó el navegador. |
| W-6 | Baja | `publicar/index.ts:153-154` | Cualquier error al publicar responde "ese comprobante ya se usó". | Un error pasajero corta los reintentos y muestra un mensaje falso. | **Arreglado (3/12).** Solo el comprobante repetido (código 23505) da ese mensaje. El resto responde 500 y se puede reintentar. |
| W-7 | Baja | `umbral.ts:204-233` | Si la red responde "intenta más tarde", no se reintenta. | En momentos de carga, la persona tiene que volver a firmar. | **Arreglado (3/12).** Se reenvía la misma acción firmada a los 2, 4 y 8 segundos, sin volver a firmar. |
| W-8 | Baja | `billetera.ts:354-372` | Si la billetera no informa la red, se firma igual y el error dice "otra cuenta". | Confunde a quien tiene la billetera en otra red. | **Arreglado (3/12).** Si la firma sirve para otra red, el aviso dice "otra red" y no "otra cuenta". |
| W-9 | Baja | `umbral.ts:180` | El aviso por falta de dólares digitales siempre sugiere pagar con saldo de prueba, también al cobrar. | Una artista sin la moneda habilitada no sabe qué hacer para cobrar. | **Arreglado (3/12).** Al cobrar, el aviso explica que la cuenta tiene que aceptar los dólares digitales. |
| W-10 | Baja | funciones del servidor | Las versiones de las librerías no están fijas. | Una versión nueva rompe la lectura de eventos sin aviso. | **Arreglado (3/12).** Versiones fijas: supabase-js 2.120.0 y stellar-sdk 17.5.0. |
| W-11 | Info | `vercel.json` | La política de seguridad solo permite el RPC de prueba. | Al pasar a la red principal, las consultas quedan bloqueadas. | **Arreglado (3/12).** El armado de la web falla si la política de seguridad no permite el RPC, Horizon y friendbot de la red configurada. |
| W-12 | Info | funciones del servidor | Aceptan pedidos desde cualquier origen. Sin cookies, el riesgo es bajo. | **Arreglado (3/12).** Solo la web de UMBRAL, sus vistas previas y localhost (o la lista de `UMBRAL_ORIGENES`). Las llamadas sin origen, como las de la base, siguen andando. |

**Dependencias.** `npm audit` marca 35 avisos, todos indirectos de Stellar Wallets Kit. Ninguno entra en la web publicada.

**Secretos.** No hay claves secretas de Stellar ni claves de servicio en el repositorio ni en la web armada.

## Lo que está bien

- **El servidor no le cree al navegador.** Rehace el código del contenido con los archivos y compara con el contrato: autor, artista, código, obra madre, sala y estado.
- **El contenido no se cambia después de firmar.** El navegador no puede editar ni borrar huellas, y los archivos solo se suben mientras el borrador está pendiente.
- **Los identificadores los calcula el contrato.** Nadie puede ocupar el de otra persona.
- **Publicar es idempotente.** Si una huella ya se pagó, se publica sin volver a cobrar.
- **Se recupera si la persona cierra la pestaña.** El pago se anota antes de confirmarse y una tarea programada reintenta.
- **Reparto exacto.** Siempre suma el precio. El piso del 30% para el artista está en el contrato, y una exposición con la institución al 0% se reparte como si no hubiera exposición.
- **Datos que no se pierden.** Todo es persistente y hay funciones para renovar cada tipo de dato.
- **Favoritos.** La firma de mensajes (SEP-53) queda atada a la acción, a la obra y a 5 minutos.
- **Política de seguridad estricta** en la web, sin código evaluado y sin marcos de otros sitios.

## Qué ofrece el ecosistema Stellar a UMBRAL

| Tema | Lo que encontramos | Fuente |
|---|---|---|
| Entrar sin instalar nada | Smart Account Kit crea cuentas con la huella digital del celular (passkeys). Tiene tutorial oficial. | [Guía de passkeys](https://developers.stellar.org/docs/build/apps/guestbook/setup-passkeys) |
| Que el visitante no necesite saldo para la comisión | Launchtube se discontinuó. El reemplazo es el Relayer de OpenZeppelin, con el servicio Stellar Channels, que paga comisiones bajo una política de uso justo. | [OpenZeppelin Relayer](https://developers.stellar.org/docs/tools/openzeppelin-relayer) |
| Cuentas sin reserva propia | Las reservas patrocinadas cubren la reserva de la cuenta. El fee-bump cubre la comisión. | [Patrocinio de comisiones](https://developers.stellar.org/docs/build/guides/transactions/fee-sponsorship) |
| Pasar de dólares digitales a pesos | Koywe y Manteca figuran con rampa de entrada y salida en Argentina. Anclap tiene un peso digital propio con SEP-6 y SEP-24. Falta confirmar tarifas y requisitos con cada uno. | [Directorio regional](https://www.regionalstarterpack.com/regions/argentina), [stellar.toml de Anclap](https://api.anclap.com/.well-known/stellar.toml) |
| Dólar digital | Circle emite USDC nativo en Stellar. | [Circle](https://www.circle.com/multi-chain-usdc/stellar) |
| Estándar de NFT | SEP-50 está en borrador y exige `transfer`. Una moneda que no se transfiere no lo cumple completo, y eso se tiene que decidir a conciencia. | [SEP-50](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0050.md) |
| Financiamiento | El Stellar Community Fund da Build Awards de hasta 150.000 USD en XLM, pagados por tramos. La ronda 46 ya cerró el envío. Las Instawards, de hasta 15.000 USD, son para pilotos locales a través de los embajadores. | [Build Award](https://stellar.gitbook.io/scf-handbook/scf-awards/build-award), [SCF 7.0](https://www.stellar.org/blog/ecosystem/introducing-scf-v7) |
| Proyectos parecidos | Stellar Passport (pasaporte de asistencia a eventos, SCF #40) e IRL (lealtad cultural con coleccionables, SCF #38). Ninguno reparte el pago entre artista e institución. | Directorio de proyectos de Stellar Raven |
| RPC para la red principal | La documentación lista más de 15 proveedores, entre ellos Validation Cloud, QuickNode, Blockdaemon y Ankr. No publica precios. | [Proveedores de RPC](https://developers.stellar.org/docs/data/apis/rpc/providers) |
| Eventos | La red guarda los eventos unos 7 días. Lo que deba durar más necesita un índice propio. | [Documentación de RPC](https://developers.stellar.org/docs/data/apis/rpc) |

**Regulación en Argentina.** Cobrar y repartir pagos en dólares digitales puede acercar a UMBRAL al rol de proveedor de servicios de activos virtuales, que registra la CNV. Esto no es un consejo legal: hay que hacer una consulta con un abogado antes de la red principal. [Registro PSAV de la CNV](https://www.argentina.gob.ar/cnv/registro-de-proveedores-de-servicios-de-activos-virtuales).

## Antes de la red principal

| # | Qué | Hallazgo |
|---|---|---|
| 1 | Administrador multifirma, tesoro en otra cuenta y plazo de aviso de 7 días o más | A-1 |
| 2 | Alerta automática ante propuestas de cambio | A-1 |
| 3 | Contrato de monedas con rotación de administrador, enlace configurable y datos en JSON | M-1, B-3 |
| 4 | Invitar y entregar la moneda en una sola llamada | M-2 |
| 5 | Archivos solo con el nombre del borrador y limpieza junto con el borrador | W-1 |
| 6 | No borrar nunca un borrador pagado | W-2 |
| 7 | Límite de pedidos en el servidor | W-3 |
| 8 | Lecturas en lote o índice propio, y RPC pago con uno de reserva | W-4 |
| 9 | USDC de Circle en la red principal y aviso de moneda no habilitada para quien paga, quien cobra y el tesoro | W-9 |
| 10 | Passkeys y comisiones patrocinadas para que el visitante no necesite instalar nada | Ecosistema |
| 11 | Rampa a pesos probada con un anchor local | Ecosistema |
| 12 | Consulta legal sobre el registro PSAV y la facturación | Ecosistema |
| 13 | Pruebas de propiedades del reparto y auditoría externa | Contratos |
| 14 | Compilación verificable con el hash publicado | Contratos |

## Recomendaciones en orden

1. **Medir el costo real de cada huella** simulando las transacciones y pasándolo a dólares. Define si 2 USD con el reparto actual cierran.
2. **W-1 y W-2: arreglados el 3/12** (función `limpiar` y regla de archivos exacta).
3. **Llave del administrador en varias firmas** y alerta de propuestas.
4. **Passkeys y comisiones patrocinadas** para un piloto con un museo, donde nadie tiene billetera.
5. **Rampa a pesos** con Koywe, Manteca o Anclap, confirmando tarifas y requisitos antes de prometerlo.
6. **Pedir una Instaward** para un piloto con un museo de Resistencia y preparar un Build Award para la próxima ronda del SCF.
7. **Consulta legal** antes de cobrar con dinero real.
