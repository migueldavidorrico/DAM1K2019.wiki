```java
public class Pantalla{
    public static final int ANCHO_PANTALLA=1200;
    public static final int ALTO_PANTALLA=900;

    public static void main(String[] args){
        System.out.println("Tu pantalla tiene un total de:");
        int numeroPixeles=ANCHO_PANTALLA*ALTO_PANTALLA; // Se lee mucho mejor que 1200*900
                                                        // Y se pueden utilizar en otros programas
        System.out.println(numeroPixeles+" píxeles");
    }
}
```