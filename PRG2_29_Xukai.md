```Java
import java.util.Scanner;
public class Ejercicio29 {

    private static final int TOTAL_MEASUREMENTS = 5;

    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        double temp, totalTemp, averageTemp;
        int dayCount, coldDayCount = 0, measurement;

        for (dayCount = 1 ; dayCount <= 10 ; dayCount++) {
            totalTemp = 0;
            System.out.println("--------------- DÍA " + dayCount + "-------------------");
            for (measurement = 1 ; measurement <= TOTAL_MEASUREMENTS ; measurement++) {
                System.out.print("Introduce la temperatura: ");
                temp = sc.nextDouble();
                totalTemp += temp;
            }

            averageTemp = totalTemp / TOTAL_MEASUREMENTS;

            if (averageTemp < 0) {
                coldDayCount++;
            }
        }

        System.out.println("Días con media de temperatura inferior a 0: " + coldDayCount);

        sc.close();
    }
}
```