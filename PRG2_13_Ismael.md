```java


import java.util.Scanner;

public class PRG2_13_Ismael {

    public static void main(String[] args) {

        Scanner teclado = new Scanner(System.in);

        int lecturaAnterior, lecturaActual, llamadas;
        int pasos;

        double gastosFijos, gastosConsumo;
        double iva, total;

        System.out.print("Introduce la lectura anterior: ");
        lecturaAnterior = teclado.nextInt();

        System.out.print("Introduce la lectura actual: ");
        lecturaActual = teclado.nextInt();

        System.out.print("Introduce el numero de llamadas: ");
        llamadas = teclado.nextInt();

        pasos = lecturaActual - lecturaAnterior;

        gastosFijos = llamadas * 4 * 0.01;

        if (pasos <= 100) {
            gastosConsumo = pasos * 0.07;
        } 
        else if (pasos <= 250) {
            gastosConsumo = (100 * 0.07)
                    + ((pasos - 100) * 0.06);
        } 
        else {
            gastosConsumo = (100 * 0.07)
                    + (150 * 0.06)
                    + ((pasos - 250) * 0.04);
        }

        iva = (gastosFijos + gastosConsumo) * 0.21;

        
        total = gastosFijos + gastosConsumo + iva;

        
        System.out.println("\n----- FACTURA TELEFONICA -----");

        System.out.printf("Gastos fijos: %.2f euros%n", gastosFijos);
        System.out.printf("Gastos de consumo: %.2f euros%n", gastosConsumo);
        System.out.printf("IVA (21%%): %.2f euros%n", iva);
        System.out.printf("TOTAL FACTURA: %.2f euros%n", total);

        teclado.close();
    }
}

```
