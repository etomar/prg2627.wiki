````java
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

        if(numero1 <= numero2 && numero1 <= numero3)
        {
            if(numero2 <= numero3)
            {
                System.out.println(numero1);
                System.out.println(numero2);
                System.out.println(numero3);
            }
           else
           {
                System.out.println(numero1);
                System.out.println(numero3);
                System.out.println(numero2);
           }
        }

        else if(numero2 <= numero1 && numero2 <= numero3)
        {
            if(numero1 <= numero3)
            {
                System.out.println(numero2);
                System.out.println(numero1);
                System.out.println(numero3);
            }
           else
           {
                System.out.println(numero2);
                System.out.println(numero3);
                System.out.println(numero1);
           }
        }

        else
        { 
            if(numero2 <= numero3)
            {
                System.out.println(numero3);
                System.out.println(numero1);
                System.out.println(numero2);
            }
           else
           {
                System.out.println(numero3);
                System.out.println(numero2);
                System.out.println(numero1);
           }
        }   
    }
}

````