```java
public class MillasMetros{
    
    private double distancia;
    
    public double getDistancia(){
        
        return distancia;
        
    }
    
    public void MillasAMetros(double mt){
        
        distancia = mt * 1852.0;
        
    }
    
    public void MillasAKilometros(double km){
        
        MillasAMetros(km);
        distancia = distancia / 1000.0;
        
    }
    
    MillasMetros (double d){
        
        distancia = d;
        
    }
    
}


import java.util.Scanner;
public class TestMillasMetros{
    public static void main (String[] args){
    Scanner tec = new Scanner (System.in);
    
    System.out.println("¿Cuantas millas marinas has recorrido?");
    double distancia = tec.nextDouble();
    
    MillasMetros ruta;
    ruta = new MillasMetros(distancia);
    
    ruta.MillasAMetros(distancia);
    
    System.out.print("El recorrido ha sido de " + ruta.getDistancia() + " metros");
    
    ruta.MillasAKilometros(distancia);
    
    System.out.print(", que son " + ruta.getDistancia() + " kilómetros");
    
    }
}
```