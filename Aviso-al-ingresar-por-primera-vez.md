Al haber un nuevo usuario en la plataforma se activa un mecanismo que hará aparecer un aviso los primeros 15 días para hacer que el usuario tenga einterés en completar su perfil. Aí mismo se le envía un correo cada ciertos días con el mismo fin. A continuación se explicará donde y como poder modificar los parámetros de dichas funciones.

### Avisos
El código que se encarga del funcionamiento de los avisos esta en
> wp-content/themes/wplms/includes/widgets/custom_bp_widgets.php

Además de los estilos para las notificaciones, se incluye una clase javascript llamada **advice** que se encarga de los efectos de trancisión. 

En la función **widget** (php) en el mismo archivo se incluye el código que obtiene la antiguedad del usuario y establece que si es menor o igual a 15 días naturales se desencadene la función **advice**

### Correo para usuarios nuevos
> ./send_mails_after15days.sh

En este script se encuentra el código que envía correos a los usuarios recientes. Se envía en el día #1, #7 y #14 a partir de la inscripción por medio del cron accesible a traves del comando **crontab -e** de linux, que se ejecuta cada día a las 11:59 pm.
