```java
// Autor: Itzel
// Muestra por pantalla la nota media de 3 notas reales, introducidas por teclado.

import java.util.Scanner;

public class PRG1_3 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce una nota: ");
        double nota1 = tec.nextDouble();

        System.out.print("Introduce una nota: ");
        double nota2 = tec.nextDouble();

        System.out.print("Introduce una nota: ");
        double nota3 = tec.nextDouble();

        // Paréntesis en el numerador para que la suma se calcule entera antes de dividir
        double media = (nota1 + nota2 + nota3) / 3;

        System.out.println("La media es: " + media);

        tec.close();
    }
}