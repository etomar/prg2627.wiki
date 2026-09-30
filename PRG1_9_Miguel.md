```Java
import java.util.Scanner;
public class Temperatura {
    public static void main(String args[]) {

        Scanner tec = new Scanner(System.in);

        // Variables temperatura
        System.out.println("Dime una temperatura en grados centígrados.");
        double C = tec.nextDouble();
        double F = C*1.8 + 32;
        double K = C + 273.15;
        double R = C*0.8;

        System.out.println("Has introducido " + C + "ºC, en las diferentes escalas sería: \n" + F + " ºF \n" + K + " K \n" + R + " ºR");

        tec.close();
    }
}
```