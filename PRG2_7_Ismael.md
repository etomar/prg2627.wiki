```java

import java.util.Scanner;

public class ejerciciosjava {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Introduce la inicial de la calificación (I, s, B, N, S): ");
        char inicial = scanner.next().charAt(0);

        if (inicial == 'I') {
            System.out.println("Insuficiente");
        } else if (inicial == 's') {
            System.out.println("Suficiente");
        } else if (inicial == 'B') {
            System.out.println("Bien");
        } else if (inicial == 'N') {
            System.out.println("Notable");
        } else if (inicial == 'S') {
            System.out.println("Sobresaliente");
        } else {
            System.out.println("Inicial de calificación no válida");
        }

        scanner.close();
    }
}
```