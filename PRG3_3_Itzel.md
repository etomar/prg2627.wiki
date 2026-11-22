```java
package Itzel;

public class Minumero {
    private int numero;

    public Minumero(int n) {
        numero = n;
    }

    public int dobleN() {
        return numero * 2;
    }

    public int tripleN() {
        return numero * 3;
    }

    public int cuadrupleN() {
        return numero * 4;
    }

    class testMinumero {
        public static void main(String[] args) {
            Minumero n = new Minumero(5);
            System.out.println("Doble: " + n.dobleN());
            System.out.println("Triple: " + n.tripleN());
            System.out.println("Cuadruple: " + n.cuadrupleN());
        }
    }
}
