---
## Front matter
title: "Отчет по лабораторной работе №2"
subtitle: "Структуры данных"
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

Основная цель работы — изучить несколько структур данных, реализованных в Julia,
научиться применять их и операции над ними для решения задач.

# Выполнение лабораторной работы

## Задания

1. Используя Jupyter Lab, повторить примеры из раздела 2.2.
2. Выполнить задания для самостоятельной работы (раздел 2.4).

## Выполнение теоретических примеров

### Кортежи

Ознакомимся с котрежами. Кортеж (Tuple) — структура данных (контейнер) в виде неизменяемой индексируемой
последовательности элементов какого-либо типа (элементы индексируются с единицы).
Синтаксис определения кортежа:
(element1, element2, ...)

 Изучим способы задания котрежей и операций над ними (рис. [-@fig:001] - рис. [-@fig:002]):

![Примеры кортежей](image/01.PNG){ #fig:001 width=100% height=100% }

![Операции над кортежами](image/02.PNG){ #fig:002 width=100% height=100% }

### Словари

Словарь — неупорядоченный набор связанных между собой по ключу данных.
Синтаксис определения словаря:
Dict(key1 => value1, key2 => value2, ...)

Изучим примеры задания словарей и операций над ними (рис. [-@fig:003]):

![Словари. Задание словарей и операции над ними](image/03.PNG){ #fig:003 width=100% height=100% }

### Множества 

Множество, как структура данных в Julia, соответствует множеству, как математическому объекту, то есть является неупорядоченной совокупностью элементов какого-либо
типа. Возможные операции над множествами: объединение, пересечение, разность;
принадлежность элемента множеству.
Синтаксис определения множества:
Set([itr])
где itr — набор значений, сгенерированных данным итерируемым объектом или пустое
множество.

Изучим примеры множеств и операций над ними (рис. [-@fig:004] - рис. [-@fig:005]):

![Изучение множеств](image/04.PNG){ #fig:004 width=100% height=100% }

![Изучение множеств. Продолжение](image/05.PNG){ #fig:006 width=100% height=100% }

### Массивы

Массив — коллекция упорядоченных элементов, размещённая в многомерной сетке.
Векторы и матрицы являются частными случаями массивов.
Общий синтаксис одномерных массивов:
 - array_name_1 = [element1, element2, ...]
 - array_name_2 = [element1 element2 ...]

Изучим примеры массивов (рис. [-@fig:007]):

![Примеры массивов](image/06.PNG){ #fig:007 width=100% height=100% }

Также изучим примеры массивов, заданных некоторыми функциями через включение (рис. [-@fig:008]):

![Примеры массивов через функции](image/07.PNG){ #fig:008 width=100% height=100% }

Некоторые операции для работы с массивами:

- length(A) — число элементов массива A;
- ndims(A) — число размерностей массива A;
- size(A) — кортеж размерностей массива A;
- size(A, n) — размерность массива A в заданном направлении;
- copy(A) — создание копии массива A;
- ones(), zeros() — создать массив с единицами или нулями соответственно;
- fill(value,array_name) — заполнение массива заранее определенным значением;
- sort() — сортировка элементов;
- collect() — вернуть массив всех элементов в коллекции или итераторе;
- reshape() — изменение размера массива;
- transpose() — транспонирование массива;

Несколько примеров (рис. [-@fig:009] - рис. [-@fig:011]):

![Примеры работы с массивами](image/08.PNG){ #fig:009 width=100% height=100% }

![Примеры работы с массивами. Продолжение](image/09.PNG){ #fig:010 width=100% height=100% }

![Примеры работы с массивами. Продолжение](image/010.PNG){ #fig:011 width=100% height=100% }

## Самостоятельная работа

В самостоятельной работе представлено большое количество заданий. 
Каждое из них последовательно выполним далее

![Выполнение самостоятельной работы](image/011.PNG){ #fig:012 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/012.PNG){ #fig:013 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/013.PNG){ #fig:014 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/014.PNG){ #fig:015 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/015.PNG){ #fig:016 width=100% height=100% }

# Вывод

В ходе выполнения лабораторной работы были изучены структуры данных на языке Julia, 
а также получены навыки по их применению и проведению операций над ними для решения задач.

# Список литературы. Библиография

[1] Julia Documentation: https://docs.julialang.org/en/v1/
