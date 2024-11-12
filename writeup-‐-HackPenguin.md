<img width="494" alt="image" src="https://github.com/user-attachments/assets/d076c096-cf99-4488-803b-e67c2cc925c5">


Empezamos con un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2**, donde descubrimos los puertos y sus versiones.

<img width="472" alt="image" src="https://github.com/user-attachments/assets/ea2e732b-b6fd-46f8-930e-6c4add4d5c79">

Accedemos a la web y vemos la página de apache

<img width="596" alt="image" src="https://github.com/user-attachments/assets/e7d0f4d3-dc38-4189-a7d2-4882b38dd20e">

con lo que haremos un **gobuster dir -u 172.17.0.2 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt  -x php,txt,py,html,zip,md**

<img width="377" alt="image" src="https://github.com/user-attachments/assets/5eb5b1db-b151-400b-9e03-4540786b4243">

donde descubrireos un directorio que se llama **penguin.html** que si accedemos a este en el navegador veremos lo siguiente.

<img width="813" alt="image" src="https://github.com/user-attachments/assets/549396f8-b7ec-46de-8362-7b8259f6791f">

revisamos el código fuente pero no vemos nada, así que nos guardamos la imagen del pinguino y miramos si tiene algo oculto.

<img width="275" alt="image" src="https://github.com/user-attachments/assets/3fdcdcad-2a57-4f73-ad29-5010182fc47b">

como observamos nos pide una contraseña que no tenemos así que usaremos **stegseek** de la siguiente manera **stegseek penguin.jpg /usr/share/wordlists/rockyou.txt** descubriendo la contraseña del archivo.

<img width="311" alt="image" src="https://github.com/user-attachments/assets/a0ebfa9d-6b82-425d-ae41-d6d8b4c0a29f">

ya con la contraseña descargamos el archivo que contiene esa imagen **steghide --extract -sf penguin.jpg**


<img width="175" alt="image" src="https://github.com/user-attachments/assets/5978db82-db81-411f-84a9-b2de234c3f63">


como observamos tenemos una base de datos de **keepass** pero no tenemos la pass de esta base de datos, así que, usaremos keepass2john para descubrirla **keepass2john penguin.kdbx > hash**

<img width="178" alt="image" src="https://github.com/user-attachments/assets/33c0c5ff-9c28-455a-9bc0-bc2cd69cbe90">

ahora que tenemos el **hash** usaremos **john hash -w=/usr/share/wordlists/rockyou.txt**

<img width="380" alt="image" src="https://github.com/user-attachments/assets/a43468f0-de54-4a4f-8797-3726cfb63562">


Ahora que tenemos la contraseña ya podemos abrir la base de datos con keepass y descubrir el contenido. Como observamos tenemos un usuario y una contraseña


<img width="440" alt="image" src="https://github.com/user-attachments/assets/cacbeb40-adc2-4987-ae04-46933f9c6de2">
<img width="330" alt="image" src="https://github.com/user-attachments/assets/0a657159-e38e-4126-9f33-dc59026d95cc">


Ahora usaremos ese usuario y contraseña para acceder por **ssh** recuerda que el usuario es **penguin** 


<img width="306" alt="image" src="https://github.com/user-attachments/assets/33bdf126-846a-4aa1-8825-2c6ad080f0fe">


una vez dentro vamos a ver como escalamos privilegios, así que procedemos con **find / -perm -4000 2>/dev/null** pero no vemos nada, probamos **sudo -l** y tampoco, listamos el directorio actual, y vemos dos **archivos** un **script.sh** y un **archivo.txt** así que vemos el contenido del **archivo.txt**

<img width="179" alt="image" src="https://github.com/user-attachments/assets/8fc55506-5ad0-47c7-abe3-3fd20c07bd4e">

ahora vemos el contenido del **script.sh**

<img width="191" alt="image" src="https://github.com/user-attachments/assets/2bdc7712-2076-41c1-afb6-7a7aefc9128c">

y vemos que permisos existen sobre estos archivos

<img width="274" alt="image" src="https://github.com/user-attachments/assets/3ec5d582-55a9-4f02-a1c1-7386ce74009d">

descubrimos que el **script.sh** que de forma automatizada crea el archivo **archivo.txt** y como tenemos permisos para ejecutarlos y escribir sobre estos, editaremos el **script.sh** para elevar privilegios **chmod u+s /bin/bash**, guardamos y esperamos un poco.

<img width="281" alt="image" src="https://github.com/user-attachments/assets/5d9ecec6-fdd1-4ac8-a3e2-54f8c4b323ed">


tras esperar unos minutos realizamos un **ps -h** y veremos el SUID **/bin/bash** en los procesos.


<img width="308" alt="image" src="https://github.com/user-attachments/assets/a9e8712c-dc79-4273-ab05-fd250540d1d8">

así que solo nos queda poner **bash -p** y debemos ser root para comprobarlo hacemos un **whoami**


<img width="272" alt="image" src="https://github.com/user-attachments/assets/fedb9bd5-c0c7-481a-a0e5-dc55fa382c5a">































