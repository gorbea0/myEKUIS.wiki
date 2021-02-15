

Procedimiento para enviar datos analíticos de aguas potables al EKUIS.

Requerimientos iniciales (Windows 7):

-	Hay que tener acceso a las bases de datos LIMS.mdb y VOC.mdb.
-	En el mismo directorio en que vamos a descargar las tablas CSV que en principio está configurado como la raíz de D: deberá encontrarse el ejecutable ekuis.exe.
-	En la configuración del ordenador deberá establecerse el (.) punto como signo decimal para ello acceder a Inicio-Panel de control-Configuración regional y de idioma- Configura-ción adicional
  
 

La opción símbolo decimal debe estar en punto y no coma.

1. Obtención de las tablas básicas:

Accedemos a la base de datos LIMS.mdb ubicada en en J:/…/Inspeccion de laboratorio
Y pinchamos en la pestaña “Formularios” el elemento MENU, aunque probablemente ya apare-cerá automáticamente la ventana MENU al abrir Access.
Pinchamos en el botón “Generar EKUIS” y nos aparece una ventana de diálogo para introducir la fecha inicial de autorización de muestra una vez introducida con formato dd/mm/aaaa aparece una nueva ventana pidiendo la fecha final (en este caso sin incluir). De esta manera acotamos el rango de fechas de autorización (Date authorised) que se van a exportar al EKUIS, para elegir las fechas tenemos que partir de las fechas del anterior envío.
Sólo se van a exportar las muestras de agua potable que tengan asignado un código de punto de muestreo EKUIS de modo que las muestras de clientes particulares no van a ser exportadas.
Las muestras se agrupan por fecha de autorización para evitar los saltos que se producen en las fechas de recogida ya que son terminadas en periodos de tiempo muy dispares. Por tanto hay que tener en cuenta la correspondencia entre fechas autorizadas y las fechas de recogida que aparecerán en cada lote. Se introduce la fecha inicial inclusive y la fecha final sin incluir (para evitar problemas con el componente hora de la fecha).
Este proceso se repite tres veces una para generar la tabla de los datos de registro, otra para las analíticas básicas y la tercera para los metales. Hay que poner en los tres casos el mismo inter-valo de fechas para que la exportación sea completa y coherente.
 

 

Tras unos instantes se habrá terminado la exportación de las tres tablas y se confirmará si todo va bien con el mensaje correspondiente:

 
Las tablas estarán en la raíz del directorio D: si hubiera versiones anteriores en dicha localización habrán sido sustituidas por las nuevas. Es conveniente para trabajar con orden comprobar pre-viamente que el directorio D: esté limpio. Los nuevos ficheros tendrán en su metadata la fecha y hora de creación que puede verse en el explorador de archivos o en el tooltip al dejar el ratón un instante sobre el  icono y puede servir si deseamos comprobar que son los archivos que acaba-mos de crear.
Cerramos la base de datos LIMS.mdb y abrimos VOCS.mdb para extraer los datos de VOCS y plaguicidas utilizando el mismo método.
En esta ocasión nos exportará dos tablas en la misma localización. Cerramos VOCS.mdb y va-mos al directorio D: para ver las tablas creadas que serán cinco:
EKUIS_muestra.csv
EKUIS_analiticaBasica.csv
EKUIS_analiticaMetales.csv
EKUIS_voc1.csv
EKUIS_voc2.csv

Proceso de los datos 

Llevamos las cinco tablas al directorio en que se encuentra el programa ekuis.exe y pinchamos sobre él.
Ekuis.exe es una aplicación escrita en lenguaje C para la consola del sistema que generará dos ficheros: Uno con los datos de las muestras en formato XML para subir al servidor de EKUIS y otro como reporte de la información que se va a subir a EKUIS y que servirá como referencia. La aplicación asignará automáticamente la fecha autorizada menor y mayor al nombre de fichero para tener esta información al alcance de la vista.
Estos ficheros se guardarán en la carpeta en J:/… /EKUIS/Envios Ekuis, para conocer la fecha a partir de la cual tenemos que hacer el siguiente envío podremos consultar aquí de un vistazo cual fue la fecha anterior. Los ficheros de los datos en bruto (los cinco ficheros de tablas) se de-ben almacenar en carpetas con un nombre descriptivo (envío_fechaXXX) ya que su nombre es siempre el mismo o bien ser comprimidos en ZIP.
El proceso de creación del fichero para enviar a Ekuis es totalmente automático. Se abrirá una pantalla de la consola dónde podremos ver la evolución del proceso o si hubiera algún error. También nos informará de los incumplimientos y de una serie de datos básicos como el intervalo de fechas, las muestras generadas, el número de incumplientos, tipos de análisis etc. Para ver mejor la información podemos maximizar la ventana y usar el scroll hacia arriba para ver la in-formación completa.
El prompt quedará a la espera de la interacción del usuario que una vez observada la informa-ción puede utilizar el menú con las opciones que se presentan:
1-	Genera el archivo XML para enviar a EKUIS.
2-	Modificar la calificación de una muestra concreta (pedirá su num de LIMS)
3-	Redactar observaciones de la calificación (pedirá num de LIMS)
4-	Redactar observaciones de laboratorio (pedirá num de LIMS)
5-	Cambiar motivo de muestra (pedirá num de LIMS).

