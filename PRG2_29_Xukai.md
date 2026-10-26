```Java
import java.util.Scanner;
public class Ejercicio29 {
    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        double temp, totalTemp, averageTemp;
        int dayCount, coldDayCount = 0, measurement;

        for (dayCount = 1 ; dayCount <= 10 ; dayCount++) {
            totalTemp = 0;
            System.out.println("--------------- DÍA " + dayCount + "-------------------");
            for (measurement = 1 ; measurement <= 5 ; measurement++) {
                System.out.print("Introduce la temperatura: ");
                temp = sc.nextDouble();
                totalTemp += temp;
            }

            averageTemp = totalTemp / 5;

            if (averageTemp < 0) {
                coldDayCount++;
            }
        }

        System.out.println("Días con media de temperatura inferior a 0: " + coldDayCount);

        sc.close();
    }
}
```