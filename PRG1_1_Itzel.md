```java
// Autor: Itzel
// Muestra por pantalla la suma de tres números enteros, introducidos por teclado.

import java.util.Scanner;

public class PRG1_1 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce un número entero: ");
        int num1 = tec.nextInt();

        System.out.print("Introduce un número entero: ");
        int num2 = tec.nextInt();

        System.out.print("Introduce un número entero: ");
        int num3 = tec.nextInt();

        int suma = num1 + num2 + num3;

        System.out.println("La suma es: " + suma);

        tec.close();
    }
}