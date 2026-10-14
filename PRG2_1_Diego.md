```java
import java.util.Scanner;
public class Ejercicio1 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        int num1, num2;

        System.out.println("Dame un numero: ");
        num1 = dato.nextInt();

        System.out.println("Dame otro numero: ");
        num2 = dato.nextInt();

        if (num1 > num2){
            System.out.println(num1 + " es mayor que " + num2);
        }
        else if (num1 < num2){
            System.out.println(num1 + " es menor que " + num2);
        }
        else {
            System.out.println(num1 + " es igual que " + num2);
        }
    }
}
```