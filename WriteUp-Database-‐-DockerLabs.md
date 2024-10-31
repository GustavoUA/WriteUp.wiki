<img width="422" alt="image" src="https://github.com/user-attachments/assets/cc2bf813-5ef2-4f24-92f8-189095440d06">

Primero realizaremos un nmap, de la siguiente manera para descubrir cada puerto y que versión corre por ellas, 
**nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2**
obteniendo el siguiente resultado.

<img width="257" alt="image" src="https://github.com/user-attachments/assets/6dde3479-c0f4-4a23-8f42-a6d06839d652">

Como observamos, el titulo de la propia máquina es "DATABASE" con esta gran pista, nos pondremos manos a la obra por donde estará esta base de datos,
primero al ver el analisis del nmap, observo el puerto 80, con lo que me lleva abrir el navegador y ver que vemos.

<img width="366" alt="image" src="https://github.com/user-attachments/assets/b5bda391-fb4b-4361-8032-f58fed49c6fc">

al ver este portal de login, me viene a la cabeza un ataque de sqlmap, con la siguiente opciones...
**sqlmap -u 172.17.0.2 --forms --dbs --batch**

Donde obtendremos el siguiente resultado.

<img width="203" alt="image" src="https://github.com/user-attachments/assets/aba0dc0a-04e3-47ff-8926-b52844cc8b73">

Como vemos ya hemos realizado una injección de SQL, así que vemos que la BD que nos interesa es "register" para acceder a ella realizamos el siguiente comando.

**sqlmap -u 172.17.0.2 --forms -D register --tables --batch** de este modo obtendremos la siguiente imagen

<img width="161" alt="image" src="https://github.com/user-attachments/assets/52fe5019-1e55-47c7-9d03-ae2586aea97a">


Así que iremos accediendo a la tabla usuario para ver que contiene, **sqlmap -u 172.17.0.2 --forms -D register -T users --columns --batch**

<img width="227" alt="image" src="https://github.com/user-attachments/assets/f73bf25d-4c7a-40d6-b59f-472d6369fc82">

A continuación accederemos a ver que usuario y que password contienen estas columnas, así que ejecutaremos el siguiente comando para descubrirlo
**sqlmap -u 172.17.0.2 --forms -D register -T users -C passwd, username --batch**

<img width="287" alt="image" src="https://github.com/user-attachments/assets/a413baf2-f066-49f9-9199-22dac0985cf4">

Así que nos apuntamos tanto el nombre de usuario como la contraseña por si acaso podamos usarla en algun otro puerto.
Tras intentar acceder por mysql o por ssh con este usuario y contraseña vemos que no funciona, lo cual pruebo en el puerto 80 en el login alojado en la web para ver si nos da algún resultado...

<img width="440" alt="image" src="https://github.com/user-attachments/assets/720544ec-223e-4103-994f-49883c7947e2">

Como observamos no tenemos ningún resultado, lo cual nos lleva a revisar el nmap a ver que información obtenemos.
Descubrimos que tenemos abierto el puerto 445 y que corre un SMB por este, así que probaremos ver que recursos compartidos existen, para ello vamos a ejecutar el siguiente comando **smbclient -L 172.17.0.2 -N**

<img width="397" alt="image" src="https://github.com/user-attachments/assets/b679ff61-58d9-4be6-8616-3f5d1748a7ac">

Aprovechando que vemos un recurso compartido que se llama "shared" vamos a ver que contiene, para ello usaremos el usuario y contraseña encontrada en la base de datos, **smbclient -U dylan%KJSDFG789FGSDF78 //172.17.0.2/shared**

<img width="329" alt="image" src="https://github.com/user-attachments/assets/a358d932-81b4-4be7-aea6-6654799e016b">

vemos un archivo llamado "augustus.txt" procederemos a descargarlo para ver que contiene **get augustus.txt** , y posteriormente realizamos un **cat augustus.txt**

<img width="183" alt="image" src="https://github.com/user-attachments/assets/1144fc6d-1552-42e3-bf25-9684c16071e0">

Obtenemos una pass codificada, así que me apoyaré en la web cracstation para descifrarla.

<img width="763" alt="image" src="https://github.com/user-attachments/assets/b949649b-7619-49af-a248-c6f649d4c33d">

bueno tras descifrar la pass del archivo, me fijo que el archivo tiene un nombre de un posible usuario, así que aprovecharemos para usarlo para acceder por ssh **ssh augustus@172.17.0.2**

<img width="321" alt="image" src="https://github.com/user-attachments/assets/d65b5b37-a1d4-4a11-b311-1c55a31c4732">


ya estamos dentro, así que solo nos queda escalar privilegios, tras probar con sudo su, vemos que el usuario no tiene permisos de ejecución

<img width="378" alt="image" src="https://github.com/user-attachments/assets/74c7ac8d-188a-4d0d-ad36-7e883b3809cf">

Así que aprovecharemos y probaremos con SUID, **find / -perm -4000 2>/dev/null** 

<img width="264" alt="image" src="https://github.com/user-attachments/assets/fb1148c9-ab9d-47a9-8ee4-7b770be34878">

Como observamos tenemos una vulnerabilidad en el SUID env, para escalar privilegios nos dirigiremos a GTFObins y vemos como podemos ejecutarlo como 
usuario root

<img width="205" alt="image" src="https://github.com/user-attachments/assets/2614de8c-0140-4e53-8a8a-eed7d1edc4eb">

tras ejecutar **./env /bin/bash -p** observamos que ya somos root

<img width="231" alt="image" src="https://github.com/user-attachments/assets/09acdd01-de4e-4c15-a0a0-19625b8cbe4a">










