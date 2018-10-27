# Planificación y administración

### a) Lista de features e historias de usuario:
[Historias de Usuario](https://drive.google.com/open?id=1Va2SWrzJSig6rse0yFI-GgFMQKiWQzArdxlbgybkGNU)
### b) Distribución de historias de usuario por criticalidad:
[Historias de Usuario por Criticalidad](https://drive.google.com/file/d/1CBF5W3WP-imjwQEWzTwSU03P7hkVH6uq/view?usp=sharing)
### c) Plan de iteraciones que agrupan cada bloque de historias de usuario (Desarrollo incremental):
[Plan de Iteraciones de Historias de Usuario](https://drive.google.com/file/d/1f4udSONM3HgXgjaAXpaSG8jXXY-OkMJm/view?usp=sharing)
### d) Descomposición de cada user story en tareas:
[Descomposicion en tareas](https://drive.google.com/file/d/1c92EjnOgJRvB8yJlxOP30IxdyYxinYHd/view?usp=sharing)
### e) Asignación de tareas a cada miembro:

1. David Quesada:
     - Parte de la realización de funciones para envío y correspondencia de datos entre servidor y cliente/interfaz gráfica.
     - Parte de elaboración de lógica y diseño del intefaz gráfico.
  - Clases:
     - DataExchange
  - Objetivos Generales:
     - Implementar algunas de las funciones necesarias para comunicar el servidor con la interfaz gráfica y viceversa.
     - Diseñar y desarrollar parte de la interfaz gráfica, así como la lógica.

2. Jonathan Gonzalez:
     - Manejo de listas enlazadas, tanto desordenadas y ordenadas. Deserializacion de JSON del Cliente
  - Clases:
     - ListSerializer
     - Rearranger
  - Objetivo General:
     - Recibir una lista enlazada de parte del servidor y descomponerla para ser utilizada en pantalla
     - Realizar el logback del lado del cliente

3. José Adrián Trejos:
     - Lógica del servidor, incluye creacion de lista de Dragones según ronda, algoritmos de ordenamiento y el servidor en liberty
  - Clases:
     - Server
     - RandomAgeGenerator
     - RandomNamegenerator
     - ArbolBinario
     - NodoAB
     - List
     - Nodo
     - ArbolAVL
     - NodoAVL
     - Dragon
     - RestAplication
     - ListaResourses

  - Objetivo General:
     - Crear la lógica del servidor para que este sea capaz de crear una lista con dragones, además de poder recivir una lista y ordenarla en la forma que se le pida. Este servidor se crea por medio de un restApi de Liberty

4. Viviana Villalobos Valverde:
     - Manejo de toda la interfaz gráfica, así como la lógica de los personajes y sus habilidades
  - Clases:
     - Main
     - Sprite
  - Objetivos Generales:
     - Crear la interfaz de usuario.
     - Crear a todos los personajes.
     - Manejar todos los movimientos del jugador y cada dragón (cuando disparar, cuando está muerto, movimiento a atacar).
     - Mostrar en pantalla toda la información correspondiente a cada uno de los dragones de la oleada.
