```java

import java.util.Scanner;

public class PRG2_5_David

{
    public static void main(String[] args)

    {
    
    // Variables

    int a, b, c;

    // Programa

    Scanner input = new Scanner(System.in);

    System.out.println("Dame el primer número: ");
    a = input.nextInt();

    System.out.println("Dame el segundo número: ");
    b = input.nextInt();

    System.out.println("Dame el tercer número: ");
    c = input.nextInt();


    if (a == b && b == c)
        System.out.println("Los tres números son iguales");

    else if (a == b && b != c)
        System.out.println("El primer y segundo número son iguales");

    else if (a != b && b == c)
        System.out.println("El segundo y tercer número son iguales");

    else if (a == c && b != c)
        System.out.println("El primer y tercer número son iguales");

    else
        System.out.println("Los tres números son diferentes");

    input.close();
    
    }
    
}