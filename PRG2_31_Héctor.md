``` java
import java.util.Scanner;

public class Ejercicio31 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);

        System.out.println("Introduce el precio del producto");
        double precio = lector.nextDouble();

        if (precio < 6) System.out.println("El precio del producto es de " + precio + " euros");
        if (precio >= 6 && precio < 60) System.out.println("El precio del producto es de " + (precio * 0.95) + " euros");
        if (precio > 60) System.out.println("El precio del producto es de " + (precio * 0.90) + " euros");

        lector.close();
    }
}

``