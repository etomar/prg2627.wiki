```java
import java.util.Scanner;

public class Ejercicio2 {
    public static void main (String Args []){
        Scanner solu = new Scanner (System.in);

        double num1, num2, num3, suma;
        
        System.out.println("Dame un numero: ");
        num1 = solu.nextDouble();
        System.out.println("Dame otro numero: ");
        num2 = solu.nextDouble();
        System.out.println("Dame otro numero: ");
        num3 = solu.nextDouble();

        suma = num1 + num2 + num3;

        System.out.println(num1 + " + " + num2 + " + " + num3 + " = " + suma);
    }

}
```