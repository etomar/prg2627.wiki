```Java
import java.util.Scanner;

public class PRG1_9 {
    
    public static void main(String[] args) {
        
        Scanner tec = new Scanner(System.in);
        double c, f, k, r;

        System.out.println("Dime una temperatura en grados centígrados: ");
        c = tec.nextDouble();

        f= c+1.8 + 32;
        k= c + 273.15;
        r = c * 0.8;

        System.out.println("Valor en grados centigrados: " + c + "ºC, Valor en Farenheit: " + f + "ºF, Su valor en Kelvin : " + k + "ºK, Su valor en Reamur : " + r + "ºR.");

        tec.close();
    }
}
```