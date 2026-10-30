``` java
import java.util.Scanner;

public class Ejercicio8 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);

        System.out.println("Introduce un valor");
        int num = lector.nextInt();

        if (num > 0) System.out.println("El numero es positivo");
        if (num == 0) System.out.println("El numero es igual a 0");
        if (num < 0) System.out.println("El numero es negativo");

        lector.close();
    }
}

``