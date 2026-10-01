```java

import java.util.Scanner;

public class PorcentajeDescuento {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce el precio de tarifa: ");
        double precioTarifa = sc.nextDouble();

        System.out.print("Introduce el precio final pagado: ");
        double precioFinal = sc.nextDouble();

        if (precioTarifa <= 0) {
            System.out.println("Error: el precio de tarifa debe ser mayor que 0.");
        } else if (precioFinal > precioTarifa) {
            System.out.println("Error: el precio final no puede ser mayor que el precio de tarifa.");
        } else {
            double descuento = ((precioTarifa - precioFinal) / precioTarifa) * 100;
            System.out.printf("El porcentaje de descuento aplicado es: %.2f%%%n", descuento);
        }

        sc.close();
    }
}

```