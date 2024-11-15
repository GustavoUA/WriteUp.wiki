<img width="494" alt="image" src="https://github.com/user-attachments/assets/8d2fa315-d9e7-4f2a-b347-320f05f63780">

Comenzamos realizando un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2**, donde descubrimos puerto **80** y **22**


<img width="472" alt="image" src="https://github.com/user-attachments/assets/6a1bc4e5-e95e-4e54-8a69-348bd421939b">


Accedemos al servicio web alojado y vemos lo siguiente


<img width="421" alt="image" src="https://github.com/user-attachments/assets/64f30c36-c615-44fd-8d6d-cf3411b4c4f2">


Realizamos un **gobuster dir -u 172.17.0.2 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt  -x php,txt,py,html,zip,md **


<img width="307" alt="image" src="https://github.com/user-attachments/assets/bee92776-5eeb-4b8b-a166-6e608796500b">


Accedemos al directorio encontrado



<img width="339" alt="image" src="https://github.com/user-attachments/assets/0f13649e-3aaa-4b85-8d51-096d61970471">


Tras ver esto probaremos realizar un **File Local Inclusion**, para ello procedemos con **http://172.17.0.2/vulnerable.php?page=../../../../../../../etc/passwd**


<img width="955" alt="image" src="https://github.com/user-attachments/assets/0171e969-93b8-43de-ae16-a7d052ff04e0">


Descubiendo así el usuario **chocolate**


<img width="305" alt="image" src="https://github.com/user-attachments/assets/31aa3b97-244a-471f-a886-ef088513fad8">


Tras probar la fuerza bruta con Hydra, vemos que pasado unos 30 minutos que no encuentra la contraseña, así que, investigaremos el Local File Inclusion y veremos si podemos dar con algún archivo interesante. Encontrando en la ruta **http://172.17.0.2/vulnerable.php?page=../../../../../../../etc/apache2/sites-available/sitio.conf** un mensaje que habla de un archivo llamado **archivitotraviesito**


<img width="554" alt="image" src="https://github.com/user-attachments/assets/e191a617-5620-46f4-a81b-33263b08ecf6">


Cuando accedemos, **http://172.17.0.2/vulnerable.php?page=archivitotraviesito** encontramos este mensaje.


<img width="890" alt="image" src="https://github.com/user-attachments/assets/808e5212-486d-48db-994c-0fa285547929">


Como ya tenemos el usuario que antes conseguimos, aqui ya tenemos la contraseña de dicho usuario, ahora solo queda entrar por ssh
**ssh chocolate@172.17.0.2** , con la password **lapasswordmasmolonadelacity**


<img width="382" alt="image" src="https://github.com/user-attachments/assets/c7971b76-bd05-4a8c-89a4-70cf6a7d6943">


Ahora que hemos ganado el acceso a la máquina, nos queda elevar privilegios.**sudo -l**


<img width="430" alt="image" src="https://github.com/user-attachments/assets/a7bccea2-4a7a-4913-81d1-82833f35202f">


Accedemos a la web de **GTFOBINS** y vemos que para elevar privilegios debemos de ejecutar dicho comando de esta forma


<img width="290" alt="image" src="https://github.com/user-attachments/assets/5ee1afaa-31ed-47d3-93b9-1893a1fc511c">


Tras ejecutarlo ya somos **root**


<img width="352" alt="image" src="https://github.com/user-attachments/assets/f91cc2ec-f931-4cba-838d-c6f0d3c10cef">














