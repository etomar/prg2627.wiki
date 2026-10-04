´´´Java

import java.util.Scanner;

public class PRG1_6 {
    public static void main(String args[]){
        Scanner num= new Scanner(System.in);
        double radio, area, volumen;

        System.out.println("Introduce el radio de la esfera: ");
        radio = num.nextDouble();

        area = 4.0 * Math.PI * Math.pow(radio, 2);

        volumen = 4.0 / 3.0 * Math.PI * Math.pow(radio, 3);

        System.out.println("El área de la esfera es: " + area);
        System.out.println("El volumen de la esfera es: " +  volumen);

        num.close();

    }
}

´´´