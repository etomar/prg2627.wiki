```java

import java.util.Scanner;

public class PRG2_25_Ismael {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[] numeros = new int[10];

        for (int i = 0; i < numeros.length; i++) {
            System.out.print("Número " + (i + 1) + ": ");
            numeros[i] = sc.nextInt();
        }

        int parMayor = 0;
        int imparMenor = 0;
        boolean hayPar = false;
        boolean hayImpar = false;

        for (int num : numeros) {
            if (num % 2 == 0) {
                if (!hayPar || num > parMayor) {
                    parMayor = num;
                }
                hayPar = true;
            } else {
                if (!hayImpar || num < imparMenor) {
                    imparMenor = num;
                }
                hayImpar = true;
            }
        }

        if (hayPar) {
            System.out.println("El par mayor es: " + parMayor);
        } else {
            System.out.println("No se introdujo ningún número par.");
        }

        if (hayImpar) {
            System.out.println("El impar menor es: " + imparMenor);
        } else {
            System.out.println("No se introdujo ningún número impar.");
        }

        sc.close();
    }
}

// Aquí abajo lo he hecho con la función "while"

 public class PRG2_25_Ismael {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[] numeros = new int[10];

        int i = 0;
        while (i < numeros.length) {
            System.out.print("Número " + (i + 1) + ": ");
            numeros[i] = sc.nextInt();
            i++;
        }

        int parMayor = 0;
        int imparMenor = 0;
        boolean hayPar = false;
        boolean hayImpar = false;

        i = 0;
        while (i < numeros.length) {
            int num = numeros[i];

            if (num % 2 == 0) {
                if (!hayPar || num > parMayor) {
                    parMayor = num;
                }
                hayPar = true;
            } else {
                if (!hayImpar || num < imparMenor) {
                    imparMenor = num;
                }
                hayImpar = true;
            }

            i++;
        }

        if (hayPar) {
            System.out.println("El par mayor es: " + parMayor);
        } else {
            System.out.println("No se introdujo ningún número par.");
        }

        if (hayImpar) {
            System.out.println("El impar menor es: " + imparMenor);
        } else {
            System.out.println("No se introdujo ningún número impar.");
        }

        sc.close();
    }
}

```