```java
// Autor: Itzel
Fecha:23/10/26
// Acepta un número entero por teclado, y muestra por pantalla su valor absoluto

import java.util.Scanner;

public class PRG2_9 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);
        System.out.println("Introduce un numero entero: ");
        int entero = tec.nextInt();
        if (entero < 0) {
            entero = entero * -1;
            System.out.println("El valor absoluto es: " + entero);
        }

        tec.close();
    }
}