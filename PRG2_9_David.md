```java

import java.util.Scanner;

public class PRG2_9_David

{
    public static void main(String[] args)

    {
    // Variables

    int valor;

    // Programa

    Scanner input = new Scanner(System.in);

    System.out.println("Dame un valor: ");
    valor = input.nextInt();

    if (valor < 0)
        System.out.println("El valor absoluto del número introducido es " + (-valor));

    else
        System.out.println("El valor absoluto del número introducido es " + valor);

    input.close();
    
    }
}