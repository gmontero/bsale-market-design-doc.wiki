Desde la versión `4.0.0` los elementos que gatillan eventos en los templates de bsale funcionan mediante el **atributo** `data-bs`

```html
<div data-bs=".."></div>
```
| data-bs | función | data-info | función |
| -----   | -----   | -----     | -----   |
| `header`| Inicializa cabecera  | Si | fija la cabecera al scrollear |
| `search`| Inicializa buscador  | Si | oculta el buscador |
| `cart.items`| productos totales en el carro | No |  |
| `cart.totalItems`| cantidad de productos en el carro | Si | productos en el carro |
| `cart.empty`| verifica si el carro esta vacío | No |  |
| `offer.alert`| Inicializa la alerta | Si | configuración de la alerta  |
| `cart.item`| productos totales en el carro | Si |  id del producto |
| `cart.item.discount`| porcentaje descuento producto | No |   |
| `cart.item.oldPrice`|  precio sin descuento | No |   |
| `cart.item.unitPrice`|  precio con descuento | No |   |
| `cart.quantity.minus`|  resta unidad del producto  | No |   |
| `cart.quantity.plus`|  suma unidad del producto | No |   |
| `cart.item.finalPrice`|  Precio final del producto | No |   |
| `cart.remove`|  Elimina producto del carro | No |   |
| `cart.filled`|  Carro lleno | No |   |
| `cart.subtotal`|  Subtotal del carro | No |   |
| `cart.keepbuying`|  Seguir comprando | No |   |
| `cart.checkout`|  Redirige al checkout | No |   |
















