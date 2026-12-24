## Bài học

### Ý thứ . . . :  Giới thiệu

Ma trận là . . . (trả lời cho câu hỏi ma trận là gì ?)

Chúng được biểu diễn . . . (ngoặc vuông hoặc ngoặc tròn đều như nhau, tùy thuộc vào cách chúng ta sử dụng)

---

### Ý thứ . . .  : Cách viết

#### Ý thứ . . .  : Thủ công bằng môi trường matrix và lệnh căn chỉnh dấu ngoặc 

$$
\left(\begin{matrix}
	1 & 2 \\
	3 & 4
\end{matrix}\right)
$$

$$
\begin{pmatrix}
1 & 2 \\
3 & 4 
\end{pmatrix}
$$

#### Ý thứ . . . :  Viết ma trận ở chế độ toán học display math

Khai báo package: 

```tex
\usepackage{amsmath}
```

Các môi trường sau đây phải được đặt viết trong các lệnh và môi trường **inline math**, **display math**. 

Sử dụng môi trường `bmatrix` để viết ma trận được bao quanh bởi dấu ngoặc vuông

```tex
\begin{bmatrix}
. . .
\end{bmatrix} 
```

Chữ cái **b** viết trước từ matrix (ma trận), chính là từ "Brackets" trong tiếng Anh, mà ta đã trình bày ở bài học [dấu ngoặc](). 

Ví dụ với một ma trận $2 \times 2$ cơ bản được viết trong chế độ toán học **display math**: 

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{bmatrix}
  1 & 2 \\
  3 & 4
\end{bmatrix}
\]
\end{document}
```

$$
\begin{bmatrix}
1 & 2 \\
3 & 4 
\end{bmatrix}
$$

Trong đó ta có: 
+ Kí hiệu `&` dùng để phân cách (? sử dụng từ khác) các phân tử bên trong ma trận.  
+ Dấu `\\` dùng để xuống hàng mới. Đây chính là dấu mà ta đã bắt gặp ở bài học xuống hàng văn bản.  

Nếu như chúng ta không sử dụng dấu `&` ở hàng đầu tiên của ma trận: 

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{bmatrix}
  1   2 \\
  3 & 4
\end{bmatrix}
\]
\end{document}
```

$$
\begin{bmatrix}
  1  2 \\
  3 & 4
 \end{bmatrix}
$$

thì người dùng có thể thấy, phần tử đầu tiên của hàng đầu tiên của ma trận lúc này là 12 thay vì 1, còn hàng thứ hai lúc này bị bỏ trống thay vì là 2 như lúc trước.  

Nếu như ta không sử dụng dấu `\\` được dùng để xuống hàng mới: 

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{bmatrix}
  1 & 2 
  3 & 4
\end{bmatrix}
\]
\end{document}
```

Lúc này, đoạn mã trên cũng tương đồng với đoạn mã sau:  

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{bmatrix}
  1 & 23 & 4
\end{bmatrix}
\]
\end{document}
```

Kết quả hiển thị ma trận trong trang tài liệu ở hai đoạn mã trên đều là như nhau: 

$$
\begin{bmatrix}
  1 & 2 
  3 & 4
 \end{bmatrix}
$$

Ở đây, ta sẽ hiểu đây ma trận trên lúc này là một ma trận $1 \times 3$. hay trong toán học chúng còn được gọi là một ma trận dòng (...tên tiếng anh), thay vì một ma trận $2 \times 2$ trên, còn được gọi là một ma trận vuông (...tên tiếng Anh). Bao gồm, phần tử thứ nhất là 1, phần tử thứ 2 là 23 và cuối cùng phần tử thứ 3 là 4.  

Để tạo một ma trận dòng với kích thước $1 \times 4$, ta có thể: 

+ Thêm một dấu phân cách `&` giữa hai số 2 và 3: 

```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{bmatrix}
  1 & 2 & 3 & 4
\end{bmatrix}
\]
\end{document}
```

Phân tử thứ ba lúc này sẽ là 3, còn phần tử thứ tư sẽ là 4. 

+ Hoặc là thêm một dấu phân cách ở 4 và thêm một số mới: 

```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{bmatrix}
  1 & 23 & 4 & \pi
\end{bmatrix}
\]
\end{document}
```

Phân tử 4 lúc này vẫn sẽ là phần tử thứ ba, còn số $\pi$ sẽ là phần tử thứ tư.

