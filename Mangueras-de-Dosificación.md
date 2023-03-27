# Objetivo
Explorar las relaciones entre los parámetros de diseño del módulo de las mangueras de dosificación usando los diseños de AguaClara Reach en Onshape.

# Retos

Vamos a manipular el diseño del módulo de las mangueras de dosificación para el coagulante. Abre el documento de [Dosing Tubes](https://cad.onshape.com/documents/cb44625fd459c6e864772681/w/e82425fe5f629337311b6212/e/17a9fc0fc98ecf8e7eba79d8?configuration=HL_max%3D0.2%3BQm_max%3D60.0%3BcoagDoseCm_max%3D50.0%3BcoagStockC%3D120.0%3Bip%3DAPP%3BtubeL_max%3D1.5&renderMode=0&rightPanel=variableTablePanel&uiState=641dc554336ae63b243fba44) en Onshape.

Abre la tabla de variables al lado derecho para ver los resultados del diseño.

![tabla de variables](https://github.com/AguaClara/IPSWOT-ES/raw/main/images/coagVariableTable.png). 

En la tabla el número de mangueras es la variable con nombre "N". El largo de las mangueras es la variable con nombre "tubeL".

1. Dado las siguientes entradas predeterminadas ( Caudal de la planta: 60 L/s, Concentración madre: 120 g/L, Dosis maximo: 50 mg/L, Maximo largo de las mangueras: 1.5 m, Maximo pérdida de carga: 0.2 m, socio de implementación: APP)
   1. ¿Cuantas mangueras tiene el módulo? respuesta: 8
   1. ¿Qué tan largos son las mangueras? respuesta: 1.191 m
   1. ¿Cual es el diámetro interno de las mangueras? Se puede seleccionar una manguera y ver la descripción en la lista de componentes a lado izquierda o en la lista de materiales? respuesta: 1/8" 
1. Aumenta el caudal de la planta a 65 L/s. 
   1. ¿Cuantas mangueras tiene el módulo? respuesta: 8
   1. ¿Qué tan largos son las mangueras? respuesta: 1.083 m
   1. ¿Puede explicar porque las mangueras si hicieron más cortas cuando se aumentó el caudal de la planta? Recuerda que la pérdida de carga de la manguera quedó igual. respuesta: Se aumentó el caudal de cada manguera reduciendo el largo de la manguera.
1. Volver a las entradas predeterminadas. Explorar qué pasa si aumenta la pérdida de carga a 0.4 m. Eso podría pasar con caudales mayores que 50 L/s si el LFOM requiere ser más alto.  
   1. Para mantener el flujo laminar en las mangueras como tendria que cambiar el largo de las mangueras si siguen con el mismo diámetro dado el aumento de la pérdida de carga?
   1. ¿Cuantas mangueras tiene el módulo? respuesta: 21
   1. ¿Qué tan largos son las mangueras? respuesta: 0.385 m
   1. ¿Cual es el diámetro interno de las mangueras? respuesta: 1/16"
   1. Puede explicar porque el diseño no escogió usar mangueras de 1/8" y más largas?
   1. Haga un cambio en las entradas que permitirá usar mangueras de 1/8". ¿Qué tan largas son las mangueras? 
1. Haga un diseño para San Francisco de Becerra que tendrá un caudal de 36 L/s y una pérdida de carga de 20 cm.

[[Solución Mangueras de Dosificación]]