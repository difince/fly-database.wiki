# Глава 3 Имплементация на Fly-database

В тази глава се описват архитектурата на базата данни, основната йерархия на класовете, входно-изходните точки, начинът на писане и четене в/от базата, както и основните правила, които се спазват при тези операции. Някои по-важни части от логиката са директно копирани, следвани от коментари и обеснения. Всичко това е придружено от много примери и UML диаграми.


## 3.1 Package structure и Hierarchy 
В дипломната работа са изложени две различни перспективи към структурата на програмата: Package Structure и Heirarchy. По подобен начин, всяка среда за разработка (IDE, Integrated development environment) ,като Eclipse, IntelliJ IDEA, NetBeans, дава на разработчика различни изгледи към структурата на програмата и нейните класове.

### 3.1.1 Package structure

На фигура 3.1.1 (UML Image) е показано, как са разделени класовете на програмата по пакети.

**Функционално и логически класовете са разделени по пакети по следният начин.** 

**com.db** пакет съдържа три класа DBManager, DBReader, DBWriter. Голямо внимание ще се обърне на тези класове и техните методи. В тях се съдържат методите отговорни за операциите четене и писане в/от базата. Всички останали пакети са негови разклонения.

**com.db.gui** пакета, съдържа класове, които са отговорни за създаването на Fly-Database системата за управление на база данни. Тези няколко класа изграждат потребителски интерфейст, чрес който клиентите правят запитвания към базата данни. Тъкато, тяхната основна роля е изграждане на GUI (graphical user interface) те използват класове от Java библиотеката, като : javax.swing, java.awt.

**com.db.parser** пакета, съдържа класовете отговорни за валидирането на клиентската заявка и превръщането и в разбираем за програмата **Statement обект. Всички **Parser обекти наследяват абстрактния клас SQLParser, който има два абстрактни метода: 
* public abstract boolean accept(String sqlText); 
* public abstract SQLStatement process(String sqlText); 
Accept метода валидира дали подадената от клиента заявка е валидна и съответно връща true, ако заявката е валидна и false, в оbратния случай. 
process метода приема вече валидираната заявка и я превръща в разбираем за програмата Statement обект.
Този пакет съдържа подпакети

- update 

- where 

      - expressions

              - booleans

              - comparison

where подпакетът съдържа логиката отговорна за валидирането на так. нар "where clases" или правила, които се прилагат от дадена заявка. Много често, клиентът не просто иска да изчете всички данни от дадена таблица, той иска да изчете само онези, които отговарят на опреденени условия. Например, следната заявка: 'Избери всички редове от таблицата градове, които се намират в северна България и имат население по-голямо от 50 000 души'



**com.db.statement** пакета съдържа всички ***Statement класове. Всички Statement класове наследяват абстрактния клас SQLStatement, който съдържа референции към обектите отговорни за писане и четене в базата (DBReader,DBWriter), както и рефернция към обект DataBase. Този абстрактен клас има един абстрактен метод 
* public abstract Object execute(); 

В execute метода всеки SQLStatement обект извършва специфична за него операция на четене/писане в базата данни.

**com.db.utils** пакета, съдържа помощни класове. 
Например, ServerSideError класа, дефенира частен вид грешка, която се изписва на определено за това поле. Видял грешката, клиентът може да предприеме подходящи действия, за да преодолее възниклалия проблем.  Messages е енумерация, която дефинира всички текстове и съобщения за грешки.

**com.db.stucture** пакета съдържа класовете, които се използват за менажиране на базата. Това са : Coursor, DataBase, Field, Record, Table, Value и абстрактният клас HasOffset. Класовете Record и Table наследяват HasOffset. HasOffset класът има един единствен параметър:

public Long offset = new Long(0);

Statement обектите използват обектите от com.db.stucture пакет за да менажират базата. Statement обектите извършват действието, чрез своя мотод "execute". Образно казано, ако Statement обектът е художник, то обектите от пакета com.db.stucture са четката и боичките на художника,а Database обектът е резултатът или картината на художника.

### 3.1.2 Hierarchy

