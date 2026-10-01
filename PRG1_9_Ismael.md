```java

import java.util.Scanner;

public class ConversorTemperatura {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce la temperatura en grados Celsius: ");
        double celsius = sc.nextDouble();

        double reaumur = celsius * 4.0 / 5.0;
        double fahrenheit = celsius * 9.0 / 5.0 + 32;
        double kelvin = celsius + 273.15;

        System.out.println("\n--- Resultados ---");
        System.out.printf("Celsius:    %.2f °C%n", celsius);
        System.out.printf("Réaumur:    %.2f °Re%n", reaumur);
        System.out.printf("Fahrenheit: %.2f °F%n", fahrenheit);
        System.out.printf("Kelvin:     %.2f K%n", kelvin);

        sc.close();
    }
}

```