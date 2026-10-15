````java
import java.util.Scanner;

public class PRG2_9
{
    private static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        int numero1;

        System.out.print("Ingrese un numero: ");
        numero1 = sc.nextInt();

        if(numero1 < 0)
        {
            numero1 *= -1;
        }

        System.out.println(numero1);
    }
}
````