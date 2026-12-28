# App lector extractos bancarios

Lee extractos bancarios, organiza los movimientos, muestra el balance y los gastos, y permite descargar todo a Excel. Los extractos se procesan en tu computador y no se envían a ningún servidor.

## Cómo abrirla
En GitHub pulsa **Code**, luego **Download ZIP**, descomprime y abre `App-lector-extractos-bancarios.html` con Chrome o Edge en un computador. No hay que instalar nada. Solo se necesita internet para leer PDF escaneados y fotos.

## Bancos y archivos
| Banco | Moneda |
|---|---|
| Terrabank y Navy Federal | Dólares (US$) |
| Davivienda, Bancolombia y Nu | Pesos ($) |

Acepta PDF, Excel, CSV y fotos (JPG, PNG, WEBP). La lectura de PDF se ha probado con extractos de Terrabank, Navy Federal, Davivienda y la cuenta de ahorros de Nu. De las tarjetas de crédito solo se leen las de Davivienda y Bancolombia. La cuenta de ahorros de Bancolombia todavía falta por probar. Los demás bancos y las fotos faltan por probar, así que compara siempre con el original.

## Cargar extractos
En **Inicio** elige el banco, escribe la clave si el PDF tiene una y selecciona los archivos. Puedes marcar varios a la vez con Ctrl (Cmd en Mac), siempre que sean del mismo banco. El año se toma del extracto.

Puedes subir dos extractos de un mismo mes, por ejemplo uno del 1 al 12 y otro hasta el 30. La app los une, agrega solo los movimientos que faltan y avisa si los saldos no encajan. Si todos ya estaban, no agrega nada. Si un extracto quedó mal leído, vuelve a subirlo y la app reemplaza lo anterior. También puedes borrar un solo mes en **Movimientos**, eligiendo el mes y pulsando **Borrar**. Si además eliges una cuenta, borra solo esa cuenta en ese mes.

Para volver a empezar pulsa **Borrar movimientos** dos veces.

### Nu
Solo lee la cuenta de ahorros, no la tarjeta de crédito. Al cargar el extracto, la app compara los movimientos con el resumen del banco y avisa si no cuadran. El saldo incluye la plata de las cajitas, pero no la de los CDT.

Los rendimientos se agregan como un depósito al cierre del mes. Las compras reembolsadas no cuentan como gasto ni ingreso. Abrir o retirar un CDT cuenta como traslado.

### Terrabank
Sus PDF son imágenes, así que la app reconoce el texto y necesita internet. Lee el formato de 2023 y el de 2026, y revisa que los movimientos cuadren con el resumen del banco. El abono a capital va en una categoría aparte de la cuota del préstamo, y ambos cuentan como gasto.

### Navy Federal
Un solo PDF trae varias cuentas, como Checking, Savings y Money Market. La app las separa, cada una con su saldo y su hoja en el Excel, y revisa que cuadren. Si una cuenta no se movió, aparece una fila "Sin movimientos" con su saldo.

El periodo puede cruzar dos meses. En Movimientos se guarda en el mes en que termina el extracto, y en Inicio cada movimiento cuenta en el mes de su fecha.

### Davivienda
Lee la cuenta corriente y la de ahorros, aunque vengan en el mismo PDF, y revisa que cuadren con el resumen del banco. La plata que pasa entre esas dos cuentas cuenta como traslado.

También lee la tarjeta de crédito. Cada compra cuenta como gasto en su fecha y el saldo sale negativo, porque es lo que se debe. Si la compra fue en dólares, muestra a cuánto cobraron el dólar.

Si cargas la cuenta y la tarjeta del mismo periodo, el pago de la tarjeta cuenta como traslado para no sumar dos veces. Si solo cargas la cuenta, el pago queda como un solo gasto en la categoría Tarjeta de crédito.

### Bancolombia
Lee la tarjeta de crédito igual que la de Davivienda. Cada compra cuenta como gasto, el pago cuenta como traslado y el saldo negativo es lo que se debe.

## Las pantallas
El menú está abajo.

