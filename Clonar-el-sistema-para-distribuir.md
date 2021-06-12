 ## Creación usb-live clonezilla soporte UEFI

1. Arrancamos con el usb-live de minino del punto anterior ["Instrucciones creación USB live"](https://github.com/aosucas499/lamentablet-vexia/wiki/1.-Instrucciones-creaci%C3%B3n-USB-live) y arrancamos como para una instalación pero sin instalar.

2. Necesitamos tener internet con un cable usb y el teléfono móvil creando un punto de acceso. Al tener conexión introducimos:

        sudo apt-get update
        
        sudo apt-get install clonezilla -y
        
        sudo umount /dev/mmcblk0p14

        sudo umount /dev/mmcblk0p16
        
        sudo clonezilla
        
3. Creamos una copia del disco de la tablet. Necesitaremos un pendrive de más de 32gb que introduciremos en el lateral del teclado y que será el repositorio de imágenes de clonezilla. La imagen local / sources será mmcblk0.
    
    