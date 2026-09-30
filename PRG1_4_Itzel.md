```java
// Autor: Itzel
// Lee dos números y calcula y escribe el valor de su suma, resta, producto y división.

import java.util.Scanner;

public class PRG1_4 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce el primer número: ");
        double num1 = tec.nextDouble();

        System.out.print("Introduce el segundo número: ");
        double num2 = tec.nextDouble();

        double suma = num1 + num2;
        double resta = num1 - num2;
        double producto = num1 * num2;
        double division = num1 / num2;

        System.out.println("Suma: " + suma);
        System.out.println("Resta: " + resta);
        System.out.println("Producto: " + producto);
        System.out.println("División: " + division);

        tec.close();
    }
}