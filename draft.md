## Note

### 2026-12-09: 

Bổ sung các bài học: 

+ box-theorem 
+ keyword 

Cách viết keyword thông thường: 

```tex
\textbf{Keywords:} keyword1, keyword2, keyword3
```

được viết ở trong . . . (? ở đâu trong cấu trúc tài liệu) ngay sau phần **abstract**. 

Một cách ví dụ khác là tạo định nghĩa cho lệnh đó thông qua lệnh `newcommand`: 

```tex
\newcommand{\keywords}[1]{\textbf{Keywords:} #1}
```

Tùy vào các lớp tài liệu mà ta sử dụng để tùy cơ ứng biến viết keyword.

Thực hành viết công thức toán học trên latex: https://texnique.xyz/

--- 

### 2026-12-11:  

Cấu trúc của soạn thảo latex (sẽ để vào lại dự án latex-draf lại sau)

```tex
\documentclass{...}

\begin{document}
...
\end{document}
```

Bên trong môi trường `document` còn được gọi là **document body**. (? công dụng là gì) 
Bên trong khai báo lớp tài liệu (`\documentclass`) và môi trường `document` , còn được gọi là **preamble** (? công dụng chính là gì)  