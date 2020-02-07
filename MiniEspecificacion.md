Inicio 

         Habitacion[300], Reserva[300], habitaciones[300]

         nombre, ubicaciones, tipo, cancelacion, cedula,nombreH (x(60) [{A-Z} {a-z} {BS})

         i, habitaciones, numhab, capacidad, option, dia, mes, año, numerohab, numdias,  cancelacionced, i [0-n]

         coste, d[0-n]

         (ocupada, salir (L))

         habitaciones<--o, numhab<--0, capacidad<--o, option<--o, dia<--o, mes<--o, anio<--0, numerohab<--o,   
         numdias<--o,  cancelacionced<--o, coste<--o

         << "Introduce el nombre del hotel"
         >> nombreH
         << "Introduce el número de habitaciones del hotel"
         >> numerohab

         Habitacion[]<-Habitacion[numerohab]

         Para (i<-0, i<numerohab, i++) Hacer
	         actual<-i+1
	         << "Habitación “ ,+actual
	
	         << "Introduce la ubicación de la habitación: "
	         >>ubicacion
	
	         << "Introduce el tipo de la habitación: "
	         >>tipo
	
	         << "Introduce el costo de la habitación: "
	         >>costo
	
	         << "Introduce la capacidad de la habitación: "
	         >>capacidad
	
	         hab(i+1, ubicacion, tipo, costo, capacidad)
	
         FinPara

        Hotel("N&H", numerohab, habitaciones)

        salir=Falso

        Mientras (salir==falso) Hacer

	        << " "
	        << "SISTEMA DE RESERVACION DEL HOTEL:", + nombreH
	        << "***************************************************"
	        << "Menú: "
	        << "1. Mostrar registro de Habitaciones"
	        << "2. Reservación de Habitaciones"
	        << "3. Liberación de Habitaciones"
	        << "4. Reporte Habitaciones reservadas y libres"
	        << "5. SALIR"
	        << "***************************************************"
	
	        >> opcion

	        Según (opcion) Hacer

		      1:
			registroHabitaciones()

		      2:
			<< "Introduce el nombre del cliente"
			>>nombre
			
			<< "Introduce el número de cedula del cliente"
			>>cedula
			
			<< "Introduce la capacidad de la habitación"
			>>capacidad
			<< "Introduce la fecha (día-mes-año"
			>>dia
			>>mes
			>>año
			
			Si (año<2019) Entonces

				<< "Fecha no valida"

			Sino
				Reserva(nombre, cedula, habitación )

				Si (reserva[]<>null) Entonces

					<< "Reserva realizada"
					<< "Nombre: " ,+nombre
					<< "N° Habitación asignada: " ,+numhab

				Sino

					<< "No se pudo realizar la reserva"

				FinSi
			FinSi

		      3:
			<< "Introduzca el nombre del cliente"
			>>cancelacion
			
			<< "Introduzca el número de cedula del cliente"
			>>cancelacionced
			
			<< "Introduzca el número de días de estancia en el hotel"
			>> numdias
			
			Si (cancelarReserva(nombre, cedula, numdias )==verdadero) Entonces

				<< "Habitación liberada"

			Sino

				<< "Datos incorrectos: La reserva que trata de cancelar no es válida o no existe"

				
			FinSi

		      4:
			reporteHabitaciones()
		      5:
			salir<-verdadero

		      De Otro Modo:

			<< "Opción no válida"
	        FinSegun
        FinMientras

Fin