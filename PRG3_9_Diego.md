```java
public class Ejercicio9 {
    private double kms;
    private double litros;
    private double vmed;
    private double pgas;

    public double getTiempo(){
        double tiempo = kms / vmed;
        return tiempo;
    }
    public double consumoMedio(){
        double conMedio = (litros * 100) / kms;
        return conMedio;
    }
    public double consumoEuros(){
        double conEuros = (pgas * 100) / kms;
        return conEuros;
    }
    //Prints
    public void printTiempo(){
        System.out.println("Tu tiempo empleado en el viaje es: " + getTiempo() + " minutos");
    }
    public void printConsumoMedio(){
        System.out.println("El consumo medio de tu coche es: " + consumoMedio() + " litros");
    }
    public void printConsumoEuros(){
        System.out.println("El coste del consumo es: " + consumoEuros() + " euros");
    }
    
    //Constructores
    Ejercicio9(){
        kms = 1.0;
        litros = 1.0;
        vmed = 1.0;
        pgas = 1.0;
    }
    Ejercicio9(double k, double l, double v_m, double p){
        kms = k;
        litros = l;
        vmed = v_m;
        pgas = p;
    }
}

import java.util.Scanner;
public class Test_Ejercicio9 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);
        Ejercicio9 miConsumo;

        double kms, litros, vmed, pgas;

        System.out.print("Kilometros?: ");
        kms = dato.nextDouble();
        System.out.print("Litros?: ");
        litros = dato.nextDouble();
        System.out.print("Velocidad?: ");
        vmed = dato.nextDouble();
        System.out.print("Paga?: ");
        pgas = dato.nextDouble();

        miConsumo = new Ejercicio9(kms, litros, vmed, pgas);

        miConsumo.printTiempo();
        miConsumo.printConsumoMedio();
        miConsumo.printConsumoEuros();
    }
}

```