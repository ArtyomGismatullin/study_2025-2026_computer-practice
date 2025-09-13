---
## Front matter
title: "Отчет по лабораторной работе №1"
subtitle: "Julia. Установка и настройка. Основные принципы."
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

Основная цель работы — подготовить рабочее пространство и инструментарий для 
работы с языком программирования Julia, на простейших примерах познакомиться 
с основами синтаксиса Julia.

# Выполнение лабораторной работы

Так как мы используем ОС типа Windows для различных установок будем использовать менеджер пакетов
Chocolatey (https://chocolatey.org/). Он у нас был ранее установлен, поэтому приступим к установке
 Far Manager, Notepad++, Julia, Anaconda Distribution (рис. [-@fig:001] - рис. [-@fig:004]):

![Установка Far Manager](image/01.PNG){ #fig:001 width=100% height=100% }

![Установка Notepad++](image/02.PNG){ #fig:002 width=100% height=100% }

![Установка Julia](image/03.PNG){ #fig:003 width=100% height=100% }

![Установка Anaconda Distribution](image/04.PNG){ #fig:004 width=100% height=100% }

Сдедующим шагом установим пакеты для работы с Jupyter. Для этого перейдём в пакетный режим
Julia, нажав на клавиатуре знак закрывающейся квадратной скобки ], затем введём  add IJulia (рис. [-@fig:006]):

![Установка пакетов для работы с Jupyter](image/05.PNG){ #fig:006 width=100% height=100% }

## Основы синтаксиса Julia на примерах

Для начала потренируемся с определением типов числовых величин (рис. [-@fig:007]):

![Примеры определения типа числовых величин](image/06.PNG){ #fig:007 width=100% height=100% }

После чего приступим к рассмотрению приведения аргументов к одному типу (рис. [-@fig:008]):

![Примеры приведения аргументов к одному типу](image/07.PNG){ #fig:008 width=100% height=100% }

И рассмотрим примеры определения функций (рис. [-@fig:009]), а также работу с массивами (рис. [-@fig:010]):

![Примеры определения функций](image/08.PNG){ #fig:009 width=100% height=100% }

![Примеры работы с массивами](image/09.PNG){ #fig:010 width=100% height=100% }

## Самостоятельная работа

В первом задании ма рассмотрим основные функции для чтения / записи / вывода информации на экран. Для этого
составим свои примеры (рис. [-@fig:011]):

![Примеры работы с функциями для чтения/записи/вывода информации на экран](image/010.PNG){ #fig:011 width=100% height=100% }

Во втором задании состаивим пример для функции parse() (рис. [-@fig:012]):

![Пример работы с функцией parse](image/011.PNG){ #fig:012 width=100% height=100% }

Далее изучим синтаксис Julia для базовых математических операций с разным типом переменных (рис. [-@fig:013] - рис. [-@fig:014]):

![Примеры работы базовых математических операций](image/012.PNG){ #fig:013 width=100% height=100% }

![Примеры работы базовых математических операций](image/013.PNG){ #fig:014 width=100% height=100% }

В конце работы приведём несколько примеров с операциями над матрицами (рис. [-@fig:015]) - рис. [-@fig:016]):

![Примеры работы с операциями над матрицами](image/014.PNG){ #fig:015 width=100% height=100% }

![Примеры работы с операциями над матрицами](image/015.PNG){ #fig:016 width=100% height=100% }

# Вывод

В ходе выполнения лабораторной работы были получены навыки по подготовке рабочего пространства и 
инструментария для работы с языком программирования Julia, а также познакомились на простейших 
примерах с основами синтаксиса Julia.

# Список литературы. Библиография

[1] Julia Documentation: https://docs.julialang.org/en/v1/
