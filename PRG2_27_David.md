```java

import java.util.Scanner;

public class PRG2_27_David
{
    public static void main(String[] args)
    {
        // Variables

        final char CHARACTER_1 = 'A';
        final char CHARACTER_2 = 'B';

        char c1, c2;
        int muertos = 0, heridos = 0;


        // Programa

        Scanner tec = new Scanner(System.in);
        
        for(int i = 1; i <= 2; i++)
        {
            System.out.println("Introduce el primer caracter: ");
            c1 = tec.next().charAt(0);

            System.out.println("Introduce el segundo caracter: ");
            c2 = tec.next().charAt(0);



            if(c1 == CHARACTER_2 && c2 == CHARACTER_1)
            {
                heridos = heridos + 2; 
            }

            else if(c2 == CHARACTER_1 || c1 == CHARACTER_2)
            {
                heridos++;
            }

            else if (c1 == CHARACTER_1 && c2 == CHARACTER_2)
            {
                muertos = muertos + 2;
            }

            else if(c1 == CHARACTER_1 || c2 == CHARACTER_2)
            {
                muertos++;
            }

            else
            {
                heridos = heridos + 0;
                muertos = muertos + 0;
            }
            
            System.out.println("---------------------");
        }


        if (muertos >= 2)
        {
            System.out.println("Has acertado. La combinación correcta es: 'A' y 'B'.");
            System.out.println("---------------------");
        }

        else
        {
            System.out.println("Has fallado");
            System.out.println("Muertos: " + muertos);
            System.out.println("Heridos: " + heridos);
            System.out.println("---------------------");
        }


        tec.close();
    }    
}