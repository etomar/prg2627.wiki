```java

import java.util.Scanner;

public class PRG2_24_David

{
    public static void main(String[] args)
    {
        // Variables

        int numero;
        int d = 0;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.println("Dame un número: ");
        numero = tec.nextInt();

        while(numero < 0)
        {
            System.out.println("El número ha de ser positivo.");
            System.out.println("Dame un número: ");
            numero = tec.nextInt();
        }
        
        if(numero == 0)
            d = 1;

        else
            while(numero > 0)
            {
                numero = numero/10;
                d++;
            }

        System.out.println("El número de dígitos del valor introducido es: " +d);

        tec.close();

    }    
}
