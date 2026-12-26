# App lector extractos bancarios

Lee extractos bancarios, organiza los movimientos, muestra el balance y los gastos, y permite descargar todo a Excel. Los extractos se procesan en tu computador y no se envían a ningún servidor.

## Cómo abrirla
En GitHub pulsa **Code**, luego **Download ZIP**, descomprime y abre `index.html` con Chrome o Edge en un computador. No hay que instalar nada. Solo se necesita internet para leer PDF escaneados y fotos.

## Bancos y archivos
| Banco | Moneda |
|---|---|
| Terrabank y Navy Federal | Dólares (US$) |
| Davivienda y Bancolombia | Pesos ($) |

Acepta PDF, Excel, CSV y fotos (JPG, PNG, WEBP). La lectura de PDF se ha probado con un extracto de Terrabank. Los demás bancos y las fotos faltan por probar, así que compara siempre con el original.

## Cargar extractos
En **Inicio** elige el banco, escribe la clave si el PDF tiene una y selecciona los archivos. Puedes marcar varios a la vez con Ctrl (Cmd en Mac), siempre que sean del mismo banco. El año se toma del extracto.

No se admiten dos extractos del mismo banco, año y mes. Para volver a empezar pulsa **Borrar movimientos** dos veces.

## Las pantallas
El menú está abajo.

### Inicio
Muestra el **balance total**, que es lo que entró menos lo que salió. En **Periodo** eliges todo, un año o un mes. En **Ver cuentas en** eliges pesos o dólares, ya que nunca se mezclan. Las barras comparan ingresos y gastos de cada mes, y el círculo reparte los gastos por categoría.

### Preguntar
Escribe una pregunta con la categoría, la propiedad o una palabra del movimiento. Puedes agregar mes, año y porcentaje.

- `cuánto se gastó en luz en 2023`
- `10% del mortgage`
- `10% de luz y mortgage en diciembre`

### Tabla dinámica
Está en la pantalla Preguntar. Suma solo los gastos, con los meses en las columnas y un total al final. En **Filas** eliges si agrupar por categoría, propiedad o banco. Usa la moneda elegida en Inicio y no cambia con el Periodo.

### Movimientos
El selector **Mes** muestra el balance de un mes aparte del total.

| Columna | Qué significa |
|---|---|
| Fecha | Día, mes y año |
| Descripción | Texto que trae el extracto |
| Débito | Plata que salió |
| Crédito | Plata que entró |
| Balance | Saldo después de ese movimiento. Con * es solo el acumulado del mes, porque el extracto no trae saldo |
| Categoría | Tipo de gasto según tus reglas |
| Propiedad | Casa o apartamento según tus reglas |
| Banco | Banco del extracto |

Si un valor quedó en la columna equivocada, pulsa **Cambiar columna**.

### Más
Aquí están las reglas y los envíos de Colombia a EE. UU.

## Reglas
Una regla le dice a la app qué es cada pago. Tiene un **texto** que aparece en la descripción, una **categoría** y, si quieres, una **propiedad**. No importan las mayúsculas ni las tildes. Si dos reglas coinciden, gana la que se creó primero.

| Texto | Categoría |
|---|---|
| FPL | Luz |
| LOAN PAYMENT | Mortgage |
| HOMEOWNE | Administración |

Usa la categoría `Traslado` para la plata que pasa entre tus propias cuentas. Así no cuenta como ingreso ni gasto.

## Envíos y tasa del dólar
En cada depósito en dólares que venga de Colombia, elige el débito sugerido o escribe los pesos que salieron. La app calcula cuántos pesos costó cada dólar y el promedio. No incluye comisiones cobradas aparte.

## Excel
**Descargar Excel** crea un archivo con las hojas Movimientos, Resumen (la tabla dinámica como valores fijos), Ahorro y Envíos.

## Privacidad
Los datos quedan guardados en el navegador de cada persona y no se sincronizan. No subas extractos ni capturas a este repositorio.
