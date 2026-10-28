``` java
import java.util.Scanner;

public class Ejercicio23 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);
        int mayor0 = 0;
        int menor0 = 0;
        int igual0 = 0;

        int numeroActual;
        
        for (int i = 1; i <= 100 ; i++) {
            System.out.println("Introduce un número");
            numeroActual = lector.nextInt();
            if (numeroActual < 0) menor0++;
            if (numeroActual > 0) mayor0++;
            if (numeroActual == 0) igual0++;
        }

        System.out.println("Numeros mayor a 0: " + mayor0);
        System.out.println("---------------------");
        System.out.println("Numeros menor a 0: " + menor0);
        System.out.println("---------------------");
        System.out.println("Numeros igual a 0: " + igual0);

        lector.close();
    }
}

``