Nếu ta thay các dấu phân cách các phần tử trong ma trận là `&` bằng dấu `\\` ta được: 

```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{bmatrix}
  1 \\ 
  2 \\ 
  3 \\
  4
\end{bmatrix}
\]
\end{document}
```

$$
\begin{bmatrix}
  1 \\ 
  2 \\ 
  3 \\
  4
\end{bmatrix}
$$

```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{bmatrix}
  1   \\ 
  23  \\ 
  4   \\ 
  \pi \\
\end{bmatrix}
\]
\end{document}
```

$$
\begin{bmatrix}
  1   \\ 
  23  \\ 
  4   \\ 
  \pi \\
\end{bmatrix}
$$

Lúc này, ta được hai ma trận đều là ma trận có kích cỡ $4 \times 1$, hay còn được gọi là ma trận dòng $4 \times 1$.  

Trong một số tài liệu toán học, khi viết các ma trận thay vì được bao quát bởi dấu ngoặc vuông, chúng lại được bao quát bởi dấu ngoặc tròn như hình dưới đây: 

(? . . . Tìm ảnh minh họa cho ma trận được bao quát bởi dấu ngoặc tròn)

Về mặt toán học, chúng tương đương nhau. Tuy vậy, khi sử dụng, cần thống nhất là sử dụng chung cho dấu vuông trên `[]` hay là dấu ngoặc tròn `()`. Không được viết, cả hai cùng một lúc. Trừ khi bạn viết tài liệu như người viết đang trình bày thì có thể có cả hai cùng lúc. Tuy nhiên, bạn có thể thấy ở phần sau giới thiệu này, nếu như có lấy ma trận làm ví dụ làm phép toán cho một ví dụ của bài học toán nào đó, thì người học sẽ thống nhất là sử dụng dấu ngoặc vuông. 

Để viết được ma trận được bao quanh bởi dấu ngoặc tròn ta sử dụng trường `pmatrix`: 

```tex
\begin{pmatrix}
. . .
\end{pmatrix} 
```

Chữ cái **p** trước từ matrix chính là từ tiếng Anh **Parentheses**  mà người viết đã trình bày học bài học [dấu ngoặc]().

Tương tự như khi sử dụng môi trường `bmatrix` để viết ma trận được bao quanh bởi dấu ngoặc vuông `[]`. Môi trường `pmatrix` đây cũng không được hệ thống mặc định cái đặt sẵn, mà phải khai báo thêm package `amsmath`, thì mới có thể sử dụng được. 

Viết lại ví dụ . . . (đánh số thứ tự) ở trên bằng môi trường `pmatrix` ta được:

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{pmatrix}
  1 & 2 \\
  3 & 4
\end{pmatrix}
\]
\end{document}
```

$$
\begin{pmatrix}
  1 & 2 \\
  3 & 4
 \end{pmatrix}
$$

```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{pmatrix}
  1   2 \\
  3 & 4
\end{pmatrix}
\]
\end{document}
```

$$
\begin{pmatrix}
  1   2 \\
  3 & 4
\end{pmatrix}
$$
```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{pmatrix}
  1 & 2 
  3 & 4
\end{pmatrix}
\]
\end{document}
```

$$
\begin{pmatrix}
  1 & 2 
  3 & 4
\end{pmatrix}
$$

```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{pmatrix}
  1 \\ 
  2 \\ 
  3 \\
  4
\end{pmatrix}
\]
\end{document}
```

$$
\begin{pmatrix}
  1 \\ 
  2 \\ 
  3 \\
  4
\end{pmatrix}
$$

```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{pmatrix}
  1   \\ 
  23  \\ 
  4   \\ 
  \pi \\
\end{pmatrix}
\]
\end{document}
```

$$
\begin{pmatrix}
  1   \\ 
  23  \\ 
  4   \\ 
  \pi \\
\end{pmatrix}
$$

#### Ý thứ . . . : Các dấu ngoặc khác bao quanh ma trận

Tương tự việc ma trận được bao quanh bởi dấu ngoặc vuông, hoặc dấu ngoặc tròn trên. Chúng ta cũng có thể viết một số ma trận được bao quanh bởi các dấu ngoặc khác, mà người dùng có thể theo dõi lại ở bài học [dấu ngoặc](). 

+ Định thức của một ma trận (với cặp dấu gạch đứng): 

```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{vmatrix}
  1 & 2 \\
  3 & 4
