<img width="497" alt="image" src="https://github.com/user-attachments/assets/f2d1805f-36ee-427f-855a-67ab287cdbed">

Primero haremos un nmap de la siguiente manera **map -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2** y descubrimos los siguientes puertos.

<img width="320" alt="image" src="https://github.com/user-attachments/assets/8a05dce5-037b-4934-98ae-70ced139e768">

en el puerto 80 podemos ver la siguiente web

<img width="933" alt="image" src="https://github.com/user-attachments/assets/57caeb40-ef8c-492f-98d7-4fcf0bc3d4ee">

se analiza todo el código de forma minuciosa pero no vemos nada sospechoso, así que probamos la técnica de FUZZING pero tampoco descubrimos nada, así que volvemos a la web y vemos un formulario 
 
<img width="223" alt="image" src="https://github.com/user-attachments/assets/da96bdc1-2aa5-4d95-ac21-d6fc1360b7d6">

nos abrimos nuestro Burpsuite y abrimos el navegador asociado al burp, y analizamos la este formulario, 

<img width="586" alt="image" src="https://github.com/user-attachments/assets/045a7f0c-9cbc-4162-86f4-1070ff37ff4d">

Como observamos, vemos un **user-input** dentro, lo cual entendemos que unificará todo los datos y será enviada la petición a traves de este, así que lo pasamos al **REPETER** ya que debemos probar la manera de obtener información desde aqui.
Así que probe con poner "1" y ver que respuesta me daba, hasta que me salio esta, descubriendo de esta manera que, debemos enviar una cadena en base 64

<img width="756" alt="image" src="https://github.com/user-attachments/assets/ba64fed9-5d77-4598-9ae0-a46c590ae336">

Así que ya viendo este funcionamiento probaré con enviar un **cat /etc/passwd** 

<img width="762" alt="image" src="https://github.com/user-attachments/assets/5af4a914-ea7e-4ed9-86d7-7394e19f73ed">

Como vemos, tenemos la lista de usuarios que tiene la máquina, así que probaré en realizar una fuerza bruta sobre el usuario **cachopin**

<img width="302" alt="image" src="https://github.com/user-attachments/assets/1707eb7b-c723-4ba2-911c-822772d5418b">

así que aprovechando que ya tenemos un usuario y una contraseña accederemos por el puerto 22 **ssh cachopin@172.17.0.2**

<img width="462" alt="image" src="https://github.com/user-attachments/assets/adaed13f-90cb-4a2a-833e-7bd7db65204b">

tras revisar la máquina, encontramos un listado de hashes en el siguiente directorio **/home/cachopin/app/personal**

<img width="320" alt="image" src="https://github.com/user-attachments/assets/ce352a8d-71f7-4517-95be-16866f3ea4ad">

intente con john y hashcat pero ninguno pudo descifrarlos, tras bajarme unos cuantos "decoder" de hashes encontré el de PatxaSec.
(https://github.com/PatxaSec/SHA_Decrypt) y tras pasarle su script he descifrado uno de los hashes con este resultado

<img width="483" alt="image" src="https://github.com/user-attachments/assets/e45e888b-b32c-4570-945f-8fab5967b0cd">

Así que he vuelto a analizar que usuarios teniamos en **/etc/passwd** y al ver que solo teniamos a **cachopin** y a **root** he probado la pass encontrada con root, obteniendo la escalada de privilegios correspondiente.

<img width="239" alt="image" src="https://github.com/user-attachments/assets/088eebc3-a24a-423b-a1e8-6119ae0d9797">