Фигура 3.2.1 (UML Image) йерархия на класовете от тип *Statement

Фигура 3.2.1 (UML Image) йерархия на класовете от тип *Parsers

Фигура 3.2.1 (UML Image)  йерархия на класовете от тип *Structure



## 3.2 Основни правила на базата данни

Преди да се потопим в детайлно обяснение как се извършва четенето и писането  от /в базата, ето ги основните правила, които се спазват: 

**всеки обект носи информация къде точно  (на кой байт от файла) е записан следващият на него обект**. Така DataBase обекта има знание за отместването на първата в базата данни таблица. Table обекта, от своя страна, знае отместването на следващата таблица (nextTableOffet), както и отместването на първата колона (firstFieldOffset) и на първия запис (firstRecordOffset). Първата колона от таблизата знае отместването на втората колона (nextFieldOffes), втората знае отместването на третата и т.н. По аналогичен начин, първият запис в таблизата знае отместването на следвацият (nextRecordOffset) запис и т.н. Така данните на една таблица могат да бъдат разпръснати измежду данните на други таблици. Начинът на записване на базата данни наподобява LinkedList.

**При четене винаги трябва да знаем точно колко да четем** 
Ето защо,например при запис на String първото нещо, което се записва, е дължината на текста, а след това самият текст. Така при четене, първо ще прочетем колко  е дълъг текста,а след това ще го прочетем.


## 3.3 Близък поглед към имплементациятаю
В тази глава детайлно ще се разгледат важни класове, като 

DBManager - клас, входна точка на програмата. Тук се отваря взъзка (connection) към файла, в които се записват данните и се инстанциират свички необходими обекти за правилното функциониране на базата.

Database - При стартиране на базата, всички данни се вдигат в паметта (в database обекта). Така свяко следващо действие по четене се извършва много бързо. 

Parser обектира ще бъдат накратко обсъдени, като по-голямо внимание ще се обърне на Where clause частта.

DBWriter и DBReader - класове, в който се извършват операциите по писане и чете в/от базата. Тук ще се разгледат конкретни методи.

### 3.3.1 DBManager и Database
DBManager класът експортва функционалността на базада данни към света. Това е входната точка към базата.
За да бъде изпълнена една заявка, първо трябва да бъде създадена инстанция на DBManager класа.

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

Класът има 2 метода : 

        public Database connect(String path); 

	public Object executeQuery(String query);

connect методът, трябва да бъде извикан непосредствено след създаването на инстанция от този клас.
Той има за задача да отвори / създаде фаил за писане и четене и да върне SeekableByteChannel. Този канал поддържа актуалната (current) позиция във файла и позволява тя да бъде променяна [референция към JavaDoc]. DBWriter and DBReader имат референция към него.
 Първото нещо, което се записва във/чете от  файла винаги е database обекта, който има следните полета : 

    * public Long magic;
    * public Long version;
    * public Long firstTableOffset;
    * public LinkedList<Table> tables = new LinkedList<>();

magic полето е число равно на 7192. Версията по настоящен е равна на 1, а firstTableOffsetе е отместването на  първата таблица,със стойност 0 при празна база данни. Ако базата данни (файлът), не е празна, то се изчитат и запазват в паметта дефинициите на всички таблици и техните колони. 

executeQuery метода приема като параметър клиентска заявка. Итерира по вече инстациираните Parser обжекти, като проверява дали подадената заявка отговаря на някой дефиниран Parser. Заявката се валидира и се връща съответния Statement обект. Ако подадената заявка, не се приеме от нито един Parser, то се хвърля съобщение за грешка.

**Сега по отделно ще разгледаме по-основните методите на DBWriter и DBReader класовете: **

### 3.3.2 *Parser обектите и техните Where clause части.
За валидацията на всеки тип заявка, отговаря съоветен *Parser обект. Всички *Parser обекти наследяват абстрактният класс SQLParser. Той има 2 абстрактни метода :

public abstract boolean accept(String sqlText);

public abstract SQLStatement process(String sqlText);

