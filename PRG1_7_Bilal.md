```Java

import java.util.Scanner;

public class PRG1_7 {
    public static void main(String args[]){
        Scanner num = new Scanner(System.in);
        double radio, circunferencia, area, volumen;

        System.out.println("Introduce la longitud del radio: ");
        radio = num.nextDouble();

        circunferencia = 2 * Math.PI * radio;

        area = Math.PI * Math.pow(radio, 2);

        volumen = (4.0/3.0) * Math.PI * Math.pow(radio, 3);

        System.out.println("La circunferencia es: " + circunferencia);
        System.out.println("El área es: " + area);
        System.out.println("El volúmen es:" + volumen);

        num.close();
    }
}

```