```java
import java.util.Scanner;
public class programacion {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
      float x;
      float problema = 0;
      System.out.println("Ingrese un numero: ");
      x = scanner.nextFloat();
      problema = 6 *(x*x*x*x) -(x*x) + 3*x -5;
      System.out.println("El valor del problema es: " + problema);
    }
}
```

