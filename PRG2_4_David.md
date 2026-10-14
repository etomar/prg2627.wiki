```java

import java.util.Scanner;

public class PRG2_4_David
{
    public static void main(String[] args)
    {

    // Variables

    int nota;

    // Programa

    Scanner tec = new Scanner(System.in);

    System.out.println("Ingresa la nota del alumno: ");
    nota = tec.nextInt();

    switch (nota)
    {
        case 0: case 1: case 2: case 3: case 4:
            System.out.println("La calificación es: Insuficiente");
            break;
        case 5:
            System.out.println("La calificación es: Suficiente");
            break;
        case 6:
            System.out.println("La calificación es: Bien");
            break;
        case 7: case 8:
            System.out.println("La calificación es: Notable");
            break;
        case 9: case 10:
            System.out.println("La calificación es: Sobresaliente");
            break;
        default:
            System.out.println("Nota inválida. Debe estar entre 0 y 10.");
            break;
    }

    tec.close();

    }
}
