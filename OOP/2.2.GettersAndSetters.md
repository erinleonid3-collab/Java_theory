Все переменные экземпляра (поля) необходимо помечать модификатором private для защиты от вмешательства(принцип [инкапсуляции](Encapsulation.md)).

Для изменения и получения этих полей необходимы геттеры и сеттеры.

Геттер:

    public String getName(){
        return name;
    }

Сеттер:

    public void setName(String name) {
        this.name = name;
    }