**Inicio **

         nombre, ubicaciones, tipo, cancelacion, cedula,nombreH (x(60) [{A-Z} {a-z})

         i, habitaciones, numhab, capacidad, option, dia, mes, año, numerohab, numdias,  cancelacionced, i [0-n]

         coste, d[0-n]

         Habitacion[], Reserva[], habitaciones[], i[o-n]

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
	        << "___________________________________________________"
                << " "
	        << "Menú: "
	        << "1. Mostrar registro de Habitaciones"
	        << "2. Reservación de Habitaciones"
	        << "3. Liberación de Habitaciones"
	        << "4. Reporte Habitaciones reservadas y libres"
	        << "5. SALIR"
	        << "___________________________________________________"
	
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

**Fin**

**Función reportehabitaciones ( )**

         << "habitaciones reservadas"

         << "num, tipo, capacidad, coste, ubicacion, reserva"

         << " "

          Para (i<-0, i<habitaciones, i++) Hacer

	          Si (ocupada==verdadero) Entonces

		          Si (capcacidad==1) Entonces

			        personas<-"persona"

		         Sino

			         personas<-"personas"

		         FinSi

		         << +num, +tipo, +capacidad, +coste, +ubicacion, +reserva

		         << " "

	         FinSi

          FinPara

         << "habitaciones libres"

         << "num, tipo, capacidad, coste, ubicacion"

         << "" 

         Para (i<-0, i<habitaciones, i++) Hacer

	         Si (ocupada==verdadero) Entonces

		         Si (capcacidad==1) Entonces

			         personas<-"persona"

		         Sino

			         personas<-"personas"

		         FinSi

		        << +num, +tipo, +capacidad, +coste, +ubicacion, +reserva

		        << ""

	         FinSi
         FinPara

**FinFuncion**

**Función Verdadero <-cancelarreserva ( nombre, cedula, numdias )**

        i<-0

         buscando<-Falso

         Mientras (i<habitaciones&&buscando==Falso) Hacer

	         Si (reservas<>null&&resevas==nombre&&reservas==cedula) Entonces

		         buscando<-Verdadero

	         FinSi

	        i<-i+1

         FinMientras

         reservas[300], reg_habitaciones[300]

         Si (buscando==verdadero) Entonces

	        reservas[i-1]<-null

	        ocupada<-Falso

	        reg_habitaciones[i-1]<-ocupada

	        total<-coste*numdias

	        << "total adeudado: " ,+total

         FinSi

**FinFuncion**

**Función Reserv (nombre, cedula, habtiacion )**

        cliente<-nombre

        cedula<-cedula

        habitacion<-habitacion

        fecha<-fecha

**FinFuncion**

**Función hotel (nombre, numhab, habitacions)**

         habitaciones<-numhab

         nombre<-nombre

         reg_habitaciones<-habitacions

         reserva<-numhab

**FinFuncion**

**Función hab ( numero, ubicacion, tipo, coste, capacidad )**

        numero <- numero

        capacidad <- capacidad

        coste <- coste

        tipo <- tipo

        ubicacion <- ubicacion

**FinFuncion**

**Función registroHabitaciones ( )**

        << "num, tipo, capacidad, coste, ubicacion, ocupada"

        << ""

         Para (i<-0, i<habitaciones, i++) Hacer

	          Si (ocupada==verdadero) Entonces

		       Si (capcacidad==1) Entonces

			        personas<-"persona"

		        Sino

			        personas<-"personas"

		        FinSi

		         << +num, +tipo, +capacidad, +coste, +ubicacion, +reserva

		         << ""

	         FinSi

         FinPara

**FinFuncion**