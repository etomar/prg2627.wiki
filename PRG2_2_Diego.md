```java
import java.util.Scanner;
public class Ejercicio2 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        int num1, num2, num3;

        System.out.println("Dame un numero: ");
        num1 = dato.nextInt();

        System.out.println("Dame otro numero: ");
        num2 = dato.nextInt();

        System.out.println("Dame otro numero: ");
        num3 = dato.nextInt();

        if (num1 > num2 && num1 > num3){
            System.out.println(num1 + " es el numero mayor entre " + num2 + " y " + num3);
        }
        else if (num2 > num1 && num2 > num3){
            System.out.println(num2 + " es el numero mayor entre " + num1 + " y " + num3);
        }
        else if (num1 == num2 || num1 == num3){
            System.out.println ("Uno de los numero es igual, vuelva a intentarlo");
        }
        else {
            System.out.println(num3 + " es el numero mayor entre " + num1 + " y " + num2);
        }
    }
}
```