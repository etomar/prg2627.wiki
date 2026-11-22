```java
package Itzel;

public class Finanzas {
    private double cambio;

    public Finanzas() {
        cambio = 1.36;
    }

    public Finanzas(double c) {
        cambio = c;
    }

    public double eurosToDolar(double e) {
        return e * cambio;
    }

    public double dolarToEuro(double d) {
        return d / cambio;
    }
}

class testFinanza {
    public static void main(String[] args) {
        Finanzas f1 = new Finanzas(); // → cambio 1.36
        Finanzas f2 = new Finanzas(1.10); // → cambio 1.10
        System.out.printf("100 € = %.2f $%n", f1.eurosToDolar(100));
        System.out.printf("100 $ = %.2f €%n", f2.dolarToEuro(100));
    }
}

