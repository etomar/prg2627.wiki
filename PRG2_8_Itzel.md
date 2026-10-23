```java
// Autor: Itzel
// Acepta un número entero por teclado y muestra un mensaje indicando si el
// número es positivo, negativo o nulo.

import java.util.Scanner;

public class PRG2_8 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce un número entero: ");
        int numero = tec.nextInt();

        if (numero > 0) {
            System.out.println("El número es positivo");
        } else if (numero < 0) {
            System.out.println("El número es negativo");
        } else {
            System.out.println("El número es nulo");
        }

        tec.close();
    }
}