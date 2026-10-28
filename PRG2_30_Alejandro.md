```java
import java.util.Scanner;

public class prg2_ej30 {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        int numero;


        System.out.print("Introduce un número entero: ");
        numero = tec.nextInt();
        boolean esPrimo = true;

        for (int divisor = 2; esPrimo && divisor <= numero / divisor; divisor++) {
            if (numero % divisor == 0) {
                esPrimo = false;
            }
        }

        if (esPrimo) {
            System.out.println("El número es primo");
        } else {
            System.out.println("El número no es primo");
        }

        tec.close();
    }
}
```