```java

import java.util.Scanner;

public class PRG2_33_David
{
    public static void main(String[] args)
    {
        // Variables
        
        int n1, n2, n3;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.println("Introduce el primer número: ");
        n1 = tec.nextInt();

        System.out.println("Introduce el segundo número: ");
        n2 = tec.nextInt();

        System.out.println("Introduce el tercer número: ");
        n3 = tec.nextInt();

        if(n1 > n2 && n1 > n3 && n2 > n3)
        {
            System.out.println("El orden ascendente es: " + n3 + ", " + n2 + ", " + n1);
        }

        else if(n1 > n2 && n1 > n3 && n3 > n2)
        {
            System.out.println("El orden ascendente es: " + n2 + ", " + n3 + ", " + n1);
        }

        else if(n2 > n1 && n2 > n3 && n1 > n3)
        {
            System.out.println("El orden ascendente es: " + n3 + ", " + n1 + ", " + n2);
        }

        else if(n2 > n1 && n2 > n3 && n3 > n1)
        {
            System.out.println("El orden ascendente es: " + n1 + ", " + n3 + ", " + n2);
        }

        else if(n3 > n1 && n3 > n2 && n1 > n2)
        {
            System.out.println("El orden ascendente es: " + n2 + ", " + n1 + ", " + n3);
        }

        else
        {
            System.out.println("El orden ascendente es: " + n1 + ", " + n2 + ", " + n3);
        }

        tec.close();
    }
    
}