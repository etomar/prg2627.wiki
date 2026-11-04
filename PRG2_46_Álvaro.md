```java
import java.util.Scanner;
public class Ejercicio46 {
    public static void main(String[] args) {
        Scanner tec = new Scanner (System.in);

        System.out.println("Dime un número");
        int num = tec.nextInt();
        
        System.out.println("Los divisores de " + num + " son:");
        
        for(int i = 1; i <= num; i++){
            
            int div = num % i;
            
            if(div == 0){
            
            System.out.println(num + " / " + i + " = " + div);
            
            }
        }
        
    }
    
}
```