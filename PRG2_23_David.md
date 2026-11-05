```java

import java.util.Scanner;

public class PRG2_23_David
{
    public static void main(String[] args)
    {
        // Variables

        int n, contadorNulos = 0, contadorPositivos = 0, contadorNegativos = 0;


        // Programa

        Scanner tec = new Scanner(System.in);

        for (int i = 1; i <= 100; i++)
        {
            System.out.print("Dame un valor: ");
            n = tec.nextInt();

            if (n < 0)
            {
                contadorNegativos++;
            }

            else if (n > 0)
            {
                contadorPositivos++;
            }

            else
            {
                contadorNulos++;
            }
        }

        System.out.println("Cantidad de números menores que 0: " + contadorNegativos);
        System.out.println("Cantidad de números mayores que 0: " + contadorPositivos);
        System.out.println("Cantidad de veces que se ha introducido 0: " + contadorNulos);

        tec.close();
    }    
}