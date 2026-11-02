```java

import java.util.Scanner;

public class PRG2_31_David
{
    public static void main(String[] args)
    {
        // Variables

        int precio;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.println("Introduce el precio del producto: ");
        precio = tec.nextInt();

        if (precio < 0)
        {
            System.out.println("Error: El precio no puede ser negativo.");
        }

        else
        {
            if (precio >= 6 && precio < 60)
                System.out.println("El precio del producto es: " + precio * 0.95 + " euros.");

            else if (precio >= 60)
                System.out.println("El precio del producto es: " + precio * 0.90 + " euros.");

            else
                System.out.println("El precio del producto es: " + precio + " euros.");
        }

        tec.close();
    }
    
}