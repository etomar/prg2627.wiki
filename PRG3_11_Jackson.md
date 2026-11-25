´´´ java
package RESTAURANTE;

public class Restaurante
{
    private int papas;
    private int chocos;
    
    
    public Restaurante(int papas, int chocos)
    {
        this.papas = papas;
        this.chocos = chocos;
    }

    public int calcularPedidos()
    {
        int clientesPorpapas = papas * 3;
        int clientesPorchocos = chocos * 6;


        if (clientesPorpapas < clientesPorchocos)
        {
            return clientesPorpapas;
        }
        else
        {
            return clientesPorchocos;
        }
    }
}
  
// MAIN


public class Menu
{
    public static void main(String[] args)
    {
        Restaurante restauranteIsrael = new Restaurante(10, 6);

        int totalClientes = restauranteIsrael.calcularPedidos();
        
        System.out.println("el restaurante puede atender a: " + totalClientes + " clientes");
    }
}

´´´