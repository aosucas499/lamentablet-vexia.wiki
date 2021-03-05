## Reconstruir el kernel (por ahora la única solución posible para obtener todos los módulos funcionando, generar un kernel que arranque y tenga activados todos los módulos, aunque desconozco todos los módulos necesarios para desarrollar en el kernel)

Descargarmos el kernel que queramos de aquí en format .gz [https://mirrors.edge.kernel.org/pub/linux/kernel/](https://mirrors.edge.kernel.org/pub/linux/kernel/) y ejecutamos:

    sudo apt-get install git build-essential kernel-package fakeroot libncurses5-dev libssl-dev ccache bison flex

    cd Descargas

    tar zxvf linux*

    cd linux*

    cp /boot/config-$(uname -r) .config

    make oldconfig

    make menuconfig (elegir las opciones o módulos nuevos a incluir)

    make clean

    make -j 4 deb-pkg LOCALVERSION=-dre
    
    cd ..
    
    sudo dpkg -i linux-libc*
    
    sudo dpkg -i linux-firmware*
    
    sudo dpkg -i linux-headers*
    
    sudo dpkg -i linux-image*
    
    
 

   