```java

import java.util.Scanner;

public class PRG1_13_Ismael {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.println("=== EVALUACIÓN DE POLIMONIO ===");
        System.out.println("Polimonio: 6x^4 - x^2 + 3x - 5");
        System.out.println();

        System.out.print("Introduce el valor de x: ");
        double x = scanner.nextDouble();

        double resultado = 6 * Math.pow(x, 4) - Math.pow(x, 2) + 3 * x - 5;

        System.out.println();
        System.out.println("6x^4 - x^2 + 3x - 5 = " + resultado);

        scanner.close();

    }
}

```