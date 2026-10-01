```java
import java.util.Scanner;

public class Ejercicio9 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        double Cel, Farin, Kel, Rea;
        
        System.out.println("Dame cuantos grados Cº hace: ");
        Cel = dato.nextDouble();

        Farin = Cel * 1.8 + 32;
        Kel = Cel + 273.15;
        Rea = Cel * 0.8;

        System.out.println("Has escrito " + Cel + " Cº");
        System.out.println("Son " + Farin + " en Fº");
        System.out.println("Son " + Kel + " en Kº");
        System.out.println("Son " + Rea + " en Rº");
    }

}
```