Si no queremos modificar nada o cuando hayamos terminado de hacer las modificaciones pul-samos 1 (y enter) y el programa generará los ficheros Muestrasekuis.xml y reporteEkuis.txt. Es-tos ficheros tendrán como parte de su nombre las fechas de autorización para un fácil archivo histórico.
Dichos archivos estarán en el mismo directorio de la aplicación y podemos visualizarlos con cualquier editor de texto como el Bloc de Notas o Wordpad . En el caso del archivo XML es mejor abrirlo con un navegador web o un XML viewer como Foxe para visualizarlo con un formateado más agradable (colores, indentaciones etc). 
El archivo reporteEkuis.txt no se enviará al EKUIS sino que se almacenará como recibo del envío correspondiente. Consta de toda la información de cada muestra así como un resumen del envío y un listado de las muestras que han resultado no aptas.

3- Subida de los datos al servidor EKUIS:
Para agregar los datos de nuestras muestras a EKUIS tenemos que conectarnos con Internet Explorer (no funciona con otros navegadores) al portal EKUIS. Previamente introducimos el nombre de usuario y contraseña en el portan de aplicaciones del Gobierno Vasco cuya URL es la siguiente : https://xlnets.servicios.euskadi.net/n38a/N38LoginEuskadi.jsp?n38id=-704873441

 

 

Nos aparecerá la siguiente ventana que podemos minimizar, pero no debemos cerrar.



 

Accedemos a EKUIS pinchando la opción correspondiente (Acceso a Ekuis-Internet):

 

En el menú que aparece pinchamos Resultados Analíticos-Boletines de Resultados-Importar fichero:
 

Escribimos la ruta a nuestro fichero MuestrasEkuisXX/XX/XX.xml que acabamos de obtener en el paso anterior o bien lo buscamos pinchando el botón Examinar y pulsamos Aceptar. 
Podemos comprobar el estado de las importaciones con el botón “consultar importaciones”.

 

Si hubiera algún error nos genera un archivo txt con el reporte de los errores en el apartado “im-portaciones fallidas” que podemos imprimir. Desde esta página también podemos gestionar los ficheros de error, podemos verlos en orden de fecha, borralos o imprimirlos.
Una vez la importación ha tenido éxito se guardan los archivos anteriores xml y txt en la carpeta de históricos de Ekuis llamada “envios Ekuis”.
En caso de que alguna muestra no pueda subir al Ekuis habrá que comprobar los motivos, co-rregirlo y volver a intentar. Los motivos puedes ser: 1- problemas en el servidor EKUIS, 2- El pun-to de muestreo no está registrado para el caso de puntos de muestreo nuevos 3- Falta algún da-to obligatorio 4- Las unidades no son las correctas 5-El método de ensayo no corresponde con el que está registrado en Ekuis.
Para saber los métodos de ensayo que tenemos declarados en Ekuis consultar las tabla de excel
“LAB_DEMSAC.xls”.


 









Anexos:

 Funcionamiento del software MyEkuis.exe

Para cada tabla se leen primeramente las cabeceras y se comprueban que los datos son los es-perados en caso de encontrar alguna discrepancia da mensaje de error. Esto se hace para evitar errores si en el futuro se cambia la estructura de alguna tabla y pueda producir un cruce de datos entre parámetros distintos (vg los datos del cobre se cambien por los del hierro). Por otra parte se ha testado que cada parámetro sea el esperado con resultado correcto con fichero de prue-bas.
Se calculan las fechas mínimas y máximas para ofrecer dichos datos y para generar el nombre de los ficheros con dicha información.
El siguiente proceso es el análisis de la tabla muestra para comprobar que todos los datos obli-gatorios estén cumplimentados. El num de LIMS, la fecha de recogida y el punto de muestreo EKUIS nunca van a faltar ya que no se hubieran podido exportar de Access pero para los otros parámetros en caso de no encontrarlos se sustituyen automáticamente de la siguiente manera:

Tipo de análisis  = LIBRE 
Motivo de análisis = Vigilancia sanitaria

En caso de que en alguna muestra no nos convenza estos valores por defecto podemos cam-biarlos manualmente bien editando el archivo XML o a través del menú del software MyEkuis.exe

Posteriormente se van procesando el resto de tablas ya con los resultados analíticos de las muestras. Los cambios que se efectúan son dos para el caso del cobre y del boro ya que las uni-dades requeridas son mg/l y nosotros lo tenemos en µg/l. A la hora de almacenar estos resulta-dos se dividen por 1000. A la hora de imprimir los resultados y teniendo en cuenta que EKUIS no permite para metales más de 2 decimales en el caso que sean menor que 0.09 se  transforma a < 0.09.
Para los plaguicidas totales también se cambian las unidades ya que el EKUIS pide µg/l y noso-tros lo damos en ng/l. Por tanto se divide por 1000 y se asigna <0.09 en caso que corresponda.
En el caso del cloro libre el parser de EKUIS da error si recibe un valor de 2 mg/l por este motivo en caso de que el valor sea mayor a 1.5 el dato se transforma a >1.5.
Mientras el software lee los datos y los asigna a estructuras de datos hace una comparación con el valor parámetrico correspondiente según la tabla siguiente dadas las unidades requeridas en Ekuis que son las especificadas en el RD 140/2003:

