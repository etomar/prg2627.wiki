```java
import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        double primer_numero ;
        double segundo_numero ;
        double tercer_numero ;
        
      System.out.println("dame un el primer numero");
      primer_numero  = tec.nextDouble();
      System.out.println("dame un el segundo numero");
      segundo_numero  = tec.nextDouble();
      System.out.println("dame un el tercer numero");
      tercer_numero  = tec.nextDouble();
       double Media = (primer_numero + segundo_numero + tercer_numero) / 3;
       System.out.println("la media es: " + Media);
    }
}
```