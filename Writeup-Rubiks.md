<img width="538" alt="image" src="https://github.com/user-attachments/assets/3e8b74dd-d8e5-4ff2-8e53-f9a7ef98826e">

Empezamos realizando un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2**


<img width="467" alt="image" src="https://github.com/user-attachments/assets/0cebc028-7d34-4022-bd6c-c7a4308cc6fc">


Observando el analisis de **nmap** debemos añadir nuestra máquina en el fichero **/etc/hosts**


<img width="334" alt="image" src="https://github.com/user-attachments/assets/0f78b146-bd62-4154-970e-385b7e833b9c">
<img width="959" alt="image" src="https://github.com/user-attachments/assets/31bd901e-4401-43e4-acc5-70cb8b0a4b6f">


Tras revisar la web y no ver nada, he realizado un **gobuster dir -u http://rubikcube.dl -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt  -x php,txt,py,html,zip,md**


<img width="411" alt="image" src="https://github.com/user-attachments/assets/89eed57d-8445-44ea-a3a5-f701ee6002b6">
<img width="959" alt="image" src="https://github.com/user-attachments/assets/7891dbfd-2cac-4635-af0d-018990b808e2">


Tras estar analizando la web, solo vemos que **console** es lo unico funcional pero que, muestra una web de que no tenemos permisos o no existe, asi que, copiamos el directorio **/myconsole.php** y lo ponemos en el directorio que tenemos funcional **http://172.17.0.2/administration/myconsole.php**


<img width="852" alt="image" src="https://github.com/user-attachments/assets/d162e31f-35e5-4294-98c4-8152cdd96a74">


Tras probar comandos codificados en URL y base64, sin obtener respuesta, he probado en codificarlo en base32  **echo "whoami" | base32**


<img width="126" alt="image" src="https://github.com/user-attachments/assets/75f3a1e4-be77-4137-a403-4b77218e5325">


Obteniendo como resultado


<img width="461" alt="image" src="https://github.com/user-attachments/assets/e02f8661-3718-4bfc-9e92-1755fe42885c">


Así que, intento ejecutar otro comando pero no funciona, así que recargo la página y veo que de este modo si funciona, ahora realizo un **ls -la** de la siguiente manera **NRZSALLMMEFA====**, observando que tenemos un **id_rsa** 


<img width="586" alt="image" src="https://github.com/user-attachments/assets/94f36c5e-9f82-4a07-ab0b-12fd0ec84751">


Ahora intento ejecutar el id_rsa para poder copiarlo y poder acceder, **cat id_rsa** , **MNQXIIBONFSF64TTMEFA====**


<img width="569" alt="image" src="https://github.com/user-attachments/assets/4cdaaefd-ccfa-400d-bfe7-b7c58ad48d44">


Ahora que ya tenemos un **id_rsa** vamos a intentar ejecutar un **cat /etc/passwd**, de la siguiente manera **MNQXIIBPMV2GGL3QMFZXG53EBI======**



<img width="623" alt="image" src="https://github.com/user-attachments/assets/e02d7520-665b-40b6-a8c6-6e8cc8130413">
<img width="366" alt="image" src="https://github.com/user-attachments/assets/5f7eea53-44db-492f-94ea-27706933b9d2">



Obteniendo un usuario que se llama **luisillo**, así que le doy permisos al id_rsa **chmod 600 id_rsa**



<img width="137" alt="image" src="https://github.com/user-attachments/assets/d5375057-fd50-4241-a424-0ad350448ead">



Ahora entramos como usuario **ssh luisillo@172.17.0.2 -i id_rsa**


<img width="292" alt="image" src="https://github.com/user-attachments/assets/aef4e026-7580-4401-abef-f65d863d0467">



Ahora toca escalar privilegios **sudo -l**


<img width="425" alt="image" src="https://github.com/user-attachments/assets/d3d0ed28-ae6a-4441-8800-040c900a2418">


Tras ver el binario, lo busque en GTFOBINS pero no existe, así que decidí realizar un **cat /bin/cube**


<img width="227" alt="image" src="https://github.com/user-attachments/assets/eea9473f-b4aa-4600-9242-49a3a3d3e3f7">


Veo que si el número es igual a 666 dara número correcto, para comprobarlo ejecuto el script ** sudo /bin/cube**


<img width="310" alt="image" src="https://github.com/user-attachments/assets/ef672e49-cfda-4a0a-a654-186fdde6412d">


Al ver que puedo ingresar cualquier cosa por teclado me aprovecho de este error, busco por google encontrando algo parecido donde indican que 
para ejecutar una bash necesitas realizar el siguiente ejemplo: **a[$(date >&2)]+42**, con lo que, yo lo adapto para escalar privilegios de la siguiente manera **a[$(/bin/bash -p >&2)]+42**


<img width="305" alt="image" src="https://github.com/user-attachments/assets/1b3b289d-b040-4a23-b972-0f4737720126">



























