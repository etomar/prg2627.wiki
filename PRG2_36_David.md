```java

import java.util.Scanner;

public class PRG2_36_David
{
    public static void main(String[] args)
    {
        // Variables

        int n, num1 = 1, num2 = 1;


        // Programa

        Scanner tec = new Scanner(System.in);

        for(int i = 1; i <= 2; i++)
        {

            System.out.println("Introduce un número: ");
            n = tec.nextInt();

            if (i == 1)
                num1 = n;

            if (i == 2)
                num2 = n;
        }

        if (num1 > num2 && num2 == 0)
        {
            System.out.println("No se puede dividir entre 0.");
        }

        else if (num2 > num1 && num1 == 0)
        {
            System.out.println("No se puede dividir entre 0.");
        }

        else if (num1 == num2)
        {
            System.out.println("El primer valor no puede ser igual que el segundo.");
        }

        else
        {
            
            if (num1 > num2)
            {
                if(num1 % num2 == 0)
                {
                    System.out.println(num2 + " es divisor de " + num1 + ", es decir, " + num1 + " es múltiplo de " + num2);
                }

                else
                {
                    System.out.println(num2 + " no es divisor de " + num1 + ", es decir, " + num1 + " no es múltiplo de " + num2);
                }
            }

            else
            {
                if(num2 % num1 == 0)
                {
                    System.out.println(num1 + " es divisor de " + num2 + ", es decir, " + num2 + " es múltiplo de " + num1);
                }

                else
                {
                    System.out.println(num1 + " no es divisor de " + num2 + ", es decir, " + num2 + " no es múltiplo de " + num1);
                }
            }
        
        }

        tec.close();
    }
    
}