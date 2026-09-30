```Java
import java.util.Scanner;

public class Esfera {
    public static void main(String agrs[]) {
        Scanner tec = new Scanner(System.in);

        System.out.println("Dime el radio en centímetros de tu esfera");

        double r = tec.nextFloat();
        double area = 4 * Math.PI * Math.pow(r, 2);
        double vol = 4/3 * Math.PI * Math.pow(r,3);

        System.out.println("El área de tu esfera es de " + (float)area + "cm^2 \nEl volumen de tu esfera es de " + (float)vol + "cm^3");

        // Los he convertido a float porque el resultado tiene muchos decimales
        tec.close();
    }
}
```