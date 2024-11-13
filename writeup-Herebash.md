<img width="503" alt="image" src="https://github.com/user-attachments/assets/0de083db-b059-47bd-822a-f0d37b26e288">


Empezamos realizando un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2**, donde descubrimos los puertos 80, 22

<img width="472" alt="image" src="https://github.com/user-attachments/assets/4320434f-6c51-4b41-8825-c3ba339b9b5d">

Posteriormente examinamos la web, tanto código fuente como el front, y no descubrimos nada

<img width="738" alt="image" src="https://github.com/user-attachments/assets/830b5ac2-e9bb-44c3-b6dc-c334417c2c8c">

Realizamos un **gobuster dir -u 172.17.0.2 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt  -x php,txt,py,html,zip,md**

<img width="388" alt="image" src="https://github.com/user-attachments/assets/bdc244a7-b163-49fc-bcad-6c259e9e1df0">

revisamos todos los directorios, y descubrimos un directorio **http://172.17.0.2/spongebob/upload/** donde descubrimos una imagen

<img width="382" alt="image" src="https://github.com/user-attachments/assets/d72809bf-6e42-48ed-92ce-55f923f63184">

La descargamos y revisamos si tiene algo oculto, **steghide --extract -sf ohnorecallwin.jpg** y nos pide una contraseña que no tenemos

<img width="267" alt="image" src="https://github.com/user-attachments/assets/6addad8f-5ccb-43ce-8650-52f202deb135">

Así que, usaremos **stegseek ohnorecallwin.jpg** donde descubriremos la contraseña, y los archivos que esconde esa imagen

<img width="290" alt="image" src="https://github.com/user-attachments/assets/8da9e1d6-38af-4f1e-93dd-c3f41f054cfb">

Procedemos a descargar su contenido **steghide --extract -sf ohnorecallwin.jpg**, donde descargaremos un archivo **.zip**

<img width="224" alt="image" src="https://github.com/user-attachments/assets/47c40919-12b9-47c4-9ffd-4716e4565e5b">


Como observamos al intentar descomprimir el contenido del **.zip** nos pide una contraseña


<img width="185" alt="image" src="https://github.com/user-attachments/assets/85037cff-60aa-4d89-9d6c-27c6f71bae9e">

Así que, procederemos a usar **zip2john seguro.zip > seguro_hash**, ahora tenemos el hash del archivo zip en un archivo con nombre **seguro_hash**


<img width="195" alt="image" src="https://github.com/user-attachments/assets/c10b2654-62b3-4709-8052-b561c77dda64">


Ahora procedemos a usar el **john seguro_hash -w=/usr/share/wordlists/rockyou.txt** para obtener la contraseña


<img width="377" alt="image" src="https://github.com/user-attachments/assets/816117c7-f0a1-401a-b46f-ad1f17dcf6df">


Una vez tenemos la contraseña vemos el contenido del archivo **.zip** , **unzip seguro.zip**, obteniendo un archivo **secreto.txt**


<img width="201" alt="image" src="https://github.com/user-attachments/assets/84a6e003-15f7-4f29-8752-ab2cbc1efdba">


visualizamos el contenido del archivo **secreto.txt** 


<img width="233" alt="image" src="https://github.com/user-attachments/assets/99bab355-8c16-4686-bc60-a02ff8ff470e">


Llegado a este punto solo nos queda hacer fuerza bruta **hydra -L /usr/share/wordlists/seclists/Usernames/xato-net-10-million-usernames-dup.txt -p aprendemos ssh://172.17.0.2**, donde obtenemos el nombre de un usuario, que usaremos para acceder por ssh.


<img width="479" alt="image" src="https://github.com/user-attachments/assets/56d9b4ad-994e-48a5-9850-155033e7086e">

Ahora que tenemos la contraseña y el usuario, accedemos por **ssh rosa@172.17.0.2**


<img width="334" alt="image" src="https://github.com/user-attachments/assets/386419fc-63cd-47cd-a007-93c4697e831b">


Listamos el directorio actual y encontramos una carpeta sin nombre **~** 


<img width="237" alt="image" src="https://github.com/user-attachments/assets/d4b5b5e9-fb77-4a4e-aa3f-ec3c16aa72ab">


así que vamos a listar el contenido a ver que hay


<img width="427" alt="image" src="https://github.com/user-attachments/assets/9fd9ea58-49e1-4373-b5d3-f7e790e6b56e">

viendo que existen muchos otros directorios, vamos a ejecutar un comando para que nos facilite la tarea **find ./- -type f -exec cat {} \; | grep -v x$** , este comando la primera parte (find ./- -type f) sirve para buscar en la ruta mencionada cualquier archivo, la segunda parte (-exec cat {} \; grep -v x$) esta abusando de esta búsqueda y ejecuta un cat y revisa si tiene contenido, encontrando así el usuario y contraseña de otro usuario.


<img width="433" alt="image" src="https://github.com/user-attachments/assets/2f88459f-6552-49c4-8a92-e2b2f34c790e">


Ahora accedemos como **pedro** con **su pedro** 


<img width="161" alt="image" src="https://github.com/user-attachments/assets/22950fe3-3d05-4cd7-bf0a-6a69cb1c1dd3">


Al listar el directorio de pedro, encontramos algo raro


<img width="294" alt="image" src="https://github.com/user-attachments/assets/247ea219-7ce8-4ff0-8ece-f142d4beb18d">


Como observamos existe un directorio que se llama **...** y dentro de este existe un archivo llamado **.misecreto**


<img width="257" alt="image" src="https://github.com/user-attachments/assets/f524e28d-014b-45e3-8887-8c074e0332c6">

Donde podemos leer un mensaje.


<img width="391" alt="image" src="https://github.com/user-attachments/assets/1924ddc9-9b9c-4af5-b6b4-3ebc64aca769">


Tras revisar media máquina encontre un directorio donde contiene algo interesante **var/mail**


<img width="238" alt="image" src="https://github.com/user-attachments/assets/87331898-b3fd-457d-85b5-02c7d16475d0">

Realizamos un **cat .pass_juan**

<img width="310" alt="image" src="https://github.com/user-attachments/assets/d00811e4-8480-4324-abea-f8ade23fa067">


Nos logeamos como usuario **juan** , **su juan** 


<img width="213" alt="image" src="https://github.com/user-attachments/assets/dd5afdd9-0721-42f1-8272-3857c345a2ac">


Tras listar el directorio de **juan** encontramos un archivo oculto llamado **.ordenes_nuevas**


<img width="242" alt="image" src="https://github.com/user-attachments/assets/049f6cb1-fd91-4ab6-bc9e-6bb5b04473a6">

Tras realizar un **cat .ordenes_nuevas** vemos el siguiente mensaje

<img width="455" alt="image" src="https://github.com/user-attachments/assets/a2554b13-87c9-40a9-b3f8-98cd23c2a8b5">


Como indica el mensaje, debemos de tener la pass de root a mano, lo cual me lleva a pensar en un acceso directo, esto en Unix son llamado **alias**
así que, pruebo con este comando para que me muestre todos los accesos directos existentes.


<img width="475" alt="image" src="https://github.com/user-attachments/assets/746d4501-863a-4065-b758-539ad8332dbc">


Como observamos existe un alias de una **pass='eljefe'** así que intentamos logearnos como **root** con **su root**


<img width="251" alt="image" src="https://github.com/user-attachments/assets/5352709d-9383-41ac-a2d8-5ecc8050ec90">














