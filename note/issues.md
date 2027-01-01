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

--- 

## 2026-12-12: 

### Vấn đề 01-12-12-26: 

Ví dụ về ghi văn bản thông thường vào văn bản toán học với ví dụ là hàm Mobius: https://epsilonvn.github.io/archives/epsilon_vol02_2015April.pdf trang 42.  ✅ 

### Vấn đề 02-12-12-26: 

Ví dụ về việc sử dụng Tikz để vẽ hình https://epsilonvn.github.io/archives/epsilon_vol02_2015April.pdf trang 44, 45 (tổng cộng ba hình 5.1 đến 5.3)

### Vấn đề 03-12-12-26: 

Vĩnh thức (permanent) tham khảo từ https://epsilonvn.github.io/archives/epsilon_vol03_2015June.pdf trang 29. 

$$
\operatorname{Perm} = . . . 
$$
