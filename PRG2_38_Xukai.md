```Java
import java.util.Scanner;
public class Ejercicio38 {

    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        int n, max = 0, counter = 0;
        boolean hayNumeros = true;

        System.out.print("Introduce un valor (0 = fin): ");
        n = sc.nextInt();

        if (n != 0) {
            max = n;
            hayNumeros = true;
        }

        while (n != 0) {

            if (n > max) {
                max = n;
            }

            if (n < 0) {
                counter++;
            }

            System.out.print("Introduce otro valor (0 = fin): ");
            n = sc.nextInt();

        }

        if (hayNumeros) {
            System.out.println("El número más grande es " + max);
        } else {
            System.out.println("No se ha introducido ningún número.");
        }

        if (counter > 0) {
            System.out.println("Se han leído " + counter + " número negativos.");
        }

        sc.close();

    }

}
```