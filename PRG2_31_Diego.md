```java
import java.util.Scanner;
public class Ejercicio31{
    public static void main(String[] args) {
        Scanner dato = new Scanner (System.in);

        double precio;

        System.out.println("Dame el precio de tu producto:");
        precio = dato.nextDouble();

        if (precio >= 6){
            precio *= 0.95;
        }
        else if (precio >= 60){
            precio *= 0.90;
        }


        System.out.println("El precio total del producto sera: " + precio);
    }
}
```