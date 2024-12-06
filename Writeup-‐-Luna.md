<img width="763" alt="image" src="https://github.com/user-attachments/assets/4d5ccf9c-15ac-4197-b5ca-1f6d552ee861">


Empezamos realizando un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 192.168.1.164**


<img width="195" alt="image" src="https://github.com/user-attachments/assets/99249dff-91f0-49ec-b7da-73510bdb22a2">


Accedemos a nuestro navegador y ponemos la ip en la url a ver que vemos. Como se observa no tenemos permisos, vamos a ver el puerto 5000, este nos muestra una web con un video y una caja de texto donde pone "ingrese su nombre"


<img width="409" alt="image" src="https://github.com/user-attachments/assets/6c2e047c-f1f7-47f4-b763-d4539303d567">
<img width="791" alt="image" src="https://github.com/user-attachments/assets/03cdd08a-d936-4254-8af0-34af3850393f">

tras analizar el código veo que la caja de **"Ingrese su nombre"** esta disabled, lo cual intuimos que debemos habilitarla y explotarla por este medio siendo un ataque de **SSTI(server side Template Injection)**, para habilitarla debemos de darle botón derecho y darle a **inspeccionar**, y debemos de cambiar **disable** por **enable** y capturarlo con **Burpsuite**


<img width="618" alt="image" src="https://github.com/user-attachments/assets/03ba8d69-52ea-4b30-82e0-d6a5a6291171">


Y posteriormente hacemos la prueba para saber si existe un SSTI, poniendo en burp **{{7*3}}** que es el ejemplo que usan para detectar esta vulnerabilidad


<img width="619" alt="image" src="https://github.com/user-attachments/assets/41340fad-1b48-4ad9-84b2-3a17d9fcd9b9">


Al buscar este tipo de vulnerabilidad en **exploit notes** encontramos el siguiente,


<img width="512" alt="image" src="https://github.com/user-attachments/assets/8f838f66-b2c3-4de5-a025-f817a13a25da">



Donde vemos entre más pruebas que podemos hacerle para asegurarnos de que podemos realizar un ataque **ssti**, pero ademas en el apartado **flask/ninja**, Para asegurarnos probaremos con uno de los comandos que nos ofrece la pagina donde nos debe devolver el **id** del usuario



<img width="390" alt="image" src="https://github.com/user-attachments/assets/9673021f-ee03-47dc-9401-5928499f588c">






<img width="492" alt="image" src="https://github.com/user-attachments/assets/a2859ad8-08ed-49ac-9089-7ea0f48c925f">
<img width="613" alt="image" src="https://github.com/user-attachments/assets/2914ec11-a43f-4f76-8c5a-43b4e39d3a69">


Tras ver que nos devuelve el **id** ahora usaremos en el apartado REVERSE SHELL el segundo enlace modificando la ip y el puerto por el nuestro.
y urlencodeado ya que sino no lo coge


<img width="515" alt="image" src="https://github.com/user-attachments/assets/28be1ba6-b35a-45c8-80d0-098ecd664451">
<img width="312" alt="image" src="https://github.com/user-attachments/assets/16890aca-5e37-45d1-a802-d36fda20ca52">


Una vez urlencodeado, ponemos en escucha nuestro equipo, **NC LVNP 1111** 


<img width="344" alt="image" src="https://github.com/user-attachments/assets/a7f7439a-2e96-4c41-8798-9a72d7422c89">


En Burp enviamos la petición, y nos fijamos que ya tenemos acceso a la máquina victima.


<img width="253" alt="image" src="https://github.com/user-attachments/assets/f7c326cb-87f8-4d27-8411-2741717e896f">


Si listamos **/home** encontramos varios usuarios, con lo que debemos ir escalando privilegios para llegar a root.


<img width="180" alt="image" src="https://github.com/user-attachments/assets/a8307ddd-1352-487f-83be-123f5a72cb73">



En **/var/RODGAR** si hacemos un **ls -la** encontramos **.mysql_history**


<img width="298" alt="image" src="https://github.com/user-attachments/assets/8c3b11cc-4b9c-4838-ba28-3c2551450f47">


Al leer ese archivo encontramos la pass de Admin **cat .mysql_history**


<img width="225" alt="image" src="https://github.com/user-attachments/assets/591d6651-0159-4d6b-b6e0-3b1d61b38f10">


Así que, accedemos por mysql, **mysql -u Admin -p**


<img width="333" alt="image" src="https://github.com/user-attachments/assets/029cb836-4262-4f3b-b890-802d0a630f3b">


mostramos las bases de datos ** show databases;** , posteriormente **use rodgar;**, **show tables;**, y por último **select * from users**


<img width="337" alt="image" src="https://github.com/user-attachments/assets/97593516-e4a9-4f16-8472-cd923079a4a0">
<img width="218" alt="image" src="https://github.com/user-attachments/assets/38849322-189a-41c3-8ef3-1b4465807f9e">


Una vez tenemos el usuario **juan** desencriptaremos su pass. **echo "YzBvW1VrbU0yTVRSVGU4QGpOLk0oOWIK" | base64 --decode**


<img width="322" alt="image" src="https://github.com/user-attachments/assets/d41df7f5-f3ed-4ba0-8612-4bf2f6705e92">


Nos logeamos como juan **su juan**


<img width="226" alt="image" src="https://github.com/user-attachments/assets/73585c6f-c1c8-4b80-88d0-966ec2001786">



Donde si vamos a **home/juan** encontramos la bandera usuario.



<img width="203" alt="image" src="https://github.com/user-attachments/assets/47f4bf61-1d70-4a71-9166-1ebd1fbf05a7">



Como tenemos varias pass en el archivo **password.txt** en **/home/juan** podemos usar el script de Mario, **Linux-Su-Force.sh**
ponemos nuestro equipo en modo servidor de resursos **python -m http.server 8003**,  y posteriormente usaremos el script **bash Linux-Su-Force.sh jose password.txt**


<img width="335" alt="image" src="https://github.com/user-attachments/assets/52de33c1-9949-4192-9734-34c5631f7b77">
<img width="270" alt="image" src="https://github.com/user-attachments/assets/111084ca-d0b1-4173-a339-93dd3ea8fd61">


Ya que tenemos la pass de jose nos logeamos como jose, **su jose** y vemos su id


<img width="271" alt="image" src="https://github.com/user-attachments/assets/4fcc2ce9-4b29-4159-84a9-898d328869ef">


tras buscar info en internet encuentro esto **https://red-orbita.com/?p=11742** donde explica como escalar privilegios 


ejecutamos este comando primero **docker run -v /:/mnt --rm -it alpine chroot /mnt sh** de esta forma montamos el contenedor


<img width="380" alt="image" src="https://github.com/user-attachments/assets/b990234f-e52c-457e-94fd-f9e711e0bd9d">


Ahora ejecutamos el comando **chmod +s /bin/bash**, de esta forma le damos permisos de propietario a **/bin/bash**


<img width="276" alt="image" src="https://github.com/user-attachments/assets/da5a3d27-5063-4001-842a-88e5674e3e89">


Ahora ejecutamos **bash -p** y ya seremos root.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/2a7e1801-3cf6-4ffa-893b-e4f049912d41">
<img width="287" alt="image" src="https://github.com/user-attachments/assets/f4001008-5061-479e-a485-17d6f82b2948">


Ahora buscaremos la flag root, que se encuentra en **/root/root.txt**



<img width="146" alt="image" src="https://github.com/user-attachments/assets/b6901a86-10b7-459e-b831-486442a208fc">




















