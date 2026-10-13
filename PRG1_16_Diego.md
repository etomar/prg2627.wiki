```java
import java.util.Scanner;
public class Ejercicio16 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        int llamada, coste;
        
        System.out.println("Dime cuantos minutos a durado tu llamada: ");
        llamada = dato.nextInt();

        coste = (llamada < 3) ? 12 : llamada * 9;

        System.out.println("El precio de la llamada es de " + coste + " Centimos");
    }
}
```