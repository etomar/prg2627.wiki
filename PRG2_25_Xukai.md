```Java

import java.util.Scanner;

public class Ejercicio25 {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int contador = 0;
        int parMayor = 0;
        int imparMenor = 0;
        boolean hayPar = false;
        boolean hayImpar = false;

        while (contador < 10) {
            System.out.print("Introduce un valor: ");
            int n = sc.nextInt();

            if (n % 2 == 0) {
                if (!hayPar || n > parMayor) {
                    parMayor = n;
                }
                hayPar = true;
            } else {
                if (!hayImpar || n < imparMenor) {
                    imparMenor = n;
                }
                hayImpar = true;
            }

            contador++;
        }

        if (hayPar) {
            System.out.println("El par mayor es: " + parMayor);
        } else {
            System.out.println("No se ha introducido ningún par.");
        }

        if (hayImpar) {
            System.out.println("El impar menor es: " + imparMenor);
        } else {
            System.out.println("No se ha introducido ningún impar.");
        }

        sc.close();
    }
}
```