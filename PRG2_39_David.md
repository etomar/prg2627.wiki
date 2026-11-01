```java

import java.util.Scanner;

public class PRG2_39_David
{
    public static void main(String[] args)
    {
        // Variables

        int n;
        int fact = 1;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.println("Dame un número entero positivo: ");
        n = tec.nextInt();

        if (n >= 0)
        {
            for(int i = 1; i <= n; i++)
            {
                fact *= i;
            }

            System.out.println("El factorial de " + n + " es: " + fact);
        }

        else
            System.out.println("Número introducido inválido");

        tec.close();
        
    }
    
}