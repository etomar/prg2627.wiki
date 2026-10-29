```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        double nota;

        System.out.print("Introduce una calificación numérica entre 0 y 10: ");
         nota = scanner.nextDouble();

        if (nota < 0 || nota > 10) {
            System.out.println("La calificación debe estar entre 0 y 10.");
        } else if (nota < 5) {
            System.out.println("Insuficiente");
        } else if (nota < 6) {
            System.out.println("Suficiente");
        } else if (nota < 7) {
            System.out.println("Bien");
        } else if (nota < 9) {
            System.out.println("Notable");
        } else {
            System.out.println("Sobresaliente");
        }

        
    }
}

```