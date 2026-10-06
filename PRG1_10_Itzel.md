```java
// Autor: Itzel
// Lee el precio final pagado por un producto y su precio de tarifa,
// y calcula el porcentaje de descuento aplicado.

import java.util.Scanner;

public class PRG1_10 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce el precio de tarifa: ");
        double tarifa = tec.nextDouble();

        System.out.print("Introduce el precio final pagado: ");
        double precioFinal = tec.nextDouble();

        double descuento = (tarifa - precioFinal) / tarifa * 100;

        System.out.println("Porcentaje de descuento: " + descuento + "%");

        tec.close();
    }
}