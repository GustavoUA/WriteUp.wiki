<img width="557" alt="image" src="https://github.com/user-attachments/assets/9b593c80-42ce-4b74-bbdb-4efe250c812a">

Empezamos por un ** nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2**

<img width="283" alt="image" src="https://github.com/user-attachments/assets/1c4e2185-eb54-4f36-95a8-bbc30f59b902">

Después realizamos un **gobuster dir -u http://172.17.0.2 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt,zip**


<img width="342" alt="image" src="https://github.com/user-attachments/assets/db00ff2e-176b-4ea8-b1da-4c4e791cdf88">


veo que corre un Worpress pero, cuando acceso a cualquier web que hemos encontrado nos redirige a index, pero esto no sucede cuando lo hago a directorio, pero al revisarlos no encuentro nada o estan en blanco, asi que hago un **dirb http://devil.lab/wp-content/**


<img width="308" alt="image" src="https://github.com/user-attachments/assets/f422a887-dbaf-47ac-8672-700b1439b76e">
<img width="358" alt="image" src="https://github.com/user-attachments/assets/af29f242-4148-4c9f-9d79-fa8407d959dc">


Tras ver los directorios descubiertos, vemos interesante **backdoor** y **uploads** tras acceder al **backdoor** (**http://devil.lab/wp-content/plugins/backdoor/**


<img width="593" alt="image" src="https://github.com/user-attachments/assets/84a06502-6cf0-45ce-9edf-5b785e53f56e">


Así que aprovechamos para subir el **php-reverse-shell** con la ip modificada y el puerto. Preparo mi máquina en escucha **nc -lvnp 1234**


<img width="313" alt="image" src="https://github.com/user-attachments/assets/3dc51f35-0b05-41fe-95fd-115f3780f84a">


Cuando accedemos al directorio **uploads** vemos el exploit que hemos subido, ya solo queda pinchar sobre este y tendremos acceso a la máquina


<img width="523" alt="image" src="https://github.com/user-attachments/assets/c8083517-10b9-4bcc-824e-d7f447d11bfe">


Tras buscar por todos lados algo que me de acceso para escalar privilegios, no encuentro nada, y somos un usuario sin acceso a nada, así que aprovecho 
hago un **cat /etc/passwd** y obtengo dos usuarios



<img width="227" alt="image" src="https://github.com/user-attachments/assets/85b6a744-c81e-4997-b0ef-b669ecc15fff">



Para obtener sus credenciales me situo en la carpeta **/tmp/** y me envio el diccionario **rockyou.txt** y el **Linux-Su-Force.sh**


<img width="145" alt="image" src="https://github.com/user-attachments/assets/316974ee-0fb7-4383-91d1-33d3613e1f38">


le doy permisos **chmod +x Linux-Su-Force.sh** y lo ejecutamos **./Linux-Su-Force.sh lucas rockyou.txt**, obteniendo la contraseña del usuario **Lucas**


<img width="234" alt="image" src="https://github.com/user-attachments/assets/7cf4a106-2603-49d3-9a26-be4239dcdfc2">


Ahora nos logeamos como este usuario **su lucas** y vemos que hay en el directorio **/home/lucas**, vemos un archivo **txt**


<img width="164" alt="image" src="https://github.com/user-attachments/assets/e24eed62-6d3f-42eb-aa3a-d33ddd18c93c">
<img width="373" alt="image" src="https://github.com/user-attachments/assets/e52853d0-ebe3-4b70-be84-1095b0154e84">


Nos da una pista de una carpeta oculta en su directorio, así que realizamos un **ls -la**


<img width="238" alt="image" src="https://github.com/user-attachments/assets/14645546-b172-49b6-83c6-05750a4c861b">


Encontrando el directorio **.game**, accedemos a este y vemos dos archivos 


<img width="143" alt="image" src="https://github.com/user-attachments/assets/2961d856-dd65-4c59-8a57-71586579dd4e">


Abrimos el archivo, **cat game.c**, donde nos indica que debemos de acertar el número para ser **root** indicandonos que ese número es el **7**


<img width="317" alt="image" src="https://github.com/user-attachments/assets/4f66fa4f-471f-4622-8e84-7df384f93838">


Ejecutamos el **EligeOmuere** y le introducimos el número **7**


<img width="248" alt="image" src="https://github.com/user-attachments/assets/c771c93e-e4ab-431f-958f-047d81fcb8f9">


Y ya somos **root**


<img width="177" alt="image" src="https://github.com/user-attachments/assets/d7ba5dc2-a1c0-4cdb-b7d8-a1ab53382ddf">






