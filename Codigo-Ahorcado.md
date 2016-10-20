//Juego Del Ahorcado en modo texto

using System;
using System.Text;//Para "StringBuilder"

public class JuegoAhorcadoCultura
{
	public static void Main()
	{
		//1a:El ordenador escoge una palabra al azar 
		//(de entre un conjunto prefijado)
		string[] palabras = {"memento", "el paciente ingles", "spiderman", 
			"star wars", "guerra y paz", "anillos para una dama", "harry potter",
			"el increible hulk", "batman", "escuadron suicida", "el secreto",
			"romeo y julieta", "las bicicletas son para el verano"};
		Random generadorAleatorio = new Random ();
		int numeroAzar = generadorAleatorio.Next (0, palabras.Length);
		string palabraAdivinar = palabras [numeroAzar];

		//1b:La palabra se muestra como una serie de guiones:--- ---
		StringBuilder palabraMostrar = new StringBuilder();
		foreach (char letra in palabraAdivinar)
			if(letra == "")
				palabraMostrar.Append ("");
		else
			palabraMostrar.Append ("-");

		//Otras Variables
		int fallosRestantes = 8;
		char letraActual;
		bool terminado = false;

		//Parte Repetitiva
		do
		{
			//2:Se muestra la palabra oculta y el usuario elige una letra
			Console.WriteLine("Palabra Oculta: {0}",palabraMostrar);
			Console.WriteLine("Fallos Restantes: {0}", fallosRestantes);

			//3:El usuario elige una letra
			Console.Write("Introduzca una letra:");
			letraActual = Convert.ToChar(Console.ReadLine());

			//4:Si la letra no es parte de la palabra, el jugador
			//pierde un intento (de los ocho iniciales)
			if(palabraAdivinar.IndexOf(letraActual) == -1)
				fallosRestantes--;

			//5:Si la letra es parte de la palabra, el jugador
			//no pierde ningun intento y la letra se muestra como
			//parte de la palabra oculta: --a -a-

			for(int i=0;i < palabraAdivinar.Length; i++)
			    if(letraActual == palabraAdivinar[i])
				  palabraMostrar[i] = letraActual;

			//6: Comprobar si ha terminado: si el usuario se queda sin
			//intentos o adivina la palabra
			if(palabraMostrar.ToString.IndexOf("-") < 0)
			{
				Console.WriteLine("¡Felicidades!¡Acertaste! ({0})",
				                  palabraAdivinar);
				terminado = true;
			}

			if(fallosRestantes == 0)
			{
				Console.WriteLine("Lo siento. Era {0}", palabraAdivinar);
				terminado = true;
			} 
			Console.WriteLine();
		}
		while(! terminado)

  }
}