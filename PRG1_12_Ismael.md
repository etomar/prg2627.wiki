```java

import java.util.Scanner;

public class EcuacionSegundoGrado {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.println("=== Soluciones de la ecuación ax² + bx + c = 0 ===");
        System.out.print("Introduce el valor de a: ");
        double a = sc.nextDouble();

        System.out.print("Introduce el valor de b: ");
        double b = sc.nextDouble();

        System.out.print("Introduce el valor de c: ");
        double c = sc.nextDouble();

        if (a == 0) {
            if (b == 0) {
                if (c == 0) {
                    System.out.println("La ecuación es 0 = 0 (infinitas soluciones).");
                } else {
                    System.out.println("La ecuación es inconsistente (no tiene solución).");
                }
            } else {

                double x = -c / b;
                System.out.println("No es una ecuación de segundo grado.");
                System.out.println("Solución de la ecuación de primer grado: x = " + x);
            }
        } else {

            double discriminante = b * b - 4 * a * c;

            System.out.println("\nDiscriminante = " + discriminante);

            if (discriminante > 0) {
                double x1 = (-b + Math.sqrt(discriminante)) / (2 * a);
                double x2 = (-b - Math.sqrt(discriminante)) / (2 * a);
                System.out.println("Hay dos soluciones reales distintas:");
                System.out.println("x1 = " + x1);
                System.out.println("x2 = " + x2);
            } else if (discriminante == 0) {
                double x = -b / (2 * a);
                System.out.println("Hay una solución real (doble):");
                System.out.println("x = " + x);
            } else {
                System.out.println("No hay soluciones reales (las soluciones son complejas).");
            }
        }

        sc.close();
    }
}

```