SelectParser, DeleteParser, UpdateTableParser обетите притевават референция към WhereParser. В тези три класа, всичко след запазената дума "where" се подава на WhereParser.process(String s) метода. 
Този текст се процесва и се превръща в масив от Token обекти. 

Ето как изглежда абстрактният класс Token : 


public abstract class Token {

	private final String value;

	Token(String value) {

		this.value = value;

	}
	
	public String getValue() {

		return value;

	}

	public abstract void mutateStackForInfixTranslation(Stack<Token> operatorStack,

			StringBuilder output);

	
	public abstract void mutateStackForCalculation(Stack<WhereItem> stack);
	
	@Override

	public String toString() {

		return String.format("value : %s", value);

	}

}
На UML диаграмата 3.3.2.1 са показани наследниците на Token класа.
NumberToken, OperatorToken, VariableToken, StringToken, ParenthesisToken. 
В дефиницията на OperatorToken се намира енумерация Operation, която всъщност определя операците който се поддържат. Ето как изглежда тя: 

	enum Operation {

		AND(1, true), 

		OR(1, true),

		GREATER(2, true),

		SMALLER(2, true),

		EQUAL(2, true),

		SMALLER_EQUAL(2, false), 

		GREATER_EQUAL(2, false),

		NO_EQUAL(2, false);
		
		private final int precedence;

		private final boolean leftAssociative;


		private Operation(int precedence, boolean leftAssociative) {

			this.precedence = precedence;

			this.leftAssociative = leftAssociative;

		}

	}

Енумерацията има две полета int precedence и boolean leftAssociative.

С **precedence**  се определя, кои операции трябва да се изпълнят първи (имат предимсво пред други). Например, операциите по умножение и деление имат предимство пред операции като събиране и изваждане. Така изразът 2 + 3 × 4 има отговор 14 (не 20).

leftAssociative определя, как оператори с едно и също предимство (precedence) се изпълняват, при липса на скоби. Нека да вземем за пример смедното уравнение 7 − 4 + 2. 
Резултатът може да бъде получен (7 − 4) + 2 = 5 или 7 − (4 + 2) = 1

Бинарна операция * изпълненена върху множество S се нарича асоциативна, ако тя отговаря на асоциативния закон:

    (x ∗ y) ∗ z = x ∗ (y ∗ z) за всички x, y, z (принадлежащи на ) S.

Тук, * се използва в замяна на символ на операция, която може да бъде всеки символ и дори липса на такъв (умножение).

    (xy)z = x(yz) = xyz for all x, y, z in S.

Например, аритметичните операции събиране и умножение на реални числа са асоциативни операции: 

(x + y) + z = x + (y + z) = x + y + z за всички x,y,x принадлежащи на Z

A left-associative operation is a non-associative operation that is conventionally evaluated from left to right, i.e.,
.......

while a right-associative operation is conventionally evaluated from right to left:

Both left-associative and right-associative operations occur. Left-associative operations include the following:

    Subtraction and division of real numbers:

    Function application:

 https://en.wikipedia.org/wiki/Associative_property



Това се постига с помоща на класа Tokenizer и неговият метод:

