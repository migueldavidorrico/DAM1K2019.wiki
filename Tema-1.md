# Resumen del Tema 1: Primer Programa
Definimos lo que es un [Programa](Programa)
## Programa de ejemplo Hola, Mundo
```java
public class Hola{
    public static void main(String[] args){
        System.out.println("Hola mundo");
    }
}
```
Consideraciones para ejecutar el programa:
* El fichero se debe llamar **como la clase pública** (sólo habrá una clase pública por fichero java)
* Para ejecutarse, la clase debe tener un método `public static void main(String[] args){}`.No es obligatorio que todas las clases lo tengan, solo las que se quieran ejecutar.
* La ejecución comienza justo después de la llave al final de main(String[] args)
* Hacemos en la consola `javac Hola.java` en el directorio en el que está el fichero para compilar el programa. Esto nos genera Hola.class que es realmente el programa.
* Hacemos `java Hola` para ejecutar el programa.

