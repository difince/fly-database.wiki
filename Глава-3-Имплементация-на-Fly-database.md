# Глава 3 Имплементация на Fly-database
В тази глава ще се опише архитектурата на базата данни. Ще се опише основната йерархия на класовете, входно-изходните точки, начинът на писане и четене в/от базата. Някои по-важни части от логиката на програмата ще бъдат изкарани и обсъдени. Всичко това ще бъде придружено от много примери и UML диаграми.

На фигура 3.1 (UML Image) е показана UML диаграма, която показва основната йерархия на проекта.

Функционално класовете са разделени по пакети по следният начин. Три класа се намират в основния пакет com.db DBManager, DBReader, DBWriter. Всички останали пакети са негови разклонения.

com.db.gui пакет съдържа класове, които са отговорни за създаването на Fly-Database системата за управление на база данни.

com.db.parser пакет, съдържа класовете отговорни за валидирането на клиентската заявка и превръщането и в разбираем за програмата **Statement обект. Всички **Parser обекти наследяват абстрактният клас SQLParser, който има два абстрактни метода: public abstract boolean accept(String sqlText); public abstract SQLStatement process(String sqlText); Accept метода валидира дали подадената от клиента заявка е валидна и съответно връща true, ако заявката е валидна и false, в оbратния случай. process метода приема вече валидираната заявка и я превръща в разбираем за програмата Statement обект.

com.db.statement пакет съдържа всички ***Statement класове. Всички Statement класовете наследяват абстрактният клас SQLStatement, който съдържа референции към обектите отговорни за писане и четене в базата (DBReader,DBWriter), както и рефернция към обект DataBase. Този абстрактен клас има един абстрактен метод public abstract Object execute(); В execute метода всеки SQLStatement обект извършва специфична за него операция на четене/писане в базата данни.

com.db.utils пакет съдържа помощни класове. ServerSideError клас дефенира частен вид грешка. Messages е енумерация, която дефинира всички текстове, съобщения за грешки.

com.db.stucture пакет съдържа класовете, които се използват за менажиране на базата. Това са : Coursor, DataBase, Field, Record, Table, Value и абстрактният клас HasOffset. Класовете Record и Table наследяват HasOffset. HasOffset класът има един единствен параметър:

public Long offset = new Long(0);

Statement обектите използват обектите от com.db.stucture пакет за да менажират базата. Statement обектите извършват действието, чрез своя мотод "execute". Образно казано, ако Statement обектът е художник, то обектите от пакета com.db.stucture са четката и боичките на художника,а Database обектът е резултатът или картината на художника.

Чрез примери ще бъде разгледано как се осъщестрява писането в базата и след това четенето от нея.



Нека започнем с заявка за създаване на нова таблиза в празна база данни. 
create table country (id INT AUTOINCREMENT, name VARCHAR(100)); 
С тази заявка ще създадем таблица с име country (държава) и с две колони - id и name. 

CREATE TABLE `artmanager`.`painting` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NOT NULL,
  `type` INT NOT NULL,
  `height` INT NOT NULL,
  `width` INT NOT NULL,
  PRIMARY KEY (`id`));


CREATE TABLE `artmanager`.`shop` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NOT NULL,
  `city` VARCHAR(45) NOT NULL,
  `contact_name` VARCHAR(45) NOT NULL,
  `telephone` VARCHAR(45) NOT NULL,
  `details` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`));

CREATE TABLE `artmanager`.`event` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `type` INT NOT NULL,
  `shop_id` INT NOT NULL,
  `painting_id` INT NOT NULL,
  PRIMARY KEY (`id`));

С помоща на тези заявки, създаваме 3 таблици, съответно таблица магазини "shop", таблица картини "painting" и събития "event". Имената на таблиците преднамерено са записани в единствено число.
За да бъде изпълнена една заявка първо трябва да бъде създадена инстанция на DBManager класа.
DBManager има следните полета:   
 
private ArrayList<SQLParser> parsers;
public Database database = new Database();
private DBReader reader = new DBReader();
private DBWriter writer = new DBWriter();

 В конструктора на DBManager се зареждат всички *Parser класове:
	@SuppressWarnings("unchecked")
	public DBManager() {
		parsers.add(new CreateTableParser());
		parsers.add(new InsertParser());
		parsers.add(new SelectParser());
		parsers.add(new DropTableParser());
		parsers.add(new UpdateTableParser());
		parsers.add(new DeleteParser());
		parsers.add(new ShowTableParser());
	}

Методът, който трябва да бъде извикан непосредствено след създаването на инстанция от този клас е connect.
public Database connect(String path);
Той има за задача да отвори / създаде фаил за писане и четене и да върне SeekableByteChannel. Този канал поддържа актуалната (current) позиция във файла и позволява тя да бъде променяна. DBWriter and DBReader имат референция към него. Първото нещо, което се записва във/чете от  файла винаги е так. нар. magic number (или 7192 число), версията (по настоящен 1) и отместването на първата таблица 0, при празна база данни. Ако базата данни (файлът), не е празна, то се изчитат и запазват в паметта дефинициите на всички таблици и техните колони. 
В настощия абзац ще се опише в детайли, какво се има предвид, изчитане дефиницията на таблица. По аналогичен начин се извършва изчитаненто дефиницията на колените от дадена таблица както и на самите данни в таблицата.
*  Нека да приемем, че разпокагаме с прана база данни, тоест, отместването на първата таблица е 0. 
* Клиентът подава заявка за създаване на таблица, например : 
CREATE TABLE `artmanager`.`painting` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NOT NULL,
  `type` INT NOT NULL,
  `height` INT NOT NULL,
  `width` INT NOT NULL,
  PRIMARY KEY (`id`));
* Заявката се валидира и процесва от *Parser обект, в случая CreateTableParser. В резултата ще получим CreateTableStatement обект.
Ето какво се има предвит под дефиниция на таблица : 
Както вече Под дефиниции се има предвид, имената и местоположението на таблиците (tableOffset или точно на кой байт от файлът започва дефиницита на таблицата ). Дефинициите на колоните ключват име, тип, и 

