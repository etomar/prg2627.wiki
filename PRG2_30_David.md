```java

import java.util.Scanner;

public class PRG2_30_David
{
    public static void main(String[] args)
    {
        // Variables

        int numero;
        boolean esPrimo = true;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.println("Dame un número para determinar si es primo o no: ");
        numero = tec.nextInt();

        for (int divisor = 2; esPrimo && divisor <= numero / divisor; divisor++)
        {
            if (numero % divisor == 0)
            {
                esPrimo = false;
            }
        }

        if (esPrimo)
            System.out.println("El número es primo");

        else
            System.out.println("El numero no es primo");

        tec.close();
    }
}