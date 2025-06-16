# 📘 Guía de Usuario - PDA Notes

Bienvenido a la guía de usuario de **PDA - Notes**, una aplicación móvil centrada en la gestión privada y local de notas y eventos. Aquí aprenderás cómo usar sus principales funciones paso a paso.

---

## 🚀 Inicio rápido

### 👤 Crear un nuevo usuario

1. Abre la aplicación.
2. Toca en **“Crear cuenta”**.
3. Ingresa:
   - Nombre de usuario *(minimo 4 carácteres)*
   - Correo electronico *(no se validará)*
   - Contraseña *(se almacenará con hash MD5)* *(Minimo 8 carácteres)*
   - Telefono *(Validara que tenga 9 digitos)*
   - Marcar terminos y condiciones
4. Registrar y accede a tu cuenta.

Cada cuenta está separada y sus datos están cifrados con AES.

<details><summary>Demo</summary>
<img src="https://github.com/user-attachments/assets/c5837cfc-654c-47be-a6f7-54f97179c973" /> 
</details>



---

### 🔐 Iniciar sesión

1. En la pantalla principal, selecciona un usuario existente.
2. Ingresa tu contraseña.
3. Si los datos coinciden, accederás a tu panel personal de notas y eventos.

> Si olvidas tu contraseña, no podrá recuperarse por seguridad (no hay backend ni sincronización en la nube).

---

### 🍔 Selecionar modo *(en el menu hamburguesa)*

Se encuentra en el lado superior izquierdo y permite entrar en los diferentes modos (notas, eventos) así como entrar en el menú de ajustes.

### 📝 Crear una nota

1. Entrar en el modo notas *(modo pordefecto al entrar en la app)*.
2. Dentro de tu cuenta, toca el botón **➕** *(crear)*.
3. Ingresa el título y contenido.
4. Guardando el contenido con el botón 💾 en el menú desplegable abajo a la derecha.

Las notas se guardan cifradas y localmente en tu dispositivo.

---

### 📅 Crear un evento

1. Entrar en el modo eventos.
2. Toca **➕** "Evento".
3. Rellena:
   - Título
   - Tipo de evento
   - Fecha
   - Hora
   - Descripción
4. Guardando el contenido con el botón 💾 en el menú desplegable abajo a la derecha.

---

### ✏️ Editar o eliminar elementos

1. Selecciona la nota o evento que deseas editar o eliminar.
2. Para **editar**, toca sobre él y editalo guardando el contenido con el botón 💾 en el menú desplegable abajo a la derecha.
3. Para **eliminar**, toca sobre el botón 🗑️ en el menú desplegable abajo a la derecha.

---

## 🔄 Sincronización de datos

**PDA - Notes** no requiere conexión a internet ni utiliza almacenamiento en la nube. Los datos siempre estarán disponibles de manera local en tu dispositivo.

---

## 🔒 Seguridad y privacidad

Todas tus notas, eventos y contraseñas están protegidos:

- Los datos se cifran con el estándar **AES**.
- Las contraseñas se almacenan de forma segura usando **MD5**.
  
Es importante que recuerdes tu contraseña, ya que no hay recuperación disponible si la olvidas.

> [!note]
> - Los datos de la cuenta pueden ser inventados
> - Las políticas de términos de privacidad fueron redactadas pensando que era un proyecto de clase que las exigían, así como los datos extra solicitados.

---

## 📬 Contacto

Si tienes algún problema o sugerencia, puedes abrir un [issue](https://github.com/RacoonByte01/PDA-Notes/issues) en el repositorio.

---
