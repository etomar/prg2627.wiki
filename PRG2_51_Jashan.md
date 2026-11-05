```

import java.util.Scanner;

public class PRG2_51 {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        int n1, n2, producto = 0;

        System.out.print("Introduce el primer factor: ");
        n1 = tec.nextInt();

        System.out.print("Introduce el segundo factor: ");
        n2 = tec.nextInt(); 

        while (n2 > 0) {
            if (n2 % 2 != 0) { 
                producto = producto + n1; 
            } 

            n1 = n1 * 2; 
            n2 = n2 / 2; 
            
        } 

        
        System.out.println("El producto es: " + producto);
        
        
         tec.close();
        
    } 
    
    
  
} 


```java