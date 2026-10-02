```java
import java.util.Scanner;
public class programacion {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
       double centigrados;
       double fahrenheit;
       double kelvin;
       double reamur;
       System.out.print("Dame  la temperatura en grados centígrados: ");
       centigrados = scanner.nextDouble();
       fahrenheit = (centigrados * 9/5) + 32;
       kelvin = centigrados + 273.15;
       reamur = centigrados * 4/5;
       System.out.println("La temperatura en grados Fahrenheit es: " + fahrenheit);
       System.out.println("La temperatura en grados Kelvin es: " + kelvin);
       System.out.println("La temperatura en grados Reamur es: " + reamur);

    }
}


```