### Inicio
Muestra el **balance total**, que es lo que entró menos lo que salió. En **Periodo** eliges todo, un año o un mes. En **Banco** eliges todos, un banco completo o una sola cuenta, y todo el resumen cambia con esa selección. Con todos, una tabla muestra cuánto entró y salió en cada banco. En **Ver cuentas en** eliges pesos o dólares, ya que nunca se mezclan. Las barras comparan ingresos y gastos de cada mes, y el círculo reparte los gastos por categoría.

**Comparar meses** muestra cuánto cambió el gasto de cada categoría entre dos meses. Si a uno de los meses le falta el extracto de alguna cuenta, la app avisa, ya que la comparación no sería justa. Usa la moneda elegida en Ver cuentas en.

**Patrimonio total** suma el último saldo de cada cuenta y resta lo que se debe en las tarjetas. Si escribes a cuánto está el dólar, junta pesos y dólares en un solo valor. No incluye propiedades, préstamos, CDT ni otras inversiones.

### Preguntar
Escribes qué quieres saber y la app suma los movimientos por ti. Solo responde sobre los meses que hayas cargado en Inicio.

**La forma más fácil** es tocar un botón. Hay uno por cada concepto que aparece en tus extractos, como Arriendo, Préstamo o Luz. Sale el total y la lista de pagos, sin escribir nada.

**Si quieres escribir**, pon la palabra de lo que buscas y pulsa **Consultar**. No tiene que ser una frase perfecta, ni importan las mayúsculas ni las tildes.

| Quiero saber | Escribo |
|---|---|
| Cuánto se fue en luz | `cuánto se gastó en luz` |
| Lo mismo, pero de un mes | `luz en septiembre de 2026` |
| Lo mismo, pero de un año | `luz en 2026` |
| Varias cosas juntas | `luz y préstamo` |
| La parte que le toca a alguien | `50% de luz y préstamo` |
| Cuánto se fue en un comercio | `uber` |
| Cuánto pagó una persona | `cuánto pagó Juan` |
| Las fechas del arriendo | `cuándo pagó cada inquilino` |
| Todo lo que se gastó | `cuánto se gastó en total` |

**Cómo leer la respuesta.** "Recibido" es plata que entró y lo demás es plata que salió. Los pesos llevan $ y los dólares US$, y nunca se suman entre sí. Al tocar **Ver los pagos** sale cada uno con su fecha.

**Si dice que no encontró pagos**, busca el pago en Movimientos y mira con qué nombre lo escribió el banco. Pregunta con esa palabra, o crea una regla para ponerle un nombre fácil.

**Lo que no entiende.** No es una inteligencia artificial, solo busca palabras y suma. No responde cosas como "¿gasté mucho?". Para comparar dos meses usa **Comparar meses**, en Inicio.

**Depósitos** muestra la plata que se puso en las cuentas, con el total de cada banco y la fecha de cada depósito. No incluye arriendos, envíos desde Colombia, rendimientos, reembolsos ni traslados.

**Envíos desde Colombia** reúne los depósitos en dólares que vienen de Colombia. El banco casi nunca lo dice, así que toca **Depósitos** y cambia la categoría de cada uno en la lista. También se reconoce solo si le pusiste los pesos en la pantalla Más.

Para los arriendos sale una tabla con la fecha y el valor que pagó cada persona en cada mes. La app reconoce los depósitos que dicen RENT o arriendo. Si un depósito no lo dice, escribe en Observaciones algo como `Arriendo Juan` y queda en la columna de Juan.

### Tabla dinámica
Está en la pantalla Preguntar. Suma solo los gastos, con los meses en las columnas y un total al final. En **Filas** eliges si agrupar por categoría, propiedad o banco. Usa la moneda elegida en Inicio y no cambia con el Periodo.

### Movimientos
El selector de mes muestra el balance de un mes aparte del total.

El **buscador** encuentra movimientos por nombre, observación, categoría o valor. También puedes filtrar por retiros o depósitos, categoría, cuenta y rango de valor, y arriba sale la suma de lo encontrado. Puedes marcar varias categorías a la vez, y sale cuánto suma cada una. Si eliges una cuenta, la lista muestra solo las categorías de esa cuenta. **Quitar filtros** muestra todo otra vez.