public Token[] tokenize(String infix){

		final List<Token> tokens = new ArrayList<Token>();

		final char[] chars = infix.toCharArray();

		// iterate over the chars and fork on different types of input

		Token lastToken;

		int parenthesesBalance = 0;

		for (int i = 0; i < chars.length; i++) {

			char c = chars[i];

			if (c == ' ')

				continue;

			if (Character.isDigit(c)) {

				final StringBuilder valueBuilder = new StringBuilder(1);

				// handle the numbers of the expression

				valueBuilder.append(c);

				int numberLen = 1;

				while (chars.length > i + numberLen && Character.isDigit(chars[i + numberLen])) {

					valueBuilder.append(chars[i + numberLen]);

					numberLen++;

				}

				i += numberLen - 1;

				lastToken = new NumberToken(valueBuilder.toString());

			}else if(OperatorToken.isOperator(String.valueOf(c))){ //case <,>,<=,>=, =\

				final StringBuilder nameBuilder = new StringBuilder();

				nameBuilder.append(c);

				int offset = 1;

				while (chars.length > i + offset &&  (chars[i + offset] == '=')) {

					nameBuilder.append(chars[i + offset++]);

				}

				String name = nameBuilder.toString();

				if(OperatorToken.isOperator(name)){ //case >= and <=

					i += offset - 1;

					lastToken = new OperatorToken(name, OperatorToken.getOperation(name));

				}else{

					throw new ServerSideError(String.format("UnparsableExpressionException reading %s position %d",c ,i));

				}

			}else if (Character.isLetter(c) || c == '\'' || c == '_') {

				// can be a variable or function

				final StringBuilder nameBuilder = new StringBuilder();

				nameBuilder.append(c);

				int offset = 1;

				while (chars.length > i + offset && (Character.isLetter(chars[i + offset]) || Character.isDigit(chars[i + offset])
						|| possibleChars.contains(chars[i + offset]) || chars[i + offset] == '_')) {

					nameBuilder.append(chars[i + offset++]);

				}

				String name = nameBuilder.toString();

				if(OperatorToken.isOperator(name)){ //case and or operators

					i += offset - 1;

					lastToken = new OperatorToken(name, OperatorToken.getOperation(name));

				}else if (isStringValue(name)) {

					// a variable

					i += offset - 1;

					lastToken = new StringToken(name);

				} else if (isVariable(name)) {

					// might be a function

					i += offset - 1;

					lastToken = new VariableToken(name);

				}  else {

					// an unknown symbol was encountered

					throw new ServerSideError(String.format("UnparsableExpressionException reading %s starting from possition %d",name ,i));

				}

			}else if (c == '(' || c == ')'/* || c == '[' || c == ']' || c == '{' || c == '}'*/) {

				lastToken = new ParenthesisToken(String.valueOf(c));

				if(((ParenthesisToken)lastToken).isOpen())

					parenthesesBalance++;

				else

					parenthesesBalance--;

			} else {

				// an unknown symbol was encountered

				throw new ServerSideError(String.format("UnparsableExpressionException reading %s position %d",c ,i));

			}

			tokens.add(lastToken);

		}

		checkParenthesesBalanceLevel(parenthesesBalance);

		return tokens.toArray(new Token[tokens.size()]);

	}

Методът итерира по свеки символ от входния текстови параметър. Проверява се всеки символ дали е цифра, оператор или буква.

Ако символът се окаже цифта, се проверява следващия на него символ дали и той не е цифра и т.н, докато не се изчетат всички цифри принадлежащи на едно число. От прочетенето число се създава NumberToken, който се добавя към масивът от Token обекти.

Ако символът се окаже оператор (<,>,=,<=,>=), изчитат се свички символи от оператора (в този случай максималкият брой символи принадлежащи на оператор са два) и се създава OperatorToken обект.

