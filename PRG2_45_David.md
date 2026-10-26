```java

import java.util.Scanner;

public class PRG2_45_David
{
    public static void main(String[] args)
    {
        // Variables

        int n;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.println("Dame un valor positivo para realizar su tabla de multiplicar: ");
        n = tec.nextInt();

        
        if(n > 0)
            for(int i = 1; i <= 10; i++)
                System.out.println(n + " x " + i + " = " + n*i);

        else
            System.out.println("El valor debe ser positivo.");


        tec.close();

    }

}