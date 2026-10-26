``` java
import java.util.Scanner;

public class Ejercicio29 {
    public static void menor0(float dia, int numDia) {
        if (dia < 10) {
            System.out.println("La temperatura media del dia " + numDia +" es menor a 0");
        }
        System.out.println("Su temperatura media es " + dia);
    }

    public static void resumen(float dia1, float dia2, float dia3, float dia4, float dia5, float dia6, float dia7, float dia8, float dia9, float dia10) {
        float temperaturaMedia = dia1 + dia2 + dia3 + dia4 + dia5 + dia6 + dia7 + dia8 + dia9 + dia10;
        int diasBajo0 = 0;
        System.out.println("La temperatura media de los 10 días es " + temperaturaMedia);
        
        if (dia1 < 0) diasBajo0++;
        if (dia2 < 0) diasBajo0++;
        if (dia3 < 0) diasBajo0++;
        if (dia4 < 0) diasBajo0++;
        if (dia5 < 0) diasBajo0++;
        if (dia6 < 0) diasBajo0++;
        if (dia7 < 0) diasBajo0++;
        if (dia8 < 0) diasBajo0++;
        if (dia9 < 0) diasBajo0++;
        if (dia10 < 0) diasBajo0++;
        System.out.println((diasBajo0 <= 1 ? "Ha habido " : "Han habido ") + diasBajo0 + (diasBajo0 <= 1 ? " día " : " días ") + " bajo cero en estos 10 días");
    }

    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);
        float dia1 = 0;
        float dia2 = 0; 
        float dia3 = 0;
        float dia4 = 0;
        float dia5 = 0;
        float dia6 = 0;
        float dia7 = 0;
        float dia8 = 0;
        float dia9 = 0;
        float dia10 = 0;
        float temperatura;

        float temp1, temp2, temp3, temp4, temp5;
        for (int i = 1; i <= 10; i++) {
            System.out.println("Introduce la temperatura del dia " + i + " a las 04:00h");
            temp1 = lector.nextFloat();
            System.out.println("Introduce la temperatura del dia " + i + " a las 08:00h");
            temp2 = lector.nextFloat();
            System.out.println("Introduce la temperatura del dia " + i + " a las 12:00h");
            temp3 = lector.nextFloat();
            System.out.println("Introduce la temperatura del dia " + i + " a las 16:00h");
            temp4 = lector.nextFloat();
            System.out.println("Introduce la temperatura del dia " + i + " a las 20:00h");
            temp5 = lector.nextFloat();
            System.out.println("Introduce la temperatura del dia " + i + " a las 23:59h");

            temperatura = temp1 + temp2 + temp3 + temp4 + temp5;
            if (i == 1) {
                dia1 = temperatura;
                menor0(dia1, i);
            }
            if (i == 2) {
                dia2 = temperatura;
                menor0(dia2, i);
            }
            if (i == 3) {
                dia3 = temperatura;
                menor0(dia3, i);
            }
            if (i == 4) {
                dia4 = temperatura;
                menor0(dia4, i);
            }
            if (i == 5) {
                dia5 = temperatura;
                menor0(dia5, i);
            }
            if (i == 6) {
                dia6 = temperatura;
                menor0(dia6, i);
            }
            if (i == 7) {
                dia7 = temperatura;
                menor0(dia7, i);
            }
            if (i == 8) {
                dia8 = temperatura;
                menor0(dia8, i);
            }
            if (i == 9) {
                dia9 = temperatura;
                menor0(dia9, i);
            }
            if (i == 10) {
                dia10 = temperatura;
                menor0(dia10, i);
            }
        }
        resumen(dia1, dia2, dia3, dia4, dia5, dia6, dia7, dia8, dia9, dia10);

        lector.close();
    }
}

``