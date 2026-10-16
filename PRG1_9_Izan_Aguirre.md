```java
import java.util.Scanner;
public class Temp {

    public static void main(String[]args){
    double c, r, f, k;

    Scanner sc = new Scanner(System.in);

    System.out.println("introduce la temperatura en ºC: ");

    c = sc.nextDouble();

    r = c * 4 / 5;

    f = c * 9 / 5 + 32;

    k = c + 273.15;

        System.out.println("las temperaturas a las que equivalen "+c+" ºC son: \n"
        +r+ " ºRé \n" 
        +f+ " ºF \n"
        +k+ " K");

        sc.close();
}
}
```