´ ´ ´Java
//Autor MarcosH

import java.util.Scanner;

public class SumaTresNumeros {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce el primer número: ");
        int num1 = teclado.nextInt();

        System.out.print("Introduce el segundo número: ");
        int num2 = teclado.nextInt();

        System.out.print("Introduce el tercer número: ");
        int num3 = teclado.nextInt();

        int suma = num1 + num2 + num3;

        System.out.println("La suma es: " + suma);

        teclado.close();
    }
}
´ ´ ´