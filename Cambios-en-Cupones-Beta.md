> # aun no liberado 
## Problema del calculo

Hoy los cupones estaban funcionando con la lógica de el descuento mayor es el que se aplica. Esto afectaba directamente los cálculos de cupones por dinero, por ejemplo

se aplica un cupón de $500 a la siguiente compra

|Producto | cantidad |precio | desc. | subtotal |
| --------- | ---------- |------- | ----------- | ----------|
|A| 2|$1.000|5%|$1.900|
|B|1|$3.000| 10%| $2.700|
| C| 1|$2.000| | $2.000|
|||||**$6.600**|

descuento total aplicado en productos $400

### Con la lógica actual 
* se distribuye los 500 entre los productos
* $500 en $7.000 (total sin descuento )es 7.14%

|Producto | cantidad |precio | desc. | subtotal | cupón| final|
| ------- | -------- |------ | :-----: | ---------:|:----------:|-----:|
|A| 2|$1.000|<del>5%</del>*|$2.000|7,14% `[$143]`|$1.857|
|B| 1|$3.000| 10%| $2.700| <del>7,14%</del>* |$2.700|
|C| 1|$2.000|    | $2.000|7,14% [$143]|$1.857|
| |  |$7.000|    |**$6.700**|-$ 286   |**$6.414**|

> * Producto A tiene descuento 5%, 7,14% es mayor por tanto manda por sobre el descuento
> * Producto B tiene 10%, 7,14% es menor por tanto se aplica 10% por sobre el cupón
> * De los $500 de descuento sólo se pudo aplicar $286 ya que en el producto B ya posee un descuento mayor, 

Esta distorsión se ve incrementada a medida que la compra posee más productos ya que a mayor cantidad más debe ser la distribución del dinero






## Actualización de configuración y funcionamiento del cupón

Se hace necesario aplicar actualizaciones a los cupón para validar correctamente y dejar claros los limites 

