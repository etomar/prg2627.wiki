```Java
import java.util.Scanner;

public class NotaMedia {
    public static void main(String[] args) {

        Dobule nota1, nota2, nota3, media;

        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce la primera nota: ");
        double nota1 = teclado.nextDouble();

        System.out.print("Introduce la segunda nota: ");
        double nota2 = teclado.nextDouble();

        System.out.print("Introduce la tercera nota: ");
        double nota3 = teclado.nextDouble();

        double media = (nota1 + nota2 + nota3) / 3;

        System.out.println("La nota media es: " + media);

        teclado.close();
    }
}
```