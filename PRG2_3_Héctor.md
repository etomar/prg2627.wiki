``` java
import java.util.Scanner;

public class Ejercicio3 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);
        int num1 = 0, num2 = 0, num3 = 0, numActual, min = 0, med = 0, max = 0;
        
        for (int i = 1; i <= 3 ; i++) {
            System.out.println(i == 1 ? "Introduce un numero" : "Introduce un valor diferente al anterior");
            numActual = lector.nextInt();
            
            if (i == 1) num1 = numActual;
            if (i == 2) num2 = numActual;
            if (i == 3) num3 = numActual;
        }

        if (num1 > num2 && num1 > num3) {
            max = num1;
        } else if (num2 > num1 && num2 > num3) {
            max = num2;
        } else if (num3 > num1 && num3 > num2) {
            max = num3;
        }
        
        if (num1 < num2 && num1 < num3) {
            min = num1;
        } else if (num2 < num1 && num2 < num3) {
            min = num2;
        } else if (num3 < num1 && num3 < num2) {
            min = num3;
        }

        if (num1 != min && num1 != max) {
            med = num1;
        } else if (num2 != min && num2 != max) {
            med = num2;
        } else if (num3 != min && num3 != max) {
            med = num3;
        }

        System.out.println("Menor: " + min + " Intermedio: " + med + " Mayor: " + max);
        lector.close();
    }
}

``