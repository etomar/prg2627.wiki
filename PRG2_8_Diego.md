```java
import java.util.Scanner;
public class Ejercicio8 {
    public static void main (String Args []) {
        Scanner dato = new Scanner (System.in);
        
        int num;

        System.out.println("Dame un numero: ");
        num = dato.nextInt();

        if (num < 0){
            System.out.println("El numero " + num + " es un numero negativo");
        }
        else{
            if (num > 0){
                System.out.println("El numero " + num + " es un numero positivo");
            }
            else {
                System.out.println("El numero " + num + " es nulo");
            }
        }
    }
}
```