# 📝 Introducción a LaTeX

> Una guía para principiantes que quieren dar sus primeros pasos en el mundo de LaTeX.

[![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)](https://www.latex-project.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Overleaf](https://img.shields.io/badge/Overleaf-47A141?style=for-the-badge&logo=overleaf&logoColor=white)](https://www.overleaf.com/)

## 📑 Tabla de contenidos

- [¿Qué es LaTeX?](#-qué-es-latex)
- [¿Por qué usar LaTeX?](#-por-qué-usar-latex)
- [Cómo empezar](#-cómo-empezar)
- [Estructura básica](#-estructura-básica-de-un-documento)
- [Comandos esenciales](#-comandos-esenciales)
- [Matemáticas en LaTeX](#-matemáticas-en-latex)
- [Paquetes útiles](#-paquetes-útiles)
- [Recursos recomendados](#-recursos-recomendados)
- [Contribuir](#-contribuir)
- [Licencia](#-licencia)

## 🤔 ¿Qué es LaTeX?

LaTeX (se pronuncia _"lah-tek"_ o _"lay-tek"_) es un sistema de composición tipográfica especialmente potente para crear documentos científicos, técnicos y académicos con un acabado profesional.

A diferencia de procesadores como Word, donde ves el resultado mientras escribes (WYSIWYG), en LaTeX escribís código que luego se **compila** para generar el documento final, generalmente en PDF.

## ✨ ¿Por qué usar LaTeX?

### Ventajas

- 🎯 **Calidad tipográfica impecable**, especialmente en ecuaciones matemáticas
- 🔢 **Numeración automática** de secciones, figuras, tablas y ecuaciones
- 📚 **Manejo automático** de referencias cruzadas y bibliografía
- 🎨 **Separación entre contenido y formato**: te concentrás en escribir
- 🆓 **Gratuito y de código abierto**
- 🌍 Es el **estándar de facto** en matemáticas, física, ingeniería y ciencias

### Desventajas

- 📖 Curva de aprendizaje inicial
- ⏱️ No ves el resultado en tiempo real (aunque hay editores con vista previa)
- 🐛 Los errores de compilación pueden ser confusos al principio

## 🚀 Cómo empezar

### Opción 1: En línea (recomendada para principiantes)

La forma más fácil es usar [**Overleaf**](https://www.overleaf.com/), un editor en línea gratuito:

- ✅ No necesitás instalar nada
- ✅ Plantillas listas para usar
- ✅ Compilación automática
- ✅ Colaboración en tiempo real

### Opción 2: Instalación local

| Sistema operativo | Distribución recomendada                                                 |
| ----------------- | ------------------------------------------------------------------------ |
| Windows           | [MiKTeX](https://miktex.org/) o [TeX Live](https://www.tug.org/texlive/) |
| macOS             | [MacTeX](https://www.tug.org/mactex/)                                    |
| Linux             | [TeX Live](https://www.tug.org/texlive/)                                 |

**Editores recomendados:**

- [TeXstudio](https://www.texstudio.org/)
- [TeXmaker](https://www.xm1math.net/texmaker/)
- [VS Code](https://code.visualstudio.com/) con la extensión [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)

## 📄 Estructura básica de un documento

Todo documento LaTeX tiene esta forma mínima:

```latex
\documentclass{article}

\begin{document}

¡Hola, mundo! Este es mi primer documento en LaTeX.

\end{document}
```

### Tipos de documento comunes

| Clase     | Uso                                  |
| --------- | ------------------------------------ |
| `article` | Artículos cortos, trabajos prácticos |
| `report`  | Informes largos, tesis               |
| `book`    | Libros                               |
| `beamer`  | Presentaciones                       |
| `letter`  | Cartas                               |

> 💡 **Tip:** Todo lo que va antes de `\begin{document}` se llama **preámbulo**, y es donde cargás paquetes y configurás el documento.

## ⚡ Comandos esenciales

### Formato de texto

```latex
\textbf{texto en negrita}
\textit{texto en cursiva}
\underline{texto subrayado}
\emph{texto enfatizado}
```

### Estructura del documento

```latex
\section{Título de sección}
\subsection{Subtítulo}
\subsubsection{Sub-subtítulo}
```

### Listas

```latex
% Lista con viñetas
\begin{itemize}
    \item Primer punto
    \item Segundo punto
\end{itemize}

% Lista numerada
\begin{enumerate}
    \item Primer elemento
    \item Segundo elemento
\end{enumerate}
```

## 🧮 Matemáticas en LaTeX

Acá es donde LaTeX realmente brilla. ✨

### Ecuaciones en línea

Se escriben entre signos de dólar: `$E = mc^2$`

### Ecuaciones destacadas

```latex
\begin{equation}
    \int_{0}^{\infty} e^{-x^2} \, dx = \frac{\sqrt{\pi}}{2}
\end{equation}
```

### Comandos matemáticos clave

| Comando                  | Resultado      |
| ------------------------ | -------------- |
| `\frac{a}{b}`            | Fracción a/b   |
| `x^{2}`                  | Exponente      |
| `x_{i}`                  | Subíndice      |
| `\sqrt{x}`               | Raíz cuadrada  |
| `\sum`                   | Sumatoria (Σ)  |
| `\int`                   | Integral (∫)   |
| `\lim`                   | Límite         |
| `\alpha`, `\beta`, `\pi` | Letras griegas |
| `\infty`                 | Infinito (∞)   |

## 📦 Paquetes útiles

Los paquetes son extensiones que agregan funcionalidades. Se cargan en el preámbulo con `\usepackage{}`:

```latex
\usepackage[utf8]{inputenc}     % Permite acentos y eñes
\usepackage[spanish]{babel}     % Idioma español
\usepackage{amsmath, amssymb}   % Matemáticas avanzadas
\usepackage{graphicx}           % Para insertar imágenes
\usepackage{hyperref}           % Hipervínculos clicables
\usepackage{geometry}           % Configurar márgenes
\usepackage{booktabs}           % Tablas más profesionales
\usepackage{listings}           % Insertar código fuente
\usepackage{xcolor}             % Colores
```

## 📝 Ejemplo completo

```latex
\documentclass{article}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}
\usepackage{amsmath, amssymb}

\title{Mi primer documento en LaTeX}
\author{Tu Nombre}
\date{\today}

\begin{document}

\maketitle

\section{Introducción}
Este es mi primer documento en \LaTeX. Puedo escribir texto en
\textbf{negrita}, \textit{cursiva} o incluso ecuaciones como
$E = mc^2$.

\section{Una ecuación}
La identidad de Euler es considerada una de las más bellas
de las matemáticas:

\begin{equation}
    e^{i\pi} + 1 = 0
\end{equation}

\end{document}
```

## 📚 Recursos recomendados

### Documentación y tutoriales

- 📖 [Overleaf Documentation](https://www.overleaf.com/learn) - La mejor referencia para principiantes
- 📕 [The Not So Short Introduction to LaTeX (lshort)](https://tobi.oetiker.ch/lshort/lshort.pdf) - Libro gratuito, ideal para empezar
- 🌐 [LaTeX Project](https://www.latex-project.org/) - Sitio oficial

### Comunidad

- 💬 [TeX Stack Exchange](https://tex.stackexchange.com/) - Para resolver dudas específicas
- 📝 [LaTeX Wikibook](https://en.wikibooks.org/wiki/LaTeX)

### Herramientas útiles

- 🖋️ [Detexify](https://detexify.kirelabs.org/classify.html) - Dibujá un símbolo y te dice el comando
- 📊 [Tables Generator](https://www.tablesgenerator.com/) - Generador visual de tablas
- 🎨 [LaTeX Color](https://latexcolor.com/) - Catálogo de colores

## 🤝 Contribuir

Las contribuciones son bienvenidas. Si querés mejorar esta guía:

1. Hacé un fork del repositorio
2. Creá una rama con tu mejora (`git checkout -b mejora/nueva-seccion`)
3. Hacé commit de tus cambios (`git commit -m 'Agrego nueva sección'`)
4. Push a la rama (`git push origin mejora/nueva-seccion`)
5. Abrí un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - mirá el archivo [LICENSE](LICENSE) para más detalles.

## ⭐ Si te resultó útil

Si esta guía te ayudó a empezar con LaTeX, ¡dejá una estrella ⭐ al repositorio!

---

**Hecho con ❤️ y mucho `\LaTeX`**
