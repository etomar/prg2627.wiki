```java
import java.util.Scanner;
public class Circulo {

    public static void main(String[] args) {
        
        System.out.println("Introduce el radio de la circunferencia: ");

        Scanner e = new Scanner(System.in);
        double r = e.nextDouble();
        
        
        System.out.println("La longitud de la circunferencia es: "+2*Math.PI*r+
"\nEl área del círculo es: "+Math.PI*Math.pow(r , 2)+ 
"\nEl volumen de la esfera es: "+4.0/3.0*Math.PI*Math.pow(r , 3));

        e.close();
    }
}
```