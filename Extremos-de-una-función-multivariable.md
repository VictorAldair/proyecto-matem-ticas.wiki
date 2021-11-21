# ¿Qué son los extremos de una función multivariable?

Una función z= f(x,y) tiene un máximo (mínimo) en un punto P(Xo,Yo) si el valor de la función en este punto es mayor (menor) que su valor en cualquier otro punto X(x,y) de algún entono de P.
Si una función diferenciable z= f(x,y) alcanza un extremo en el punto P(Xo,Yo) entonces sus derivadas parciales de primer orden en este punto son iguales a cero, o sea: 


![](https://sites.google.com/site/calculovectorial2015lp1/_/rsrc/1467896105298/3er-parcial/extremos-de-funciones-de-varias-variables/Diapositiva1.JPG?height=112&width=200)



Los puntos en los que las derivadas parciales son iguales a cero se llaman puntos críticos o estacionarios. No todo punto crítico es un punto extremo. 


Dada una función suficientemente diferenciable f(x): A c R --> R definida en un intervalo abierto de R , 

Se debe de realizar los siguientes pasos 

1. Se halla la primera derivada de  f--> f´(x)

2. Se halla la segunda derivada de f--> f´´ (x)

3. Se iguala la primera derivada a 0:  f´(x) = 0

4. Se despeja la variable independiente y se obtienen todos los valores posibles de la misma: 


![](https://sites.google.com/site/calculovectorial2015lp1/_/rsrc/1467896104287/3er-parcial/extremos-de-funciones-de-varias-variables/Diapositiva2.JPG?height=180&width=320)


5. Se halla la imagen de cada X sustituyendo la variable independiente en la función. 

6. Ahora, en la segunda derivada, se sustituye cada  X: 

1. Si  f´´(x)<0 , se tiene un máximo en el punto M(x,f(x)) . 

2. Si  f´´(x)>0 , se tiene un mínimo en el punto m(x,f(x)). 

3. Si  f´´(x) = 0, debemos sustituir x en las sucesivas derivadas hasta sea distinto de cero. Cuando se halle la derivada para la que x  no sea nulo, hay que ver qué derivada es: 

1. Si el orden de la derivada es par, se trata de un extremo local; un máximo si   f(x)<0 y un mínimo si f(x) >0

2. Si el orden de la derivada es impar, se trata de un punto de inflexión, pero no de un extremo. 


(a) Caso de dos variables. Sea P(Xo,Yo)un punto crítico de una función z= f(x,y) con las derivadas parciales de segundo orden continuas en P, y sea el determinante de su matriz hessiana, entonces: 


![](https://sites.google.com/site/calculovectorial2015lp1/_/rsrc/1467896103395/3er-parcial/extremos-de-funciones-de-varias-variables/Diapositiva3.JPG?height=225&width=400)

(b) Caso de tres o más variables. Calculamos los siguientes determinantes: 

https://sites.google.com/site/calculovectorial2015lp1/_/rsrc/1467896103999/3er-parcial/extremos-de-funciones-de-varias-variables/4.jpg?height=225&width=400

Si todos los determinantes tienen signo positivo, entonces la función tiene un mínimo en P(Xo,Yo)
 Si los determinantes tienen signo alterno , entonces la función tiene un máximo en  P(Xo,Yo)

nota: el punto silla se refiere a que cerca del punto crítico la función toma valores superiores y otros inferiores al valor que toma en dicho punto como se muestra en la siguiente imagen


![](https://sites.google.com/site/calculovectorial2015lp1/_/rsrc/1467896105310/3er-parcial/extremos-de-funciones-de-varias-variables/silla1.jpg)



