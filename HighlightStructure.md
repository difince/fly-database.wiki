# HighlightStructure
## Глава 1

1.Основни понятия. Що е база данни/database ?

2.RDBMS и нормални форми 

## Глава 1 Имплементация на Fly-database

1.Цел на главата

2.Package Structures representation ot the code.

3.Основни правила за писане/четене в/от базата:

    * всеки обект носи информация къде точно е записан следващият на него обект.
    * при четене винаги трябва да знаем точно колко да четем

4.Основни методи за писане в базата. Методи на DBWriter класс

   * public Long writeLong(Long value) + обяснение
   * public Long writeString(String value) + обяснение
   * .... и други

  4.1 