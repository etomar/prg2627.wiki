`````java
import java.util.Scanner;

public class PRG2_2
{
    private static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        int numero1, numero2, numero3;

        System.out.print("Introduce un numero: ");
        numero1 = sc.nextInt();

        System.out.print("Introduce un numero: ");
        numero2 = sc.nextInt();

        System.out.print("Introduce un numero: ");
        numero3 = sc.nextInt();

        if(numero1 >= numero2 && numero1 >= numero3)
        {
            System.out.println("El numero " + numero1 + " es mayor que " + numero2 + " y que " + numero3);
        }

        else if(numero2 >= numero1 && numero2 >= numero3)
        {
            System.out.println("El numero " + numero2 + " es mayor que " + numero1 + " y que " + numero3);
        }

        else
        {
            System.out.println("El numero " + numero3 + " es mayor que " + numero1 + " y que " + numero2);
        }
    }
}
````