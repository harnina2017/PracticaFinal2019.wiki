Debido al posible lio que se nos puede plantear hemos decidido lo siguiente:<br>
1.- Las clase cita debe llevar una referencia directa al Paciente y Medico (no el id, la referencia).<br>
2.- Las citas pendientes se almacenan en una Colección.<br>
3.- Esa colección se almacena en un único fichero<br>
4.- Cuando en el formulario "citas pendientes" se necesiten las citas de un citado paciente se cargarán de dicho Almacén las que les correspondan<br>
5.- Cuando en el formulario "Atender cita" o "pedir cita" se necesite conocer las citas del médico se cargarán todas las citas del mismo desde el Almacen de citas pendientes.<br>
5.5.- La fecha de la cita (aunque así lo parezca por la rejilla que os pasé) no debe llevar una fecha de tipo LocalDate. Debe llevar una referencia al día de la semana (a la fecha LocalDate se le puede preguntar por el día de la semana).<br>
6.- Cuando una cita es atendida desaparece de las citas pendientes pero se inserta en la colección de citas del paciente. 
7.- Lo anterior es valido para para las operaciones, es decir, existe otra lista con las operaciones pendientes<br>
8.- El Paciente contiene una lista con las citas realizadas y/o los tratamientos y otra con las operaciones terminadas (es decir con el resultado puesto)<br>
