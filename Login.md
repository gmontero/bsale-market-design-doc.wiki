url: /login

Corresponde al registro de usuarios en sitio y al inicio de sesión.

| variable | valor | 
| -------- | ----- | 
| `{{login}}`|  `boolean` devuelve si el login esta habilitado en la configuración|
| **Usuario** ||
| `{{user.name}}`| `number` id del usuario|
| `{{user.name}}`| `string` nombre del usuario |
| `{{user.email}}`| `string` correo electrónico del usuario |
| `{{user.loged}}`|  `boolean` devuelve si el usuario está logueado |
| `{{user.account_url}}`| `string` url del perfil de usuario  |
| `{{user.logout_url}}`| `string` url de salida del usuario  |


## Liquid para Componente “ Login” 

Se utiliza:
```

{% if login %}
      <div class="login">
        {% if user.loged == true %}
        <div class="dropdown">
          <a href="#" class="dropdown-toggle" data-toggle="dropdown" style="color: #333; font-size:12px;">
            {{ user.name }}
          </a>
          <ul id="usermenu" class="dropdown-menu">
            <li>
              <a href="{{ user.account_url }}">Mi Cuenta</a>
            </li>
            <li>
              <a href="{{ user.logout_url }}">Cerrar Sesi&oacute;n</a>
            </li>
          </ul>
        </li>
        {% else %}
        <div>
          <a href="{{ user.login_action }}" style="color: #333; font-size:12px;">Login</a>
        </div>
        {% endif %}
      </div>
      {% endif %}

```


***
