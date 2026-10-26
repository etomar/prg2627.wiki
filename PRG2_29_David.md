```java

import java.util.Scanner;

public class PRG2_29_David
{
    final static int NUM_TEMP = 5;
    final static int DIAS = 10;

    public static void main(String[] args)
    {
        // Variables

        double temperatura;
        double media;
        int negativa = 0;


        // Programa

        Scanner tec = new Scanner(System.in);

        for (int dia = 1; dia <= DIAS; dia++)
        {
            media = 0;

            System.out.println("Día " + dia);

            for (int i = 1; i <= NUM_TEMP; i++)
            {
                System.out.println("Introduce la temperatura " + i + ":");
                temperatura = tec.nextDouble();

                media += temperatura;
            }

            media = media / NUM_TEMP;

            System.out.println("Media del día " + dia + ": " + media);

            if (media < 0)
                negativa++;
        }

        System.out.println("El número de días con temperatura media negativa es: " + negativa);

        tec.close();
    }
}