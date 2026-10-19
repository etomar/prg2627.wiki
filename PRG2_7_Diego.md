```java
import java.util.Scanner;
public class Ejercicio7 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);
        char nota;

        System.out.println("Dame una letra para la nota: ");
        nota = dato.next().charAt(0);

        if (nota == 'I') {
            System.out.println("Insuficiente");
        }

        else if (nota == 's') {
            System.out.println("Suficiente");
        }

        else if (nota == 'B') {
            System.out.println("Bien");
        }

        else if (nota == 'N') {
            System.out.println("Notable");
        }

        else if (nota == 'S') {
            System.out.println("Sobresaliente");
        }
    }
}
```