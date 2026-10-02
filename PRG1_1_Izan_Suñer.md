```java
import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        int primer_numero ;
        int segundo_numero ;
        int tercer_numero ;
        
      System.out.println("dame un el primer numero");
      primer_numero  = tec.nextInt();
      System.out.println("dame un el segundo numero");
      segundo_numero  = tec.nextInt();
      System.out.println("dame un el tercer numero");
      tercer_numero  = tec.nextInt();
      int suma = primer_numero + segundo_numero + tercer_numero;
      System.out.println("La suma es: " + suma);
    }
}
 ```