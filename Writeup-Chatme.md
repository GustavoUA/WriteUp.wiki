<img width="514" alt="image" src="https://github.com/user-attachments/assets/1759e6a9-25f6-453f-a900-3ada9635f2a2">

Comenzamos con un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2**


<img width="254" alt="image" src="https://github.com/user-attachments/assets/e40899c9-fbf0-4857-820f-e76170cfcfcb">


Al ver el contenido en la url, vemos esta web, una vez analizado el código no vemos nada


<img width="797" alt="image" src="https://github.com/user-attachments/assets/26b6e124-320b-43aa-b8d8-6c598731dd12">


Pero si pinchamos en el botón que pone **chat right now** nos intenta redireccionar a **chat.chatme.dl**


<img width="404" alt="image" src="https://github.com/user-attachments/assets/1a912694-c39d-4f02-9ed6-b928a1267796">


Entonces añadiremos a nuestro archivo **/etc/host/** tanto **chat.chatme.dl**, como **chatme.dl** , si accedemos ahora vemos que aparece esta nueva web


<img width="836" alt="image" src="https://github.com/user-attachments/assets/5fc9dad6-bb32-4b24-8f36-c25ffaa6611c">


Donde al poner el nombre **admin** o cualquier otro se nos habilita con **chat** y si observamos vemos un botón de **browser**


<img width="804" alt="image" src="https://github.com/user-attachments/assets/3b834f42-179e-4cd3-b829-45af73126831">



Hacemos un **dirb http://chat.chatme.dl** para ver que directorio encontramos usando la nueva **url**, como observamos encontramos varias pero la interesante es **uploads** 


<img width="286" alt="image" src="https://github.com/user-attachments/assets/fb7c7583-9e09-4aa9-a7be-8e926923e9d5">


Así que en la ventana de chat, enviaremos un **exploit.pyz** y nos saldrá que se ha enviado correctamente,


<img width="284" alt="image" src="https://github.com/user-attachments/assets/4d25bc11-d3b9-4377-b0fd-b1b9c235d4c4">


Dejaremos nuestra máquina en escucha **nc -lvnp 1234**


<img width="322" alt="image" src="https://github.com/user-attachments/assets/f8c8ee71-6edc-4b1f-a265-290d7562eec3">


Pasado 1 minuto tendremos el acceso a la máquina


<img width="296" alt="image" src="https://github.com/user-attachments/assets/f85428ea-75ef-4f36-90e8-8a9cf2f7e5c4">


Ahora que tenemso el acceso ganado, hacemos un **sudo -l** para ver como escalamos privilegios


<img width="398" alt="image" src="https://github.com/user-attachments/assets/905f4597-9af3-440e-869c-f5c8fe4c0296">
 

Tras buscar información de este binario, solo he encontrado información de que necesitamos crear un archivo en la carpeta **tmp**, con el siguiente contenido **TMP="/bin/bash" :0 | touch $TMP; chmod u+s /bin/bash**


<img width="179" alt="image" src="https://github.com/user-attachments/assets/83adf2ce-a6d0-433c-a33f-9f74cfa0b7c3">


Una vez tenemos el archivo creado, tenemos que ejecutar el binario de la siguiente forma **echo 'test' | sudo procmail -m procmailrc**, sabremos que ha fucionado porque cuando hacemos un **ls** tenemos creado un archivo **pwned.txt** y que si miramos los permisos de este archivo son de **root**, si queremos comprobar los permisos del **/bin/bash** hacemos un **ls -la /bin/bash**

<img width="259" alt="image" src="https://github.com/user-attachments/assets/b4d50c48-1bd8-4bfb-89fd-6384b79ea2c9">
<img width="292" alt="image" src="https://github.com/user-attachments/assets/1001d68d-0a99-4096-a323-49bd1f720f92">


Así que, solo nos queda ejecutar **bash -p** para ser **root**


<img width="260" alt="image" src="https://github.com/user-attachments/assets/09a944b6-2364-404d-a571-1709b66c4fd5">
