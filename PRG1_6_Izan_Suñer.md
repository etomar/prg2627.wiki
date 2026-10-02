```java
import java.util.Scanner;
public class programacion {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
       double radio;
       double area;
       double perimetro;
        System.out.print("Dame el radio del circulo para calcular su area y perimetro: ");
        radio = scanner.nextDouble();
       area = Math.PI * Math.pow(radio, 2);
       perimetro = 2 * Math.PI * radio;
       System.out.println("El área del círculo es: " + area);
       System.out.println("El perímetro del círculo es: " + perimetro);
    }
}



```