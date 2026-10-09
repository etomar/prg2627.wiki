```java

import java.util.Scanner;

public class PRG1_11_Ismael {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.println("=== CÁLCULO DE INTERÉS SIMPLE ===");
        System.out.println();

        System.out.print("Introduce el capital depositado (C) en euros: ");
        double capital = scanner.nextDouble();

        System.out.print("Introduce el interés anual (R) en %: ");
        double interes = scanner.nextDouble();

        System.out.print("Introduce el tiempo (T) en años: ");
        double tiempo = scanner.nextDouble();

        double intereses = (capital * interes * tiempo) / 100;

        System.out.println();
        System.out.println("-----------------------------------------");
        System.out.println("Capital depositado: " + capital + " €");
        System.out.println("Interés anual: " + interes + " %");
        System.out.println("Tiempo: " + tiempo + " años");
        System.out.println("-----------------------------------------");
        System.out.println("Intereses a recibir: " + intereses + " €");
        System.out.println("-----------------------------------------");

        scanner.close();
    }
}

```