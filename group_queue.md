# group_queue wiki - работа с очередью
Для корректной работы программы необходимы следующие модули:
1. [Date](https://github.com/AppLoidx/lilly-chan/tree/master/parser_m) (_из parser_m.parser_) для day.py
<br>Нужен для получения текущей даты и четности недели.
2. [random] (стандартная библиотека Python)

***
## Основы работы
Во-первых, необходимо создать экземпляр класса ScheduleFromFile:<br>
`from group_queue.queue import Queue`<br>
`queue = Queue()`<br>
Во-вторых, нужно создать очередь:<br>
`queue.new_queue()`<br>
После этого можно редактировать эту очередь, используя соответствующие методы.<br><br>
Для получения описания метода сделайте вызов:
<br>
`help(<имя_метода>)`<br>Например:<br>
`help(queue.new_queue)`

### Интерфейс класса Queue:
**new_queue(self, group_list: list=None) -> None**<br><br>
Создает очередь<br><br>
<$group_list: list> - список с элементами класса Person, с которыми будет создана очередь. По-умолчанию None<br><br>

**person_passed(self) -> None:**<br><br>
Инициализирует прохождение очереди одним объектом из списка.<br><br>

**get_last_person_in_queue(self) -> Person:**<br><br>
Возвращает объект класса Person из очереди, который проходил последним. Person("0","None"), если такого нет.<br><br>

**get_current_person_in_queue(self) -> Person:**<br><br>
Возвращает объект класса Person который стоит первым в очереди.<br><br>

**get_next_person_in_queue(self) -> Person:**<br><br>
Возвращает объект класса Person следующего в очереди (т.е. второго), если круг уже закончился начинает его заново.<br><br>

**get_queue(self) -> list:**<br><br>
Возвращает списки с элементами класса Person, соответствующая текущего списка очереди.<br><br>

**get_person_queue_position(self, person_id: str) -> int:**<br><br>
Возвращает позицию объекта по индексному номеру (из класса Person). Возвращает 0, если не найден.<br><br>
<$person_id> - индекс искомого объекта.<br><br>

**delete_person(self, person_id: str):**<br><br>
Удаляет объект из очереди.<br><br>
<$person_id> - индекс удаляемого объекта.<br><br>

**add_person(self, person_id: str, position: int=-1)**<br><br>
Добавляет объект в очередь. Невозможно добавить объект, который раньше не был в очереди<br><br>
<$person_id> - индекс добавляемого объекта.<br>
<$position> - позиция, в которую будет помещен объект. По умолчанию в конец очереди.<br><br>

**swap(self, person1_id: str, person2_id: str):**<br><br>
Меняет объекты местами в очереди<br><br>
<$person1_id> - индекс первого объекта.<br>
<$person2_id> - индекс второго объекта<br><br>
## Удачной работы
![...From Lilly](https://s1.zerochan.net/Platelet.600.2360751.jpg)