| Columna | Qué significa |
|---|---|
| Fecha | Día, mes y año |
| Novedad | Texto que trae el extracto |
| Retiros | Plata que salió |
| Depósitos | Plata que entró |
| Saldo | Lo que queda después de ese movimiento. Con * es solo el acumulado del mes, porque el extracto no trae saldo |
| Observaciones | Explicación del movimiento. La app la llena con tus reglas y puedes cambiarla escribiendo encima |
| Categoría | Tipo de gasto o ingreso. Puedes cambiarla solo para ese movimiento. Para cambiar todos los que tengan el mismo texto, crea una regla |
| Banco | Banco o cuenta del extracto |

La app ya reconoce la luz (FPL y Enel), el préstamo, el HOA, el cargo de servicio y comercios comunes de transporte, comida, domicilios, mercado, farmacia, suscripciones y compras en línea. Si creas una regla para ese texto, se usa la tuya.

Si un valor quedó en la columna equivocada, pulsa **Cambiar columna**.

### Más
Aquí están las reglas y los envíos de Colombia a EE. UU.

## Reglas
Una regla le dice a la app qué es cada pago. Tiene un **texto** que aparece en la descripción y una **categoría**. La **propiedad** es opcional y solo sirve para pagos de una casa o apartamento, como la luz o el HOA. Un gasto como Uber o mercado se deja sin propiedad. No importan las mayúsculas ni las tildes. Si dos reglas coinciden, gana la que se creó primero.

| Texto | Categoría |
|---|---|
| FPL | Luz |
| LOAN PAYMENT | Mortgage |
| HOMEOWNE | HOA |

Usa la categoría `Traslado` para la plata que pasa entre tus propias cuentas. Así no cuenta como ingreso ni gasto.

## Envíos y tasa del dólar
En cada depósito en dólares que venga de Colombia, elige el débito sugerido o escribe los pesos que salieron. La app calcula cuántos pesos costó cada dólar y el promedio. No incluye comisiones cobradas aparte.

## Excel
**Descargar Excel** crea una hoja por banco con Fecha, Novedad, Retiros, Depósitos, Saldo y Observaciones. Incluye también las hojas Resumen (la tabla dinámica como valores fijos), Ahorro y Envíos. Trae filtros y la primera fila fija.

Para bajar solo una parte, filtra en **Movimientos** y pulsa **Descargar esto en Excel**. Trae los movimientos que se ven en pantalla, con el total al final y una hoja para pesos y otra para dólares.

## Cómo responde las preguntas
No usa inteligencia artificial y la pregunta no sale de tu computador. La app busca palabras clave en lo que escribes.

Ignora las tildes y las mayúsculas, e identifica el porcentaje, el año, el mes y la propiedad. Luego busca las categorías de tus reglas y algunos sinónimos. Por ejemplo, `luz` también encuentra `FPL` y `Enel`, y `mortgage` encuentra `hipoteca`. Las demás palabras las busca en la descripción de los movimientos. Al final suma los retiros y los depósitos que coinciden, por separado, y calcula el porcentaje, separando pesos y dólares.

Por eso no entiende preguntas libres como "¿gasté más que el mes pasado?".

## Tecnología
| Herramienta | Para qué se usa |
|---|---|
| HTML, CSS y JavaScript | La app completa, sin servidor |
| PDF.js 3.11.174 | Abrir y leer los PDF |
| Tesseract.js 5.1.1 | Reconocer texto (OCR) en PDF escaneados y fotos. Se descarga de internet |
| SheetJS 0.18.5 | Leer extractos en Excel y CSV |
| ExcelJS 4.4.0 | Crear el Excel con formato |
| localStorage del navegador | Guardar movimientos y reglas en tu computador |

## Privacidad
Los datos quedan guardados en el navegador de cada persona y no se sincronizan. No se guardan los PDF, solo los movimientos. En **Inicio** se ve cuánto espacio ocupan, de unos 5 MB disponibles. No subas extractos ni capturas a este repositorio.
