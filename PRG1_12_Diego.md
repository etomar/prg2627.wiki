```java
import java.util.Scanner;
public class Ejercicio12 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        float a, b, c;
        double des, solu1, solu2;

        System.out.println("Dime que es a: ");
        a = dato.nextFloat();
        System.out.println("Dime que es b: ");
        b = dato.nextFloat();
        System.out.println("Dime que es c: ");
        c = dato.nextFloat();

        des = Math.pow(b, 2) - 4 * a * c;
    

        solu1 = (a != 0 && des >= 0) ? (-b - Math.sqrt(des)) / (2 * a) : 0;
        solu2 = (a != 0 && des >= 0) ? (-b + Math.sqrt(des)) / (2 * a) : 0;

        System.out.println("Solucion 1 = " + solu1);
        System.out.println("Solucion 2 = " + solu2);
        System.out.println("Desinencia = " + des);
    }
}
```