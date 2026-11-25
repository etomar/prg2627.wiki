```java
public class Finanzas { 

private double cambio;

public Finanzas() { 

this.cambio = 1.36; }

public Finanzas(double nuevoCambio) { 

this.cambio = nuevoCambio; }

public double dolaresToEuros(double dolares) { 

return dolares / this.cambio; }

public double eurosToDolares(double euros) { 

return euros * this.cambio; } 

}

public class test_Finanzas { 

public static void main(String[] args) {

Finanzas f1 = new Finanzas(); System.out.println("100€ a dólares (1.36)
" + f1.eurosToDolares(100))

Finanzas f2 = new Finanzas(1.10); System.out.println("100€ a dólares (1.10)
" + f2.eurosToDolares(100)) } 

} 
```