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

            System.out.println("Introduce un número. El primer valor es para el valor alto, y el segundo para el valor bajo: ");
            n = tec.nextInt();

            if (i == 1)
                num1 = n;

            if (i == 2)
                num2 = n;

            if (num2 == 0)
            {
                System.out.println("No se puede dividir entre 0.");
            }

            else if (num1 == num2)
            {
                System.out.println("El primer valor no puede ser igual que el segundo.");
            }

            else
            {
                if(num1 % num2 == 0)
                {
                    System.out.println("El segundo valor es divisor del primero o lo que es lo mismo, el primero es múltiplo del segundo.");
                }

                else
                {
                    System.out.println("El segundo valor no es divisor del primero o lo que es lo mismo, el primero no es múltiplo del segundo.");
                }
            }

        }

        tec.close();
    }
    
}