´´´´ java
import java.util.Scanner;

public class PRG1_1_Jackson
{
    public static void main(String[] args)
    {
        Scanner scan = new Scanner(System.in);

        double num1;
        double num2;
        double num3;
        double suma;

        System.out.println("ingrese el numero 1: ");
        num1 = scan.nextDouble();

        System.out.println("ingrese el numero 2: ");
        num2 = scan.nextDouble();

        System.out.println("ingrese el numero 3: ");
        num3 = scan.nextDouble();

        suma = num1 + num2 + num3;

        System.out.println("la nota final es de: "  + suma);
    }
    
}

´´´´