``` java
import java.util.Scanner;

public class Ejercicio16 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);

        int total = 0;

        for (int c = 0; c < 10; c++) {
            System.out.println("Introduce el numero n." + (c + 1));
            int num = lector.nextInt();
            total += num;
        }

        System.out.println("El total de los 10 números es: " + total);

        lector.close();
    }
}

``