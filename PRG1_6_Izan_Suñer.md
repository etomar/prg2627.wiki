```java
import java.util.Scanner;
public class programacion {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
       double radio;
       double area;
       double volumen;
       double longuitud;
        System.out.print("Dame la longuitud del radio de la esfera para calcular su area y volumen: ");
        radio = scanner.nextDouble();
        longuitud = 2 * radio;
       area = 4 * Math.PI * Math.pow(radio, 2);
       volumen = (4/3) * Math.PI * Math.pow(radio, 3);
       System.out.println("El área de la esfera es: " + area);
       System.out.println("El volumen de la esfera es: " + volumen);
       System.out.println("La longitud del radio de la esfera es: " + longuitud);
    }
}


```