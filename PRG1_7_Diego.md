```java
import java.util.Scanner;

public class Ejercicio7 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        double radio, longi, area, volumen;
        
        System.out.println("Dame el radio de tu esfera: ");
        radio = dato.nextDouble();

        volumen = 4.0 / 3.0 * Math.PI * Math.pow(radio, 3);
        area = Math.PI * Math.pow(radio, 2);
        longi =  2 * Math.PI * radio;

        System.out.println("El Volumen es = " + (float)volumen + " cm"); //"(Float)" se aplica para que el decimal no sea tan largo.
        System.out.println("El Area es = " + (float)area + " cm");
        System.out.println("El Longitud es = " + (float)longi + " cm");

    }

}
```