Parámetro	 Valor límite	Valor miniin-cumplimiento	Es incumpli-miento
Coniformes totales  *	10	0	SI
ecoli   *	0		SI
turbidez  *	5		SI
amonio  *	0.2		SI
pH 		<6.5 o >9.5	
sulfato 		250	
conductividad 		<100 o >2500	
Fluor  *	0.75		SI
cloruro 		250	
nitrato *	50		SI
nitrito  *	0.5		SI
nitrato/50+nitrito/3    *	1		SI
cloro lib  *	1.5		SI
cloro combinado 		2	
enterococos  *	0		SI
aerobios 		5000	
clostridios *	0		SI
oxidabilidad 		5	SI
			
AL  		200	
Sb *	5		SI
As  *	10		SI
Ba 		2000	
Boro  *	1		SI
Cd  *	5		SI
Cu *	2		SI
Cr  *		50	SI
Fe  		200	
Mo  		70	
Mn 		50	
Ni *	20		SI
Pb  *	10		SI
Se  *	10		SI
Zn 		5000	
			
tetracloroeteno  		200	
tricloroetano 		200	
1,2dicloroetano 		3	
dicloropropano 		200	
1,3 diclorobenceno 		200	
1,4 diclorobenceno 		200	
benceno 		1	
bromodiclorometano 		100	
bromoformo 		100	
dicloropropeno 		200	
clorobenceno 		200	
cloroformo 		100	
cloruro vinilo 		0.5	
aldrin  *	30		SI
dieldrin *	30		SI
heptacloro *	30		SI
heptacloro epox  *	30		SI
plaguicidas totales  *	0.5		SI
suma trihalometanos  *	100		SI
tolueno		200	
etilbenceno 		200	
tricloroeteno+tetracloroeteno  *	10		SI
En gris se muestran valores no legislados

A cada muestra con incumplimientos se le asigna una frase con los valores de los parámetros que ha incumplido y su numeral. Esta frase se adjudicará al campo “observaciones de califica-ción”.
Por cada la aplicación comprueba que haya resultados para los siguientes parámetros: pH, turbi-dez, conductividad, amonio, coniformes totales y e coli en caso de que faltase alguno de estos parámetros la muestra se califica como “CUMPLE VALORES PARAMETRICOS” (código 4) salvo que algún parámetro no cumpla con las condiciones de potabilidad en cuyo caso de califica como “NO APTA PARA EL CONSUMO” (código 2) en ningún caso se calificará como “APTA” (código 1) si falta alguno de los parámetros indicados anteriormente.
En caso de que haya datos suficientes para calificar el software determina la calificación como “APTA” o “NO APTA” según la tabla. En caso de querer cambiar la calificación de una muestra puntualmente podemos hacerlo manualmente. Si de alguna muestra se sospecha que los datos podrían no ser representativos o correctos por problemas en el transporte, muestreo o análisis se calificará como “SIN CALIFICACION” (código 3) en este caso habría que hacerlo manualmente.
También se hace un recuento de las calificaciones, tipos y motivos para presentarlo en el reporte final como resumen de los datos enviados.


Descripción de las consultas para extraer los datos a enviar al EKUIS:

Para filtrar los registros correspondientes a muestras del Ekuis se debe garantizar que no se in-cluyan blancos ni muestras a clientes particulares para ello se ha filtrado el campo número de Ekuis como no nulo; Sample Type negado como “CONTROL*”; Jon name como “aguas*” y  Sam-pling point como “aguas*” siendo * el carácter comodín de tamaño indefinido.
Asimismo en el programa ekuis.exe se avisa en caso de encontrar conductividades anormalmen-te bajas.

Tabla EKUIS_muestra:

SELECT DATOS_REGISTRO.[ID Numeric], Format([Ekuis],"#####") AS NumEkuis, DATOS_REGISTRO.Tipo_Analisis, DATOS_REGISTRO.[Motivo ekuis], Format([Sampled da-te],"dd/mm/yyyy") AS SampledDate, DATOS_REGISTRO.[Obser ekuis], DATOS_REGISTRO.Nombre, DATOS_REGISTRO.[Date authorised]
FROM DATOS_REGISTRO
WHERE (((Format([Ekuis],"#####"))<>"") AND ((DATOS_REGISTRO.[Date authorised])>=[Fecha auth inicial(inclusive):] And (DATOS_REGISTRO.[Date authorised])<=[fecha auth final (sin in-cluir):]) AND ((DATOS_REGISTRO.[Sample type]) Not Like "CONTROL*") AND ((DATOS_REGISTRO.[Job Name]) Like "aguas*") AND ((DATOS_REGISTRO.[Sampling point]) Not Like "POT-*"))
ORDER BY DATOS_REGISTRO.[ID Numeric];

Tabla Analítica básica:

