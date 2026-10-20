```java
import java.util.Scanner;
public class Ejercicio9{
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        int num;

        System.out.println("Dame un numero: ");
        num = dato.nextInt();

        if (num <= 0){
            num *= -1;
            System.out.println("El numero absoluto es: " + num);
        }
        else{
            System.out.println("Error, elige un numero menor de 0");
        }
    }
}
```