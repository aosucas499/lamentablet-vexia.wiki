# Actualizar de una versión anterior 
### a la versión Minino TDE Rolling (autoactualizable en el tiempo) con control de brillo y táctil reparado.

1. Abrir una terminal y ejecutar el siguiente código, uno por línea:

`git clone https://github.com/aosucas499/lamentablet-vexia

`cd lamentablet-vexia`

`./updateToRolling.sh`

![](https://user-images.githubusercontent.com/72696244/119392112-96409880-bccf-11eb-985c-840f87d89231.png)

2. Nos pedirá la contraseña del usuario que estamos utilizando, la introduciremos y pulsaremos la tecla "Enter".



3. Nos preguntará si queremos actualizar a la nueva versión. Pulsaremos en "Sí".


4. Por último, nos avisará de que el equipo se va a reiniciar, dejamos que lo haga y a continuación iniciará el sistema totalmente actualizado a la versión "rolling".


# Usar el control de presencia de Séneca 
### y lanzar Firefox al inicio y en modo pantalla completa.

Puedes añadir el control de presencia usando customize-minino e instalarlo si tienes la versión de Minino-TDE que autoactualiza customize-minino.

![VirtualBox_minino TDE_29_04_2021_19_14_33](https://user-images.githubusercontent.com/72696244/116592783-acea0e80-a920-11eb-92f4-f0c17c1c270a.png)

También sería recomendable instalar las opciones "Inicio de sesión automático" para que no pida usuario y contraseña al iniciar y "apagado automático" para que el dispositivo se apague al final de la jornada laboral. 

Si tu versión de Minino-TDE no autoactualiza customize-minino, es decir, no te salen las opciones anteriores, sigue las siguientes instrucciones:

1. Configura en firefox la dirección del control de presencia como tu página principal.

https://seneca.juntadeandalucia.es/controldepresencia/

2. Abre una terminal y escribe los siguiente comandos, uno por línea.

`wget https://raw.githubusercontent.com/aosucas499/minino-TDE/main/tools/Firefox-latest-sleep30`

`sudo cp Firefox-latest-sleep30 /etc/xdg/autostart/Firefox-latest-sleep30.desktop`

3. Abre la aplicación del escritorio "customize minino" e instala la opción "Inicio de sesión automático" para que no te pida usuario y contraseña al inicio del sistema.

4. Configura las opciones de Ahorro de energía si necesitas que no se apague la pantalla o el tiempo de espera, en el menú de inicio, utilidades de minino y "apagado de pantalla"

# Recuperar panel inferior

Si por error eliminas el panel inferior de Minino en el que, entre otros, se muestra el botón de menú, el de apagado y la hora, siempre puedes recuperarlo:

![](https://i.imgur.com/hBekTYS.png)



1. Abriendo una terminal (deberás pulsar simultáneamente `CTRL+ALT+F2`) 
1. Escribiendo el comando `minino-restore-defaults`
1. y pulsando Enter (o retorno de carro)

![](https://user-images.githubusercontent.com/604744/109041935-e0fe4480-76cf-11eb-8b80-e0870cad3d3c.png)

Pulsa el botón "Restaurar" y sigue las indicaciones que te aparecerán en pantalla.

Para que los cambios surtan efecto, deberás cerrar sesión y volver a entrar por lo que escribe (en la misma terminal que tienes abierta) un `lxde-logout`

![](https://user-images.githubusercontent.com/604744/109042085-1145e300-76d0-11eb-92a2-16a344b86145.png)

Cuando vuelvas a entrar, tendrás tu panel inferior en su sitio 👍🏻 