| concepto | definición |
| ---------- |-----------|
|<ins>**Descuento automático**</ins>| descuento cargado dentro de Bsale desde el administrador de descuentos, puede ser único o por cantidad de productos. | 
|<ins>**Oferta**</ins> |Descuento aplicado un producto o servicio en especifico, disminuyendo su precio de venta. La oferta siempre visible dentro del sitio web. Un descuento automático es una oferta |
|<ins>**Promoción**</ins> |"_Mecanismo_" que altera el precio del un ítem en el carro de compra, ya sea producto o servicio (el "servicio" de despacho se considera un ítem del carro) disminuyéndolo. Es un mecanismo ya que requiere la activación por parte del usuario, quien debe ingresar un código, y que considera condiciones a aplicabilidad especificas (montos mínimos y/o máximos, fecha de caducidad, etc...  | 
|<ins>**Descuento por Medio de pago**</ins>| Descuento aplicado al monto total de la compra después de aplicar Ofertas y/o Promociones. no se considera promoción ya que no posee directrices de aplicación, no se deben cumplir condiciones para aplicar un descuento por medio de pago, más que emplear un medio de pago en especifico |

- Los cupones no pueden no deben modificar los descuentos automáticos de los productos, el descuento automático es un precio publicado y por tanto no puede ser modificados. 
- Los cupones pueden o no sumarse a otras promociones, ser acumulable:
  - Si es acumulable el descuento del cupón se suma al descuento automático del producto y/u otros descuentos de otros cupones también acumulables.
  - No se puede sumar cupones acumulables con NO acumulables
  - Si <ins>NO es acumulable</ins> el descuento no debe ser aplicado a productos que tengan descuento automático.


### Tipo de Cupón

| Aplica para | significado |
| ---------- | -------------- |
|Todas las compras| cupón valido para cualquier compra |
|Productos Seleccionados| Cupón es valido sólo si el cliente tiene en su carro productos en promoción<br>El descuento se aplica sólo en productos seleccionados|
|Colecciones Seleccionadas| Cupón es valido sólo si el cliente tiene en su carro productos que pertenezcan a colecciones  en promoción<br>El descuento se aplica sólo en productos seleccionados|

### Tipo de Descuento

|Monto en dinero |  |
| ------ | ------- |
| Monto de Descuento | Valor del descuento en la moneda de la tienda |
|Compra mínima| El monto total del carro, después de aplicados descuentos automáticos deberá ser igual o mayor a este |

Los cupones de dinero pueden ser generados con Montos de descuentos mayores a la compra mínima requerida, si esto ocurre es necesario indicar: 
> _El monto de descuento es mayor a la compra mínima requerida, esto puede provocar compras con valor $0_ 

|Porcentaje |  |
| ------ | ------- |
|Compra mínima| El monto total del carro, después de aplicados descuentos automáticos deberá ser igual o mayor a este |
|Monto máximo de descuento| Del monto del descuento no podrá ser mayor a este |

Los cupones de Porcentaje pueden ser generados con Montos de descuentos de 100%, si esto ocurre es necesario indicar: 
> _El monto de descuento es 100%, esto puede provocar compras con valor $0_ 

|Porcentaje |  |
| ------ | ------- |
| Compra mínima | El monto total del carro, después de aplicados descuentos automáticos deberá ser igual o mayor a este |
| Monto máximo de descuento | Del monto del descuento no podrá ser mayor a este |



### Limites de Uso

| Antiguo | Nuevo | Cupones |
| ------ | ---------| ------ | 
| <del>Limites de uso</del> | Parámetros de Uso| `Dinero`, `Porcentaje`,  `Shipping` |
|<del>Fijar fecha de caducidad</del>| Establecer fecha limite del cupón  | `Dinero`, `Porcentaje`,  `Shipping` |
| Fijar numero de cupones | Fijar número de Cupones  | `Dinero`, `Porcentaje`,  `Shipping` |
| Permitir varios Cupones por Usuario | Permitir varios Cupones por Usuario | `Dinero`, `Porcentaje`,  `Shipping` |
| Acumulable con otros Cupones  | Acumulable con otras Ofertas y/o Promociones  | `Dinero`, `Porcentaje`,  `Shipping` |

### Acumulable con otras Ofertas y/o Promociones

**¿Acumulable con otras Ofertas y/o Promociones?** 



1. Al tener esta opción marcada el descuento del cupón se suma a los descuentos automáticos del productos y/u otros cupones 
2. Si la opción no está habilitada el cupón no se aplica en productos con descuentos automáticos y no se podrá sumar a compras que ya tengan agregando otro cupón.

**Convivencia de cupones**

En caso de que el cliente trata de ingresar más de un cupón a la compra se podrá responder de 2 maneras, según sea el caso: 

| casos | al ingresar el 2° cupón despliega mensaje | 
| ------ | --------- |
| 1° acumulable <br>2° NO|  _**"Ya hay una promoción aplicada a la compra, este cupón no es acumulable con otras promociones"**_ | 
|1° NO <br> 2° acumulable| **_"La compra tiene aplicada un cupón que no permite sumar otras promociones"_**|


### Ejemplos de Cupones

|Producto | cantidad |precio | descuento | total | 
| --------- | ----------|------- |------------ | ------ | 
|A| 2|$1.000| | $2.000| 
|B|1|$3.000| 5%| $2.850| 
| C| 1|$2.000| | $2.000|
|||||**$6.850**|

### 1. Cupón **10% en productos seleccionados** por compras en Producto A o B 

- NO acumulable con otras promociones 

|Producto | cantidad |precio | desc. | subtotal | cupón | total |
| --------- | ---------- |------- | ----------- | ----------|--------|-------|
|A| 2|$1.000||$2.000|10% | $1.800| 
|B|1|$3.000| 5%| $2.850| no aplica | $2.850|
| C| 1|$2.000| | $2.000|no aplica | $2.000|
|||||**6.850**||**$6.650**|
> Como el producto B ya tiene un descuentos no se aplica el descuento en el 

- Acumulable con otras promociones 

|Producto | cantidad |precio | desc. | subtotal | cupón | total |
| --------- | ---------- |------- | ----------- | ----------|--------|-------|
|A| 2|$1.000||$2.000|10% | $1.800| 
|B|1|$3.000| 5%| $2.850| 10% | $2.565|
| C| 1|$2.000| | $2.000|no aplica | $2.000|
|||||**$6.850||**$6.365**|
---
### 2.  Cupón **$5.000 en productos seleccionados(A o B)** por compras sobre $5.000

- NO acumulable con otras promociones 

|Producto | cantidad |precio | desc. | subtotal | cupón | total |
| --------- | ---------- |------- | ----------- | ----------|--------|-------|
|A| 2|$1.000||$2.000|100% | $0| 
|B|1|$3.000| 5%| $2.850| no aplica | $2.850|
| C| 1|$2.000| | $2.000|no aplica | $2.000|
|||||**$6.850**||**$4.850**|

> * Sólo A puede entrar en la promoción porque B ya tiene descuento
> * A = $2.000
> * Se calcula 5.000 de 2.000 = (5000*100)/2000
> * descuento = 250% por cada producto válido = 100% en cada producto. 
> * A - 100% = $0

- Acumulable con otras promociones 

|Producto | cantidad |precio | desc. | subtotal | cupón | total |
| --------- | ---------- |------- | ----------- | ----------|--------|-------|
|A| 2|$1.000||$2.000| 100% | $0| 
|B|1|$3.000| 5%| $2.850| 100%  | $0|
| C| 1|$2.000| | $2.000|no aplica | $2.000|
|||||**6.850**||**$2.000**|

> * A + B = 4.850 (calculo se hace luego de descuentos automáticos)
> * Se calcula 5.000 de 4.850 = (5000*100)/4850
> * descuento = 103% por cada producto válido = 100% en cada producto. 
> * A y B quedan con valor $0
---
### 3. Cupón **$1.000 en productos seleccionados(A o B)** por compras sobre $5.000

- NO acumulable con otras promociones 

|Producto | cantidad |precio | desc. | subtotal | cupón | total |
| --------- | ---------- |------- | ----------- | ----------|--------|-------|
|A| 2|$1.000||$2.000| 50% | $1000| 
|B|1|$3.000| 5%| $2.850| no aplica | $2.850|
| C| 1|$2.000| | $2.000|no aplica | $2.000|
|||||**$6.850**||**$5.850**|

> * Sólo A puede entrar en la promoción porque B ya tiene descuento
> * A = $2.000
> * Se calcula 1.000 de 2.000 = (1000*100)/2000
> * descuento = 50% por cada producto válido
> * A - 50% = $1.000

- Acumulable con otras promociones 

|Producto | cantidad |precio | desc. | subtotal | cupón | total |
| --------- | ---------- |------- | ----------- | ----------|--------|-------|
|      A       | 2             |$1.000|                    |$2.000| 20,62% | $1.588| 
|B             |1              |$3.000| 5%             | $2.850|20,62%  | $2.262|
| C            | 1             |$2.000|                  | $2.000|no aplica | $2.000|
|               |               |            |                  |**$6.850**|           |**$5.850**|

> * A + B = 4.850 (calculo se hace luego de descuentos automáticos)
> * Se calcula 1.000 de 4.850 = (1000*100)/4850
> * descuento = 20,62% por cada producto válido

---
### 4. Cupón de 10% en productos A o B + Cupón de 1.000 en productos  B o C

* ambos cupones permite ser acumulables 

|Producto | cantidad |precio | desc. | subtotal | cupón 10% + 1.000 | total |
| --------- | ---------- |------- | ----- | ----------|-----------------------|------|
|A             | 2             |$1.000 |          |$2.000     |10%                          | $1.800| 
|B             |1              |$3.000 | 5%    | $2.850    | 10% + 20,62%         | $1.977| 
| C            | 1            |$2.000|            | $2.000| 20,62% | $1.588|
|||||**$6.850**||**$5.365**|

> * A recibe 10% del cupón de 10%
> * El Cupón de B y C se transforma a porcentaje
> * B + C = 4.850 (calculo se hace luego de descuentos automáticos)
> * Se calcula 1.000 de 4.850 = (1000*100)/4850
> * descuento = 20,62% por cada producto válido
> * B recibe descuento de 10% + 20,62% = 30,62% (ambos cupones se suman)
> * C recibe sólo 20,62%, no esta dentro del cupón de 10%

---

### 5. Calcular limite del cupón 

- Cupón para productos A y B
- acumulable
- 50% 
- descuento máximo $1.000

|Producto | cantidad |precio | desc. | subtotal | cupón | total |
| --------- | ---------- |------- | ----- | ----------|--------|-------|
| A            | 2              |$1.000|                  |$2.000| 20,62% | $1588| 
| B            | 1              |$3.000| 5%            | $2.850| 20,62%  | $2.262|
| C            | 1              |$2.000|                  | $2.000|no aplica | $2.000|
|||||**6.850**||**$5.850**|

> * A + B = 4.850 (calculo se hace luego de descuentos automáticos)
> * 50% > $1.000? (tope de descuento)
> * 1.225 > $1.000
> * SI, por tanto cupón se gestiona como si fuera un cupón de dinero $1.000 ya que no se puede descontar más que el tope
> * Se calcula 1.000 de 4.850 = (1.000*100)/4850
> * descuento = 20,62% por cada producto válido, 20,62% es el descuento máximo de un producto para que el descuento total no sea mayor a $1.000




### 6. Cupón acumulable

|producto|precio|cant.|desc.|subtotal| cupón 30% | cupón $1.000 | total |
|----------|------:|-----:|-----:|---------:|-------------:|---------------:|-----:|
|A            |$15.990|2   |50% |$15.990  |30% `[$4.797]`|3,32% `[$531]`| **$10.662**|
|B           |$17.700|1   |50% |$8.850  |30% `[$2.655]`|3,32% `[$294]`| **$5.901**|
|C           |$5.875|1   |10% |$5.288  |30% `[$1.586]`|3,32% `[$176]`| **$3.526**|
|subtotales |      |     |        |**$30.128** |30% `[$9.038]`|3,32% `[$1.000]`| **$20.089**|

### Porcentajes superan el precio

> * cupón de $25.000 =  `82,98%` de $30.128
> * cupón de 30% = $9.038 de $30.128
> ### Cupón de 30% + cupón de $25.000
> * se aplica 30%
> * 30% + 82,98% = 112,98%
> * diferencia con 100% = 12,98%
> * 82,98% - 12,98% = 70%

|producto|precio|cant.|desc.|subtotal| cupón 30% | cupón $25.000 | total |
|----------|------:|-----:|-----:|---------:|-------------:|---------------:|-----:|
|A            |$15.990|2   |50% |$15.990  |30% `[$4.797]`|70% `[$11.193]`| **$0**|
|B           |$17.700|1   |50% |$8.850  |30% `[$2.655]`|70% `[$6.195]`| **$0**|
|C           |$5.875|1   |10% |$5.288  |30% `[$1.586]`|70% `[$3.702]`| **$0**|
|subtotales |      |     |        |**$30.128** |30% `[$9.038]`|70% `[$21.090]`| **$0**|



> ###  cupón de $25.000 + Cupón de 30%
> * cupón de $25.000 =  `82,98%` de $30.128
> * 82,98% + 30% = 112,98%
> * diferencia con 100% = 12,98%
> * 30% - 12,98% = 17,02%
> * porcentaje aplicado del cupon de 30% = 17,02%

|producto|precio|cant.|desc.|subtotal| cupón $25.000 | cupón 30% | total |
|----------|------:|-----:|-----:|---------:|-------------:|---------------:|-----:|
|A            |$15.990|2   |50% |$15.990  |82,98% `[$13.269]`|17,02% `[$2.721]`| **$0**|
|B           |$17.700|1   |50% |$8.850  |82,98% `[$7.344]`|17,02% `[$1.506]`| **$0**|
|C           |$5.875|1   |10% |$5.288  |82,98% `[$4.388]`|17,02% `[$900]`| **$0**|
|subtotales |      |     |        |**$30.128** |82,98% `[$25.000]`|17,02% `[$5.128]`| **$0**|
## Resumen de un cupón

El resumen de un cupón debe dejar claros todos los parámetros y directrices del cupón

1. Tipo:
   - Monto dinero: indicar monto del descuento
   - Porcentaje: indicar monto del descuento
   - Despacho gratis
3. Compra mínima requerida, aunque sea $0 debe ir explicita en el resumen 
4. Tope máximo del descuento (sólo `porcentaje` y` shipping`)
5. Validez del cupón (fecha tope en que puede ser usado, ese día incluido)
6. Acumulabilidad:
   - Acumulable con otras promociones
   - No Acumulable con otras promociones
7. Limite de uso por usuario 
   - Descuento único por usuario.
   - Descuento sin limite de usos. 
8. Aplicabilidad:
   - Aplicable en todos los productos.
   - Aplicable sólo en productos seleccionados