SELECT DATOS_REGISTRO.[ID Numeric], IIf(IsNull([Fcoliformes37.Result text]),'E',[Fcoliformes37.Fuera rango]) AS colifTipo, IIf(IsNull([Fcoliformes37.Result text]),'',CogeSoloDigitos([Fcoliformes37.Result text])) AS colif, IIf(IsNull([Fecoli.Result text]),'E',[Fecoli.Fuera rango]) AS ecoliTipo, IIf(IsNull([Fecoli.Result text]),'',CogeSoloDigitos([Fecoli.Result text])) AS ecoli, IIf(IsNull([Fturbidez.Result text]),'E',[Fturbidez.Fuera rango]) AS turbTipo, IIf(IsNull([Fturbidez.Result text]),'',CogeSoloDigitos([Fturbidez.Result text])) AS turb, IIf(IsNull([Famonio.Result text]),'E',[Famonio.Fuera rango]) AS amonTipo, IIf(IsNull([Famonio.Result text]),'',CogeSoloDigitos([Famonio.Result text])) AS amon, IIf(IsNull([Fph.Result text]),'E',[Fph.Fuera rango]) AS phTipo, IIf(IsNull([Fph.Result text]),'',CogeSoloDigitos([Fph.Result text])) AS ph, IIf(IsNull([Fsulfato.Result text]),'E',[Fsulfato.Fuera rango]) AS sulfTipo, IIf(IsNull([Fsulfato.Result text]),'',CogeSoloDigitos([Fsulfato.Result text])) AS sulf, IIf(IsNull([Fconductividad.Result text]),'E',[Fconductividad.Fuera rango]) AS condTipo, IIf(IsNull([Fconductividad.Result text]),'',CogeSoloDigitos([Fconductividad.Result text])) AS cond, IIf(IsNull([Ffluor.Result text]),'E',[Ffluor.Fuera rango]) AS fluorTipo, IIf(IsNull([Ffluor.Result text]),'',CogeSoloDigitos([Ffluor.Result text])) AS fluor, IIf(IsNull([Fcloruro.Result text]),'E',[Fcloruro.Fuera rango]) AS cloruTipo, IIf(IsNull([Fcloruro.Result text]),'',CogeSoloDigitos([Fcloruro.Result text])) AS cloru, IIf(IsNull([Fnitrato.Result text]),'E',[Fnitrato.Fuera rango]) AS nitratoTipo, IIf(IsNull([Fnitrato.Result text]),'',CogeSoloDigitos([Fnitrato.Result text])) AS nitrato, IIf(IsNull([Fnitrito.Result text]),'E',[Fnitrito.Fuera rango]) AS nitritoTipo, IIf(IsNull([Fnitrito.Result text]),'',CogeSoloDigitos([Fnitrito.Result text])) AS nitrito, IIf(IsNull([Fclorolibre.Result text]),'E',[Fclorolibre.Fuera rango]) AS cllibTipo, IIf(IsNull([Fclorolibre.Result text]),'',CogeSoloDigitos([Fclorolibre.Result text])) AS cllib, IIf(IsNull([Fclorocombinado.Result text]),'E',[Fclorocombinado.Fuera rango]) AS clcombTipo, IIf(IsError([Fclorocombinado.Cloro comb]),'',[Fclorocombinado.Cloro comb]) AS Clcomb, IIf(IsNull([Fenterococos.Result text]),'E',[Fenterococos.Fuera rango]) AS enteroTipo, IIf(IsNull([Fenterococos.Result text]),'',CogeSoloDigitos([Fenterococos.Result text])) AS entero, IIf(IsNull([Faerobios22.Result text]),'E',[Faerobios22.Fuera rango]) AS aerobTipo, IIf(IsNull([Faerobios22.Result text]),'',CogeSoloDigitos([Faerobios22.Result text])) AS aerob, IIf(IsNull([Fclostridios.Result text]),'E',[Fclostridios.Fuera rango]) AS closTipo, IIf(IsNull([Fclostridios.Result text]),'',CogeSoloDigitos([Fclostridios.Result text])) AS clos, IIf(IsNull([Foxidabilidad.Result text]),'E',[Foxidabilidad.Fuera rango]) AS oxiTipo, IIf(IsNull([Foxidabilidad.Result text]),'',CogeSoloDigitos([Foxidabilidad.Result text])) AS oxi, DATOS_REGISTRO.[Date author-ised]
FROM ((((((((((((((((DATOS_REGISTRO LEFT JOIN Faerobios22 ON DATOS_REGISTRO.[ID Numeric] = Faerobios22.[Id numeric]) LEFT JOIN Fclorocombinado ON DATOS_REGISTRO.[ID Numeric] = Fclorocombinado.[Id numeric]) LEFT JOIN Fclorolibre ON DATOS_REGISTRO.[ID Numeric] = Fclorolibre.[Id numeric]) LEFT JOIN Fcloruro ON DATOS_REGISTRO.[ID Numeric] = Fcloruro.[Id numeric]) LEFT JOIN Fclostridios ON DATOS_REGISTRO.[ID Numeric] = Fclos-tridios.[Id numeric]) LEFT JOIN Fcoliformes37 ON DATOS_REGISTRO.[ID Numeric] = Fcolifor-mes37.[Id numeric]) LEFT JOIN Fconductividad ON DATOS_REGISTRO.[ID Numeric] = Fcon-ductividad.[Id numeric]) LEFT JOIN Fecoli ON DATOS_REGISTRO.[ID Numeric] = Fecoli.[Id nu-meric]) LEFT JOIN Fenterococos ON DATOS_REGISTRO.[ID Numeric] = Fenterococos.[Id nu-meric]) LEFT JOIN Ffluor ON DATOS_REGISTRO.[ID Numeric] = Ffluor.[Id numeric]) LEFT JOIN Foxidabilidad ON DATOS_REGISTRO.[ID Numeric] = Foxidabilidad.[Id numeric]) LEFT JOIN FpH ON DATOS_REGISTRO.[ID Numeric] = FpH.[Id numeric]) LEFT JOIN Fsulfato ON DATOS_REGISTRO.[ID Numeric] = Fsulfato.[Id numeric]) LEFT JOIN Fturbidez ON DATOS_REGISTRO.[ID Numeric] = Fturbidez.[Id numeric]) LEFT JOIN Famonio ON DATOS_REGISTRO.[ID Numeric] = Famonio.[Id numeric]) LEFT JOIN Fnitrato ON DATOS_REGISTRO.[ID Numeric] = Fnitrato.[Id numeric]) LEFT JOIN Fnitrito ON DATOS_REGISTRO.[ID Numeric] = Fnitrito.[Id numeric]
WHERE (((DATOS_REGISTRO.[Date authorised])>=[Fecha auth inicial Analitica Basica (inclu-sive):] And (DATOS_REGISTRO.[Date authorised])<=[fecha auth final Analitica Basica (sin in-cluir):]) AND ((DATOS_REGISTRO.[Job Name]) Like "agua*") AND ((DATOS_REGISTRO.[Sampling point]) Not Like "POT-*") AND ((DATOS_REGISTRO.[Sample type]) Not Like "CONTROL*"))
ORDER BY DATOS_REGISTRO.[ID Numeric];


