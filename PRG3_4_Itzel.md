```java
package Itzel;

public class Numero {
    public int valor;

    public Numero() {
        valor = 0;
    }

    public Numero(int n) {
        valor = n;
    }

    public void aniade(int newN) {
        valor += newN;
    }

    public void resta(int r) {
        valor -= r;
    }

    int getValor() {
        return valor;
    }

    int getDoble() {
        return valor * 2;
    }

    public int getTriple() {
        return valor * 3;
    }

    public void setNumero(int valor) {
        this.valor = valor;
    }

}

class PruebaN {
    public static void main(String[] args) {
        Numero n = new Numero(5);

        n.aniade(6);

        System.out.println("Valor interno tras añadir 6: " + n.getValor());
        n.resta(2);
        System.out.println("Valor interno tras restar 2: " + n.getValor());
        System.out.println("Valor interno doble: " + n.getDoble());
        System.out.println("Valor interno triple: " + n.getTriple());
        n.setNumero(7);
        System.out.println("Tras setNumero(7): " + n.getValor());

        Numero n2 = new Numero();
        System.out.println("Constructor por defecto: " + n2.getValor());

    }
}
