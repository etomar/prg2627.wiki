```java

import java.util.Scanner;

public class Ejercicio_9n
{
    public static void main(String[] args)
    {

    // Variables

    int n;

    // Programa y logica

    Scanner tec = new Scanner(System.in);

    System.out.print("Introduce un número entero: ");
    n = tec.nextInt();

    System.out.println("Valor en Decimal: " + n);
    System.out.println("Valor en Octal: " + Integer.toOctalString(n));
    System.out.println("Valor en Hexadecimal: " + Integer.toHexString(n));


    }

}