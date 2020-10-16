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
