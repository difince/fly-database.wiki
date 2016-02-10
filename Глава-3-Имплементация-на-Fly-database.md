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

С помоща на тези заявки, създаваме 3 таблици, ответно таблица за магазини "shop", таблица картини "painting" и за събития "event". Прието е имената на таблиците за се изписват в единствено число.