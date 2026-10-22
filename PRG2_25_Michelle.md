````java 
import java.util.Scanner;

public class PRG2_25
{
    private static Scanner sc = new Scanner(System.in);
    public static void main(String[] args)

        int numero = 0, contador = 0;
        int parMayor = Integer.MIN_VALUE;
        int imparMenor = Integer.MAX_VALUE;

        while(contador < 10)
        {
            System.out.print("Introduce 10 numeros: ");
            numero = sc.nextInt();

            if (numero % 2 == 0)
            {
                if (numero > parMayor)
                {
                    parMayor = numero;
                }
            }
            else
            {
                if (numero < imparMenor)
                {
                    imparMenor = numero;
                }
            }
            contador++;
        }
        System.out.println("El numero par mayor es: " + parMayor);
        System.out.println("El numero impar menor es: " + imparMenor);
}
````