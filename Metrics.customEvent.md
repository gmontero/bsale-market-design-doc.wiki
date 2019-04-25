<sup>[[JS Bsale]] > [[Metrics]] > customEvent</sup>

# Metrics.customEvent()

Enviar evento personalizado a Google Tag Manager, Google Analytics y/o Facebook Pixel.

## Parámetros

### evento
Objeto con la información del evento.

### Retorna
undefined

```js
Metrics.customEvent({
  gtm: {
    event: null,
    data: null
  },
  analytics: {
    event: null,
    data: null
  },
  pixel: {
    event: null,
    data: null
  }
})
```
