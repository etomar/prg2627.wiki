```java
import java.util.Scanner;
public class Ejercicio24 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        int num, digito;
        digito = 0; 

        System.out.println("Dame un numero: ");
        num = dato.nextInt();

        while(num < 0){
            System.out.println("Error// Dame un numero que sea positivo: ");
            num = dato.nextInt();
        }

        while (num % 10 >= 0){
            num = num / 10;
            digito++;
        }

        System.out.println("El numero de digitos es: " + digito);

    }
}
```