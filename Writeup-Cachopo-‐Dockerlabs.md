<img width="497" alt="image" src="https://github.com/user-attachments/assets/f2d1805f-36ee-427f-855a-67ab287cdbed">

Primero haremos un nmap de la siguiente manera **map -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2** y descubrimos los siguientes puertos.

<img width="170" alt="image" src="https://github.com/user-attachments/assets/8a05dce5-037b-4934-98ae-70ced139e768">

en el puerto 80 podemos ver la siguiente web

<img width="933" alt="image" src="https://github.com/user-attachments/assets/57caeb40-ef8c-492f-98d7-4fcf0bc3d4ee">

se analiza todo el código de forma minuciosa pero no vemos nada sospechoso, así que probamos la técnica de FUZZING pero tampoco descubrimos nada, así que volvemos a la web y vemos un formulario 
 


