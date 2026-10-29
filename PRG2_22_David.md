```java

import java.util.Scanner;

public class PRG2_22_David
{
    public static void main(String[] args)
    {
        // Variables

        int n, a, a1 = 0, a2 = 1;


        // Programa

        Scanner tec = new Scanner(System.in);


        System.out.println("Escribe la cantidad de términos de la sucesión de Fibonacci te gusaría ver (en positivo): ");
        n = tec.nextInt();

        

        if (n < 1)
            System.out.println("Cantidad inválida");

        else
        {
            System.out.println("--------");  // Para separar el número introducido de la progresión.

            System.out.println(a1);

            if (n >= 2)
                System.out.println(a2);


            for(int i=3; i <= n; i++)
            {
                a = a1 + a2;
                a1 = a2;
                a2 = a;

                System.out.println(a);
            
            }
        }

        tec.close();
    }

}