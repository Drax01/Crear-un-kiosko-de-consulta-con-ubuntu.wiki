Welcome to the Crear-un-kiosko-de-consulta-con-ubuntu wiki!

Autor: José Daniel Cardona Nogueira

# Introducción

La idea es utilizar un equipo de bajo recursos que sea todavía funcional y poderlo aprovechar un tiempo más, en este caso mi proyecto es usarlo como un kiosko de consulta utilizando el navegador web con un sistema operativo moderno que no consuma muchos recursos de la maquina y sea cómodo para el usuario.

# 1. Sistema Operativo

El sistema operativo que voy a utilizar es un GNU/Linux, los linux en general son livianos lo que los hace pesados son las aplicaciones que corra en segundo plano y el escritorio que tiene instalado, así que instalare Ubuntu, pero cambiando el escritorio, un escritorio recomendado es: Xfce, para instalarlo utilice los siguientes comandos:

sudo apt update

sudo apt install xfce4

sudo apt install -f

cierre sesión, seleccione el escritorio xfce y loguese, para ver como se realiza este procedimiento recomiendo la siguiente URL: https://www.youtube.com/watch?v=g4GTL3U9pw8 del canal de Ana Santos.
Listo ya tenemos un sistema operativo actualizado y liviano para nuestro proyecto.

# 2. Quitar salvapantallas

Vamos a quitar el salva pantalla para que siempre se mantenga activo nuestro kiosko de consulta, el comando a ejecutar es:

sudo apt-get remove gnome-screensaver

# 3. Quitar hibernación del sistema

Adicionalmente vamos a deshabilitar la hibernación  automática de ubuntu, vamos a /configuración del sistema/energía y en los campos:

- Suspender cuando esté inactivo: No suspender 

# 4. Iniciar navegador web

Cree un usuario que se llama Biblioteca, para que las personas que realicen las consultas siempre tengan activo y disponible el navegador web en el escritorio vamos a crear el siguiente script:

#!/bin/bash

#Realziardo por: José Daniel Cardona Nogueira

#Utilizamos for para mantener el proceso vivo y se ejecute en pantalla completa

for i in {1..10000};do chromium-browser --app=http://www.google.com --start-fullscreen;done

## Nota: cambie la url facebook por la url que usted requiere.

guardamos nuestro script puede ser con el nombre kiosko.sh y lo copiamos en la raíz de la carpeta personal del perfil del usuario que en este caso seria el de Bilbioteca,recuerde darle permisos de ejecución con el comando:

chmod +x kiosko.sh

debemos tener en cuenta la ruta del script, como ejemplo este quedaría de la siguiente manera:

/home/biblioteca/kiosko.sh

Ahora vamos añadirlo a la configuración del inicio del sistema operativo para cuando inicie el computador ejecute el script y mantenga activo el proceso.

para esto vamos al Dash, escribimos en su buscado la palabra clave "inicio" nos aparecerá la aplicación "Aplicaciones del inicio"

clic en "Añadir", en "Nombre" podemos colocar cualquier nombre, en este caso para identificarlo le colocare "kiosko" en "Orden" digitamos lo siguiente:

nohup "/home/biblioteca/kiosko.sh" &

clic en "Añadir" y finalizamos con "Cerrar"

Reiniciamos el computador y se ejecutara automáticamente el navegador web; google chrome y si el usuario lo cierra se abrirá automáticamente solo y siempre en pantalla completa.

si no funciona, pruebe en la ruta no colocar las comillas ("")quedando simplemente así:

nohup /home/biblioteca/kiosko.sh &

Listo, ya depende de su creatividad que tipo de aplicación web correrá en el equipo.