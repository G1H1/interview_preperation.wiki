1. A class Person has name (String) and age (int) and constructor , getter , setters, hashcode, equals are defined than,

Person p1 = new Person("Gulzar",22);
Map<Person, String> map = new HashMap<>();

map.put(p1, "apple");
p1.setAge(34);
map.get(p1); --> what will be the output

Ans: 
map.get(key) -> answer should be its value
but in this case p1 is modified after using age 22 in key (hashcode calculation)
hence for age 34 in p1 hashcode value is different hence output will be NULL 

To avoid this use immutable classes in hashcode calculation (Like String, Interger etc)
awaly avoid updaing objects which takes part in key / hashcode calculation 

* In the above case, if we do not override hashCode and equals than output will be "apple" -> Object class hashCode and equals is used and its reference to address location as key not content 

|Senario | 'map.get(p1) after 'setAge()' | Why? |
|-------------------- | ------| ----------------------------------------------------------- |
|Overridden hashCode |  null   | The hash is based on data. Data changed -? hash changed     |
|Default hashCode | '"apple"' | The hash is based on memory address. Address never changed. |





