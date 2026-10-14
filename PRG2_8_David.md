```java

import java.util.Scanner;

public class PRG2_8_David
{
    public static void main(String[] args)
    {

    // Variables

    int n;


    // Programa

    Scanner tec = new Scanner(System.in);

    System.out.println("Introduce un valor: ");
    n = tec.nextInt();

    if (n > 0)
        System.out.println("El valor es positivo.");
    
    else if (n < 0)
        System.out.println("El valor es negativo.");

    else
        System.out.println("El valor es nulo.");

    tec.close();

    }
}
