url: /login

Corresponde al registro de usuarios en sitio y al inicio de sesión.

| variable | valor | 
| -------- | ----- | 
| `{{login}}`|  `boolean` devuelve si el login esta habilitado en la configuración|
| **Usuario** ||
| `{{user.id}}`| `number` id del usuario|
| `{{user.name}}`| `string` nombre  |
| `{{user.surname}}`| `string` apellido  |
| `{{user.email}}`| `string` correo electrónico |
| `{{user.loged}}`|  `boolean` devuelve si el usuario está logueado |
| `{{user.account_url}}`| `string` url del perfil de usuario  |
| `{{user.logout_url}}`| `string` url de salida del usuario  |

Ejemplo utilizando bootstrap 4.3
```django

{% if login %}
   <div class="login">
   {% if user.loged == true %}
      <div class="dropdown">
         <a href="#" class="dropdown-toggle" data-toggle="dropdown">
           {{ user.name }}
         </a>
         <div class="dropdown-menu">
            <a class="dropdown-item" href="{{ user.account_url }}">
                 Mi Cuenta
            </a>
            <a class="dropdown-item" href="{{ user.logout_url }}">
                 Cerrar Sesión
            </a>
        </div>
     </div>
  {% else %}
     <a class="btn" href="{{ user.login_action }}">
        Iniciar Sesión
     </a>
  {% endif %}
  </div>
{% endif %}
```
