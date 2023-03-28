# Objetivo

Explorar las relaciones entre los parámetros de diseño del LFOM usando los diseños de AguaClara Reach en Onshape.

# Retos

Vamos a explorar el diseño del LFOM (medidor lineal de caudal). Abre el documento de [LFOM]() en Onshape.

Abre la tabla de variables al lado derecho para ver los resultados del diseño. Aquí hay algunas variables claves con sus definiciones.
* HL_max - perdida de carga actual con el caudal de diseño.
* ND - diámetro nominal del tubo
* orificeD - diámetro de los orificios
* rowB - distancia entre orificios en el sentido vertical (centro a centro)
* rowN - numero de filas de orificios
* orificeNPerRow - matriz de numero de orificios en cada fila
* orificePerRowN_max - numero máximo de orificios en una fila dado la circunferencia del tubo

Dado las siguientes entradas predeterminadas 
   * Caudal - Flow (L/s): 36, 
   * Rango de elevación de agua - Water Elevation range (m): 0.2
   * Diámetro máximo de la broca - Maximum drill diameter (m): 0.051 (2")
   * Mínimo filas - Minimum rows: 5
   * Diámetro nominal máximo - Maximum nominal diameter (inch) : 12
   * Nivel mínimo de agua - Minimum water level (m) : 0.2
   * Espesor mínimo de la pared de la tubería - Minimum pipe wall thickness (mm) : 3
   * Socio de implementación - Implementation partner: APP
1. ¿Cuál es el rango real de elevaciones de agua según el variable HL_max? respuesta: 0.2 m
1. ¿Cuantos orificios tiene la fila inferior? Puede contarlos, pero es mejor encontrar el numero en la tabla de variables. respuesta: 16 orificeNPerRow [16, ...]
1. ¿Cuantos orificios máximo podría tener una fila?
1. ¿Es menor el numero de orificios actuales que el numero máximo?
1. ¿Que es el diámetro actual de la broca en pulgadas?
1. Porque es que el diámetro actual de la broca es menor que el diámetro máximo de la broca (0.051 m)? 
1. Buscaste en tu caja de herramientas y encontraste que la broca con máximo diámetro que tengas es de 1/2". Cambia el diseño para usar este broca. Se puede entrar 0.5 inch directamente en las configuraciones. ¿Que opinas de este diseño? ¿Puede explicar porque este diseño es un fracaso?
1. Un posible opción es aumentar el numero de filas para así tener mas area disponible para que salga el agua. Aumenta el numero de filas a 10. ¿Cuáles son las ventajas y desventajas de este diseño?
1. Aumenta el tamaño máximo de la broca a 2" y aumenta el caudal a 60 L/s. Dado el máximo diámetro de tubo disponible, este diseño opta por aumentar el rango de elevación del agua para acomodar el alto caudal ¿Cuál es el rango real de elevaciones de agua según el variable HL_max?
1. Haga algunos cambios al diseño para explorar los resultados y escribe algo que aprendiste.

[[Solución LFOM]]