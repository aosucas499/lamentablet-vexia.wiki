# Defecto de arranque en tablet de cargador negro/9v tras reinicio.

En algunas ocasiones se observa que la tablet **no arranca tras un reinicio**, va perfecta si arrancamos estando apagada.
Esto se soluciona entrando en la BIOS (pulsar la tecla Esc en el arranque del dispositivo, es decir, cuando
aparece el logo Vexia), y cambiando la siguiente opción:

+ Buscamos la pestaña **Advanced**, moviéndonos con las flechas del teclado. 

+ Seleccionamos con la tecla "Enter" la opción **"Thermal Configuration"**

![](https://github.com/aosucas499/lamentablet-vexia/blob/main/boot/bios.jpg)

+ Bajando con las teclas del teclado, buscamos las opciones **"Power Control Setting"** y **"Performance Control Setting"**.
![](https://github.com/aosucas499/lamentablet-vexia/blob/main/boot/bios2.jpg)

+ Con la tecla "Enter" pulsamos en cada una de ella y cambiamos su valor actual de **"CORE offlining"** a **"Disabled"**
![](https://github.com/aosucas499/lamentablet-vexia/blob/main/boot/bios3.jpg)

Con esta opción que agradecemos al compañero [Jaime](https://github.com/jaimecarrascogarcia), parece que se soluciona el problema de arranque tras reinicio.