\end{vmatrix}
 \]
\end{document}
```

$$
\begin{vmatrix}
  1 & 2 \\
  3 & 4
\end{vmatrix}
$$

Từ đây ta có: 

. . . tính định thức trên 

Bài học [định thức]() sẽ được trình bày đầy đủ ở một bài học riêng, cùng trong chủ đề toán học về [đại số tuyến tính](). 

+ . . . (ma trận chuẩn (matrix norm)) 

```latex
\begin{Vmatrix}
. . .
\end{Vmatrix}
```

. . . 

```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{Vmatrix}
  1 & 2 \\
  3 & 4
\end{Vmatrix}
 \]
\end{document}
```

. . . 

$$
\begin{Vmatrix}
  1 & 2 \\
  3 & 4
\end{Vmatrix}
$$

Về mặt toán học, thì ma trận chuẩn trên, không phải là một ma trận . . . (gì nhỉ). Mà . . . (giải thích toán học) 

Với lại, chúng ta sẽ cho sẵn một ma trận $A$ là một ma trận , sau đó chúng ta chỉ cần ghi lại một cách đơn giản như sau:  

$$
\Vert A \Vert . . . 
$$

mà không cần phải sử dụng môi trường trên. 

---

#### Ý thứ . . . : Ma trận có các phần tử là các phân số

Khi viết các phần tử bên trong ma trận có các số là phân số, chẳng hạn như ở ví dụ sau: 

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{bmatrix}
       \frac{5}{6} & \frac{1}{6} & 0           \\
       \frac{5}{6} & 0           & \frac{1}{6} \\
       0           & \frac{5}{6} & \frac{1}{6}
\end{bmatrix}
 \]
\end{document}
```

$$
\begin{bmatrix}
       \frac{5}{6} & \frac{1}{6} & 0           \\
       \frac{5}{6} & 0           & \frac{1}{6} \\
       0           & \frac{5}{6} & \frac{1}{6}
\end{bmatrix}
$$

Người dùng có thể thấy, tử số của phân số phần tử $a_{21} = \dfrac{5}{6}$ là 5, bị dính với mẫu số của phân số phần tử $a_{12} = \dfrac{5}{6}$. Và điều này cũng xảy ra tương tự ở phần tử $a_{33} = \dfrac{2}{3}$ với phần tử $a_{23} = \dfrac{2}{3}$. 

Để khắc phục được điều trên, người dùng chỉ cần viết dính liền, ngay sau dấu ngăn cách các hàng trong ma trận `\\` với dấu ngoặc vuông `[]`. 

Và bên trong dấu ngoặc vuông đó chứa thông số . . . .(? thông số gì) để co giãn hai phân tử cùng cột mà khác hàng . . .(? viết lại)

Chẳng hạn, người viết muốn . . . 

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{bmatrix}
       \frac{5}{6} & \frac{1}{6} & 0           \\[0.5em]
       \frac{5}{6} & 0           & \frac{1}{6} \\[0.5em]
       0           & \frac{5}{6} & \frac{1}{6}
\end{bmatrix}
 \]
\end{document}
```


$$
\begin{bmatrix}
       \frac{5}{6} & \frac{1}{6} & 0           \\[0.5em]
       \frac{5}{6} & 0           & \frac{1}{6} \\[0.5em]
       0           & \frac{5}{6} & \frac{1}{6}
\end{bmatrix}
$$

Nếu như người dùng viết cách dấu `\\` và `[]`: (? viết chưa rõ ý)

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{bmatrix}
       \frac{5}{6} & \frac{1}{6} & 0           \\[0.5em]
       \frac{5}{6} & 0           & \frac{1}{6} \\[0.5em]
       0           & \frac{5}{6} & \frac{1}{6}
\end{bmatrix}
 \]
\end{document}
```

thì hệ thống sẽ hiểu `[]` . . . (? hiểu gì)

$$
\begin{bmatrix}
       \frac{5}{6} & \frac{1}{6} & 0           \\ [0.5em]
       \frac{5}{6} & 0           & \frac{1}{6} \\[0.5em]
       0           & \frac{5}{6} & \frac{1}{6}
\end{bmatrix}
$$

