---
title: Introduction tikz
description: Giới thiệu về tikz
---
## Bài học: 

Các bài học toán học sử dụng Tikz mà mình quan tâm sẽ gồm: 

+ Lý thuyết phạm trù (Category Theory)
+ Lý thuyết Galois (Galois Theory)
+ Định lý Gauss - Wantzel về đa giác đều n-cạnh có thể được dựng bằng thước và compa 
+ Lý thuyết đồ thị (Graph Theory)
+ Xác suất có điều kiện
+ Ma trận 
..vv..

---

### Ý thứ . . . : Tikz là gì ? 

. . .  (trả lời một số câu hỏi về Tikz như là phần chung giới thiệu về Tikz)  

Đây là một chủ đề rất rộng, nên ta sẽ có Roadmap như sau . . . 

---

### Ý thứ . . . : Tư duy sử dụng Tikz

Trước khi học về cách sử dụng Tikz ta sẽ ôn lại phần kiến thức cơ bản về cách vẽ các hình trên một giấy kẻ ô thông thường (hay ngắn gọn là cách vẽ truyền thống). 

Sau đó hãy tư duy như ở bài học căn chỉnh phương trình , ..vv.. (có dấu `&`, `\\`  là điểm nhấn). 

--- 

### Ý thứ . . . :  Sử dụng Tikz để vẽ sơ đồ giao hoán 

Sơ đồ giao hoán (commutative diagram) trong lý thuyết phạm trù . . . 


Hệ quả: Vẽ cơ bản sơ đồ giao hoán của bổ đề Snake 

```tex
% This document is compiled using pdfLaTeX
% You can switch XeLaTeX/pdfLaTeX/LaTeX/LuaLaTeX in Settings

\documentclass{article}

\usepackage{tikz-cd}

\begin{document}

Snake lemma : 

\[
    \begin{tikzcd}
                 & A \ar[r,"f"] \ar[d, "a"] & B \ar[r, "g"] \ar[d, "b"]  & C \ar[r] \ar[d, "c"] & 0\\
        0 \ar[r] & A' \ar[r, "f'"]          & B' \ar[r, "c'"]            & C'                   &
    \end{tikzcd}
\]

\end{document}
```

---

### Ý thứ . . . : Sử dụng Tikz cho lý thuyết Galois 

. . . .

---

### Ý thứ . . . : Sưu tập ví dụ

**Ví dụ 1**: Tham khảo từ https://ebooks.karbust.me/Mathematics/Jean-Pierre%20Escofier%20-%20Galois%20Theory%20(2001)%20[978-1-4613-0191-2].pdf trang 26. 

**Ví dụ 2**: Tham khảo từ https://arxiv.org/pdf/2501.10554 trang 9 

---

## Câu hỏi: 

**Câu hỏi 1**: Có app, web nào giúp chỉnh sửa các sơ đồ (package tikz) nhanh hơn so với việc chỉnh sửa bằng tay không ?

Tham khảo https://tikz.dev/editor/ từ anh dev đây https://github.com/DominikPeters  

Dự án đó vừa có thể chỉnh sửa trên web hoặc app tải về theo hệ điều hành tương ứng. 

--- 

## Tài liệu tham khảo 

\[1]: https://tikz.dev/tikz-cd/
