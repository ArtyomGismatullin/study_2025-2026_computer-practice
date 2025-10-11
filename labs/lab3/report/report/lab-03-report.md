---
## Front matter
title: "Отчет по лабораторной работе №3"
subtitle: "Управляющие структуры"
author: "Гисматуллин Артём Вадимович НПИбд-01-22"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Ligatures=TeX,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
biblatex: true
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# Цель работы

Основная цель работы — освоить применение циклов функций и сторонних для Julia
пакетов для решения задач линейной алгебры и работы с матрицами.

# Выполнение лабораторной работы

## Задания

1. Используя Jupyter Lab, повторить примеры из раздела 3.2.
2. Выполнить задания для самостоятельной работы (раздел 3.4).

## Выполнение теоретических примеров

### Циклы while и for

Для различных операций, связанных с перебором индексируемых элементов структур
данных, традиционно используются циклы while и for.

 Например, while можно использовать для формирования элементов массива: (рис. [-@fig:001])

![Цикл while](image/01.PNG){ #fig:001 width=100% height=100% }

Другой пример демонстрирует использование while при работе со строковыми элементами массива, подставляя имя из массива в заданную строку приветствия и выводя
получившуюся конструкцию на экран: (рис. [-@fig:002])

![Цикл while](image/02.PNG){ #fig:002 width=100% height=100% }


Пример использования цикла for для создания двумерного массива, 
в котором значение каждой записи является суммой индексов строки и столбца (рис. [-@fig:003]):

![Цикл for](image/03.PNG){ #fig:003 width=100% height=100% }

### Условные выражения

Довольно часто при решении задач требуется проверить выполнение тех или иных
условий. Для этого используют условные выражения

Например, пусть для заданного числа 𝑁 требуется вывести слово «Fizz», если 𝑁 делится
на 3, «Buzz», если 𝑁 делится на 5, и «FizzBuzz», если 𝑁 делится на 3 и 5 (рис. [-@fig:004]):

![Условные выражения](image/04.PNG){ #fig:004 width=100% height=100% }

### Функции

Julia дает нам несколько разных способов написать функцию. Первый требует ключевых
слов function и end (рис. [-@fig:005]):

![Изучение функций](image/05.PNG){ #fig:006 width=100% height=100% }

Функция sort(v) возвращает отсортированный массив, который содержит те же
элементы, что и массив v, но исходный массив v остаётся без изменений. Если же использовать sort!(v), то отсортировано будет содержимое исходного массива v.
В программировании под функцией высшего порядка понимается функция, принимающая в качестве аргументов другие функции или возвращающая другую функцию
22 Лабораторная работа № 3. Управляющие структуры
в качестве результата. Основная идея состоит в том, что функции имеют тот же статус,
что и другие объекты данных.
В Julia функция map является функцией высшего порядка, которая принимает функцию
в качестве одного из своих входных аргументов и применяет эту функцию к каждому
элементу структуры данных, которая ей передаётся также в качестве аргумента. Примеры: (рис. [-@fig:007])

![Примеры функций](image/06.PNG){ #fig:007 width=100% height=100% }

### Сторонние библиотеки Julia

Julia имеет более 2000 зарегистрированных пакетов, что делает их огромной частью
экосистемы Julia. Есть вызовы функций первого класса для других языков, обеспечивающие интерфейсы сторонних функций. Можно вызвать функции из Python или R,
например, с помощью PyCall или Rcall.

При первом использовании пакета в вашей текущей установке Julia вам необходимо
использовать менеджер пакетов, чтобы явно его добавить

При каждом новом использовании Julia (например, в начале нового сеанса в REPL
или открытии блокнота в первый раз) нужно загрузить пакет, используя ключевое слово
using (рис. [-@fig:008]):

![Примеры использования сторонних библиотек](image/07.PNG){ #fig:008 width=100% height=100% }

## Самостоятельная работа

В самостоятельной работе представлено большое количество заданий. 
Каждое из них последовательно выполним далее

![Выполнение самостоятельной работы](image/011.PNG){ #fig:012 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/012.PNG){ #fig:013 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/013.PNG){ #fig:014 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/014.PNG){ #fig:015 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/015.PNG){ #fig:016 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/016.PNG){ #fig:017 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/017.PNG){ #fig:018 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/018.PNG){ #fig:019 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/019.PNG){ #fig:020 width=100% height=100% }

# Вывод

В ходе выполнения лабораторной работы были изучены функции и сторонние библиотеки на языке Julia. С их
 помощью удалось успешно решить многие задачи линейной алгебры и научиться работе с матрицами

# Список литературы. Библиография

[1] Julia Documentation: https://docs.julialang.org/en/v1/
