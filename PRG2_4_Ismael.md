```java

import java.util.Scanner;

public class Calificacion {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce una calificación entre 0 y 10: ");
        double nota = teclado.nextDouble();

        if (nota < 0 || nota > 10) {
            System.out.println("Calificación no válida.");
        } else if (nota < 5) {
            System.out.println("Calificación: Insuficiente");
        } else if (nota < 6) {
            System.out.println("Calificación: Suficiente");
        } else if (nota < 7) {
            System.out.println("Calificación: Bien");
        } else if (nota < 9) {
            System.out.println("Calificación: Notable");
        } else {
            System.out.println("Calificación: Sobresaliente");
        }

        teclado.close();
    }
}

``