Tabla Metales:

SELECT DATOS_REGISTRO.[ID Numeric], IIf(IsNull([Faluminio.Result text]),'E',[Faluminio.Fuera rango]) AS AlTipo, IIf(IsNull([Faluminio.Result text]),'',CogeSoloDigitos([Faluminio.Result text])) AS Al, IIf(IsNull([Fantimonio.Result text]),'E',[Fantimonio.Fuera rango]) AS SbTipo, IIf(IsNull([Fantimonio.Result text]),'',CogeSoloDigitos([Fantimonio.Result text])) AS Sb, IIf(IsNull([Farsenico.Result text]),'E',[Farsenico.Fuera rango]) AS AsTipo, IIf(IsNull([Farsenico.Result text]),'',CogeSoloDigitos([Farsenico.Result text])) AS [As], IIf(IsNull([Fbario.Result text]),'E',[Fbario.Fuera rango]) AS BaTipo, IIf(IsNull([Fbario.Result text]),'',CogeSoloDigitos([Fbario.Result text])) AS Ba, IIf(IsNull([Fboro.Result text]),'E',[Fboro.Fuera rango]) AS BTipo, IIf(IsNull([Fboro.Result text]),'',CogeSoloDigitos([Fboro.Result text])) AS B, IIf(IsNull([Fcadmio.Result text]),'E',[Fcadmio.Fuera rango]) AS CdTipo, IIf(IsNull([Fcadmio.Result text]),'',CogeSoloDigitos([Fcadmio.Result text])) AS Cd, IIf(IsNull([Fcobre.Result text]),'E',[Fcobre.Fuera rango]) AS CuTipo, IIf(IsNull([Fcobre.Result text]),'',CogeSoloDigitos([Fcobre.Result text])) AS Cu, IIf(IsNull([Fcromo.Result text]),'E',[Fcromo.Fuera rango]) AS CrTipo, IIf(IsNull([Fcromo.Result text]),'',CogeSoloDigitos([Fcromo.Result text])) AS Cr, IIf(IsNull([Fhierro.Result text]),'E',[Fhierro.Fuera rango]) AS FeTipo, IIf(IsNull([Fhierro.Result text]),'',CogeSoloDigitos([Fhierro.Result text])) AS Fe, IIf(IsNull([Fmanganeso.Result text]),'E',[Fmanganeso.Fuera rango]) AS MnTipo, IIf(IsNull([Fmanganeso.Result text]),'',CogeSoloDigitos([Fmanganeso.Result text])) AS Mn, IIf(IsNull([Fmolibdeno.Result text]),'E',[Fmolibdeno.Fuera rango]) AS MoTipo, IIf(IsNull([Fmolibdeno.Result text]),'',CogeSoloDigitos([Fmolibdeno.Result text])) AS Mo, IIf(IsNull([Fniquel.Result text]),'E',[Fniquel.Fuera rango]) AS NiTipo, IIf(IsNull([Fniquel.Result text]),'',CogeSoloDigitos([Fniquel.Result text])) AS Ni, IIf(IsNull([Fplomo.Result text]),'E',[Fplomo.Fuera rango]) AS PbTipo, IIf(IsNull([Fplomo.Result text]),'',CogeSoloDigitos([Fplomo.Result text])) AS Pb, IIf(IsNull([Fselenio.Result text]),'E',[Fselenio.Fuera rango]) AS SeTipo, IIf(IsNull([Fselenio.Result text]),'',CogeSoloDigitos([Fselenio.Result text])) AS Se, IIf(IsNull([Fzinc.Result text]),'E',[Fzinc.Fuera rango]) AS ZnTipo, IIf(IsNull([Fzinc.Result text]),'',CogeSoloDigitos([Fzinc.Result text])) AS Zn, DATOS_REGISTRO.[Date authorised]
FROM ((((((((((((((DATOS_REGISTRO LEFT JOIN Faluminio ON DATOS_REGISTRO.[ID Nu-meric] = Faluminio.[Id numeric]) LEFT JOIN Fantimonio ON DATOS_REGISTRO.[ID Numeric] = Fantimonio.[Id numeric]) LEFT JOIN Farsenico ON DATOS_REGISTRO.[ID Numeric] = Farsenico.[Id numeric]) LEFT JOIN Fbario ON DATOS_REGISTRO.[ID Numeric] = Fbario.[Id numeric]) LEFT JOIN Fboro ON DATOS_REGISTRO.[ID Numeric] = Fboro.[Id numeric]) LEFT JOIN Fcadmio ON DATOS_REGISTRO.[ID Numeric] = Fcadmio.[Id numeric]) LEFT JOIN Fcobre ON DATOS_REGISTRO.[ID Numeric] = Fcobre.[Id numeric]) LEFT JOIN Fcromo ON DATOS_REGISTRO.[ID Numeric] = Fcromo.[Id numeric]) LEFT JOIN Fhierro ON DATOS_REGISTRO.[ID Numeric] = Fhierro.[Id numeric]) LEFT JOIN Fmanganeso ON DATOS_REGISTRO.[ID Numeric] = Fmanganeso.[Id numeric]) LEFT JOIN FMolibdeno ON DATOS_REGISTRO.[ID Numeric] = FMolibdeno.[Id numeric]) LEFT JOIN Fniquel ON DATOS_REGISTRO.[ID Numeric] = Fniquel.[Id numeric]) LEFT JOIN Fplomo ON DATOS_REGISTRO.[ID Numeric] = Fplomo.[Id numeric]) LEFT JOIN Fselenio ON DATOS_REGISTRO.[ID Numeric] = Fselenio.[Id numeric]) LEFT JOIN Fzinc ON DATOS_REGISTRO.[ID Numeric] = Fzinc.[Id numeric]
WHERE (((DATOS_REGISTRO.[Date authorised])>=[Fecha auth inicial Metales (inclusive) ] And (DATOS_REGISTRO.[Date authorised])<=[fecha auth final Metales (sin incluir) ]) AND ((DATOS_REGISTRO.[Sample type]) Not Like "CONTROL*") AND ((DATOS_REGISTRO.[Job Name]) Like "agua*") AND ((DATOS_REGISTRO.[Sampling point]) Not Like "POT-*"))
ORDER BY DATOS_REGISTRO.[ID Numeric];


