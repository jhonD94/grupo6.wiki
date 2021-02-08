Algoritmo sin_titulo //V 1.0.1
	tallaUsuario<-""
	Dimension tallaS[2]
	tallaS[1]<-20
	tallaS[2]<-30000
	Dimension tallaM[2]
	tallaM[1]<-100
	tallaM[2]<-50000
	Escribir "Ingrese su talla con letra mayuscula"
	leer tallaUsuario
	Segun tallaUsuario Hacer
		"S":
			Escribir "Existen camisetas de la talla seleccionada"
			Escribir "la cantidad de camisetas talla S es de: ",tallaS[1]
			Escribir "El precio de la camisetas talla S es de: ",tallaS[2]
			Escribir "Total de tallas encontradas= 1"
		"M":
			Escribir "Existen camisetas de la talla seleccionada"
			Escribir "la cantidad de camisetas talla M es de: ",tallaM[1]
			Escribir "El precio de la camisetas talla M es de: ",tallaM[2]
			Escribir "Total de tallas encontradas= 1"
		"L":
			Escribir "Existe"
		"XL":
			Escribir "Existe"
		"XXL":
			Escribir "Existe"
		De Otro Modo:
			Escribir "No tenemos existencias para esa talla"
			Escribir "Total de tallas encontradas= 0"
	Fin Segun
FinAlgoritmo
