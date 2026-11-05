```java

import java.util.Scanner;

public class PRG2_38_David
{
    public static void main(String[] args)
    {
        // Variables

        int numero, max = -2147483648, negativos = 0;
        boolean hayNegativo = false;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce números no nulos: ");
        numero = tec.nextInt();

        while(numero != 0)
        {
            if(numero < 0)
            {
                hayNegativo = true;
                negativos++;
            }

            if(numero > max)
            {
                max = numero;
            }

            System.out.print("Introduce números no nulos: ");
            numero = tec.nextInt();
        }

        if(hayNegativo)
        {
            System.out.println("Se han introducido números negativos");
            System.out.println("Número de negativos introducidos: " + negativos);
            System.out.println("Máximo valor introducido: " + max);
        }
        else
        {
            System.out.println("No se han introducido números negativos");
        }

        tec.close();
    }
    
}