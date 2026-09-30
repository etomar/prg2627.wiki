```Java
//Autor MarcosH
import java.util.Scanner;

public class Ejercicio4 {
    public static void main(String[] args) {

    Scanner teclado= new Scanner(System.in);
    double num1, num2, suma, resta, multi, division;

        System.out.print("Introduce un número: ");
        num1 = teclado.nextDouble();

        System.out.print("Introduce otro número: ");
        num2 = teclado.nextDouble();

        suma = num1 + num2;
        resta = num1 - num2;
        multi= num1 * num2;
        division = num1 / num2;

        System.out.println("Suma: "+ suma);
        System.out.println("Resta: "+ resta);
        System.out.println("Multiplicación: "+ multi);
        System.out.println("División: "+ division);
    }
}
```