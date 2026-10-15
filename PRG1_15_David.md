```java

import java.util.Scanner;

public class PRG1_15_David

{
    public static void main(String[] args)
    {

    // Variables

    char caracter;

    // Programa y logica

    Scanner tec = new Scanner(System.in);

    System.out.print("Introduce un carácter: ");
    caracter = tec.next().charAt(0);

    int asciiDecimal = (int) caracter;

    System.out.printf("Código ASCII en Decimal: %d\n ", asciiDecimal);
    System.out.printf("Código ASCII en Hexadecimal: %X\n", asciiDecimal);

    tec.close();
    
    }
    
}
