```java
// Autor: Itzel
//Fecha:23/10/26
// Acepta 10 enteros y muestra el par mayor y el impar menor.

import java.util.Scanner;

public class Ejercicio25_While {

    public static void main(String[] args) {
        final int TOTAL = 10;
        Scanner tec = new Scanner(System.in);
        int parMayor = 0;
        int imparMenor = 0;
        boolean hayPar = false;
        boolean hayImpar = false;

        int contador = 0;

        while (contador < TOTAL) {
            System.out.print("Introduce un entero (" + (contador + 1) + "/" + TOTAL + "): ");
            int num = tec.nextInt();

            if (num % 2 == 0) {
                if (!hayPar || num > parMayor) {
                    parMayor = num;
                    hayPar = true;
                }
            } else {
                if (!hayImpar || num < imparMenor) {
                    imparMenor = num;
                    hayImpar = true;
                }
            }

            contador++;
        }

        if (hayPar) {
            System.out.println("El par mayor es: " + parMayor);
        } else {
            System.out.println("No has introducido ningún número par.");
        }

        if (hayImpar) {
            System.out.println("El impar menor es: " + imparMenor);
        } else {
            System.out.println("No has introducido ningún número impar.");
        }

        tec.close();
    }
}

//FOR
import java.util.Scanner;

public class Ejercicio25_for {
    public static Scanner tec = new Scanner(System.in);

    public static void main(String[] args) {
        /* Acepta 10 enteros y muestra el par mayor y el impar menor. */
        int parMayor = 0;
        int imparMenor = 0;
        final int TOTAL = 10;
        boolean hayPar = false;
        boolean hayImpar = false;

        for (int i = 1; i <= TOTAL; i++) {
            System.out.print("Introduce un entero (" + i + "/" + TOTAL + "): ");
            int num = tec.nextInt();
            if (num % 2 == 0) {
                if (!hayPar || num > parMayor) {
                    parMayor = num;
                    hayPar = true;
                }
            } else {
                if (!hayImpar || num < imparMenor) {
                    imparMenor = num;
                    hayImpar = true;
                }
            }
        }

        if (hayPar) {
            System.out.println("El par mayor es: " + parMayor);
        } else {
            System.out.println("No has introducido ningún número par.");
        }

        if (hayImpar) {
            System.out.println("El impar menor es: " + imparMenor);
        } else {
            System.out.println("No has introducido ningún número impar.");
        }
    }
}
