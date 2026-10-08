```java
import java.util.Scanner;
public class Ejercicio11 {
    public static void main (String Args []){
        double c, r, t, resul;
        
        Scanner dato = new Scanner (System.in);

        System.out.println("Dame la capital: ");
        c = dato.nextDouble();
        System.out.println("Dame la capital: ");
        r = dato.nextDouble();
        System.out.println("Dame la capital: ");
        t = dato.nextDouble();

        resul = c * r * t / 100;

        System.out.println("Tu Capital es de: " + c);
        System.out.println("Tu Interes que quieres aportar: " + r);
        System.out.println("En cuantos años lo depositaras?: " + t);
        System.out.println("El total es = " + resul);
    }
    
}
```