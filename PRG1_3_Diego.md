```java
import java.util.Scanner;

public class Ejercicio3 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        double num1, num2, num3, media;
        
        System.out.println("Dame un numero: ");
        num1 = dato.nextDouble();
        System.out.println("Dame otro numero: ");
        num2 = dato.nextDouble();
        System.out.println("Dame otro numero: ");
        num3 = dato.nextDouble();

        media = num1 + num2 + num3 / 3;

        System.out.println(num1 + " + " + num2 + " + " + num3 + " /3 = " + media);
    }

}
```