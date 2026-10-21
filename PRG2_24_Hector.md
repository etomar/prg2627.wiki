``` java
import java.util.Scanner;

public class DigitosNumeroBucle {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);

        int num = lector.nextInt();
        int digitos = 0;

        if (num < 0) {
            System.out.println("El número debe ser positivo");
        } else {
            while (num > 1) {
                num = num / 10;
                digitos++;
            }
            System.out.println("El número tiene " + digitos + " dígitos");
        }

        lector.close();
    }
}

``