18 de Octubre
Reunión a las 12:00pm
El Ingeniero Benjamín realizó la entrega de 3 Tarjetas Tiva Serie C TM4C1294. Las tarjetas fueron repartidas entre el Ingeniero Oscar Tuxpan, Santiago Renteria y Carolina Ortega; correspondiéndole a cada uno una de las anteriores.

14 de Octubre Reunión a las 2:30 pm Asisten: Diana Urquiza, Oscar Tuxpan, Santiago Rentería y Carolina Ortega. *Santiago Rentería continúa trabajando el Plugin en C++, Utiliza el Xcode *Se crea un proyecto en Github para los videos. https://github.com/LinaOrmos/EDAXAUDIO.git Se habla de la posibilidad de recibir fondos por parte del ITESM para financiar el proyecto.

7 de Octubre Se toma la decisión de utilizar las tarjetas Tiva. Quedamos en espera de que el Ingeniero Benjamín nos brinde el material.

25 de Septiembre Santiago Rentería nos comparte un mensaje con sus avances. “Hice pruebas con la clase de OSC de JUCE. Creo será la forma más sencilla para lograr la comunicación. No lo probé directamente con MIDI porque OSC nos da más flexibilidad, se puede usar desde un cable Ethernet hasta una tarjeta WiFi conectada al microcontrolador. Voy a subir el código a Github para que lo puedan utilizar. Lo que se me ocurre para reconocer las tarjetas de procesamiento en el equipo modular (Como la serie 500), es que desde el microcontrolador se envíe un código único vía OSC para que el plugin lo reconozca y muestre la GUI correspondiente. Por otra parte para que el plugin envíe los datos a la(s) tarjeta(s) correspondiente(s) se requerirá que desde la programación del microcontrolador se redirijan los mensajes a los pines.”

13 de Septiembre Se lleva a cabo junta a las 12:00 pm Se descarta la idea de las placas de Analog y El Ingeniero Benjamín nos propone un nuevo circuito integrado.

11 de Septiembre Santiago Rentería nos comparte un recurso sobre lo que es la serie 500 http://serie500audio.com/que-es-serie-500-de-audio/

8 de Septiembre Carolina Ortega nos comparte un comunicado “Estuve realizando algo de investigación con mi compañero Oscar Tuxpan. Checamos algunos productos de Analog. Estuvimos consultando las data sheets de algunas tarjetas diseñadas para productos de audio. La mayoría de las tarjetas son programables, se pueden programar desde una aplicación llamada sigma studio. Tienen bajo costo. Lo que es necesario es que se analicen las data sheets para poder elegir cual de las tarjetas es la más conveniente. Por el momento sólo hemos encontrado como requisito que tengan puerto ISP. Les dejo adjunta la liga y espero puedan analizar la información para obtener una retroalimentación. Las tarjetas están diseñadas para ser soldadas. Muchos saludos, quedamos al pendiente. “

http://www.analog.com/…/produ…/audio-video/audio-codecs.html

30 de Agosto Junta en a las 12:00pm en el salón 3006

29 de Agosto Carolina Ortega nos Comparte una publicación académica Sobre los algoritmos de osciladores y sus problemáticas. https://lookaside.fbsbx.com/file/Synchronous%20Programming%20inAudio%20Processing.pdf?token=AWw8I15_g5alXFn-hlgk35MumqqGDtSyvyaacG4CO9bzjLwcUOByWHOTHKhG-Y7B7geXFT-dmgZpFD_2npdvXsXaheBYM15u63ZI48SJ0PLlS0DX0AQ62eB1wivHpeWmNdYGHsXoenpofsj9DWfvUW0C

19 de Julio El ingeniero Oscar Tuxpan nos comparte un video con sus avances en el control de matrices Led utilizando Raspbery.

1 de Julio Santiago Rentería nos comparte un prototipo con Cabbage + Csound. Con el objetivo de dar la opción al usuario de seleccionar el puerto usb.

28 de junio Hay una junta a las 12:00 pm El Ingeniero Oscar Tuxpan nos comparte un video Sobre los display touch en raspberry https://www.youtube.com/watch?v=Eah3Zq18OyM