Ако прочетеният съмвол се окаже буква, прочитат се всички прилепени една до друга букви, включително символите единична кавичка (') и долна черата (_). Така прочетеният тект се проверява дали е оператор (and, or, not), дали е текстова стойност (те започват и завършват с единични кавички), дали е име на колона от таблицата или е отваряща/затваряща скоба. Съответно се опразуват OperatorToken, StringToken, VariableToken или ParenthesisToken.

Всеки новообразуван *Token обект се добавя съм лист от Tokens.
Накрая преди да се напусне този метод се валидира дали броят на отварящите и затварящите скоби е равен. Ако не е се хрърля грешка.

 

### 3.3.3 DBWriter
DBWriter класът енкапсулира цялата функционалност отговорна за писане в базата данни. Тук се разглеждат в детаили метоги на класа , като първо се 
**DBWriter.writeLong**

 	public Long writeLong(Long value) {

		Long valOffset = new Long(0);

		try {

			valOffset = channel.position();

			ByteBuffer buf = ByteBuffer.allocate(8).putLong(value);

			buf.position(0);

			channel.write(buf);

		} catch (IOException e) {

			e.printStackTrace();

		}

		return valOffset;

	}

1.Задаваме позия в края на канала, и запазваме позицията в променлива (valOffset). 

2.Създава се ByteBuffer с дължина 8 байта и се слага числото.

3.Записва се буфера в базата.

4.Като резултат се връща променливата, запазена в точка 2, тоeст, връщаме позицията, в която е записано числото.

**DBWriter.writeString**

	public Long writeString(String value) {

		Long stringOffset = new Long(0);

		try {

			stringOffset = channel.position();

			byte[] bytes = value.getBytes();

			writeLong(new Long(bytes.length));

			ByteBuffer buf = ByteBuffer.wrap(bytes);

			channel.write(buf);

		} catch (IOException e) {

			e.printStackTrace();

		}

		return stringOffset;

	}

1.Задава се позия в края на канала и се запазва позицията в променлива (stringOffset). 

2.Текста се превръща от String в байт масив. 

3.Извиква се метода writeLong, който разгледахме малко по-горе. Така се записва в базата дължината на масива.

4.Записва се самият масив.

5.Като резултат се връща променливата запазена в точка 2, тоeст, връщаме позицията, в която е записана дължината на таблицата. По този начин, при четене се знае точно колко байта трябва да бъдат изчетени, за да се получи името на таблицата.

Тези два метода, са в основата на други методи от DBWrite класа като : 
* public void writeDatabase(Database database);
* public void writeNewTable(Table table);
* public void writeField(com.db.stucture.Field field);
* public void writeRecord(Record record); и др.


Ето го и примерът:

*  Нека да приемем, че разпокагаме с празна база данни, тоест, отместването на първата таблица е 0.
*  Клиентът подава заявка за създаване на таблица, например : 
CREATE TABLE `artmanager`.`painting` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NOT NULL,
  `type` INT NOT NULL,
  `height` INT NOT NULL,
  `width` INT NOT NULL,
  PRIMARY KEY (`id`));
* Заявката се валидира и процесва от *Parser обект, в случая CreateTableParser. В резултата ще получим CreateTableStatement обект, който разполага с цялата информация за таблицата , която ще бъде създадена (име на таблицата, имена и тип на колоните).

В execute() метода на CreateTableParser се създава обект Table,който има следните полета:

	public String name;

	public Long nameOffset;

	public Long firstFieldOffset;

	public long firstRecordOffset;

	public Long nextOffset = new Long(0);

	public LinkedList<Field> fields = new LinkedList<>();

Първото нещо, което се записва е **името на таблицата**, което става с помоща на метода DbWriter.writeNewTable(Table table) по следният начин:

1.Задаваме позия в края на канала, тоест курсорът сочи краят на файла. 

2.Записваме името на таблицата използвайки метода writeString, резултатът на който го пристояване на table.nameOffset. 

3.Текущата позиция на канала е различна от table.nameOffset. Записваме и table.nameOffset използвайки writeLong метода.След това за записват "firstFieldOffset", "firstRecordOffset" и "nextOffset", които изначално са нула.
Следващата крачка е да се провери дали това е първата таблица в базата. Ако това е наистина първата таблица, трябва да се актуализира полето на database обекта database.firstTableOffset да сочи изместването на току що създадената таблица, така че, курсорът отива на 16 байт(8 байта са запазени за магическото число, 8 байата са запазени за версията) от файла, и презаписва следващите 8 байта с отместването на първата таблица. 
Ако това не е първата таблица, се извиква метода writer.updateNextTableOffset(previousTable), с помоща на който, на предходно записаната таблица се актуализира полето nextOffset, за да спазим правило номер едно : "всеки обект носи информация къде точно е записан следващият на него обект".


След това се итерира по полетата на таблицата, fields,  и се извиква метода writer.writeField(newField) за всяко едно от тях.

	public void writeField(com.db.stucture.Field field) {

		try {

			setChannelEndPossition();

			field.nameOffset = writeString(field.name);

			field.offset = channel.position();

			writeLong(field.nameOffset);

			writeLong(new Long(field.type));

			writeLong(new Long(field.nextFieldOffset));

		} catch (IOException e) {

			e.printStackTrace();

		}

	}
Ето и стъпките, които се изпълняват за да се запише едно поле от таблица в базата данни.

1.Задаваме позиция в края на канала, тоест курсорът сочи края на файла. 

