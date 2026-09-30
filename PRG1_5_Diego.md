```java
import java.util.Scanner;

public class Ejercicio5 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        int num, solu;
        
        System.out.println("Dame un numero: ");
        num = dato.nextInt();

        solu = num + 2 - (num % 2);

        System.out.println("El numero par mas cercano a " + num +" es = " + solu);
    }

}
```