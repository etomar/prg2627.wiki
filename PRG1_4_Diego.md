```java
import java.util.Scanner;

public class Ejercicio4 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        double num1, num2, suma, resta, div, mult;
        
        System.out.println("Dame un numero: ");
        num1 = dato.nextDouble();
        System.out.println("Dame otro numero: ");
        num2 = dato.nextDouble();


        suma = num1 + num2;
        resta = num1 - num2;
        div = num1 / num2;
        mult = num1 * num2;

        System.out.println(num1 + " + " + num2 + " = " + suma);
        System.out.println(num1 + " - " + num2 + " = " + resta);
        System.out.println(num1 + " / " + num2 + " = " + div);
        System.out.println(num1 + " * " + num2 + " = " + mult);
    }

}
```