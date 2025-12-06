---
## Front matter
title: "Отчет по лабораторной работе №5"
subtitle: "Построение графиков"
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
Основной целью работы является освоение синтаксиса языка Julia для построения различных типов графиков с использованием специализированных пакетов.

# Выполнение лабораторной работы

## Задания
1. Используя Jupyter Lab, повторить примеры из раздела 5.2.
2. Выполнить задания для самостоятельной работы (раздел 5.4).

## Выполнение теоретических примеров

### Основные пакеты для работы с графиками в Julia

Для работы с графиками в Julia был установлен и подключен пакет Plots:

```julia
using Pkg
Pkg.add("Plots")
Pkg.add("GR")
using Plots
```

### Построение базового графика функции

Рассмотрим построение графика функции 𝑓(𝑥) = (3𝑥² + 6𝑥 − 9)𝑒^(−0,3𝑥):

```julia
# задание функции:
f(x) = (3x.^2 + 6x .- 9).*exp.(-0.3x)

# генерирование массива значений x
x = collect(range(-5,10,length=151))

# генерирование массива значений y
y = f(x)

# построение графика
plot(x,y,
    title="A simple curve",
    xlabel="Variable x",
    ylabel="Variable y",
    color="blue")
```

![График функции](image/1.png){ #fig:001 width=70% }

### Построение графиков с использованием различных бэкендов

Julia поддерживает несколько бэкендов для построения графиков. В работе использовался GR():

```julia
gr()
plot(x,y,
    title="Простая кривая",
    xlabel="Переменная x",
    ylabel="Переменная y",
    color="blue")
```

![График функции с русскими подписями](image/2.png){ #fig:002 width=70% }

### Дополнительные возможности оформления графиков

Были изучены дополнительные возможности оформления графиков на примере функции sin(x) и её разложения в ряд Тейлора:

```julia
# задание функции sin(x):
sin_theor(x) = sin(x)

# задание функции разложения в ряд Тейлора:
sin_taylor(x) = [(-1)^i*x^(2*i+1)/factorial(2*i+1) for i in 0:4] |> sum

# построение двух функций на одном графике:
plot(sin_theor, label="sin(x)")
plot!(sin_taylor, label="Ряд Тейлора")
```

![Сравнение sin(x) и её разложения в ряд Тейлора](image/3.png){ #fig:003 width=70% }

### Точечные графики

Были построены различные типы точечных графиков:

```julia
# простой точечный график
x = range(1,10,length=10)
y = rand(10)
plot(x, y, seriestype = :scatter, title = "Точечный график")

# точечный график с кодированием размера точек
n = 50
x = rand(n)
y = rand(n)
ms = rand(50) * 30
scatter(x, y, markersize=ms)

# 3-мерный точечный график
z = rand(n)
scatter(x, y, z, markersize=ms)
```

![Точечные графики](image/4.png){ #fig:004 width=70% }

### Аппроксимация данных

Была выполнена аппроксимация данных полиномом 5-й степени:

```julia
# массив данных
x = collect(0:0.01:9.99)
y = exp.(ones(1000)+x) + 4000*randn(1000)

# аппроксимация полиномом 5-й степени
A = [ones(1000) x x.^2 x.^3 x.^4 x.^5]
c = A\y
f = c[1]*ones(1000) + c[2]*x + c[3]*x.^2 + c[4]*x.^3 + c[5]*x.^4 + c[6]*x.^5

# построение графика
scatter(x,y,markersize=3,alpha=.8,legend=false)
plot!(x,f,linewidth=3, color=:red)
```

![Аппроксимация данных](image/5.png){ #fig:005 width=70% }

### Графики с двумя осями ординат

Был построен график с двумя осями ординат для отображения траекторий с различными масштабами значений:

```julia
plot(randn(100), ylabel="y1", leg=:topright, grid = :off)
plot!(twinx(), randn(100)*10, c=:red, ylabel="y2", 
       leg=:bottomright, grid = :off, box = :on)
```

![График с двумя осями ординат](image/6.png){ #fig:006 width=70% }

### Полярные координаты

Был построен график в полярных координатах для функции 𝑟(𝜗) = 1 + cos 𝜗 sin² 𝜗:

```julia
r(θ) = 1 + cos(θ) * sin(θ)^2
θ = range(0, stop=2π, length=50)
plot(θ, r.(θ), proj=:polar, lims=(0,1.5))
```

![График в полярных координатах](image/7.png){ #fig:007 width=70% }

### Параметрические графики

Были построены параметрические графики кривых на плоскости и в пространстве:

```julia
# параметрическая кривая на плоскости
x(t) = sin(t)
y(t) = sin(2t)
plot(x, y, 0, 2π, leg=false, fill=(0,:orange))

# параметрическая кривая в пространстве
t = range(0, stop=10, length=1000)
x = cos.(t)
y = sin.(t)
z = sin.(5t)
plot(x, y, z)
```

![Параметрические графики](image/8.png){ #fig:008 width=70% }

### Графики поверхностей

Были построены различные типы графиков поверхностей:

```julia
f(x,y) = x^2 + y^2
x = -10:10
y = x

# поверхность с помощью surface()
surface(x, y, f)

# каркасная поверхность
plot(x, y, f, linetype=:wireframe)

# сглаженная поверхность
x = -10:0.1:10
y = x
plot(x, y, f, linetype = :surface)
```

![Графики поверхностей](image/9.png){ #fig:009 width=70% }

### Линии уровня

Были построены линии уровня для функции 𝑔(𝑥, 𝑦) = (3𝑥 + 𝑦²)| sin(𝑥) + cos(𝑦)|:

```julia
x = 1:0.5:20
y = 1:0.5:10
g(x, y) = (3x + y ^ 2) * abs(sin(x) + cos(y))

# линии уровня
contour(x, y, g)

# линии уровня с заполнением
contour(x, y, g, fill=true)
```

![Линии уровня](image/10.png){ #fig:010 width=70% }

### Векторные поля

Было построено векторное поле для функции ℎ(𝑥, 𝑦) = 𝑥³ − 3𝑥 + 𝑦²:

```julia
X = range(-2, stop=2, length=100)
Y = range(-2, stop=2, length=100)
h(x, y) = x^3 - 3x + y^2

# производная от исходной функции:
dh(x, y) = [3x^2 - 3; 2y] / 25

# построение векторного поля:
quiver!(x, y', quiver=dh, c=:blue)
xlims!(-2, 2)
ylims!(-2, 2)
```

![Векторное поле](image/11.png){ #fig:011 width=70% }

### Анимация

Была создана анимация поверхности:

```julia
pyplot()
X = Y = range(-5,stop=5,length=40)
@gif for i in range(0,stop=2π,length=100)
    surface(X, Y, (x,y) -> sin(x+10sin(i))+cos(y))
end
```

![Анимация поверхности](image/12.gif){ #fig:012 width=70% }

### Гистограммы

Были построены гистограммы с использованием пакета Distributions:

```julia
using Distributions

# нормальное распределение
d=Normal(35.0,10.0)
ages = rand(d,1000)
histogram(ages, label="Распределение по возрастам (года)",
          xlabel = "Возраст (лет)", ylabel= "Количество")
```

![Гистограмма нормального распределения](image/13.png){ #fig:013 width=70% }

### Подграфики

Были созданы композиции из нескольких графиков:

```julia
x=range(-2,2,length=10)
y = rand(10,4)

# серия из 4-х графиков в ряд
plot(x,y, layout=(4,1))

# серия из 4-х графиков в сетке
plot(x,y, layout=4)
```

![Подграфики](image/14.png){ #fig:014 width=70% }

#### Выполнение заданий для самостоятельной работы

### Задание 1: Все возможные типы графиков функции 𝑦 = sin(𝑥)

```julia
x = range(0, 2π, length=100)
y = sin.(x)

# Создаем различные типы графиков
p1 = plot(x, y, title="Линейный график", legend=false)
p2 = scatter(x, y, title="Точечный график", legend=false)
p3 = bar(x, y, title="Столбчатая диаграмма", legend=false)
p4 = histogram(y, title="Гистограмма", legend=false)

# Объединяем все графики в одном окне
plot(p1, p2, p3, p4, layout=(2,2), size=(800,600))
```

![Различные типы графиков sin(x)](image/15.png){ #fig:015 width=70% }

### Задание 2: Графики с различными типами оформления линий

```julia
f4(x) = sin.(x)
# сгенерируем масссив значений x в диапазоне от 0 до П с шагом 0.1
x = collect(range(0, 2*pi, length=200))
# зададим функцию
y = f4(x)

fig1 = plot(x, y, 
    title="Solid Line",
    line = (:blue, 0.2, 5, :solid),
    xlabel="X", 
    ylabel="Y")
fig2 = plot(x, y, 
    title="Dash Line",
    line = (:blue, 0.2, 5, :dash),
    xlabel="X", 
    ylabel="Y")
fig3 = plot(x, y,
    line = (:green, 0.2, 5, :dot),
    title="Dot Line", 
    xlabel="X", 
    ylabel="Y")
fig4 = plot(x, y,
    line = (:green, 0.2, 5, :dashdot),
    title="Dash and Dot Line", 
    xlabel="X", 
    ylabel="Y")
fig5 = plot(x, y,
    line = (:blue, 0.2, 5, :scatter),
    title="Scatter Line", 
    xlabel="X", 
    ylabel="Y")
fig6 = plot(x, y,
    line = (:blue, 0.2, 5, :auto),
    title="Auto Line", 
    xlabel="X", 
    ylabel="Y")
plot(fig1, fig2, fig3, fig4, fig5, fig6, layout=(3, 2), legends=false, size=(800, 600))
```

![Различные стили линий](image/16.png){ #fig:016 width=70% }

### Задание 3: График функции 𝑦(𝑥) = 𝜋𝑥² ln(𝑥) с кастомизацией

```julia
using Plots.PlotMeasures
f5(x) = (pi*x.^2).*log.(x)
# сгенерируем масссив значений x в диапазоне от 0 до 2П
x = collect(range(0, 2*pi, length=200))
# зададим функцию
y = f5(x)
plotly()
plot(x,y, color="red", box = :on, foreground_color="green",
    xaxis = ("Ось x", (0, 6.5), 6.5:-0.5:0), yaxis = ("Ось y", (0, 250), 250:-25:0),
    leg=:right,
    title="График функции (задание №3)", 
    titlefont = (15, "montserrat", :black),
    top_margin = 10mm,
    right_margin = 5mm,
    legendfontsize = 8, 
    guidefont = (12, "montserrat", :black), 
    tickfont = (8, "montserrat",:black),
    xrotation = 90)
```

![Кастомизированный график](image/17.png){ #fig:017 width=70% }

### Задание 4: Графическое представление функции 𝑦(𝑥) = 𝑥³ − 3𝑥

```julia
# зададим функцию
f(x) = x.^3 - 3*x
x = [-2, -1, 0, 1, 2]
y = f(x)
using Plots.PlotMeasures
pyplot()
fig1 = scatter(x, y, 
    title="Point graphic", 
    xlabel="X", 
    ylabel="Y", 
    color="green")
fig2 = plot(x, y, 
    title="Sticks graphic",
    seriestype = :sticks,
    xlabel="X", 
    ylabel="Y", 
    color="red")
fig3 = plot(x, y, 
    title="Step graphic",
    marker = '.',
    seriestype = :step,
    xlabel="X", 
    ylabel="Y", 
    color="purple")
fig4 = plot(x, y,
    title="Simple graphic", 
    xlabel="X", 
    ylabel="Y", 
    color="blue")
plot(fig1, fig2, fig3, fig4, layout=(2, 2), legends=false, size=(800, 600))
# Сохраню полученное изображение
#savefig("figure_123.png")
```

![Различные представления функции](image/18.png){ #fig:018 width=70% }

### Задание 5: Графики функций 𝑦₁(𝑥) = 𝜋𝑥 и 𝑦₂(𝑥) = exp(𝑥) cos(𝑥)

```julia
f_1(x) = pi*x
f_2(x) = exp.(x).*cos.(x)
x = [i for i in 3:0.1:6]
y_1 = f_1(x)
y_2 = f_2(x)

pyplot()
plot(x, y_1, 
    title="График функций (Задание №5)", 
    xlabel="X", 
    ylabel="Y", 
    leg=:topleft,  
    color="blue",  
    grid = (:y, :orange, :dot),
    right_margin = 20mm)

plot!(x, y_2, 
    color="purple", 
    leg=:bottomright, 
    grid = :on, 
    box = :on)
   ```

![Графики с двумя функциями](image/19.png){ #fig:019 width=70% }

### Задание 6: График экспериментальных данных с учетом ошибок

```julia
f_3(x) = x.^2 - 2*x
x = rand(20)
y_3 = f_3(x)
n = 20

error = 1.23 * y_3 / sqrt(n)

plot(y_3, ylims=(-5, 5), err = error)
```

![Экспериментальные данные с ошибками](image/20.png){ #fig:020 width=70% }

### Задания 7-8: Точечные графики 2D и 3D

```julia
x = rand(20)
y = rand(20)

scatter(x, y,
    title = "Точечный график случайных чисел",
    label = "Точки (x; y)",
    leg = :topright,
    xlabel="X", 
    ylabel="Y")
    
 x = rand(60)
y = rand(60)
z = rand(60)

scatter(x, y, z,
    xlabel = "x",
    ylabel = "у",
    zlabel = "z",
    label = "Точки (x; y; z)",
    title = "Точечный 3D-график")
 ```

![Точечные графики](image/21.png){ #fig:021 width=70% }

### Задание 9: Анимация построения синусоиды

```julia
n = 300
x = collect(0*pi : 2*pi/100 : 10*pi+pi/100)

anim = @animate for i in 1:n
    fig = plot(1,
                xlim=(0, 10),
                ylim=(-2, 2), 
                c=:purple, 
                aspect_ratio=1,
                legend=false, 
                framestyle=:origin)
    step = x[1 : i]
    y = sin.(step)
    plot!(step, y)
end
#Сохранил анимацию в gif-файл
#gif(anim, "sinusoida.gif")
```

![Анимация синусоиды](image/22.png){ #fig:022 width=70% }

### Задания 10-11: Анимированные гипоциклоиды и эпициклоиды

```julia
# Функция для построения гипоциклоиды
function hypocycloid(r, k, n=100)
    θ = range(0, 2π, length=n)
    x = r*(k-1)*cos.(θ) + r*cos.((k-1)*θ)
    y = r*(k-1)*sin.(θ) - r*sin.((k-1)*θ)
    return x, y
end

# Функция для построения эпициклоиды
function epicycloid(r, k, n=100)
    θ = range(0, 2π, length=n)
    x = r*(k+1)*cos.(θ) - r*cos.((k+1)*θ)
    y = r*(k+1)*sin.(θ) - r*sin.((k+1)*θ)
    return x, y
end

# Анимация гипоциклоиды для разных k
k_values = [3, 4, 5/2, 7/3]
anim_hypo = @animate for k in k_values
    x, y = hypocycloid(1, k)
    plot(x, y,
         aspect_ratio=:equal,
         title="Гипоциклоида (k=$k)",
         xlabel="x", ylabel="y",
         legend=false,
         linewidth=2)
end

gif(anim_hypo, "hypocycloid_animation.gif", fps=1)

# Анимация эпициклоиды для разных k
anim_epi = @animate for k in k_values
    x, y = epicycloid(1, k)
    plot(x, y,
         aspect_ratio=:equal,
         title="Эпициклоида (k=$k)",
         xlabel="x", ylabel="y",
         legend=false,
         linewidth=2)
end

gif(anim_epi, "epicycloid_animation.gif", fps=1)
```

![Анимация гипоциклоиды](image/23.gif){ #fig:023 width=70% }

# Выводы

В ходе выполнения лабораторной работы были успешно изучены и применены на 
практике возможности языка Julia для построения различных типов графиков.

# Список литературы. Библиография

[1] Julia Documentation: https://docs.julialang.org/en/v1/
