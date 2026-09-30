```java
// Autor: Itzel
// Muestra por pantalla la suma de tres números reales, introducidos por teclado.

import java.util.Scanner;

public class PRG1_2 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce un número: ");
        double num1 = tec.nextDouble();

        System.out.print("Introduce un número: ");
        double num2 = tec.nextDouble();

        System.out.print("Introduce un número: ");
        double num3 = tec.nextDouble();

        double suma = num1 + num2 + num3;

        System.out.println("El resultado es: " + suma);

        tec.close();
    }
}