```` java

import java.util.Scanner;

public class PRG1_1_Michelle
{
    private static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        int input;

        System.out.print("Introduce un numero: ");
        input = Integer.parseInt(sc.nextLine());

        int miles = input / 1000;
        int centenas = (input / 100) % 10;
        int decenas = (input / 10) % 10;
        int unidad = input % 10;

        int numeroInvertido = (unidad * 1000) + (decenas * 100) + (centenas * 10) + miles;

        System.out.println("Numero invertido: " + numeroInvertido);

    }
}
````