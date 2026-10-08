````java
import java.util.Scanner;

public class Ejercicio4
{
    private static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        int num1, num2;

        System.out.print("Introduce un numero: ");
        num1 = sc.nextInt();

        System.out.print("Introduce un numero: ");
        num2 = sc.nextInt();
         
        int suma = num1 + num2;
        int resta = num1 - num2;
        int producto = num1 % num2;
        int division = num1 / num2;

        System.out.println("La suma de " + num1 + " + " + num2 + " es = " + suma);
        System.out.println("La resta de " + num1 + " - " + num2 + " es = " + resta);
        System.out.println("El producto de " + num1 + " % " + num2 + " es = " + producto);
        System.out.println("La division de " + num1 + " / " + num2 + " es = " + division);
    }
}
````