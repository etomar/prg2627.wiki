```Java

import java.util.Scanner;

public class PRG1_2 {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        System.out.println("Introducir nota de primer trimestre: ");
        double numero1 = tec.nextDouble();

        System.out.println("Introduce nota de segundo trimestre: ");
        double numero2 = tec.nextDouble();

        System.out.println("Introducir nota de tercer trimestre: ");
        double numero3 = tec.nextDouble();

        double media = (numero1 + numero2 + numero3) / 3;

        System.out.println("Media: " + media);

        tec.close();
    }
}

```