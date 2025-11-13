# actividad-de-clase-1
#-----------------ejercicio-1-------------------------------
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        Console.WriteLine("Como te llamas ");
        string nombre = Console.ReadLine();
        Console.WriteLine("Hola " + nombre);
        
        Console.ForegroundColor = ConsoleColor.Red;
    }
}

#----------------ejercicio-2----------------------
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        string nombre = "Julian";
        int edad = 20;
        Console.WriteLine ("Mi nombre es:" + nombre + " y tengo " + edad);

    }
}
#---------------ejercicio-3-----------------------
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        string nombre = "Julian";
        int edad = 20;
        Console.WriteLine (String.Format("nombre ; {0}, y edad {1} ",nombre, edad));

    }
}
