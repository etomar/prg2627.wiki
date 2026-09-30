```java
//Autor MarcosH

import java.util.Scanner;

public class Descuento {
    public static void main(String[] args) {
       
        double precioFinal, precioTarifa, descuento;

        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce el precio de tarifa: ");
        precioTarifa = teclado.nextDouble();

        System.out.print("Introduce el precio final pagado: ");
        precioFinal = teclado.nextDouble();

        descuento = ((precioTarifa - precioFinal) / precioTarifa) * 100;

        System.out.println("El porcentaje de descuento es: " + descuento + "%");

        teclado.close();
    }
}
```