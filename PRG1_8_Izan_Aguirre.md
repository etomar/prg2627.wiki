```java
import java.util.Scanner;
public class Inv{

    public static void main(String[] args) {
        int a, b, c, d, e, inv;
        boolean t;

        Scanner in = new Scanner(System.in);
          
        System.out.println("dame un número de 4 dígitos: ");

        a = in.nextInt();
        b = a % 10 * 1000;
        c = (a % 100 - a % 10) * 10;
        d = (a % 1000 - a % 100)/10;
        e = a / 1000;
        inv = b + c + d + e;
        t = 999 < a  && a < 10000 ;

        System.out.println(t ? "El número invertido es: "+ String.format("%04d", inv) : "el número introducido no tiene 4 dígitos");

        in.close();
    
    }
}
```