```` java

import java.util.Scanner;

public class PRG1_1_Michelle
{
    private static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        int numero1, numero2, numero3;

        System.out.print("Introduce un número: ");
        numero1 = Integer.parseInt(sc.nextLine());

        System.out.print("Introduce un número: ");
        numero2 = Integer.parseInt(sc.nextLine());

        System.out.print("Introduce un número: ");
        numero3 = Integer.parseInt(sc.nextLine());
        
        int suma = numero1 + numero2 + numero3;

        System.out.println("La suma de los números " + numero1 + " + " + numero2 + " + " + numero3 + "\nEs igual a: " + suma);
    }
}
````