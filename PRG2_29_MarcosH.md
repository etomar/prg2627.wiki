```Java
import java.util.Scanner;

public class Ejercicio29 {
    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        final int NUM_DIAS = 10;
        final int NUM_TEMP = 5;

        float temperatura, suma, media;

        int negativa = 0;

        // j es el número de días
        // i es el número de temperaturas de cada día

        for (int j = 1; j <= NUM_DIAS; j++) {

            suma = 0; // Reiniciamos la suma para cada día

            System.out.println("Temperaturas del día " + j + ":");

            for (int i = 1; i <= NUM_TEMP; i++) {

                System.out.print("\tTemperatura " + i + ": ");
                temperatura = tec.nextFloat();

                suma = suma + temperatura;
            }

            media = suma / NUM_TEMP;

            System.out.println("Media del día " + j + ": " + media);

            if (media < 0) {
                negativa++;
            }
        }

        System.out.println("El número de días con temperatura media negativa es: " + negativa);

        tec.close();
    }
}
```