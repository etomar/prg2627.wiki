```Java
import java.util.Scanner;

public class Ejercicio28 {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        
        double nota, media;
        double suma = 0;
        int contador = 0;

        System.out.println("Dame una nota (negativa para terminar):");
        nota = tec.nextDouble();

        //Con este while da igual las notas que introduzcas, terminará cuando introduzcas una negativa.

        while (nota >= 0) {

            suma = suma + nota;
            contador++;

            System.out.println("Dame otra nota (negativa para terminar):");
            nota = tec.nextDouble();
        }

        if (contador > 0) {
            media = suma / contador;
            System.out.println("La media es: " + media);
        } else {
            System.out.println("No se han introducido notas.");
        }

        tec.close();


    }
}
```