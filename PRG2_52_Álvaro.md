```java
import java.util.Scanner;
public class Ejercicio52{
    public static void main(String[] args) {
        Scanner tec = new Scanner (System.in);
        
        int mayor = -2147483640;
        char rico = ' ';
        int menor = 2147483640;
        char pobre = ' ';
        
        for(int i = 1; i <= 100; i++){
            
            System.out.println("Ponme la inicial del trabajador y después su salario");
            char inicial = tec.next().charAt(0);
            int sueldo = tec.nextInt();
        
            if(sueldo > mayor){
            
                mayor = sueldo;
                rico = inicial;
            
            }
        
            if (sueldo < menor){
            
            menor = sueldo;
            pobre = inicial;
            
            }
        
        }
        
        System.out.println("El que cobra más es " + rico + " con un salario de " + mayor + " mientras que el que cobra menos es " + pobre + " con un salario de " + menor);
        
    }
    
}
```