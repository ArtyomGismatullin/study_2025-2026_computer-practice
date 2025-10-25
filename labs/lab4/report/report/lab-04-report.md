---
## Front matter
title: "Отчет по лабораторной работе №4"
subtitle: "Линейная алгебра"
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

Основной целью работы является изучение возможностей специализированных пакетов Julia для выполнения и оценки эффективности операций над объектами линейной
алгебры.

# Выполнение лабораторной работы

## Задания

1. Используя Jupyter Lab, повторить примеры из раздела 4.2.
2. Выполнить задания для самостоятельной работы (раздел 4.3).

## Выполнение теоретических примеров

### Поэлементные операции над многомерными массивами

Для матрицы 4 × 3 рассмотрим поэлементные операции сложения и произведения её
элементов: (рис. [-@fig:001])

![Операции над матрицей](image/01.PNG){ #fig:001 width=100% height=100% }

Для работы со средними значениями можно воспользоваться возможностями пакета
Statistics: (рис. [-@fig:002])

![Подключение библиотеки и работа с ней](image/02.PNG){ #fig:002 width=100% height=100% }

### Транспонирование, след, ранг, определитель и инверсия матриц

Для выполнения таких операций над матрицами, как транспонирование, диагонализация, определение следа, ранга, определителя матрицы и т.п. можно воспользоваться
библиотекой (пакетом) LinearAlgebra (рис. [-@fig:003] - рис. [-@fig:004]):

![LinearAlgebra](image/03.PNG){ #fig:003 width=100% height=100% }

![LinearAlgebra. Продолжение](image/04.PNG){ #fig:004 width=100% height=100% }

### Вычисление нормы векторов и матриц, повороты, вращения

Изучим вычисление нормы векторов, матриц, поворотов и вращений с пакетом LinearAlgebra (рис. [-@fig:005] - (рис. [-@fig:006])):

![Вычисление нормы векторов, матриц](image/05.PNG){ #fig:005 width=100% height=100% }

![Вычисление нормы векторов, матриц. Продолжение](image/06.PNG){ #fig:006 width=100% height=100% }

### Матричное умножение, единичная матрица, скалярное произведение

![Матричное умножение, единичная матрица, скалярное произведение](image/07.PNG){ #fig:007 width=100% height=100% }

### Факторизация. Специальные матричные структуры

Рассмотрим несколько примеров. 
Для работы со специальными матричными структурами потребуется пакет LinearAlgebra. (рис. [-@fig:008] - рис. [-@fig:011])

![Факторизация. Специальные матричные структуры](image/08.PNG){ #fig:008 width=100% height=100% }

![Факторизация. Специальные матричные структуры. Продолжение](image/09.PNG){ #fig:009 width=100% height=100% }

![Факторизация. Специальные матричные структуры. Продолжение](image/010.PNG){ #fig:010 width=100% height=100% }

![Факторизация. Специальные матричные структуры. Продолжение](image/011.PNG){ #fig:011 width=100% height=100% }

### Общая линейная алгебра

Обычный способ добавить поддержку числовой линейной алгебры - это обернуть
подпрограммы BLAS и LAPACK. Собственно, для матриц с элементами Float32,Float64,
Complex {Float32} или Complex {Float64} разработчики Julia использовали такое же
решение. Однако Julia также поддерживает общую линейную алгебру, что позволяет,
например, работать с матрицами и векторами рациональных чисел.
Для задания рационального числа используется двойная косая черта:
1//2
В следующем примере показано, как можно решить систему линейных уравнений с рациональными элементами без преобразования в типы элементов с плавающей запятой
(рис. [-@fig:012]):

![Общая линейная алгебра](image/012.PNG){ #fig:012 width=100% height=100% }

## Самостоятельная работа

В самостоятельной работе представлено большое количество заданий. 
Каждое из них последовательно выполним далее

![Выполнение самостоятельной работы](image/013.PNG){ #fig:013 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/014.PNG){ #fig:014 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/015.PNG){ #fig:015 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/016.PNG){ #fig:016 width=100% height=100% }

![Выполнение самостоятельной работы. Продолжение](image/017.PNG){ #fig:017 width=100% height=100% }

# Вывод

В ходе выполнения лабораторной работы были изучены возможности специализированных пакетов Julia для выполнения и оценки эффективности операций над объектами линейной
алгебры.

# Список литературы. Библиография

[1] Julia Documentation: https://docs.julialang.org/en/v1/
