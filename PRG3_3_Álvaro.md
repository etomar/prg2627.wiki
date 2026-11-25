
```java
public class Numero{
    
    private int numero;
    
    public int getNumero(){
        
        return numero;
        
    }
    
    public void doble(int d){
        
        numero = d * 2;
        System.out.println("El doble de ese número es " + numero);
        
    }
    
    public void triple(int t){
        
        numero = t * 3;
        System.out.println("El triple de ese número es " + numero);
        
    }
    
    public void cuadruple(int c){
        
        numero = c * 4;
        System.out.println("El cuádruple de ese número es " + numero);
        
    }
    
    Numero (int n){
        
        numero = n;
        
    }
    
}


import java.util.Scanner;
public class TestNumero{
    public static void main (String[] args){
     Scanner tec = new Scanner (System.in);
     
     System.out.println("Número:");
     int numero = tec.nextInt();
     
     Numero Elegido;
     Elegido = new Numero(numero);
     
     Elegido.doble(numero);
     Elegido.triple(numero);
     Elegido.cuadruple(numero);
        
    }
}
```