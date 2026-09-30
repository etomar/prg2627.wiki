```Java
import java.util.Scanner;

public class Circunferencia {
    public static void main(String agrs[]) {
        Scanner tec = new Scanner(System.in);

        System.out.println("Dime el radio en centímetros de tu esfera");

        double r = tec.nextFloat();
        double circ = 2 * Math.PI * r;
        double area = 4 * Math.PI * Math.pow(r, 2);
        double vol = 4/3 * Math.PI * Math.pow(r,3);

        System.out.println("\nLa circunferencia de tu esfera es de "+ (float)circ + "cm \nEl área de tu esfera es de " + (float)area + "cm^2 \nEl volumen de tu esfera es de " + (float)vol + "cm^3");

        // Convertidos a float para no tener tantos decimales

        tec.close();
    }
}
```