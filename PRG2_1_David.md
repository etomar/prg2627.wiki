```java

import java.util.Scanner;

public class PRG2_1_David
{
    public static void main(String[] args)
    {

    // Variables

    int n1, n2;


    // Programa

    Scanner tec = new Scanner(System.in);

    System.out.println("Ingresa el primer número: ");
    n1 = tec.nextInt();

    System.out.println("Ingresa el segundo número: ");
    n2 = tec.nextInt();

    if (n1 > n2)
        System.out.println("El número mayor es: " + n1);
    
    else if (n1 < n2)
        System.out.println("El número mayor es: " + n2);
    
    else 
        System.out.println("Ambos números son iguales.");
    
    tec.close();

    }

}