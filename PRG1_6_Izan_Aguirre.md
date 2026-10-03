```java
import java.util.Scanner;
public class Esfera {

    public static void main(String[] args) {
        
        System.out.println("Introduce el radio de la esfera: ");

        Scanner e = new Scanner(System.in);
        double r = e.nextDouble();
        
        
        System.out.println("El volumen de la esfera es: "+4.0/3.0*Math.PI*Math.pow(r , 3)+ " \nEl area es: "+4*Math.PI*Math.pow(r , 2));

        e.close();
    }
}
```