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
Al compilar y ejecutar el programa se abre este Menú Inicial:
![](https://github.com/aigora/twE105-huevos_rotos_con_jamon/blob/master/Images/menu%20de%20inicio.JPG)








- En función de su grupo y de la hora el usuario podrá optar entre 3 opciones:
1. Que el programa señale en el mapa el aula donde el usuario tiene clase a la hora en la que se ha iniciado sesión.
2. Que el programa señale en el mapa el aula o despacho al que el usuario desea dirigirse.
3. Que el programa señale en el mapa el aula en el que el usuario tiene clase a la hora deseada

