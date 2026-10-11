```java
import java.util.Scanner;
public class Ejercicio10 {
    public static void main (String Args []) {
        Scanner dato = new Scanner (System.in);

        double Tarifa, Precio_F, Descuento;

        System.out.println("Dame el precio de tu tarifa: ");
        Tarifa = dato.nextDouble();
        System.out.println("Dame el precio final de lo pagado: ");
        Precio_F = dato.nextDouble();

        Descuento = ((Tarifa - Precio_F) / Tarifa) * 100;
        
        System.out.println ("Se te da un " + (int)Descuento + " %");
    }
}
```