Pantallas de la aplicación MyEkuis.exe:
 


 

Ejemplo de Reporte Ekuis.txt:

** No hay suficientes parametros para evaluar esta muestra lims 197517   punto 1010059146 (Residencia Etxebidea)  fecha 15/01/2019 
** No hay suficientes parametros para evaluar esta muestra lims 198087   punto 1514059002 (Monasterioguren)  fecha 13/02/2019 
** No hay suficientes parametros para evaluar esta muestra lims 198515   punto 1010059222 (Ascarza)  fecha 06/03/2019 
** No hay suficientes parametros para evaluar esta muestra lims 198516   punto 1010059043 (Junguitu)  fecha 06/03/2019 

*** Fecha actual: 14/12/20 11:26:19 
*** Fecha auth min: 11/02/2019  fecha auth max: 14/06/2019
*** Id lims desde 197348 hasta 199910
*** Grifo:96 Supervision: 0 completos: 88 libres: 2 total muestras: 186 
*** Fecha recogida menor:07/01/2019  fecha mayor:21/05/2019
*** analisis basicos realizados: 186  Test metales realizados:187  Test voc1 realizados:93    Test voc2 realizados:93

*** Resultado calificacion de potabilidad para los 186 muestras:  APTAS: 166   NO APTAS: 16 SIN CALIF. 0  CUMPLE 4

