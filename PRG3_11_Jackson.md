``` java
public class Restaurante
{
    //Ejercicio 11 de la UD3 el cual lo elegí en clase, hecho por robert jackson 

    private int papas;
    private int chocos;

    public restaurante(int papas, int chocos)
    {
        this.papas = papas;
        this.chocos = chocos;
    }
    
    public int calcularPedido()
    {
        int clientesPorPapas = papas * 3;
        int clientesPorChocos = chocos * 6;

        return (clientesPorPapas < clientesPorChocos) ? clientesPorPapas : clientesPorChocos;
    }

    public int getPapas()
    {
        return papas;
    }

    public int getChocos()
    {
        return chocos;
    }

    public void setPapas(int papas)
    {
        this.papas = papas;
    }

    public void setChocos(int chocos)
    {
        this.chocos = chocos;
    }

    public void mostrarAmbos()
    {
        System.out.println("mostrar la cantidad de papas y chocos que hay.");
        System.out.println("papas: " + papas);
        System.out.println("chocos: " + chocos);
    }
}
  
// MAIN


public class testRestaurante 
{
    public static void main(String[] args)
    {
        restaurante israelRestaurante = new restaurante(10, 5);

        int totalClientes = israelRestaurante.calcularPedido();
        System.out.println("El restaurante puede atender a: " + totalClientes + " clientes");
    
        israelRestaurante.setChocos(15);
        israelRestaurante.setPapas(21);
        
        israelRestaurante.mostrarAmbos();
    }
}


```