#### Ý thứ . . . : Viết ma trận ở chế độ toán học inline math 

Nếu chúng ta sử dụng môi trường `bmatrix`, để viết ma trận vuông cấp 22 ở ví dụ trên, vào chế độ toán học **inline math** bằng một ví dụ mới sau: 

```tex
\documentclass{article}

\usepackage{amsmath}

\begin{document}

To produce a small matrix suitable for use in text, there is a smallmatrix environment 
\(\begin{bmatrix} 
    1 & 2 \\ 
    3 & 4
\end{bmatrix}\) 
that comes closer to fitting within a single text line than a normal matrix. This example was produced by . . .

To produce a small matrix suitable for use in text, there is a smallmatrix environment 
. . .
that comes closer to fitting within a single text line than a normal matrix. This example was produced by . . .

\end{document}
```

Ta thấy, vì ma trận vuông trên được viết có kích cỡ cao hơn so với các dòng của đoạn văn, làm cho chúng bị giãn dòng ra, không đồng đều, khiến chúng ta khó đọc. 

Để khắc phục được điều này, giải pháp thay thế cho việc sử dụng các môi trường để viết ma trận trong chế độ toán học **display math**, bằng cách sử dụng môi trường mới là `smailmatrix`: 

```tex
\begin{smailmatrix}
. . . 
\begin{smailmatrix}
```

Người dùng nhớ cần phải khai báo thêm package `mathtools` ở phần preamble soạn thảo latex, thì mới có thể sử dụng được môi trường mới trên. 

Cũng giống như phần mở đầu của việc viết ma trận trong chế độ **display math** bằng môi trường `matrix`. Môi trường `smailmatrix` này cũng chỉ đưa ra một ma trận không có sẵn các dấu ngoặc bao quanh chúng, mà ta phải tự làm thủ công điều đó. 

Và cũng tương tự vậy, ta chỉ cần thêm chữ các **b** trước từ **smallmatrix**, để tạo nên một môi trường `bsmallmatrix`, giúp chúng ta viết ma trận vuông được bao quanh bởi dấu ngoặc vuông, mà không cần phải làm thủ công ở môi trường `smallmatrix`.

Quay trở lại vấn đề ở ví dụ . . . (... đánh số ví dụ) trên, ta sẽ sử dụng môi trường `bsmallmatrix` để viết ma trận vuông được bao quanh bởi dấu ngoặc vuông trong chế độ **inline math**:  

```tex
To produce a small matrix suitable for use in text, there is a `smallmatrix` environment \(\begin{bsmallmatrix}1 & 2 \\ 3 & 4\end{bsmallmatrix}\) that comes closer to fitting within a single text line than a normal matrix. This example was produced by . . .
```

Tương tự như vậy, ta cũng có thể viết ma trận vuông trên, được bao quanh bởi dấu ngoặc tròn trong chế độ **inline math** bằng môi trường `psmallmatrix`:

```tex
To produce a small matrix suitable for use in text, there is a `smallmatrix` environment $\begin{psmallmatrix}1 & 2 \\ 3 & 4\end{psmallmatrix}$ that comes closer to fitting within a single text line than a normal matrix. This example was produced by . . .
```

> [!NOTE]
> Ta chỉ nên viết ma trận ở chế độ **inline math** khi và chỉ khi ma trận đó là một ma trận dòng $1 \times n$, ma trận cột $2 \times 1$ và ma trận vuông cấp 1,2. 
> 
> Với các ma trận cấp 3 trở lên, hoặc phân tử bên trong các ma trận kể trên đó có các chỉ số viết rất phức tạp, chẳng như phân số, . . . (? còn nữa không), thì người dùng nên để ma trận đó ở dòng riêng biệt, hay cụ thể hơn là viết chúng vào trong chế độ toán học **display math**
  
---

#### Ý thứ . . . :  Kết hợp với các bài học khác trong latex

+ Ma trận $A$ cấp $1 \times n$ (kết hợp lệnh `\dots`) 

$$
\begin{bmatrix} 
a_{11} & a_{12} & \dots & a_{1n} 
\end{bmatrix}
$$

```tex
\[
	\begin{bmatrix} 
	a_{11} & a_{12} & \dots & a_{1n} 
	\end{bmatrix}
\]
```

+ Ma trận $A$ cấp $n \times 1$ (kết hợp với `\vdots`)

