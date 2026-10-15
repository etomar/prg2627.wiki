```java

import java.util.Scanner;

public class PRG2_7_David

{
    public static void main(String[] args) 

    {

    // Variables

    char nota;

    // Programa
    Scanner input = new Scanner(System.in);

    System.out.println("Dame la nota alfabética: ");
    nota = input.nextLine().charAt(0);

    if (nota == 'I')
        System.out.println("Insuficiente");

    else if (nota == 'S')
        System.out.println("Suficiente");

    else if (nota == 'B')
        System.out.println("Bien");

    else if (nota == 'N')
        System.out.println("Notable");

    else if (nota == 'E')
        System.out.println("Excelente");

    else
        System.out.println("La nota introducida no es válida");

    input.close();

    }

}