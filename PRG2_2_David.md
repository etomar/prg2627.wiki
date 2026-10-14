```java

import java.util.Scanner;

public class PRG2_2_David
{
    public static void main(String[] args)
    {

    // Variables

    int n1, n2, n3;


    // Programa

    Scanner tec = new Scanner(System.in);

    System.out.println("Ingresa el primer número: ");
    n1 = tec.nextInt();

    System.out.println("Ingresa el segundo número: ");
    n2 = tec.nextInt();

    System.out.println("Ingresa el tercer número: ");
    n3 = tec.nextInt();

    if (n1 > n2 && n1 > n3)
        System.out.println("El número mayor es: " + n1);
    
    else if (n2 > n1 && n2 > n3)
        System.out.println("El número mayor es: " + n2);
    
    else if (n3 > n1 && n3 > n2)
        System.out.println("El número mayor es: " + n3);

    else 
        System.out.println("Todos los números son iguales.");
    
    tec.close();

    }

}