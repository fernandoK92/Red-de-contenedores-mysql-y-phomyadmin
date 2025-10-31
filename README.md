# Práctica Red de contenedores mysql y phomyadmin

## 1. Título  
Red de contenedores mysql y phomyadmin
## 2. Tiempo de duración  
25 minutos.  

## 3. Fundamentos  

La práctica se basa en el uso de contenedores Docker para desplegar servicios de bases de datos y su administración de manera aislada y reproducible.

Docker permite ejecutar aplicaciones en entornos aislados llamados contenedores, garantizando que funcionen de manera idéntica en cualquier sistema operativo.

MySQL es un sistema de gestión de bases de datos relacional, usado para almacenar, consultar y administrar información estructurada.

phpMyAdmin es una herramienta web que permite administrar MySQL mediante una interfaz gráfica, facilitando la creación de bases de datos, tablas y registros sin necesidad de usar únicamente la línea de comandos.

La comunicación entre contenedores se establece mediante redes Docker, permitiendo que MySQL y phpMyAdmin interactúen de forma segura dentro del mismo entorno virtual.

## 4. Conocimientos previos  

Para realizar esta práctica se requiere:

Conceptos básicos de bases de datos (tablas, registros, relaciones).

Conocimiento de MySQL: creación de bases de datos y usuarios, privilegios y comandos básicos.

Manejo de Docker: creación y gestión de contenedores, redes y volúmenes.

Familiaridad con línea de comandos (Terminal, PowerShell o CMD).

Navegación básica en herramientas web para administrar bases de datos (phpMyAdmin).

## 5. Objetivos a alcanzar  

Objetivo general:

Implementar un entorno de base de datos MySQL gestionado mediante phpMyAdmin en contenedores Docker, para comprender la administración de bases de datos en entornos virtualizados.

Objetivos específicos:

Crear un contenedor MySQL con credenciales y una base de datos inicial.

Crear un contenedor phpMyAdmin y conectarlo al contenedor de MySQL mediante una red Docker personalizada.

Administrar la base de datos desde phpMyAdmin: crear bases de datos, tablas y registros de prueba.

Comprender la configuración de permisos y usuarios en MySQL para garantizar la seguridad y funcionalidad del sistema.

## 6. Equipo necesario  

Computadora con sistema operativo Windows, Linux o macOS.

Docker Desktop o Docker Engine instalado y funcionando.

Navegador web actualizado (Chrome, Edge, Firefox, etc.) para acceder a phpMyAdmin.

## 7. Material de apoyo  
Documentación oficial de Docker: https://docs.docker.com/

Documentación oficial de MySQL: https://dev.mysql.com/doc/

Documentación de phpMyAdmin: https://www.phpmyadmin.net/docs/

Tutoriales de YouTube o blogs sobre Docker + MySQL + phpMyAdmin para referencia visual.

Ejemplos de comandos y configuración de redes, usuarios y permisos vistos en la práctica.
## 8. Procedimiento   
Crear una red personalizada en Docker

Ejecutar el comando para crear una red que permita la comunicación entre contenedores:


<img width="798" height="232" alt="image" src="https://github.com/user-attachments/assets/a21cfc2d-4185-45b9-9632-c9637028eb09" />


Verificar que la red se creó correctamente:

<img width="556" height="167" alt="image" src="https://github.com/user-attachments/assets/7f5cdd79-1e27-4538-bdca-5dab8369c9cf" />


Crear el contenedor MySQL

Ejecutar el contenedor MySQL con las credenciales necesarias y asignarlo a la red:

<img width="1452" height="423" alt="image" src="https://github.com/user-attachments/assets/88cdfcc5-9c09-48a7-ba5f-11e36afabd5f" />


Verificar que el contenedor esté activo:

<img width="1456" height="115" alt="image" src="https://github.com/user-attachments/assets/5779d460-2412-4187-b2bb-e4e53f1c1ee0" />


Crear el contenedor phpMyAdmin

Ejecutar phpMyAdmin conectado a la misma red, sin usuario ni contraseña preconfigurados:

<img width="1452" height="635" alt="image" src="https://github.com/user-attachments/assets/10aea4b6-4f04-471a-9b32-6d541ec40a86" />


Abrir el navegador y acceder a http://localhost:8080


Iniciar sesión con:

Servidor: contenedor_mysql

Usuario: root

Contraseña: 12345


<img width="589" height="293" alt="image" src="https://github.com/user-attachments/assets/0bf5daca-80da-4bd8-aeb7-7bd782b7eb06" />



Crear base de datos y tablas de prueba



En phpMyAdmin, crear la base de datos Fernando_db.


<img width="589" height="336" alt="image" src="https://github.com/user-attachments/assets/7e6a6029-c8af-4a79-93aa-99886d190606" />



Crear una tabla de ejemplo dentro de la base:


<img width="757" height="187" alt="image" src="https://github.com/user-attachments/assets/c747c26c-8c93-4c08-b7a0-9bd1bca33176" />


<img width="1117" height="203" alt="image" src="https://github.com/user-attachments/assets/7589f1c2-e9ef-4203-a40e-f415b9fef8c7" />


Verificar la comunicación entre contenedores

Desde la terminal, conectarse al contenedor MySQL y comprobar tablas:


<img width="1010" height="331" alt="image" src="https://github.com/user-attachments/assets/19aaa40f-bf6d-4076-94f7-55d6196b817f" />


<img width="641" height="337" alt="image" src="https://github.com/user-attachments/assets/5e13022e-91c4-406e-93bd-78f6798614be" />



Terminariamos con la practica de Red de contenedores mysql y phomyadmin


## 9. Resultados esperados:
Red Docker: La red red_mysql permite la comunicación entre contenedores MySQL y phpMyAdmin.

Contenedor MySQL: Inicia correctamente, con la base Fernando_db creada y el usuario root con permisos completos.

Contenedor phpMyAdmin: Accesible desde el navegador, permite iniciar sesión con root y administrar bases de datos sin problemas.

Base de datos y tablas: Se pueden crear bases, tablas y registros de prueba (usuarios) que se reflejan correctamente en MySQL y phpMyAdmin.

Verificación: La información es consistente entre MySQL y phpMyAdmin, confirmando que la comunicación entre contenedores funciona.

## 10. Bibliografias:
Docker Documentation. Docker, Inc. (2025). Docker Overview and Containers. Recuperado de: https://docs.docker.com/get-started/overview/

MySQL Reference Manual. Oracle Corporation (2024). MySQL 8.0 Reference Manual. Recuperado de: https://dev.mysql.com/doc/

phpMyAdmin Documentation. The phpMyAdmin Project (2025). phpMyAdmin User Documentation. Recuperado de: https://www.phpmyadmin.net/docs/

Bozic, D. (2022). Docker for Developers: Build and Ship Applications on Any Platform. Packt Publishing.

Turnbull, J. (2018). The Docker Book: Containerization is the New Virtualization. Leanpub.