$$
\begin{bmatrix} 
	a_{11} \\ 
	a_{12} \\ 
	\vdots \\ 
	a_{1n} 
\end{bmatrix}
$$

+ Ma trận $A$ cấp $m \times n$ (kết hợp với các lệnh `cdots`, `\dots`, `\ddots`) 

. . .

+ Các phép tính ma trận (Kết hợp với toán tử $+, -, =$, hai ma trận với nhau)

. . . 

---

#### Ý thứ . . . :  Sưu tập một số ma trận khác

##### Ma trận bổ sung: 

Cho một hệ phương trình tuyến tính tổng quát . . . 

$$
. . . 
$$

Đưa về dạng ma trận ta được: 

$$
. . .
$$

. . . (trình bày ma trận hệ số (coefficient matrix), ma trận cột ẩn số, ma trận cột hệ số tự do)

. . . (chúng ta còn có thể biểu diễn dạng ma trận trên thành ma trận bổ sung (augmented matrix)) 

Để viết ma trận bổ sung, người dùng sẽ sử dụng gián tiếp thông qua môi trường `array`. 

Ví dụ . . . : Cho một hệ phương trình tuyến tính sau 

```latex
\begin{cases}
	x_1 + 2x_2 + 3x_3 = 4 \\
	2x_1 + 3x_2 + 4x_3 = 5 \\s
	3x_1 + 4x_2 + 5x_3 = 6
\end{cases}
```

$$
\begin{cases}
	x_1 + 2x_2 + 3x_3 = 4 \\
	2x_1 + 3x_2 + 4x_3 = 5 \\
	3x_1 + 4x_2 + 5x_3 = 6
\end{cases}
$$

Ta viết gọn lại bằng ma trận bổ sung như sau: 

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\left[
	\begin{array}{@{}ccc|c@{}}
	2 & 3 & 4 & 5 \\ 
	3 & 4 & 5 & 6 \\
	4 & 5 & 6 & 7 
	\end{array} 
\right]
\]
\end{document}
```

$$
\left[
\begin{array}{@{}ccc|c@{}}
1 & 2 & 3 & 4 \\ 
3 & 4 & 5 & 6 \\
4 & 5 & 6 & 7 
\end{array} 
\right] 
$$

Lệnh `@{}` được đặt hai bên . . . (? gì đó) trong dấu ngoặc nhọn, dùng để căn chỉnh hai dấu ngoặc vuông của ma trận bổ sung khi viết ở phần thảo LaTeX sao cho  .  .  . (? giúp chúng như thế nào)  

Nếu như người dùng không sử dụng lệnh `@{}`, thì ở trong trang tài liệu lúc này sẽ hiện thị một kết quả hoàn toàn khác:   

$$
\left[
\begin{array}{ccc|c}
1 & 2 & 3 & 4 \\ 
3 & 4 & 5 & 6 \\
4 & 5 & 6 & 7 
\end{array} 
\right] 
$$

---

##### Ý thứ . . . : Viết Pp khử Gauss và pp khử Gauss - Jordan (hệ quả từ bài học ma trận bổ sung trên)

(? . . . . Giới thiệu phương pháp khử Gauss - Jordan) 

Ví dụ . . . : Cho một hệ ba phương trình ba ẩn sau: 

```latex
\[
\begin{cases}
    x + 2y -z = 3 \\[0.5em]
    2x + 5y + z = 10 \\[0.5em] 
    3x + 6y + 2z = 15 
\end{cases}
\]
```

$$
\begin{cases}
    x + 2y -z = 3 \\[0.5em]
    2x + 5y + z = 10 \\[0.5em] 
    3x + 6y + 2z = 15 
\end{cases}
$$

Viết lại dưới dạng ma trận bổ sung ta được: 

```latex
\[
\left[
\begin{array}{ccc|c}
    1 & 2 & -1 & 3 \\
    2 & 5 & 1 & 10 \\
    3 & 6 & 2 & 15 
\end{array}
\right]
\]
```

$$
\left[
\begin{array}{ccc|c}
    1 & 2 & -1 & 3 \\
    2 & 5 & 1 & 10 \\
    3 & 6 & 2 & 15 
\end{array}
\right]
$$

Sử dụng phương pháp khử Gauss - Jordan để tìm nghiệm hệ trên: 

```latex
\[
\left[
\begin{array}{ccc|c}
    1 & 2 & -1 & 3 \\
    2 & 5 & 1 & 10 \\
    3 & 6 & 2 & 15 
\end{array}
\right] 
\xrightarrow{\substack{R_2 \to R_2 - 2R_1 \\[0.3em] R_3 \to R_3 - 3R_1}}
\left[
\begin{array}{ccc|c}
    1 & 2 & -1 & 3 \\
    0 & 1 & 3 & 4 \\
    0 & 0 & 5 & 6 
\end{array}
\right] 
\xrightarrow{R_3 \to \dfrac{1}{5}R_3} 
\left[
\begin{array}{ccc|c}
    1 & 2 & -1 & 3 \\
    0 & 1 & 3 & 4 \\
    0 & 0 & 1 & \dfrac{6}{5} 
\end{array}
\right] 
\]

