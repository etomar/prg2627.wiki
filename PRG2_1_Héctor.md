``` java
import java.util.Scanner;

public class Ejercicio1 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);
        int num1 = 0, num2 = 0, numActual;

        for (int i = 1; i <= 2; i++) {
            System.out.println("Introduce un valor");
            numActual = lector.nextInt();

            if (i == 1) num1 = numActual;
            if (i == 2) num2 = numActual;
        }

        if (num1 > num2) {
            System.out.println(num1 + " Es mayor que " + num2);
        } else if (num2 > num1) {
            System.out.println(num2 + " Es mayor que " + num1);
        } else {
            System.out.println(num1 + " Es igual que " + num2);
        }

        lector.close();
    }
}

``