```java
import java.util.Scanner;
public class Ejercicio13{
    public static void main (String Args[]){
        Scanner dato = new Scanner (System.in);

        int x;
        double poli;

        System.out.println("Dame el valor de X: ");
        x = dato.nextInt();

        poli = 6 * Math.pow(x, 4) - Math.pow (x, 2) + 3 * Math.pow (x, 5);

        System.out.println("6x^4-x^2+3x-5= " + poli);
    }
}
```