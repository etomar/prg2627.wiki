```java

import java.util.Scanner;

public class PRG2_16_David
{
    public static void main(String[] args)
    {
        // Variables

        int num;
        int suma = 0;
        

        // Programa

        Scanner tec = new Scanner(System.in);

        for(int i = 1; i <= 10; i++)
        {
            System.out.println("Dame un número: ");
            num = tec.nextInt();

            suma = suma + num;
        }

        System.out.println("La suma de los números introducidos: " + suma);
        
        tec.close();

    }
    
}