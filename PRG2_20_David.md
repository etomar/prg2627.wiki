```java

import java.util.Scanner;

public class PRG2_20_David
{
    public static void main(String[] args)
    {
        // Variables

        int a, b, resultado = 1;
        
        
        // Programa

        Scanner tec = new Scanner(System.in);
        
        System.out.println("Introduce un número: ");
        a = tec.nextInt();

        System.out.println("Introduce otro número: ");
        b = tec.nextInt();

        
        // Sólo sirve para números enteros positivos.

        for(int i = 1; i <= b; i++)
        {
            resultado *= a;
        }

        System.out.println("El resultado de la potencia es: " + resultado);

        tec.close();
        
    }
    
}