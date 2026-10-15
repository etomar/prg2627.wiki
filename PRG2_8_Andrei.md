```java
import java.util.Scanner;

// Autor: Andrei Anton Veres
// Descripción: Acepta un número entero por teclado, y muestra un mensaje indicando si el número 
// es positivo, negativo o nulo.
// Fecha:  15/10/2026

public class PRG2_8 {

    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        System.out.println("Dame un número: ");
        int num = tec.nextInt();

        if (num > 0) {
            System.out.println("El número es positivo");
        } else if (num < 0) {
            System.out.println("El número es negativo");
        } else {
            System.out.println("El número es nulo");
        }

    }
}
```