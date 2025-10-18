# 🐳 Hoja de Trabajo - Docker Compose: Flask + PostgreSQL

Marta Y Evan :)

Este proyecto implementa una aplicación web multi-contenedor usando Docker Compose que integra:

Estructura del proyecto y comando: docker compose up -d y docker ps
<img width="1102" height="632" alt="image" src="https://github.com/user-attachments/assets/ca8df4d6-4eb5-4adb-85ba-87b611e2445a" />

Contenedor de docker
<img width="1580" height="853" alt="image" src="https://github.com/user-attachments/assets/0ecd584e-6917-43ae-97d9-6f9899382df1" />

Imagenes de Docker
<img width="1592" height="902" alt="image" src="https://github.com/user-attachments/assets/2a6177b8-5ac5-418b-bc11-76dee1293ab5" />

comando: curl http://localhost:8080/list
<img width="1095" height="633" alt="image" src="https://github.com/user-attachments/assets/5f4dc2a5-c652-4bcc-a200-7a8992d36848" />

Preguntas:
1. ¿Por qué es mejor usar variables de entorno que hardcodear credenciales?}
   R/ Porque es una mejor práctica para almacenar datos como contraseñas o tokens que pueden ser vulnerados ya que no son mostrados al publico y fuera del código fuente.
   
2. ¿Qué ventaja ofrece Docker Compose frente a ejecutar contenedores por separado?
   R/ Los contenedores por separado utilizan más tiempo, mientras que con docker compose es más facil y rápido por como se define y administra varios contenedores como un solo servicio. 
   
3. ¿Qué sucede si eliminas el volumen db_data?
   R/ El volumen garantiza la persistencia de la información incluso si los contenedores se detienen o se eliminan.


