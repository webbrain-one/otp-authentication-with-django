

# otp-authentication-with-django

Hola a todos, este repositorio trata sobre cómo autenticarse con verificación OTP por móvil usando Django <br>

<img src="image/Screenshot 2021-04-26 at 5.40.54 PM.png">

<h6>API que utilicé para enviar el OTP</h6>
Ve a este sitio web https://www.fast2sms.com/ y simplemente regístrate; recibirás un crédito de 50 dólares que puedes usar para enviar SMS.<br>
Sigue este enlace https://www.fast2sms.com/dashboard/dev-api y aquí obtendrás tu clave API; simplemente copia la clave API y pégala en el archivo views.py dentro de la función send_otp() en la variable api.

<h3>módulos utilizados </h3>
Django==3.0.5 --->> pip / pip3 install django <br>
requests==2.25.1 --->>> pip / pip3 install requests


 <h1> 1. Registro con OTP </h1><br>
 <p> Ingresa tus credenciales y simplemente haz clic en crear cuenta</p> <br>
 
 
 <img src="https://github.com/Aashishkumar123/otp-authentication-with-django/blob/main/image/Screenshot%202021-04-26%20at%204.50.17%20PM.png" width="600px;">
 
 <br>
 <p> Ahora se ha enviado un OTP a tu número de móvil; copia el OTP y pégalo aquí</p> <br>
 <img src="https://github.com/Aashishkumar123/otp-authentication-with-django/blob/main/image/Screenshot%202021-04-26%20at%204.52.24%20PM.png" width="600px;">

<br><br>

<h1> 2. Inicio de sesión con OTP </h1><br>
 <p> Ingresa tus credenciales y simplemente haz clic en Iniciar sesión</p> <br>
  <img src="https://github.com/Aashishkumar123/otp-authentication-with-django/blob/main/image/Screenshot%202021-04-26%20at%204.52.49%20PM.png" width="600px;">
  <br>
 <p> Ahora se ha enviado un OTP a tu número de móvil registrado; copia el OTP y pégalo aquí</p> <br>
 <img src="https://github.com/Aashishkumar123/otp-authentication-with-django/blob/main/image/Screenshot%202021-04-26%20at%204.53.05%20PM.png" width="600px;">

<br><br>

<h5>Ahora serás redirigido a la página de inicio; ahora haz clic en verificar ahora, recibirás un correo electrónico, simplemente copia el OTP y pégalo. <h5>
 <img src="image/Screenshot 2021-04-26 at 5.40.32 PM.png" width="600px;">




<h5>Ahora te redirige nuevamente a la página de inicio, pero tu correo electrónico ya está verificado. <h5>
 <img src="image/Screenshot 2021-04-26 at 4.53.17 PM.png" width="600px;">
