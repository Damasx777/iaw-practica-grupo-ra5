# Los Santos Online · Práctica guiada de PHP (GTA VI)

## Enlace al repositorio
https://github.com/Damasx777/Practica-GTA-6

## Resumen de la práctica
Aplicación web en PHP que funciona como panel interno de misiones de GTA VI.
El usuario rellena un formulario (nombre, dificultad, protagonista y comentario),
`procesar.php` valida los datos y redirige a `resultados.php`, que muestra las
misiones filtradas por dificultad, la recompensa total y la misión más cara.

El código está organizado en plantillas reutilizables con `include`/`require_once`
(`header.php`, `footer.php`), configuración (`config.php`), datos (`datos.php`)
y funciones propias (`funciones.php`).

## Elementos no realizados
He conseguido realizar todo a pesar de estar varias horas.

## Problemas encontrados y su solución
Todo me ha dado problemas y no te voy a engañar, he tenido que usar la IA. A pesar de ello sabia que tennía que hacer (ficheros que tenía que cambiar etc), mi problema es crear el codigo en si, porque vale, por ejemplo, tengo que crear una función y se que es en el fichero de funciones y que luego la tengo que invocar en el fichero que fuese y tal, pero la parte de escribir el codigo se me complica.

## Mejoras realizadas
- Función `generarEstrellas($dificultad)` que devuelve las estrellas como cadena de emojis.
- Función `obtenerMisionMasCara($misiones)` y visualización de la misión más cara en el resumen económico.
- Nuevo personaje (Lucia) añadido al array `$personajes`.
- Campo `comentario` en el formulario, validado (`trim`, longitud máxima) y escapado con `htmlspecialchars()`.
- Misiones ordenadas por recompensa de mayor a menor con `usort()`.

## Elementos destacables del desarrollo
- Separación del código en includes reutilizables.
- Escapado de toda la salida del usuario con `htmlspecialchars()`.
- Validación en el servidor además de los atributos HTML (`required`, `maxlength`).
- Funciones tipadas y documentadas con PHPDoc.

## Conclusiones personales
Tengo que práticar PHP y no se ni por donde empezar. Y creo a modo personal que hemos pasado por php muy por encima en el sentido de que tu explicabas el for, las funciones, etc, que al final es como en cualquier otro lenguaje pero siento que a faltado esa parte de mandar ejercicios de más simples a más complejos para que aprendieramos a hacer el codigo por nosotros mismos como por ejemplo hemos hecho con Dani en Python o con eva en lenguaje de Marcas e año pasado, porque ahora me pides que haga una funcion y vale, se lo que es y como funciona y si veo una se decirte que hace, pero escribirla yo desde 0...