*punto 1010059146 (Residencia Etxebidea) No potable lims 197349 por los test:   *ENTEROCOCOS 4   07/01/2019
*punto 1010059146 (Residencia Etxebidea) miniincumplimiento lims 197349 por los test:  Coliformes totales 4 fecha 07/01/2019 
*punto 1556059006 (Hueto Abajo) No potable lims 197894 por los test:   *Cloro libre 2.0   *Suma trihalometanos 104.3 04/02/2019
*punto 1514059002 (Monasterioguren) No potable lims 197904 por los test:   *COLIFORMES TOTALES 69 *ECOLI 7 *CLOSTRIDIOS 10   05/02/2019
*punto 1010059222 (Ascarza) No potable lims 198473 por los test:   *COLIFORMES TOTALES 150 *ECOLI 1 *ENTEROCOCOS 150   04/03/2019
*punto 1010059043 (Junguitu) No potable lims 198476 por los test:   *COLIFORMES TOTALES 150 *ECOLI 1 *ENTEROCOCOS 150   04/03/2019
*punto 1010059157 (Polidep Aranalde) No potable lims 198657 por los test:   *Fluor 0.8   12/03/2019
*punto 1010059158 (Polidep Landazuri) No potable lims 198658 por los test:   *Fluor 0.8   12/03/2019
*punto 1010059159 (CC Salburua) No potable lims 198659 por los test:   *Fluor 0.8   12/03/2019
*punto 1010059033 (Ariñez) No potable lims 199011 por los test:  *Pb 18.1    01/04/2019
*punto 1010059033 (Ariñez) miniincumplimiento lims 199011 por los test:  Coliformes totales 4 fecha 01/04/2019 
*punto 1010059065 (Lermanda) miniincumplimiento lims 199012 por los test:  Coliformes totales 4 fecha 01/04/2019 
*punto 1010059002 (Crispijana) No potable lims 199014 por los test:    *Dicloroetano 4.3  01/04/2019
*punto 1010059066 (Gobeo) No potable lims 199017 por los test:    *Dicloroetano 3.4  01/04/2019
*punto 1010059167 (CC abetxuko) No potable lims 199179 por los test:    *Dicloroetano 6.9  09/04/2019
*punto 1010059102 (CC Arriaga) No potable lims 199181 por los test:    *Dicloroetano 7.6  09/04/2019
*punto 1010059169 (Complejo deportivo Betoño) No potable lims 199182 por los test:    *Dicloroetano 6.0  09/04/2019
*punto 1010059170 (Parque Gamarra) No potable lims 199183 por los test:    *Dicloroetano 5.0  09/04/2019
*punto 1514059002 (Monasterioguren) No potable lims 199529 por los test:   *COLIFORMES TOTALES 51 *ECOLI 4   06/05/2019
*punto 1010059217 (Esquivel) miniincumplimiento lims 199554 por los test:  Coliformes totales 4 fecha 07/05/2019 

 ***Se han generado las siguientes muestras:  197348 ,
 197349 , 197350 ,

**************************************************NO APTA************************************************************************
---------------------------------------------------------------------------------------------------------------------------------------------
-->LIMS 197349  punto 1010059146 (Residencia Etxebidea) tipo COMPLE  motivo 3  calif 2  obscal:  Coliformes totales 4  fecha 07/01/2019  obs: .
coliformes tot <4 UFC/100ml
e coli  0 UFC/100ml
turbidez  0.18 UNF
amonio <0.20 mg/l
pH  7.8
sulfatos  12.30 mg/l
Conductividad  191 µS/cm
fluor  0.66 mg/l
cloruros  12.51 mg/l
nitrato  1.85 mg/l
nitrito <0.15 mg/l
cloro libre <0.1 mg/l
cloro combinado  0.2 mg/l
enterococos <4 UFC/100ml
aerobios  0 UFC/ml
clostridios per.   0 UFC/100ml
oxidabilidad  1.39 mg/l
Aluminio.   65.01 µg/l
Antimonio. < 1.00 µg/l
Arsenico.  <1.00 µg/l
Bario.   10.12 µg/l
Cadmio.  <1.00 µg/l
Cobre.  <0.09 mg/l
cromo. < 1.00 µg/l
Hierro.   18.87 µg/l
Manganeso.   1.61 µg/l
Niquel.  <1.00 µg/l
Plomo. < 1.00 µg/l
Selenio. < 1.00 µg/l
12DCE.  <1.0 µg/l
benceno. < 1.0 µg/l
Bromodiclorometano.   7.2 µg/l
bromoformo. < 1.0 µg/l
cloroformo.   34.6 µg/l
Aldrin. < 0.1 ng/l
Dieldrin. < 0.1 ng/l
Heptacloro. < 0.1 ng/l
Heptacloro epoxi. < 0.1 ng/l
Plaguicidas totales. <0.09 µg/l
Trihalometanos.   41.8 µg/l
CLET. < 1.0 µg/l

Ejemplo de MuestrasEkuis.xml:


