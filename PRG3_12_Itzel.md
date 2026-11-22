```java
package Itzel;

public class Restaurante {
    private static int PERSONAS_POR_KG_PAPAS = 3;
    private static int PERSONAS_POR_KG_CHOCOS = 6;
    private int papas;
    private int chocos;

    /*
     * public int getComensales(int papas, int chocos) {
     * int personaPapas = PERSONAS_POR_KG_CHOCOS * chocos; // ← esto son los chocos
     * int personaCochos = PERSONAS_POR_KG_PAPAS * papas; // ← esto son las papas
     * return Math.min(personaPapas, personaCochos);
     * }
     */

    public void addChocos(int x) {
        chocos += x;

    }

    public void addpapas(int x) {
        papas += x;

    }

    public void showChocos() {
        System.out.println("Chocos: " + chocos);
    }

    public void showPapas() {
        System.out.println("Papas: " + papas);
    }

    public int getComensales() {
        int personaPapas = PERSONAS_POR_KG_CHOCOS * chocos;
        int personaCochos = PERSONAS_POR_KG_PAPAS * papas;
        return Math.min(personaPapas, personaCochos);
    }
}

class TestRestaurante {
    public static void main(String[] args) {
        Restaurante r = new Restaurante();
        r.addpapas(4);
        r.addChocos(2);
        r.showChocos();
        r.showPapas();
        System.out.println("4 kg papas y 1 kg chocos:  " + r.getComensales() + " clientes");

    }

}
