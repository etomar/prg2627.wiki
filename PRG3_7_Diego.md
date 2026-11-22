```java
public class Ejercicio7 {
    private double millas;

    public double millasAMetros(){
        millas *= 1852;
        return millas;
    }
    public double millasAKilometros(){
        millas = millasAMetros() / 1000;
        return millas;
    }

    public void printMillasAMetros(){
        System.out.println("Son " + millasAMetros() + " metros");
    }
    public void printmillasAKilometros(){
        System.out.println("Son " + millasAKilometros() + " Kilometros");
    }

    //Constructores
    public Ejercicio7(){
        millas = 1;
    }

    public Ejercicio7(double m){
        millas = m;
    }
}

import java.util.Scanner;
public class Test_Ejercicio7 {
    public static void main(String[] args) {
        Scanner dato = new Scanner (System.in);
        Ejercicio7 miDistancia;
        double millas;

        System.out.println("Dame las millas que necesitas: ");
        millas = dato.nextDouble();
        miDistancia = new Ejercicio7(millas);

        miDistancia.printMillasAMetros();
        miDistancia.printmillasAKilometros();
    }
}
```