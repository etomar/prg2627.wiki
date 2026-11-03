```java

import java.util.Scanner;

public class PRG2_32_David
{
    public static void main(String[] args)
    {
        // Variables
        
        int n, menor = 0;


        // Programa

        Scanner tec = new Scanner(System.in);

        for(int i = 1; i <= 3; i++)
        {
            System.out.println("Introduce un número: ");
            n = tec.nextInt();

            if(i == 1)
            {
                menor = n;
            }

            else
            {
                if(n < menor)
                {
                    menor = n;
                }
            }
        }

        System.out.println("El menor es: " + menor);

        tec.close();
    }
    
}