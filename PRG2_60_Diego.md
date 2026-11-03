```java
import java.util.Scanner;
public class Ejercicio60 {
    public static void main(String [] Args){
        Scanner dato = new Scanner(System.in);

        int cantidad;

        String asterisco = "";

        System.out.println("Cuantos asteriscos quieres poner?: ");
        cantidad = dato.nextInt();

        for(int i = 1; i <= cantidad; i++){ //realizara el bucle mientra "i" siga siendo menor o igual que "cantidad".
            for(int j = 1; j <= 1; j++){ // Este bucle solo sirve para añadirle un asterisco mas por cada vez que se repite el bucle.
                asterisco += "*";
                System.out.println(asterisco);
            }
        }
    }
}
```