```Java
import java.util.Scanner;

public class PRG1_10 {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        System.out.println("Dame el precio final del prroducto: ");
        double precio_final = tec.nextDouble();

        System.out.println("Dame el precio de tarifa del producto: ");
        double precio_tarifa = tec.nextDouble();

        double porcentaje = (1 - precio_final / precio_tarifa) * 100;

        System.out.println("El porcentaje aplicado es: " + porcentaje + "%");

        tec.close();

    }
}
```