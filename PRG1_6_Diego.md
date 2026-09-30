```java
import java.util.Scanner;

public class Ejercicio6 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        double radio, area, volumen;
        
        System.out.println("Dame el radio de tu esfera: ");
        radio = dato.nextDouble();

        volumen = 4.0 / 3.0 * Math.PI * Math.pow(radio, 3);
        area = 4.0 * Math.PI * Math.pow(radio, 2);

        System.out.println("El Volumen es = " + volumen);
        System.out.println("El Area es = " + area);
    }

}
```