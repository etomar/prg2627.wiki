````java 

import java.util.Scanner;

public class PRG2_1
{
    private static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        int numero1, numero2;

        System.out.print("Introduce un numero: ");
        numero1 = sc.nextInt();

        System.out.print("Introduce un numero: ");
        numero2 = sc.nextInt();

        if(numero1 > numero2)
        {
            System.out.println("El numero " + numero1 + " es mayor que " + numero2);
        }

        else if(numero1 < numero2)
        {
            System.out.println("El numero " + numero1 + " es menor que " + numero2);
        }

        else
        {
            System.out.println("Ambos numeros son iguales");
        }
    }
}
````