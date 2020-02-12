### Материалы
- [Строки (Руководство по программированию на C#)](https://msdn.microsoft.com/ru-ru/library/ms228362.aspx)
- [Особенности строк в .NET](https://habrahabr.ru/post/172627/)
### Задачи
 
- Реализовать для объектов класса **Customer**, у которого есть строковые свойства **Name**, **ContactPhone** и свойство **Revenue** типа decimal, возможность строкового представления различного вида. Например, для объекта со значениями **Name = "Jeffrey Richter"**, **Revenue = 1 000 000**, **ContactPhone = "+1 (425) 555-0100"**, могут быть следующие варианты: 
Customer record:      Jeffrey Richter, 1 000 000.00, +1 (425) 555-0100   
Customer record: +1 (425) 555-0100    
Customer record:      Jeffrey Richter, 1000 000.00   
Customer record: Jeffrey Richter   
Customer record: 1 000 000.  
- Добавить для объектов данного класса дополнительную возможность форматирования (класс при этом не менять!), не предусмотренную классом.  
- Разработать unit-тесты.