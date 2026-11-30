## Bài học: 

Mục đích của bài học này là gì ? Các quy tắc cần nắm cho bài học này ?

Các lệnh để thực hành macros cơ bản gồm:

+ `\newcommand`
+ `\renewcommand`
+ `\providecommand`
+ `\DeclareMathOperator`
+ `\DeclarePairedDelimiter`

### `\newcommand`: 

```tex
\newcommand{\name}[num]{definition}
```

trong đó: 
+ \name: 
+ num: . . .
+ definition: . . .

Ví dụ cơ bản: Thay vì sử dụng lệnh `\mathbb{Z}` nhiều lần để viết tập số nguyên $\mathbb{Z}$ ta có thể viết gọn lại như sau: 

```tex
\newcommand{\Z}{\mathbb{Z}}
```

Vì vẫn phải định nghĩa bằng lệnh `\mathbb{Z}` nên nhớ phải báo package `amsfont`. 

Đầy đủ ta có được: 

```tex
\documentclass{article}

\usepackage{amsfonts}

\newcommand{\Z}{\mathbb{Z}}

\begin{document}

\[
    \Z
\]

\end{document}
```

### `\DeclareMathOperator`:

Tạo toán tử hạng của ma trận mà ko cần sử dụng quá nhiều lần lệnh `operatorname`: 

```tex
\documentclass{article}

\usepackage{amsmath}

\DeclareMathOperator{\rank}{rank}

\begin{document}

\[
    \rank
\]

\end{document}z
```