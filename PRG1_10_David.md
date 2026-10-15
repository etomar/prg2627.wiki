```java

import java.util.Scanner;

public class PRG1_10_David

{
    public static void main (String args[]) 
    
    {

    // Variables

    double precioFinal;
    double precioTarifa;
    double porcentajeDescuento;


    // Programa

    Scanner tec = new Scanner(System.in);

    System.out.println("Dame el precio final pagado por el producto: ");
    precioFinal = tec.nextDouble();

    System.out.println("Dame el precio de tarifa del producto: ");
    precioTarifa = tec.nextDouble();

    porcentajeDescuento = (precioTarifa > 0 && precioFinal >= 0 && precioTarifa >= precioFinal) ? ((precioTarifa - precioFinal) / precioTarifa) * 100 : Double.NaN;

    System.out.println("El porcentaje de descuento aplicado es: " + porcentajeDescuento + "%");

    tec.close();

    }
    
}