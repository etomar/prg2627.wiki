```java
import java.util.Scanner;
public class programacion {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
      double C; // capital euros
      double R; //interes
      double T ; //tiempo
      double beneficios;
      System.out.println("Introduce el capital en euros: ");
      C = scanner.nextDouble();
      System.out.println("Introduce el interes: ");
      R = scanner.nextDouble();
      System.out.println("Introduce el tiempo: ");
      T = scanner.nextDouble();
        beneficios = C * R * T;
        System.out.println("El beneficio es: " + beneficios);



    }
}
```
