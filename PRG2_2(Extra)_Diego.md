```java
import java.util.Scanner;
public class Ejercicio2 {
    public static void main(String[] args) {
       Scanner dato = new Scanner(System.in);
       
       int min, total;

       System.out.println("Cuantos minutos a durado tu llamada?");
        min = dato.nextInt();
       
        if(min < 3){
            System.out.println("Debe pagar 30 centimos");
        }
        else{
            total = 30 + (min - 3) * 9;
            System.out.println("Debe pagar 9 centimos cada hora adicional");
            System.out.println("Total = " + total + " centimos");
        }
    }
}
```