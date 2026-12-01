# Act31 - La pasarela

## Intento inicial

Al principio he hecho una prueba inicial con variables iniciales de `aceleración` y `frenado`. Para mí el movimiento de jugador en aceleración y a frenar parecieron muy lento, como si el jugador se deslizara sobre el hielo.
Es bastante interesante, para utilizarlo en algún tipo de nivel donde todo esta frio, pero no de manera permanente.

## El cambio de variables

El código de jugador tiene las variables como `aceleracion` que se encarga en coger velocidad y `frenado` que se encarga en parar esa velocidad. 

Primero, he intentado cambiar `aceleracion` a 250.0 y `frenado` a 200.0. Ha cambiado poco, la velocidad se cogía mas rápido, pero no suficiente. 

Espera lograr un nivel en el que la aceleración del personaje fuera lo suficientemente rápida, y que la frenada también fuera más precisa, pero con un ligero deslizamiento.

Para tener eso, he alcanzado al punto donde `aceleración` sea 800.0 y `frenado` sea 400.0, así creo que esta perfecto, porque el jugador se acelera muy rápido y también se frena rápido. 

## Comparación de resultados

**Primera prueba**: Con valores iniciales ` var aceleracion: float = 190.0 ` y ` var frenado: float = 110.0 ` el jugador se acelera y se frena muy lento, deslizándose muchísimo.

**Segunda prueba**: Con valores modificados ` var aceleración: float = 250.0 ` y ` var frenado: float = 200.0 ` el jugador se acelera un poco rápido pero igualmente lento.

**Tercera prueba**: Con valores ` var aceleracion: float = 800.0 ` y ` var frenado: float = 400.0 ` el jugador ya se acelera bastante mas rápido en 0.25-0.3 segundos, y se frena también muy rápido, dejando un poco hueco de deslizarse, para crear este smooth efecto de movimiento.

## Explicación de valores

He elegido los valores de `aceleracion` y `frenado`, porque estos son valores principales de movimiento, y en su mayor parte, se encargan de todo el movimiento del jugador.
