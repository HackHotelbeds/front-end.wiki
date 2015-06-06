Operación getServices 

Entrada
- String ubicationAirport
- String startAirport
- String finishAirpot
- String startDate (dd/mm/yyyy)
- String finishDate (dd/mm/yyyy)
- int numberOfPassenger
- String[]  travelPoint 

Salida (JSON)
-  Vuelo[] ida
-  Coche[] cars
-  Hotel[] hotelDate1
-  Ticket[] ticketDate1
...
....
-  Hotel[] hotelDateN
-  Ticket[] ticketDateN
-  Vuelo[] vuelta

Operacion changeAirport

Entrada
- String newAirpot

Salida
- Vuelo[] ida
- Vuelo[] vuelta

Operacion confirm

Entrada
- String[] identificadores
- DATOS FORMULARIO

Salida
- URL[] urls (QR, PDF, Link FB)
