```java
// Autor: Itzel
// Calcula el volumen y el área de una esfera a partir de su radio.
// v = 4/3 * PI * r^3    s = 4 * PI * r^2

import java.util.Scanner;

public class PRG1_6 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce el radio de la esfera: ");
        double radio = tec.nextDouble();

        double volumen = (4.0 / 3.0) * Math.PI * Math.pow(radio, 3);
        double area = 4 * Math.PI * Math.pow(radio, 2);

        System.out.println("El volumen de la esfera es: " + volumen);
        System.out.println("El área de la esfera es: " + area);

        tec.close();
    }
}