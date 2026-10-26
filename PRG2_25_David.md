```java

// Ejercicio 25 usando el "for".

import java.util.Scanner;

public class PRG2_25_David_For
{
    public static void main(String[] args)
    {
        // Variables

        int num, max = -2147483648, min = 2147483647;
        int contador;
        

        // Programa

        Scanner tec = new Scanner(System.in);

        for(contador = 1; contador <= 10; contador++)
        {
            System.out.println("Dame un número: ");
            num = tec.nextInt();

            if(num % 2 == 0)
            {
                if(num > max)
                    max = num;
            }

            else
            {
                if(num < min)
                    min = num;
            }

        }

        System.out.println("Par mayor: " + max);
        System.out.println("Impar menor: " + min);

        tec.close();

    }
}



// Ejercicio 25 usando "while".

import java.util.Scanner;

public class PRG2_25_David_While
{
    public static void main(String[] args)
    {
        // Variables

        int num, max = -2147483648, min = 2147483647;
        int contador = 0;
        

        // Programa

        Scanner tec = new Scanner(System.in);

        while(contador < 10)
        {
            System.out.println("Dame un número: ");
            num = tec.nextInt();
            contador++;

            if(num % 2 == 0)
            {
                if(num > max)
                    max = num;
            }

            else
            {
                if(num < min)
                    min = num;
            }

        }

        System.out.println("Par mayor: " + max);
        System.out.println("Impar menor: " + min);

        tec.close();

    }
}
