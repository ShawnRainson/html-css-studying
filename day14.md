Задание 1. Проверяем теорию
Ответь своими словами:
1 За что отвечает font-family? - семейство шрифтов
2 Чем font-weight отличается от font-style? - первый отвечает за ширину шрифта, второй за его оформление
3 Что делает text-align: center? - выравнивает текст по центру
4 Как убрать подчёркивание у ссылки? - text-decoration: none
5 Что делает line-height? - расстояние между строками
6 Чем letter-spacing отличается от line-height? - первый отвечает за расстояние между буквами, а второй за расстояние между строками
7 Что произойдёт с текстом при text-transform: uppercase? - все буквы будут заглавными
8 Почему полезно указывать запасной шрифт в font-family? - потому-что некоторые шрифты могут быть недоступны в браузере

Задание 2. Определи результат
Напиши, как будет выглядеть текст после применения каждого правила.
h1 {
    text-transform: uppercase; - заглавные буквы все
}


p {
    text-decoration: line-through; - зачёркнутый
}


a {
    text-decoration: none; - нет подчёркивания у ссылки
}


h2 {
    font-style: italic; - курсив
}


span {
    letter-spacing: 3px; - 3 пикселя между буквами
}


Задание 3. Подбери свойства
Напиши CSS для следующих требований:
1 Для h1: размер 36px, жирность 700, выравнивание по центру.
h1 {
    font-size: 36px;
    font-weight: 700;
    font-align: center;
}

2 Для p: размер 18px, высота строки 1.6.
p {
    font-size: 18px;
    line-height: 1.6;
}
3 Для .link: убрать подчёркивание.
.link {
    text-decoration: none;
}
4 Для .old-price: зачеркнуть текст.
.old-price {
    text-decoration: line-through;
}
5 Для .uppercase: сделать все буквы заглавными.
.uppercase {
    text-transform: uppercase;
}
6 Для .logo: установить шрифт Arial с запасным sans-serif и расстояние между буквами 2px.
.logo {
    font-family: Arial, sans-serif;
    letter-spacing: 2px;
}

Задание 4. Найди ошибки
Исправь CSS:
h1 {
    font-size: 32px;
    font-weight: bold;
    text-align: center;
}

p {
    line-height: 20px;
    font-style: italix;
}

a {
    text-decoration: line-through;
}


Объясни, что было неправильно.


Задание 7. Контрольный вопрос
Допустим, у тебя есть абзац:
<p class="text">Я изучаю CSS</p>


И CSS:
.text {
    font-size: 20px;
    line-height: 2;
    letter-spacing: 3px;
}


Вопрос: какие три характеристики текста изменятся и что именно произойдёт с каждой? - размер шрифта, расстояние между строками и расстояние между буквами