\[
\xrightarrow{\substack{R_2 \to R_2 - 3R_3 \\[0.3em] R_1 \to R_1 + R_3}} 
\left[
\begin{array}{ccc|c}
    1 & 2 & 0 & \dfrac{21}{5} \\[0.3em]
    0 & 1 & 0 & \dfrac{2}{5} \\[0.3em]
    0 & 0 & 1 & \dfrac{6}{5} 
\end{array}
\right] 
\xrightarrow{R_1 \to R_1 - 2R_2} 
\left[
\begin{array}{ccc|c}
    1 & 0 & 0 & \dfrac{17}{5} \\[0.3em]
    0 & 1 & 0 & \dfrac{2}{5} \\[0.3em]
    0 & 0 & 1 & \dfrac{6}{5} 
\end{array}
\right] 
\]
```

$$
\left[
\begin{array}{ccc|c}
    1 & 2 & -1 & 3 \\
    2 & 5 & 1 & 10 \\
    3 & 6 & 2 & 15 
\end{array}
\right] 
\xrightarrow{\substack{R_2 \to R_2 - 2R_1 \\[0.3em] R_3 \to R_3 - 3R_1}}
\left[
\begin{array}{ccc|c}
    1 & 2 & -1 & 3 \\
    0 & 1 & 3 & 4 \\
    0 & 0 & 5 & 6 
\end{array}
\right] 
\xrightarrow{R_3 \to \dfrac{1}{5}R_3} 
\left[
\begin{array}{ccc|c}
    1 & 2 & -1 & 3 \\
    0 & 1 & 3 & 4 \\
    0 & 0 & 1 & \dfrac{6}{5} 
\end{array}
\right] 
$$

$$
\xrightarrow{\substack{R_2 \to R_2 - 3R_3 \\[0.3em] R_1 \to R_1 + R_3}} 
\left[
\begin{array}{ccc|c}
    1 & 2 & 0 & \dfrac{21}{5} \\[0.3em]
    0 & 1 & 0 & \dfrac{2}{5} \\[0.3em]
    0 & 0 & 1 & \dfrac{6}{5} 
\end{array}
\right] 
\xrightarrow{R_1 \to R_1 - 2R_2} 
\left[
\begin{array}{ccc|c}
    1 & 0 & 0 & \dfrac{17}{5} \\[0.3em]
    0 & 1 & 0 & \dfrac{2}{5} \\[0.3em]
    0 & 0 & 1 & \dfrac{6}{5} 
\end{array}
\right] 
$$

Cách viết thứ hai . . . bằng cách sử dụng môi trường `align`

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\begin{align*}
\left[\begin{array}{ccc|c}
1 & 2 & -1 & 3 \\
2 & 5 & 1 & 10 \\
3 & 6 & 2 & 15 
\end{array}\right]
&\xrightarrow{\substack{R_2 \to R_2 - 2R_1 \\[0.2em] R_3 \to R_3 - 3R_1}}
\left[\begin{array}{ccc|c}
1 & 2 & -1 & 3 \\
0 & 1 & 3 & 4 \\
0 & 0 & 5 & 6 
\end{array}\right] \\[1em] % xuống hàng mới 
& \xrightarrow{R_3 \to \dfrac{1}{5}R_3} % Vô hàng
\left[\begin{array}{ccc|c}
1 & 2 & -1 & 3 \\
0 & 1 & 3 & 4 \\
0 & 0 & 1 & \frac{6}{5} 
\end{array}\right] \\[1em]
& \xrightarrow{\substack{R_2 \to R_2 - 3R_3 \\[0.3em] R_1 \to R_1 + R_3}} 
\left[
\begin{array}{ccc|c}
    1 & 2 & 0 & \frac{21}{5} \\[0.3em]
    0 & 1 & 0 & \frac{2}{5} \\[0.3em]
    0 & 0 & 1 & \frac{6}{5} 
\end{array}
\right] \\[1em]
& \xrightarrow{R_1 \to R_1 - 2R_2} 
\left[
\begin{array}{ccc|c}
    1 & 0 & 0 & \frac{17}{5} \\[0.3em]
    0 & 1 & 0 & \frac{2}{5} \\[0.3em]
    0 & 0 & 1 & \frac{6}{5} 
\end{array}
\right] 
\end{align*}
\end{document}
```

