```java
// Autor: Andrei Anton Veres
// Media de tres Numeros Reales
import java.util.Scanner;

public class NotaMedia {ç
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        dobule nota1, nota2, nota3, media;


        System.out.print("Introduce la primera Nota: ");
        nota1 = tec.nextDouble();

        System.out.print("Introduce la segunda Nota: ");
        nota2 = tec.nextDouble();

        System.out.print("Introduce la tercera Nota: ");
        nota3 = tec.nextDouble();

        media = (nota1 + nota2 + nota3) / 3;

        System.out.println("La Nota Media es: " + media);

        teclado.close();
    }
}
```