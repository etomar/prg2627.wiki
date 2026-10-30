``` java
import java.util.Scanner;

public class Ejercicio22 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);

        System.out.println("Introduce un numero positivo");
        int valor = lector.nextInt();
        System.out.println("Introduce la cantidad de sucesión fibonacci que deseas ver");
        int sucesion = lector.nextInt();
        int base = 0, numAnt = 0;

        //Versión while
        int contador = 0;
        while (contador < sucesion) {
            if (base < valor) {
                System.out.println(numAnt + " + " + base);
                base += numAnt;
                numAnt = base;
                base++;
            }
        }


        // Versión for
        for (int i = 1; i <= sucesion; i++) {
            if (base < valor) {
                System.out.println(numAnt + " + " + base);
                base += numAnt;
                numAnt = base;
                base++;
            }
        }

        lector.close();
    }
}

``