<?xml version="1.0" encoding="UTF-8"?>
<laboratorio codigo="DEMSAC">
<muestra referencia="197348" punto="01010059145" tipo="COMPLE" motivo="3" calificacion="1" obscal="" fecharec="07/01/2019" fechaana="07/01/2019" obslab=" " > 
<parametro codigo="COTO" ensayo="PNTE-MI-016" tiporesultado="N" resultado="0" unimed="UFC/100 ml"/>
<parametro codigo="ECOLI" ensayo="PNTE-MI-016" tiporesultado="N" resultado="0" unimed="UFC/100 ml"/>
<parametro codigo="TURB" ensayo="PNTE-AI-008" tiporesultado="N" resultado="0.19" unimed="UNF"/>
<parametro codigo="AMON" ensayo="PNTE-AI-004" tiporesultado="L" resultado="0.20" unimed="mg/l"/>
<parametro codigo="PH" ensayo="PNTC-AI-019" tiporesultado="N" resultado="7.4" unimed="-"/>
<parametro codigo="SULF" ensayo="PNTC-AI-005" tiporesultado="N" resultado="12.00" unimed="mg/l"/>
<parametro codigo="CONDUC" ensayo="PNTC-AI-001" tiporesultado="N" resultado="174" unimed="&#181;S/cm"/>
<parametro codigo="F" ensayo="PNTE-AI-005" tiporesultado="N" resultado="0.66" unimed="mg/l"/>
<parametro codigo="CLO" ensayo="PNTE-AI-005" tiporesultado="N" resultado="12.06" unimed="mg/l"/>
<parametro codigo="NITRA" ensayo="PNTE-AI-005" tiporesultado="N" resultado="1.50" unimed="mg/l"/>
<parametro codigo="NITRI" ensayo="PNTE-AI-005" tiporesultado="L" resultado="0.15" unimed="mg/l"/>
<parametro codigo="CL2LIB" ensayo="PNTE-LC-001" tiporesultado="N" resultado="0.5" unimed="mg/l"/>
<parametro codigo="CL2COB" ensayo="PNTE-LC-001" tiporesultado="N" resultado="0.2" unimed="mg/l"/>
<parametro codigo="ENTCO" ensayo="PNTE-MI-013" tiporesultado="N" resultado="0" unimed="UFC/100 ml"/>
<parametro codigo="BH22" ensayo="PNTE-MI-068" tiporesultado="L" resultado="1" unimed="UFC/ml"/>
<parametro codigo="CLPER" ensayo="PNTE-MI-030" tiporesultado="N" resultado="0" unimed="UFC/100 ml"/>
<parametro codigo="OXI" ensayo="PNTE -AI-006" tiporesultado="N" resultado="1.47" unimed="mg/l"/>
<parametro codigo="AL" ensayo="PNTE-AI-015" tiporesultado="N" resultado="66.69" unimed="&#181;g/l"/>
<parametro codigo="SB" ensayo="PNTE-AI-015" tiporesultado="L" resultado="1.00" unimed="&#181;g/l"/>
<parametro codigo="AS" ensayo="PNTE-AI-015" tiporesultado="L" resultado="1.00" unimed="&#181;g/l"/>
<parametro codigo="BA" ensayo="PNTE-AI-015" tiporesultado="N" resultado="8.98" unimed="&#181;g/l"/>
<parametro codigo="CD" ensayo="PNTE-AI-015" tiporesultado="L" resultado="1.00" unimed="&#181;g/l"/>
<parametro codigo="CU" ensayo="PNTE-AI-015" tiporesultado="L" resultado="0.09" unimed="mg/l"/>
<parametro codigo="CR" ensayo="PNTE-AI-015" tiporesultado="L" resultado="1.00" unimed="&#181;g/l"/>
<parametro codigo="FE" ensayo="PNTE-AI-015" tiporesultado="N" resultado="6.49" unimed="&#181;g/l"/>
<parametro codigo="MN" ensayo="PNTE-AI-015" tiporesultado="N" resultado="1.24" unimed="&#181;g/l"/>
<parametro codigo="NI" ensayo="PNTE-AI-015" tiporesultado="L" resultado="1.00" unimed="&#181;g/l"/>
<parametro codigo="PB" ensayo="PNTE-AI-015" tiporesultado="L" resultado="1.00" unimed="&#181;g/l"/>
<parametro codigo="SE" ensayo="PNTE-AI-015" tiporesultado="L" resultado="1.00" unimed="&#181;g/l"/>
<parametro codigo="12DCE" ensayo="PNTE-AI-037" tiporesultado="L" resultado="1.0" unimed="&#181;g/l"/>
<parametro codigo="BEN" ensayo="PNTE-AI-037" tiporesultado="L" resultado="1.0" unimed="&#181;g/l"/>
<parametro codigo="BDCM" ensayo="PNTE-AI-037" tiporesultado="N" resultado="8.0" unimed="&#181;g/l"/>
<parametro codigo="BR3CH" ensayo="PNTE-AI-037" tiporesultado="L" resultado="1.0" unimed="&#181;g/l"/>
<parametro codigo="CL3CH" ensayo="PNTE-AI-037" tiporesultado="N" resultado="43.6" unimed="&#181;g/l"/>
<parametro codigo="ALD" ensayo="PNTE-AI-044" tiporesultado="L" resultado="0.1" unimed="ng/l"/>
<parametro codigo="DIEL" ensayo="PNTE-AI-037" tiporesultado="L" resultado="0.1" unimed="ng/l"/>
<parametro codigo="HPCL" ensayo="PNTE-AI-037" tiporesultado="L" resultado="0.1" unimed="ng/l"/>
<parametro codigo="HPCLE" ensayo="PNTE-AI-037" tiporesultado="L" resultado="0.1" unimed="ng/l"/>
<parametro codigo="PLTOT" ensayo="PNTE-AI-044" tiporesultado="L" resultado="0.09" unimed="&#181;g/l"/>
<parametro codigo="THM" ensayo="PNTE-AI-044" tiporesultado="N" resultado="51.6" unimed="&#181;g/l"/>
<parametro codigo="CLET" ensayo="PNTE-AI-044" tiporesultado="L" resultado="1.0" unimed="&#181;g/l"/>
</muestra>
