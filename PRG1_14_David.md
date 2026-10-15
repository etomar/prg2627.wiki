```java

import java.util.Scanner;

public class PRG1_14_David
{
    public static void main(String[] args)
    {

    // Variables

    int n;


    // Programa

    Scanner tec = new Scanner(System.in);

    System.out.print("Introduce un número entero: ");
    n = tec.nextInt();

    System.out.printf("Valor en Decimal: %d%n", n);
    System.out.printf("Valor en Octal: %o%n", n);
    System.out.printf("Valor en Hexadecimal: %X%n", n);

    tec.close();
    
    }

}