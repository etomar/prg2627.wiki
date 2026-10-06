```java
// Autor: Itzel
// Lee una temperatura en grados centígrados y la convierte a Reamur, Farenheit y Kelvin.
// Equivalencias: C/100 = R/80 = (F-32)/180 = (K-273)/100

import java.util.Scanner;

public class PRG1_9 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce la temperatura en grados centígrados: ");
        double celsius = tec.nextDouble();

        double reamur = celsius * 80.0 / 100.0;
        double farenheit = celsius * 180.0 / 100.0 + 32;
        double kelvin = celsius * 100.0 / 100.0 + 273;

        System.out.println("Reamur: " + reamur);
        System.out.println("Farenheit: " + farenheit);
        System.out.println("Kelvin: " + kelvin);

        tec.close();
    }
}