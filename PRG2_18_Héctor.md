``` java
import java.util.Scanner;

public class Ejercicio18 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);
        int num1, num2, numBase;

        System.out.println("Introduce el primer valor");
        num1 = lector.nextInt();
        numBase = num1;

        System.out.println("Introduce el segundo valor");
        num2 = lector.nextInt();

        for (int i = 1; i < num2; i++) {
            System.out.println(num1 + numBase);
            num1 = num1 + numBase;
        }

        System.out.println("El resultado final de la multiplicación sucesiva es: " + num1);
        lector.close();
    }
}

``