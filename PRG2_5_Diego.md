```java
import java.util.Scanner;
public class Ejercicio5 {
    public static void main (String Args []) {
        Scanner dato = new Scanner (System.in);

        int num1, num2, num3;
        boolean igualdad;

        System.out.println("Dame un numero: ");
        num1 = dato.nextInt();
        System.out.println("Dame otro numero: ");
        num2 = dato.nextInt();
        System.out.println("Dame otro numero: ");
        num3 = dato.nextInt();

        if (num1 == num2) {
            System.out.println(num1 + " es igual que " + num2);
            igualdad = true;
        }

        if (num1 == num3) {
            System.out.println(num1 + " es igual que " + num3);
            igualdad = true;
        }

        if (num2 == num3) {
            System.out.println(num2 + " es igual que " + num3);
            igualdad = true;
        } 

        else if (igualdad = false) {
            System.out.println("No hay ningun numero con igual, intentelo de nuevo");
        }
        
    }
}
```