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
