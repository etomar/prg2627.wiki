```java

import java.util.Scanner;

public class PRG2_18_David
{
    public static void main(String[] args)
    {
        // Variables

        int a, b, resultado = 0;
        

        // Programa

        Scanner tec = new Scanner(System.in);
        
        System.out.println("Introduce un número: ");
        a = tec.nextInt();

        System.out.println("Introduce otro número: ");
        b = tec.nextInt();


        // Sólo sirve para números enteros positivos.

        for(int i = 1; i <= b; i++)
        {
            resultado += a;
        }

        System.out.println("El resultado de la multiplicación es: " + resultado);

        tec.close();
        
    }
    
}