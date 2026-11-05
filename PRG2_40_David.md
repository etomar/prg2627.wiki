```java

import java.util.Scanner;

public class PRG2_40_David
{
    public static void main(String[] args)
    {
        // Variables

        int a, b, c;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce el primer número: ");
        a = tec.nextInt();

        System.out.print("Introduce el segundo número: ");
        b = tec.nextInt();

        System.out.print("Introduce el tercer número: ");
        c = tec.nextInt();

        if (a > b && b > c)
        {
            System.out.println("Orden ascendente: " + c + " < " + b + " < " + a);
        }

        else if (a < b && b < c)
        {
            System.out.println("Orden ascendente: " + a + " < " + b + " < " + c);
            System.out.println("El orden de menor a mayor coincide con el orden en el que se han introducido.");
        }

        else if (a < b && b > c && a > c)
        {
            System.out.println("Orden ascendente: " + c + " < " + a + " < " + b);
        }

        else if (a < b && b > c && a < c)
        {
            System.out.println("Orden ascendente: " + a + " < " + c + " < " + b);
        }

        else if (a > b && b < c && a > c)
        {
            System.out.println("Orden ascendente: " + b + " < " + a + " < " + c);
        }

        tec.close();
    }
}