2.Записваме името на колоната на таблицата по познатия вече начин, използвайки метода writeString(String s), като резултата от метода присвояваме на променливата field.nameOffset.

3.Текущата позиция на курсора присвояваме на променливата field.offset.

4.Използвайки метода writeLong записваме field.nameOffset. Така, при четене програмата ще знае къде точно е записано името, ще прочете дължината на името и след това, самото име на колоната.

5.Следва записване на типа на данните, които ще се записват в тази колона. 

6.И накрая, се записва къде точно започва дефиницията на следващата колона.Но, точно в този момент, програмата няма знание за точното местоположение на следващата колона. Затова, тук се записва 0. (запазва се място, което ще бъде модифицирано в бъдещ момент).

След като, са записани всички колони на таблицата в базата и знаем къде точно са записани те, следва да итерираме отново по колоните, с цел да изпълним правило номер 2, а именно:всеки обект носи информация къде точно е записан следващият на него обект. Table обекта трябва да знае къде точно е записана първата колона на таблицата. От своя страна, всяка колона трябва да знае къде точно е написана следващата на нея колона. Това се постига чрез следния "for" цикъл:

		Field[] arr = table.fields.toArray(Field[table.fields.size()]);

		for (int i = 0; i < arr.length; i++) {

			if(i == 0){

				table.firstFieldOffset = arr[0].offset;

				writer.updateFirstFieldOffset(table);

			}else{

				arr[i-1].nextFieldOffset =arr[i].offset;

				writer.updateNextFieldOffset(arr[i-1]);

			}

		}


До тук, успяхме успешно да запишем първата таблица в базата.
Следвашата задача е да запишем няколко реда в таблицата. Например, клиентът подава заявката : 
insert into painting values ('distant proximity', 
  `name` VARCHAR(45) NOT NULL,
  `type` INT NOT NULL,
  `height` INT NOT NULL,
  `width` INT NOT NULL,
  PRIMARY KEY (`id`));
Заявката се валидира от класът InsertParser и се поема от InsertStatement. В неговият execute метод се създава обект Record, който се подава на DBWrite.writeRecord(Record record) метода.

	public void writeRecord(Record record) {

		try {

			setChannelEndPossition();

			record.offset = channel.position();

			if(record.nextRecordOffset != 0){

				writeLong(record.nextRecordOffset);

			} else {

				writeLong(new Long(0));

			}

			for (Value value : record.values) {

				if (value.field.type == ValueType.DOUBLE.val) { // 1 == INT

					writeLong((Long) value.value);

				}else if (value.field.type ==2){

					writeString((String)value.value);

				}

			}

		} catch (IOException e) {

			e.printStackTrace();

		}

	}

DBWrite.writeRecord(Record record) методът, по аналогичен на DBWriter.writeDatabase(), DBWriter.writeTable() начин записва нов ред в базата. След добавянето на нов запис е важно да да гарантираме правило номер 2. това се постига с следният методи:

...

	       writer.writeRecord(record);

		writer.updateNextRecordOffset(reader.getLastRecordOffset(table), record.offset);
...

	public long getLastRecordOffset(Table table) {

		long recordOffset = table.firstRecordOffset;

		if (recordOffset == 0){

			table.firstRecordOffset =  table.offset+16;

			return table.firstRecordOffset;

		}

		long nextRecorOffset = recordOffset;

		do {

			recordOffset = nextRecorOffset;

			nextRecorOffset = getNextRecordOffset(recordOffset);

		} while (nextRecorOffset != 0);

		return recordOffset;

	}



	
	private long getNextRecordOffset(long recordOffset) {

		try {

			channel.position(recordOffset);

		} catch (IOException e) {

			e.printStackTrace();

		}

		return readLong();

	}


Ето какво се има предвит под дефиниция на таблица : 
Както вече Под дефиниции се има предвид, имената и местоположението на таблиците (tableOffset или точно на кой байт от файлът започва дефиницита на таблицата ). Дефинициите на колоните ключват име, тип, и 






––––––––––––––––––––––––––––––––––––––––––––––––––––––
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
