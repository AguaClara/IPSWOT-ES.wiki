# Objetivo

Explorar las relaciones entre los parámetros de diseño del LFOM usando los diseños de AguaClara Reach en Onshape.

# Retos

Vamos a explorar el diseño del LFOM (medidor lineal de caudal). Abre el documento de [LFOM]() en Onshape.

Abre la tabla de variables al lado derecho para ver los resultados del diseño. Aquí algunos variables claves.
* HL_max - perdida de carga con el caudal de diseño.
* ND - diámetro nominal del tubo
* orificeD - diámetro de los orificios
* rowB - distancia entre orificios en el sentido vertical (centro a centro)
* rowN - numero de filas de orificios
* orificeNPerRow - matriz de numero de orificios en cada fila
* orificePerRowN_max - numero máximo de orificios en una fila dado la circunferencia del tubo

Dado las siguientes entradas predeterminadas 
   * Caudal - Flow (L/s): 36, 
   * Rango de elevación de agua - Water Elevation range (m): 0.2
   * Diámetro máximo de la broca - Maximum drill diameter (m): 0.051
   * Mínimo filas - Minimum rows: 5
   * Diámetro nominal máximo - Maximum nominal diameter (inch) : 12
   * Nivel mínimo de agua - Minimum water level (m) : 0.2
   * Espesor mínimo de la pared de la tubería - Minimum pipe wall thickness (mm) : 3
   * Socio de implementación - Implementation partner: APP
1. ¿Cuantos orificios tiene la fila inferior? Puede contarlos, pero es mejor encontrar el numero en la tabla de variables. respuesta: 16 orificeNPerRow [16, ...]
1. ¿Cuantos orificios máximo podría tener una fila? respuesta: 20 orificePerRowN_max
1. ¿Es menor el numero de orificios actuales que el numero máximo? respuesta: si
1. ¿Que es el diámetro actual de la broca en pulgadas? respuesta: 0.0381 m = 1.5" orificeD
1. Porque es que el diámetro actual de la broca es menor que el diámetro máximo de la broca (0.051 m)? respuesta: El diámetro máximo es mayor que el espacio para una fila (20 cm/5 filas es 4 cm)
1. Busca en tu caja de herramientas y encuentras que la broca con máximo diámetro es de 1". Cambia el diseño para usar este broca. ¿Cuantos orificios tiene la fila inferior? respuesta: 29

the following doesn't seem helpful
1. ¿Cuantos orificios máximo podría tener una fila? respuesta: 29 orificePerRowN_max
1. Eso significa que no había espacio para todos los orificios en la primera fila y resulta que el caudal no es lineal con profundidad hasta que el nivel de agua es saliendo de la segunda fila. Si quiere poder medir un caudal aun menAumenta el numero de filas para ver si puedes encontrar un diseño en lo cual el numero de orificios en la primera fila es menos que el máximo. Cuantas filas recomiendas?
  