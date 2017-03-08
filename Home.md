# Casos de uso #

* __up__: crea un entorno,con los servicios que se pasen por linea de comandos y las opciones. En caso de ya existir ver nota.
 
* __down__: tira todos los servicios, borra los containers, los docker-compose .. en definitiva elimina TODO EL DIRECTORIO DE COMPILACION. Si nos pasan un servicio, o lista de servicios por linea de comandos tira esos servicios y borra los containers PERO no elimina el entorno. 

* __reset__: down de todo y up de nuevo.  

* __restart__: ejecuta un stop/start a una lista de servicios o a todos

* __reload__: regenera los docker-compose, tira de las imágenes y ejecuta un **docker-compose up**

* __ps__: estado de todo lo instalado

* __task__: Correr un conjunto de tareas en un servicio

## Nota comando up

Si ya existe ese entorno tenemos varias posibilidades:  

 - que nos pasen un servicio que está dentro del entorno: en este caso se recarga el servicio indicado, con las opciones iniciales fusionadas con las nuevas opciones.

 -  que no exista el servicio en el entorno: en este caso el comando casca indicando que ya existe un entorno creado y que no se puede alterar. Sería necesario borrarlo con down y volverlo a lanzar.


# [Generar binarios](https://github.com/prefapp/puzzle/wiki/Generar-binarios)