# Objetivo
Explorar las relaciones entre los parámetros de diseño del dosificador y confirmar los resultados usando los diseños de AguaClara Reach en Onshape.

# Retos

Vamos a manipular el diseño del modulo de tubos de dosificación para el coagulante. Abre el documento de [Dosing Tubes](https://cad.onshape.com/documents/cb44625fd459c6e864772681/w/e82425fe5f629337311b6212/e/17a9fc0fc98ecf8e7eba79d8?configuration=Qm_max%3D60.0%3BcoagDoseCm_max%3D50.0%3BcoagStockC%3D120.0%3Bip%3DAPP%3BtubeL_max%3D1.5&renderMode=0&rightPanel=customTablePanel&uiState=641db066336ae63b243f2068) en Onshape.

Abre la tabla de variables al lado derecho para ver los resultados del diseño.

![tabla de variables](https://github.com/AguaClara/IPSWOT-ES/raw/main/images/coagVariableTable.png). 

En la tabla el número de mangueras es la variable con nombre "N". El largo de las mangueras es la variable con nombre "tubeL".

1. dado las entradas ( Caudal de la planta: 60 L/s, Concentracion madre: 120 g/L, Dosis maximo: 50 mg/L, Maximo largo de las mangueras: 1.5 m, Maximo pérdida de carga: 0.2 m)
   1. ¿Cuantas mangueras tiene el módulo? repuesta: 8
   1. ¿Qué tan largos son las mangueras? repuesta: 1.191 m
1. Aumenta el caudal de la planta a 65 L/s. 
   1. ¿Cuantas mangueras tiene el módulo? repuesta: 8
   1. ¿Qué tan largos son las mangueras? repuesta: 1.083 m
   1. ¿Puede explicar porque las mangueras si hicieron más cortas cuando se aumentó el caudal de la planta? Recuerda que la pérdida de carga de la manguera quedó igual. repuesta: Se aumentó el caudal de cada manguera reduciendo el largo de la manguera.