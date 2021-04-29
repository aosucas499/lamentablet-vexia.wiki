### Tengo la primera versión de minino en las tablet vexia y me gustaría actualizar (sin usar la nueva ISO) la versión HGR-Sigala para que funcione el server y el cliente cuando me conecto al server-hgr de guadalinex edu o al docker [hgr-dre](https://github.com/aosucas499/hgr-dre) instalado en EducaAndOs.

1. Comprueba que tienes conexión a Internet.

2. Abre la aplicación del escritorio llamada "customize-minino". Te aparecerá un aviso de que existe una nueva versión y si desea actualizar, pulse en "Sí".

![](https://github.com/aosucas499/minino-TDE/blob/main/tools/imagenes/update1.png)

3. Introduce en la terminal tu contraseña para el usuario, normalmente "usuario", y pulsa "enter".

4. Desactiva la opción "Instalar HGR-Sigala", esto desinstalará la aplicación antigua.

![](https://github.com/aosucas499/minino-TDE/blob/main/tools/imagenes/update2.png)

5. Abre de nuevo la aplicación "customize-minino" y activa la opción "Instalar HGR-Sigala", esto instalará la nueva versión añadiendo el HGR-Sigala Server y haciendo el cliente compatible con el server de Guadalinex Edu y el Docker HGR-dre que puedes instalar en educaAndOS.

![](https://github.com/aosucas499/minino-TDE/blob/main/tools/imagenes/update3.png)

6. Introduce en la terminal tu contraseña para el usuario, normalmente "usuario", y pulsa "enter".

7. Reinicia el equipo y ya la tendrás instalada y funcional.

### Tengo la primera versión de minino en las tablet vexia y me gustaría instalar la aplicación del control de brillo que se aloja en la barra de tareas (sin usar la nueva ISO).

1. Abre una consola de terminal.

2. Ejecuta los siguientes comandos.

`git clone https://github.com/aosucas499/lamentablet-vexia`

`sudo dpkg -i lamentablet-vexia/guadalinex/cga-brillo/*`

`sudo apt-get install -f -y`

`sudo rm -r lamentablet-vexia`

3. Reinicia el equipo y ya la tendrás instalada y funcional.

### Me gustaría usar el control de presencia de Séneca y lanzar Firefox al inicio y en modo pantalla completa.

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