27 de junio Santiago Renteria nos comparte una pagina para convertir archivos VST a formato AU http://cabbageaudio.com

12 de Junio Santiago Rentería nos comparte un importante avance: “Ya integre la comunicación serial al VST y funciona muy bien con la automatización. Tengo problemas al correr la versión de AU en Logic por un problema de validación. Ableton no lee mi VST (creo que sólo acepta VST3). Probé el VST con el DAW Reaper. También estuve leyendo que para que Pro Tools acepte plugins AAX, antes deben estar validados por su centro de desarrollo. Era de esperarse, el control de calidad de Avid es muy estricto. De cualquier manera seguiré investigando al respecto. Por lo pronto les comparto mis avances.”

11 de junio Santiago rentería nos comparte un video en el cual nos muestra un Switch (LED ON/OFF) mediante comunicación serial desde c++.. Adjunta la siguiente nota al video: “Sólo falta integrarlo al plugin, pero el comportamiento es el mismo en el caso de un knob. La diferencia es que enviará distintos valores.”

3 de junio La Maestra Diana Urquiza nos comparte la minuta de la junta del 31 de Mayo

Junta EDAX

Minuta 31 de mayo de 2016

Tiempo: 17:00 hrs- 20:00 hrs Ubicación: Aulas III 3006

Asisten:

Mtro. Mijael Gutierrez , Director de Carrera de IMI CSF Mtra. Diana Urquiza, Coordinadora de la Carrera IMI CSF Ing. Benjamin Melivosky Alumno IMI Santiago Renteria ExAlumno IMI Oscar Tuxpan Alumna IMI Alejandra Laveaga

Discusión

Temas:

Probar arduino mandando datos analógicos a la computadora
a)Mediante 3 potenciometros enviar señal a un DAW usando de momento processing

Trabajar la interfase en C++
a) Seguir realizando pruebas para control con c++ b)Utilizaremos el lenguaje c++ para diseñar plug in

Identificar la lista de valores que se envían con arduino
a)Reunir los valores y enviarlos a Benjamín.

Dispositivos a probar
a) Display y placa para encoder

Por hacer

Tema Responsable Fecha Revisar minuta de reunión del 31 de mayo, confirmar lectura colocando comentario Todos A partir de 3 de jun Probar arduino mandando datos analógicos a la computadora

Santiago Renteria y Alejandra Laveaga A partir de 3 de jun Trabajar la interfase en C++ Santiago Renteria y Alejandra Laveaga, Mtra. Diana Urquiza A partir de 3 de jun Listado de valores serial enviar a Benjamin Santiago Renteria A partir de 3 de jun

Próxima reunión

Día: 14 de junio Horario y lugar: 12:00 hrs en el 3006

31 de Mayo del 2016 *Hay una junta a de 17:00 a 20:00 hrs *Santiago Rentería nos Comparte la página Musica & Software para la creación de imágenes knob http://www.g200kg.com/en/software/knobman.html También nos presenta la opción número uno para el display http://www.buydisplay.com/default/4-3-lcd-touch-screen-module-display-tft-ssd1963-controller-mcu

30 de Mayo del 2016 El ingeniero Santiago Rentería nos comparte el avance obtenido en juce. Este avance nos muestra un potenciómetro digital. Asimismo nos comparte un documento sobre la programación de Arduino mediante el lenguaje c++. https://geekytheory.com/como-usar-arduino-y-cplusplus/

23 de Mayo Santiago Rentería remarca la importancia de comenzar a realizar pruebas. Propone utilizar una placa de Arduio para controlar leds por medio de mensajes MIDI.

31 de Mayo 2016 Se realizó una reunión en el ITESM CSF a las 17:00

21 de Mayo 2016 El ingeniero Benjamín comparte un blog de programación musical http://www.martin-finke.de/blog/ El cual incluye métodos y ejemplos para la creación de plugins de Audio.

18 de Mayo 2016 El proyecto consiste en

18 de Mayo del 2016 Se creó el grupo de facebook “EDAX AUDIO PROJECT”
