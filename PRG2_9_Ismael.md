```java

import java.util.Scanner;

public class PRG2_9_Ismael {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce un número entero: ");
        int numero = teclado.nextInt();

        long valorAbsoluto = Math.abs((long) numero);
        System.out.println("Su valor absoluto es: " + valorAbsoluto);

        teclado.close();
    }
}

```