$$
\begin{align*}
\left[\begin{array}{ccc|c}
1 & 2 & -1 & 3 \\
2 & 5 & 1 & 10 \\
3 & 6 & 2 & 15 
\end{array}\right]
&\xrightarrow{\substack{R_2 \to R_2 - 2R_1 \\[0.2em] R_3 \to R_3 - 3R_1}}
\left[\begin{array}{ccc|c}
1 & 2 & -1 & 3 \\
0 & 1 & 3 & 4 \\
0 & 0 & 5 & 6 
\end{array}\right] \\[1em] % xuống hàng mới 
& \xrightarrow{R_3 \to \dfrac{1}{5}R_3} % Vô hàng
\left[\begin{array}{ccc|c}
1 & 2 & -1 & 3 \\
0 & 1 & 3 & 4 \\
0 & 0 & 1 & \frac{6}{5} 
\end{array}\right] \\[1em]
& \xrightarrow{\substack{R_2 \to R_2 - 3R_3 \\[0.3em] R_1 \to R_1 + R_3}} 
\left[
\begin{array}{ccc|c}
    1 & 2 & 0 & \frac{21}{5} \\[0.3em]
    0 & 1 & 0 & \frac{2}{5} \\[0.3em]
    0 & 0 & 1 & \frac{6}{5} 
\end{array}
\right] \\[1em]
& \xrightarrow{R_1 \to R_1 - 2R_2} 
\left[
\begin{array}{ccc|c}
    1 & 0 & 0 & \frac{17}{5} \\[0.3em]
    0 & 1 & 0 & \frac{2}{5} \\[0.3em]
    0 & 0 & 1 & \frac{6}{5} 
\end{array}
\right] 
\end{align*}
$$

Vậy 

$$
(x, y, z) = \left(\frac{17}{5}, \frac{2}{5}, \frac{6}{5}\right)
$$


<div align="center">
	
<img src="./draft img/Gauss-Jordan.jpg" alt="Gauss-Jordan">

Hai nhà toán học người Đức là Carl Gauss (trái) và Wilhelm Jordan (phải) (không nền nhầm lẫn với hai nhà toán học cùng tên khác là Camille Jordan và Pascual Jordan) 

</div>

---

### Ý thứ . . . : Viết nháp ví dụ cho các bài học trên 

Ma trận vuông $2 \times 2$ từ phương trình đa thức một ẩn sau 

$$
x^2 - x - 1 = 0
$$

được bao quanh bởi dấu ngoặc vuông

$$
\begin{bmatrix}
	0 & 1 \\
	1 & 1
\end{bmatrix}
$$

được bao quanh bởi dấu ngoặc tròn 

$$
\begin{pmatrix}
	0 & 1 \\
	1 & 1
\end{pmatrix}
$$

Hệ quả từ cách viết ma trận tổng quát về ma trận $n \times n$ **[companion matrix](https://mathworld.wolfram.com/CompanionMatrix.html). 

Phép chuẩn Frobenius . . . (tham khảo trang 5,6 https://mathworld.wolfram.com/CharacteristicPolynomial.html)  

Sau đó thay một ma trận vuông $2 \times 2$ ở ví dụ đầu vào chuẩn Frobenius trên để làm ví dụ cho bài học sử dụng môi trường `Vmatrix`. 

Frobenius norm is submultiplicative . . . https://math.stackexchange.com/questions/3966447/showing-that-frobenius-norm-is-submultiplicative (nằm trong phần **Kết hợp với các bài học khác trong latex**). 


