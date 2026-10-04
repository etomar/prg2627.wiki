```Java

import java.util.Scanner;

public class PRG1_2 {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        System.out.println("Introducir 1º número: ");
        double numero1 = tec.nextDouble();

        System.out.println("Introduce 2º número: ");
        double numero2 = tec.nextDouble();

        System.out.println("Introducir 3º número: ");
        double numero3 = tec.nextDouble();

        double suma = numero1 + numero2 + numero3;

        System.out.println("Suma: " + suma);

        tec.close();
    }
}
```