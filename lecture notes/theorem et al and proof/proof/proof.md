---
title: Bằng chứng (proof)
description: Trình bày về cách viết phần chứng minh vào trong soạn thảo latex
---

## Bài học: 

### Ý thứ nhất: Khởi động

Bằng chứng (tiếng anh là proof) là . . . (? giải thích nghĩa từ bằng chứng, cũng như phân biệt chứng minh toán học so với các chứng minh ở bên vật lý, hóa học, ...vv...)

Để viết bằng chứng trong soạn thảo LaTeX, người dùng sử dụng môi trường `proof`

```latex
\begin{proof}
. . .
\begin{proof}
```

đã được có trong sẵn package `amsthm` mà ta đã khai báo ở . . . (? phần bài học nhân xét mà không đánh số ở trên) 

Ví dụ về môi trường `proof` với việc chứng minh định lý về bất đẳng thức Bernoulli:  

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsmath,amsthm, amsfonts}

\newtheorem{theorem}[subsection]{Định lý}
\theoremstyle{plain}

\begin{document}

\begin{theorem}[Bất đẳng thức Bernoulli]
    Với mọi $x \in \mathbb{R}$ lớn hơn hoặc bằng $-1$ và với mọi $n \in \mathbb{Z}$ lớn hơn hoặc bằng 1 ta có:
     \[
         (1+x)^n \geq 1 + xn
     \]
\end{theorem}

\begin{proof}
    Ta sẽ chứng minh định lý trên bằng nguyên lý quy nạp. \\
    . . .
\end{proof}

\end{document}
```

---

### Ý thứ hai: Q.E.D

Khi hoàn thành xong phần chứng minh cho định lý, mệnh đề, bổ đề, ..vv.. nào đó trong toán học, chúng ta luôn luôn kết lại bằng câu "điều phải chứng minh".

<div align="center">
    <img src="LaTeX-Library-project-v1.0.0/images/Q.E.D._(manga)_1.jpg">
</div>

À nhầm cái này mới đúng 

. . .  (? Ảnh) 

hoặc bởi một ô vuông trắng: 

. . . (? Ảnh)  

hoặc đen: 

. . . (? ảnh)

Điều này bắt nguồn từ . . . (? một chút lịch sử về việc tại sao phải có điều này) và được viết tắt ngắn gọn lại là QED[^1] . 

Mặc định sẵn khi sử dụng môi trường `proof` trên, hệ thống tự động cập nhật ở dòng cuối chứng minh là một ô vuông trắng. 

Để sử dụng từ QED khi kết thúc chứng minh trong soạn thảo LaTeX, người dùng sử dụng lệnh: 

```latex
\renewcommand\qedsymbol{QED}
```

được đặt ở (? ở đâu)

Từ QED trên thông thường có thể được thay thế ngắn gọn lại bằng một [kí hiệu đặc biệt]() ô vuông đen 

```latex
\renewcommand\qedsymbol{$\blacksquare$}
```

Các lệnh trên đều phải được đặt trước môi trường `proof` . . . 

. . .  nếu như người dùng muốn thay ô vuông trắng (mặc định) ở . . . thành ô vuông đen: 

```latex
\documentclass{article}

% Khai báo font tiếng Việt cho LaTeX
\usepackage[utf8]{vietnam}
% . . .
\usepackage{amsmath}
% . . . 
\usepackage{amsthm} 
% . . .
\usepackage{amssymb}

%  . . .
\theoremstyle{plain}
\newtheorem{thm}{Định lý}

\begin{document}

% Định lý F_5 là hợp số 

\begin{thm}
   Số Fermat $F_5$ là hợp số
\end{thm} 

% Chứng minh định lý F_5 là hợp số

\renewcommand\qedsymbol{$\square$} % . . . 

\begin{proof}
Ta thấy rằng 
\[
    \begin{split}
        F_5 &= 2^{32} + 1 \\
            &= 2^4 \cdot 2^{28} + 1 \\ 
            &= . . .
    \end{split}
\]
Kết quả này chứng tỏ \(F_5 \, \vdots \, 641\). Vậy \(F_5\) là hợp số. 
\end{proof}

\end{document}
```

<div align="center">
	<img src="#" alt="Jacob Bernoulli">
</div> 

