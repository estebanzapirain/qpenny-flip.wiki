## Introducción

QPennyFlip (QPF) es un Serious Game orientado a mejorar la comprensión de los principios de la mecánica cuántica, en particular el principio de superposición.

Está basado en el artículo Quantum games and Quantum Algorithms de David A. Meyer, en el cual el autor presenta un enfrentamiento entre el jugador clásico Capitán Picard (basado en la serie Star Trek) y el jugador cuántico Q.

El juego consiste en lo siguiente: Q mete una moneda en una caja, de modo que no pueda verse, con la cara hacia arriba. Luego, en sucesivos turnos, pasan los jugadores, pudiendo dejar la moneda como está, o darla vuelta: primero Q, después Picard, y luego nuevamente Q. Si la moneda finaliza con la cara hacia arriba, Q gana. Sino, gana Picard.
Aplicando la compuerta cuántica Hadamard, que configura a la moneda en un principio de superposición entre los dos estados, Q gana invariablemente, ya que la compuerta es su propia inversa, por lo que no importa si Picard en su turno la invierte o no.

QPF transporta la dinámica de este juego teórico a un formato de videojuego. El jugador asume el rol de Q, y el adversario (la CPU o un jugador 2) toma el rol de Picard. En QPF, se genera una lluvia de monedas que se invierten de color blanco a negro y viceversa cuando el jugador las toca. El objetivo del jugador es que todas lleguen al fondo de la pantalla en el estado negro.

La dificultad es que existe una banda prohibida en el centro de la pantalla en la que los toques del jugador no tienen efecto sobre la moneda, pero otro jugador (la CPU o un jugador Nº2) puede invertir la moneda y desconcertar al jugador Nº1.

A su vez, existe un power-up (representando la compuerta Hadamard) que brinda invencibilidad al jugador, ya que garantiza que todas las monedas llegarán al fondo de color negro. El power-up provoca que la moneda cambie a un estado de superposición (mitad blanco, mitad negro) en los límites de la zona prohibida.

![](https://upload.wikimedia.org/wikipedia/commons/c/cd/Q_Penny_Flip_coin_path_cases.png)