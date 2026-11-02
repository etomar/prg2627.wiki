```java

import java.util.Scanner;

public class PRG2_21_David
{
    public static void main(String[] args)
    {
        // Variables

        int dividendo, divisor, cociente = 0;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.println("Introduce el dividendo: ");
        dividendo = tec.nextInt();

        System.out.println("Introduce el divisor: ");
        divisor = tec.nextInt();


        while(dividendo >= divisor)
        {
            dividendo = dividendo - divisor;
            cociente++;
        }

        System.out.println("El cociente final es: " + cociente);

        tec.close();
    }   

    
}