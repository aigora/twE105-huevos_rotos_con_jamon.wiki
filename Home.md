# **Objetivo**
- Ayudar al alumno a orientarse en la ETSIDI

# **Contenido del trabajo**
- Planos de la ETSIDI, con flecha interactiva mostrando el aula/despacho deseado.
- Base de datos que almacena los datos de los alumnos inscritos.
- Al final no conseguimos implementar las librerías necesarias para proyectar el plano en C.

# **Funcionalidades Implementadas**
- Tras compilar y ejecutar el programa, aparece un Menú de Inicio con 4 opciones:

**1. Nuevo usuario** : En caso de que el alumno no se haya registrado, podrá hacerlo pulsando la tecla 1.
**2. Iniciar Sesión** : En el caso de que ya se haya registrado, podrá iniciar su sesión pulsando la tecla 2.
**3. En qué consiste** : Si el alumno desea recibir mas información sobre la utilidad y funcionalidades del programa, podrá hacerlo pulsando la tecla 3
**4. Exit** : Finalmente si el usuario desea salir del programa podrá hacerlo simplemente pulsando la tecla 4

**1.1 Nuevo usuario**

Tras pulsar la opción de Nuevo usuario, el programa le pedirá al alumno su nombre, apellido, número de matrícula y grado.
Después de rellenar los datos, el usuario será reconducido por el programa al menú de inicio donde podrá iniciar sesión con sus datos.

**2.1 Iniciar Sesión**

Al elegir la opción de Nuevo usuario, el programa pedirá el número de matrícula del alumno.
Después de introducirlo, el alumno tendrá la opción de ver sus datos, preguntarle al programa dónde tiene clase, sus tutorías con sus profesores, preguntarle el día y la hora al programa y finalmente la opción de volver al menú principal.

**3.1 En que consiste**

Cuando el alumno elige esta opción, se desplegara en la pantalla un texto explicativo del programas y sus funcionalidades.

**4.1 Exit** 

Esta opción permite al alumno cerrar el programa.

# **Tutorial**
- Al compilar y ejecutar el programa se abre este Menú Inicial:
![](https://github.com/aigora/twE105-huevos_rotos_con_jamon/blob/master/Images/menu%20de%20inicio.JPG)


- Si el alumno elige la opcion de nuevo usuario, aparece la siguiente ventana que podra rellenar comodamente con sus datos
![](https://github.com/aigora/twE105-huevos_rotos_con_jamon/blob/master/Images/nuevo_usuario_rellenando_datos.JPG)

- A continuacion, le aparecera una nueva ventana preguntado al alumno su carrera, que debera elegir pulsando el numero correspondiente a su carrera

![](https://github.com/aigora/twE105-huevos_rotos_con_jamon/blob/master/Images/nuevo_usuario_rellenando_carrera.JPG)

- Despues de Registrarse, el alumno sera reconducido al menu de Inicio. Para acceder a su perfil tiene que iniciar sesion, pulsando en la tecla 2 y le aparecera la siguiente ventana donde escribira su numero de matricula
![](https://github.com/aigora/twE105-huevos_rotos_con_jamon/blob/master/Images/al_iniciar_sesion.JPG)

- Tras introducir su numero de matricula, se desplegara su menu personal donde podra acceder a diferentes funcionalidades:
![](https://github.com/aigora/twE105-huevos_rotos_con_jamon/blob/master/Images/despues_de_meter_los_datos_en_el_inicio_de_sesion.JPG)

- Si el alumno desea ver su ficha con sus datos, tendra que pulsar en la tecla 1, a continuacion le aparecera la siguiente ventana:

![](https://github.com/aigora/twE105-huevos_rotos_con_jamon/blob/master/Images/tras_clicar_en_la_opcion_ver_mi_ficha.JPG)

- Si el alumno desea saber que clase tiene, y a que hora, tendra que pulsar la tecla 2 y le aparecera la siguiente ventana en funcion de su clase y matricula

![](https://github.com/aigora/twE105-huevos_rotos_con_jamon/blob/master/Images/donde_hay_clase.JPG)

- Si el alumno desea saber que dia y hora es, pulsará la tecla 4:

![](https://github.com/aigora/twE105-huevos_rotos_con_jamon/blob/master/Images/tras_clicar_en_la_opcion_ver_hora_y_dia.JPG)

- Volvemos al Menu Inicial, si un alumno desea iniciar sesion con un numero de matricula que no ha sido registrado, el 
programa no le deja avanzar y lo manda de vuelta al menu de inicio:

![](https://github.com/aigora/twE105-huevos_rotos_con_jamon/blob/master/Images/al_iniciar_sesion_con_un_numero_matricula_no_registrado.JPG)

- Todvia en el Menu Inicial si un alumno intenta crear un nuevo usuario con un numero de matricula ya registrado el 
programa no le deja avanzar y lo manda de vuelta al menu de inicio:

![](https://github.com/aigora/twE105-huevos_rotos_con_jamon/blob/master/Images/si_intentas_crear_un_nuevo_usuario_y_ya_existe_para_ese_numero_de_matricula.JPG)

- En el Menu Inicial, si el alumno, intrigado por el programa que esta utilizando, desea obtener mas informacion sobre este ultimo, tendra que pulsar en la tecla 3y le aparecera una ventana con un mensaje explicativo:

![](https://github.com/aigora/twE105-huevos_rotos_con_jamon/blob/master/Images/al_darle_a_la_opcion_en_que_consiste.JPG)


