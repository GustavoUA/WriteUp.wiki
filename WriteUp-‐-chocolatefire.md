<img width="496" alt="image" src="https://github.com/user-attachments/assets/0c12965a-91bd-465b-9103-edc7737161a8">

Realizamos un nmap 
**map -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2 ** y descubrimos los siguientes puertos.

<img width="281" alt="image" src="https://github.com/user-attachments/assets/0786e658-75b2-4c58-b9c8-5920db46f96e">

Posteriormente analizamos el nmpa y descubrimos que corre un web server en el puerto 9090


<img width="348" alt="image" src="https://github.com/user-attachments/assets/ff6df62c-74da-4d77-b5ad-0f47ff206b13">


accedemos a través de navegador y descubrimos un login donde corre un **openFire 4.7.4** 

<img width="363" alt="image" src="https://github.com/user-attachments/assets/5c41061e-8222-4da9-ae29-30c764cc55b9">

que al buscar en google encontramos un github donde existe una vulnerabilidad (https://github.com/miko550/CVE-2023-32315)
lo descargamos con **git clone https://github.com/miko550/CVE-2023-32315.git**

<img width="304" alt="image" src="https://github.com/user-attachments/assets/c4d8d4ff-d6cf-4dbc-9155-ad70866eac8b">

y seguimos sus indicaciones de uso, **python3 CVE-2023-32315.py -t http://172.17.0.2:9090** , obteniendo un usuario y contraseña válido

<img width="443" alt="image" src="https://github.com/user-attachments/assets/81c75e82-b20a-49c0-9c10-c81d08222422">

Accedemos con ese usuario y contraseña por web y descubrimos los siguientes usuarios 

<img width="952" alt="image" src="https://github.com/user-attachments/assets/0040b8a2-4f67-4e23-8af8-74cc21dc5733">


Donde podemos cambiar la pass y poner una nuestra y así no tenemos que usar ninguna fuerza bruta para averiguarla

<img width="454" alt="image" src="https://github.com/user-attachments/assets/9bbfaa27-9f15-4706-a135-e9c9fd91aa42">

Tras cambiar la pass del usuario "Chocolatitochingon" por una nueva, en mi caso le he puesto "chocolate", procedo a acceder por ssh

<img width="397" alt="image" src="https://github.com/user-attachments/assets/2473712c-54d8-4fa6-98cb-b74b4d0f5d55">

Como vemos ya tengo acceso a la máquina, ahora toca realizar la escalada de privilegios.

<img width="451" alt="image" src="https://github.com/user-attachments/assets/e8c468d3-155d-42b2-945e-0ddea30d078a">

Tras realizar el sudo -l vemos que para escalar privilegios debe ejecutar como usuario "pinguinacio" el binario "dpkg", lo buscamos en GTFOBINS

<img width="357" alt="image" src="https://github.com/user-attachments/assets/d8587790-7c27-4b59-9b2b-8243f761ca35">

y nos indica que debemos de proceder de la siguiente manera

<img width="245" alt="image" src="https://github.com/user-attachments/assets/303fd33c-94d4-4e42-8e9d-40c3aba98020">


Modificandolo ya que debemos hacerlo con el usuario que nos indican

<img width="385" alt="image" src="https://github.com/user-attachments/assets/8092cb2e-1b81-4225-a686-844b336f43bf">


y como observamos ya hemos escalado al usuario "pinnguinacio"

<img width="61" alt="image" src="https://github.com/user-attachments/assets/d4c642c7-d8af-420d-a186-8a751e6d058c">


ahora intentaremos escalar privilegios a root, para ello repetimos el comando sudo -l como se observa a continuación.

<img width="452" alt="image" src="https://github.com/user-attachments/assets/1fa688b1-159b-40c9-8338-0de4e0a2093b">

como observamos, para escalar privilegios a root debemos ejecutar **/bin/bash /home/pinguinacio/script.sh**
lo que haremos es lo siguiente, primero iré a ver que contiene el script.sh que se encuentra en el directorio /home/pinguinacio

<img width="416" alt="image" src="https://github.com/user-attachments/assets/ce254f0e-0330-4e39-91ee-2b62e766dba8">

como observamos es una tarea de backup, así que lo que haré es primero renombrar el archivo **script.sh** por **script1.sh**

<img width="234" alt="image" src="https://github.com/user-attachments/assets/419c370a-9a16-4de2-81ab-7d921e115f18">

Ahora lo que haré es hacer mi script para escalar privilegios, así que tras probar el comando **nano** veo que no me funciona así que lo hice con **echo**, de la siguiente manera **echo ./bash -p > script.sh** 

<img width="363" alt="image" src="https://github.com/user-attachments/assets/c465a1de-7bb0-4ce0-b0c5-13fa1b86026a">


Y por último ejecutaremos el binario como indica, primero me situo en la carpeta **/bin**

<img width="288" alt="image" src="https://github.com/user-attachments/assets/0337b844-556c-42d8-b9c9-364c56200b07">

Y ahora ejecuto el binario, **sudo ./bash /home/pinguinacio/script.sh**

<img width="277" alt="image" src="https://github.com/user-attachments/assets/905ba26d-ebc0-46dd-b32a-a47fcfbb8408">


Y como observamos ya somos root.

<img width="426" alt="image" src="https://github.com/user-attachments/assets/65f5a9b2-9451-4d45-9aac-304ff7c3b6f4">












