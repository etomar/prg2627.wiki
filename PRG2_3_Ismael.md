```java

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        int num1, num2, num3, aux;

        System.out.print("Introduce el primer número: ");
        num1 = teclado.nextInt();

        System.out.print("Introduce el segundo número: ");
        num2 = teclado.nextInt();

        System.out.print("Introduce el tercer número: ");
        num3 = teclado.nextInt();

        // Ordenar los números de menor a mayor
        if (num1 > num2) {
            aux = num1;
            num1 = num2;
            num2 = aux;
        }

        if (num1 > num3) {
            aux = num1;
            num1 = num3;
            num3 = aux;
        }

        if (num2 > num3) {
            aux = num2;
            num2 = num3;
            num3 = aux;
        }

        System.out.println("Números ordenados de forma ascendente:");
        System.out.println(num1 + ", " + num2 + ", " + num3);

        teclado.close();
    }
}

``