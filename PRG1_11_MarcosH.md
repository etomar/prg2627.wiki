´´´Java

//Autor MarcosH

import java.util.Scanner;

public class Capital_Tiempo {
    public static void main(String[] args) {
        double c, r, t, interes;
        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce el capital: ");
        c = tec.nextDouble();

        System.out.print("Introduce el interés (%): ");
        r = tec.nextDouble();

        System.out.print("Introduce el tiempo: ");
        t = tec.nextDouble();

        interes  = c * r * t / 100;

        System.out.println("El interés generado es de: " + interes);
        
        tec.close();
    }
}
´´´