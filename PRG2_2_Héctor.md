``` java
import java.util.Scanner;

public class Ejercicio2 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);

        int num1 = 0, num2 = 0, num3 = 0, numActual, max;

        for (int i = 1; i <= 3; i++) {
            System.out.println(i == 1 ? "Introduce un valor" : "Introduce un valor diferente al anterior");
            numActual = lector.nextInt();

            if (i == 1) num1 = numActual;
            if (i == 2) num2 = numActual;
            if (i == 3) num3 = numActual;
        }

        if (num1 > num2 && num1 > num3) {
            max = num1;
        } else if (num2 > num1 && num2 > num3) {
            max = num2;
        } else max = num3;

        System.out.println("El número mayor es " + max);

        lector.close();
    }
}

``