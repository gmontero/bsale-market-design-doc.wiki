## Configuración

Para configurar el objetivo debes ir en Analytics a 

`configuración` => `Objetivos`

Y llenar la configuración los pasos con los siguientes datos 


### 1. Configuración del Objetivo
- [x] Personalizado

### 2. Descripción del Objetivo 
| Configuración | Valor |
| --- |----|
| Nombre | `Venta` | 
| Tipo | `Destino` | 


### 3. Información del objetivo

| Destino | Valor |
| --- |----|
| Expresión Regular | `\/checkout\/success\/.` |  

- [x] Activar Embudo de conversión 

| Paso | Nombre | Pantalla/página | Obligatorio | 
|:---:|---|---|---|                                 
| 1 | Colección o búsqueda | `\/(collection\|brand)\/.*\|\/.*search_text.*`| NO|
| 2 | Producto | `\/product\/.*`| |
| 3 | Carro | `\/cart\/display.*`| |
| 4 | Checkout | `\/checkout`| | 
| 5 | Resumen de Carro | `\/checkout\/get_checkout_summary\/.*` | | 
    
