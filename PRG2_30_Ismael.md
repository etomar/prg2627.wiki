```java

import java.util.Scanner;

public class PRG2_30_Ismael {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Introduce un número entero: ");
        int numero = scanner.nextInt();
        boolean esPrimo = numero > 1;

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

        scanner.close();
    }
}

```