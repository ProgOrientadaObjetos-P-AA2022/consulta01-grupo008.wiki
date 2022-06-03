UNIVEVERSIDAD TECNICA PARTICULAR DE LOJA
PROGRAMACION ORIENTADA A OBJETOS 


ESTUDIANTE:
•	Iván Eduardo Peralta Córdova
•	Solano Sotomayor Gilbert Josue
CARRERA:
•	Computación
CICLO:
•	Segundo
DOCENTE:
•	Elizalde Solano Rene Rolando
PERIODO:
•	Abril 2022 – Agosto 2022









CLASES
Las clases proveen una forma de empaquetar datos y funcionalidad juntos. Al crear una nueva clase, se crea un nuevo tipo de objeto, permitiendo crear nuevas instancias de ese tipo. Cada instancia de clase puede tener atributos adjuntos para mantener su estado. Las instancias de clase también pueden tener métodos (definidos por su clase) para modificar su estado.
Comparado con otros lenguajes de programación, el mecanismo de clases de Python agrega clases con un mínimo de nuevas sintaxis y semánticas. Es una mezcla de los mecanismos de clases encontrados en C++ y Modula-3. Las clases de Python proveen todas las características normales de la Programación Orientada a Objetos: el mecanismo de la herencia de clases permite múltiples clases base, una clase derivada puede sobre escribir cualquier método de su(s) clase(s) base, y un método puede llamar al método de la clase base con el mismo nombre. Los objetos pueden tener una cantidad arbitraria de datos de cualquier tipo. Igual que con los módulos, las clases participan de la naturaleza dinámica de Python: se crean en tiempo de ejecución, y pueden modificarse luego de la creación.

OBJETOS
Los objetos tienen individualidad, y múltiples nombres (en muchos ámbitos) pueden vincularse al mismo objeto. Esto se conoce como aliasing en otros lenguajes. Normalmente no se aprecia esto a primera vista en Python, y puede ignorarse sin problemas cuando se maneja tipos básicos inmutables (números, cadenas, tuplas). Sin embargo, el aliasing, o renombrado, tiene un efecto posiblemente sorpresivo sobre la semántica de código Python que involucra objetos mutables como listas, diccionarios, y la mayoría de otros tipos. Esto se usa normalmente para beneficio del programa, ya que los renombres funcionan como punteros en algunos aspectos. Por ejemplo, pasar un objeto es barato ya que la implementación solamente pasa el puntero; y si una función modifica el objeto que fue pasado, el que la llama verá el cambio; esto elimina la necesidad de tener dos formas diferentes de pasar argumentos, como en Pascal.

CONSTRUCTORES
Tipos de constructores:
se utilizan generalmente para crear instancias de un objeto. La tarea de los constructores es inicializar (asignar valores) a los miembros de datos de la clase cuando se crea un objeto de la clase. En Python, el método __init __() se llama constructor y es siempre se llama cuando se crea un objeto
constructor predeterminado: El constructor predeterminado es un constructor simple que no acepta ningún argumento. Su definición tiene solo un argumento que es una referencia a la instancia que se está construyendo.
constructor parametrizado: el constructor con parámetros se conoce como constructor parametrizado. El constructor parametrizado toma su primer argumento como una referencia a la instancia que se está construyendo conocida como self y el resto de los argumentos son proporcionados por el programador.
Conclusión
Hasta ya hemos estado usando efectos de fase completamente transparente, casi sin ser conscientes de ello. Pero, realmente, todo en Python es un propósito, desde espectáculos a jerarquías. El diccionario provee ciertos pernios para no tener que beneficiarse explícitamente normas de dirección a fines. Llegados a este acierto, investigaremos en bajura sobre la génesis y falsificación de condiciones y fines, y todas las operaciones que engloban esta excelencia.
 La diferencia entre las hablas escusadas self y cls reside nada más en el tipo de razonamiento inventado, en dado incidente que el uso sea un sistema de demanda se utiliza la voz self, adicionalmente si el uso es un procedimiento de ralea se utiliza el habla misteriosa cls. Finalmente, si el razonamiento es un estilo inmóvil no se utiliza ninguna fidelidad insondable pues no tendrá umbralado tampoco a variables tampoco a usos de demanda o variedad.







Referencias:
J. (s. f.). Como crear un Constructor en Python. Steemit. https://steemit.com/spanish/@jza/como-crear-un-constructor-en-python
M. (2022, 14 mayo). Clases en Python 3: Fundamentos de OOP y Ejemplos ☑. Pythones. https://pythones.net/clases-y-metodos-python-oop/
9. Clases — documentación de Python - 3.10.4. (s. f.). 9. Clases — documentación de Python - 3.10.4. https://docs.python.org/es/3/tutorial/classes.html#:%7E:text=Las%20clases%20de%20Python%20proveen,clase%20base%20con%20el%20mismo