```java

import java.util.Scanner;

public class PRG2_51_David
{
    public static void main(String[] args)
    {
        // Variables

        int n1, n2, producto = 0;

        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.println("Introduce el primer número: ");
        n1 = tec.nextInt();

        System.out.println("Introduce el segundo número: ");
        n2 = tec.nextInt();

        while(n2 > 0)
        {
            if(n2 % 2 != 0)
            {
                producto += n1;
            }

            n1 *= 2;
            n2 /= 2;
        }

        System.out.println("El producto es: " + producto);

        tec.close();
    }   
}