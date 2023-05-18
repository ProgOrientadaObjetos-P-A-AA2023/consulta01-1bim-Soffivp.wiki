# Objetos en Python
***
Los objetos suelen representar conceptos del dominio del programa, como un estudiante, un coche, un teléfono, etc. Los datos que describen las características del objeto se llaman atributos y son la parte estática del objeto, mientras que las operaciones que puede realizar el objeto se llaman métodos y son la parte dinámica del objeto.
Los objetos son una parte fundamental de las clases, empezando por decir que una clase, es el razonamiento abstracto de un objeto, mientras que el objeto, es su materialización. Y cada uno de ellas tiene sus propios métodos a las que se puede acceder dependiendo del tipo de dato del objeto a utilizar 
A la acción de crear objetos, se la denomina instanciar una clase y dicha instancia, consiste en asignar la clase, como valor a una variable:

   Los objetos en Python pueden ser de diferentes tipos, tales como: 
* cadena de caracteres (string)
* booleanos (booleans) 
* números enteros (integer)
* números decimales (float)
* listas (list)
* clases (MyClase)
![](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-Soffivp/blob/main/imagenes/Captura%20de%20pantalla%202023-05-17%20232102.png)
### Atributos y Métodos de un objeto
***
Para conocer y usar cada uno de los métodos tenemos sentencias especiales que pueden ser usadas en el entorno de Python como los que mencionamos a continuación 
dir(objeto): Devuelve una lista con los nombres de los atributos y métodos del objeto objeto.
Para ver si un objeto tiene un determinado atributo o método se utiliza la siguiente función:

hasattr(objeto, elemento): Devuelve True si elemento es un atributo o un método del objeto objeto y False en caso contrario.
Para acceder a los atributos y métodos de un objeto se pone el nombre del objeto seguido del operador punto y el nombre del atributo o el método.

objeto.atributo: Accede al atributo atributo del objeto objeto.
objeto.método(parámetros): Ejecuta el método método del objeto objeto con los parámetros que se le pasen.
![](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-Soffivp/blob/main/imagenes/Captura%20de%20pantalla%202023-05-18%20175811.png)
   

### Bibliografia
https://uniwebsidad.com/libros/python/capitulo-5/programacion-orientada-a-objetos.
https://aprendeconalf.es/docencia/python/manual/objetos/.
https://docs.python.org/es/3/tutorial/classes.html#class-objects