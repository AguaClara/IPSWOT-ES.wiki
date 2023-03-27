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

1. Dado las siguientes entradas predeterminadas 
   * Caudal - Flow (L/s): 36, 
   * Rango de elevación de agua - Water Elevation range (m): 0.2
   * Diámetro máximo de la broca - Maximum drill diameter (m): 0.051
   * Mínimo filas - Minimum rows: 5
   * Diámetro nominal máximo - Maximum nominal diameter (inch) : 12
   * Nivel mínimo de agua - Minimum water level (m) : 0.2
   * Espesor mínimo de la pared de la tubería - Minimum pipe wall thickness (mm) : 3
   * Socio de implementación - Implementation partner: APP
   1. ¿Cuantos orificios tiene la fila inferior? Puede contarlos, pero es mejor encontrar el numero en la tabla de variables. respuesta: 16 orificeNPerRow [16, ...]
   1. 
  