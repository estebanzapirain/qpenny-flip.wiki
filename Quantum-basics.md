# Qubit

Una introducción accesible a los qubits puede encontrarse en la guía básica de la IBM Quantum Experience:

[The Weird and Wonderful World of the Qubit](https://quantumexperience.ng.bluemix.net/qx/tutorial?sectionId=beginners-guide&page=004-The_Weird_and_Wonderful_World_of_the_Qubit~2F001-The_Weird_and_Wonderful_World_of_the_Qubit)

El modelo para un Qubit es de la forma 

a|0> + b|1>

Donde |0> y|1> son los dos estados posibles para el qubit, y a y b son las **amplitudes de probabilidad** de que el qubit se encuentre en el estado respectivo.

Probabilidad = sqr(amplitud de probabilidad)

Por ejemplo, una probabilidad de 1/2 está dada por una amplitud 1/sqrt(2).

# Compuerta Hadamard

El estado de superposición idemprobable está dado por 1/sqrt(2)|0> + 1/sqrt(2)|1>

La compuerta Hadamard simboliza esta operación:

|0> --> |H| --> 1/sqrt(2)|0> + 1/sqrt(2)|1> --> |H| --> |0>
|1> --> |H| --> 1/sqrt(2)|0> - 1/sqrt(2)|1> --> |H| --> |1>

La compuerta Hadamard es su propia inversa