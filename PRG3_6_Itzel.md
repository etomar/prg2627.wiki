```java
package Itzel;

public class Peso {
    private double kg;

    public Peso(double peso, String medida) {
        this.kg = peso * factor(medida);
    }

    public double getKg() {
        return kg;
    }

    public double getLibras() {
        return kg / factor("Lb");
    }

    public double getLingotes() {
        return kg / factor("Li");
    }

    public double getPeso(String medida) {
        return kg / factor(medida);
    }

    private double factor(String medida) {
        switch (medida) {
            case "K":
                return 1;
            case "Lb":
                return 0.453;
            case "Li":
                return 14.59;
            case "Oz":
                return 0.02835;
            case "P":
                return 0.00155;
            case "G":
                return 0.001;
            case "Q":
                return 43.3;
            default:
                return 1;
        }
    }
}

class TestPeso {
    public static void main(String[] args) {
        Peso p = new Peso(2, "Lb");
        Peso p2 = new Peso(14.59, "K");
        Peso p3 = new Peso(1, "Lb");
        Peso p4 = new Peso(1, "Q");
        System.out.printf("2 libras = %.3f kg%n", p.getKg());
        System.out.printf("14,59 kg = %.2f lingotes%n", p2.getLingotes());
        System.out.printf("1 libra = %.0f gramos%n", p3.getPeso("G"));
        System.out.printf("1 quintal = %.2f libras%n", p4.getLibras());
    }
}
