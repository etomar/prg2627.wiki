```java

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        int num1, num2, num3;

        System.out.print("Introduce el primer número: ");
        num1 = teclado.nextInt();

        System.out.print("Introduce el segundo número: ");
        num2 = teclado.nextInt();

        System.out.print("Introduce el tercer número: ");
        num3 = teclado.nextInt();

        if (num1 == num2) {
            System.out.println(num1 + " es igual a " + num2);
        }

        if (num1 == num3) {
            System.out.println(num1 + " es igual a " + num3);
        }

        if (num2 == num3) {
            System.out.println(num2 + " es igual a " + num3);
        }

        if (num1 != num2 && num1 != num3 && num2 != num3) {
            System.out.println("No hay ningún número igual.");
        }

        teclado.close();
    }
}

```