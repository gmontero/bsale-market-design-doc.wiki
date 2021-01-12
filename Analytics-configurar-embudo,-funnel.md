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
| 1 | Collection, Brand or search | `\/(collection\|brand)\/.*\|\/.*search_text.*`| NO|
| 2 | Product | `\/product\/.*`| |
| 3 | Carro | `\/cart\/display.*`| |
| 4 | Checkout | `\/checkout`| | 
| 5 | Summary | `\/checkout\/get_checkout_summary\/.*` | | 
    
