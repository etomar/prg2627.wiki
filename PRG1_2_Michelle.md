`````java
import java.util.Scanner;

public class Ejercicio3
{
    private static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        int num1, num2, num3;

        System.out.print("Introduce un numero: ");
        num1 = sc.nextInt();

        System.out.print("Introduce un numero: ");
        num2 = sc.nextInt();

        System.out.print("Introduce un numero: ");
        num3 = sc.nextInt();
         
        int suma = num1 + num2 + num3;
        
        System.out.println("La suma de " + num1 + " + " + num2 + " + " + num3 + " es = " + suma);
    }
}
````