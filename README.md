# Act31 - La pasarela

## Intento inicial

Al principio he hecho una prueba inicial con variables iniciales de `aceleración` y `frenado`. Para mí el movimiento de jugador en aceleración y a frenar parecieron muy lento, como si el jugador se deslizara sobre el hielo.
Es bastante interesante, para utilizarlo en algún tipo de nivel donde todo esta frio, pero no de manera permanente.

## El cambio de variables

El código de jugador tiene las variables como `aceleración` que se encarga en coger velocidad y `frenado` que se encarga en parar esa velocidad. 

Primero, he intentado cambiar `aceleración` a 250.0 y `frenado` a 200.0. Ha cambiado poco, la velocidad se cogía mas rápido, pero no suficiente. 

Espera lograr un nivel en el que la aceleración del personaje fuera lo suficientemente rápida, y que la frenada también fuera más precisa, pero con un ligero deslizamiento.

Para tener eso, he alcanzado al punto donde `aceleración` sea 800.0 y `frenado` sea 400.0, así creo que esta perfecto, porque el jugador se acelera muy rápido y también se frena rápido. 


