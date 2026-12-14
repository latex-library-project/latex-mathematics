## Bài học:

### 1. Nguyên tắc hiển thị dấu ngoặc nhọn `\{ \}`

Trong cú pháp của LaTeX, dấu ngoặc nhọn `{}` được mặc định nhằm sử dụng để nhóm các tham số hoặc tập lệnh lại với nhau. 

. . . (? trình bày gì đó thêm chăng)

Nếu như người dùng viết trực tiếp chúng vào phần soạn thảo LaTeX, thì dấu ngoặc nhọn đó sẽ không được hiển thị trực tiếp khi người dùng biên dịch trang tài liệu, vì hệ thống sẽ không thể phân biệt được . . . (? vì sao thế nhỉ)   

Để dễ hình dung, người dùng hãy xem qua ví dụ sau đây với tích Descartes của hai tập hợp $A$ và $B$, kí hiệu là $A \times B$ là tập hợp của các cặp $(a,b)$ trong đó $a \in A$, $b \in B$ theo thứ tự $a$ trước, $b$ sau:

```latex
\documentclass{article}
\begin{document}
\[
A \times B = { (a,b)|a \in A, b \in B }
\]
\end{document}
```

Kết quả cho ra được sẽ là 

$$A \times B = { (a,b)|a \in A, b \in B }$$

Người dùng có thể thấy, dấu ngoặc nhọn sẽ không xuất hiện nhằm bao quát thành một tập hợp. (? viết lại đoạn "nhằm bao quát thành ...")

Do đó, để hiển thị được dấu ngoặc nhọn trong trang tài liệu, người dùng bắt buộc cần phải thêm dấu gạch chéo ngược `\`, mà người viết đã đề cập ở bài học [kí tự đặc biệt]() vào ngay trước chúng.

```latex
\documentclass{article}
\begin{document}
\[
A \times B = \{(a,b)|a \in A, b \in B\}
\]
\end{document}
```

Kết quả nhận được từ ví dụ trên lúc này sẽ là: 

$$
A \times B = \{(a,b) | a \in A, b \in B\}
$$

<div align="center">

<img src="./images/Rene Descartes.jpg" alt="Descartes">

Nhà toán học và triết gia người Pháp René Descartes

</div>

---

### 2. Quy tắc tự động thay đổi kích thước (Auto-resizing)

Nếu phương trình toán học có các biểu thức được chứa bên trong dấu ngoặc là [phân số]() ($\frac{a}{b}$), [tích phân]()($\int$), [số mũ]() ($a^x$) . . . vv. . . (? như thế nào đó so với dấu các dấu ngoặc), các dấu ngoặc thông thường sẽ bị quá nhỏ và mất cân đối như ở ví dụ về phương trình Friedmann thứ nhất . . .  : 

```latex
\documentclass{article}
\usepackage{amsmath} 
\begin{document}
% . . . 
\[ 
\text{H}^2 = (\frac{\dot{a}}{a})^2 = \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}
\] 
\end{document}
```

Kết quả lúc này cho ra được sẽ là: 

$$
\text{H}^2 = (\frac{\dot{a}}{a})^2 = \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}
$$

Người dùng có thể thấy, dấu ngoặc tròn `()` ở mỗi bên phân số $\dfrac{\dot{a}}{a}$ không được tự điều chỉnh kích thước sao cho phù hợp với kích thước của phân số đó. 

Để dấu ngoặc có thể tự động co giãn và bao quát trọn vẹn đều hai bên theo chiều cao của phần công thức bên trong, người dùng hãy thêm lệnh `\left` và `\right` vào ngay trước mỗi bên của dấu ngoặc tương ứng. Trong đó, lệnh `\left` phải được viết trước lệnh `\right`. 

Để người dùng dễ hình dung, người viết giả sử rằng người dùng muốn dấu ngoặc nhọn được tự động co giãn đều hai bên . Người dùng cần phải đặt lệnh `\left` vào trước dấu `{`, rồi sau đó mới đến lệnh `\right` vào trước dấu `}`, trong đó lệnh `\left` viết trước lệnh `\right` :  

```latex
\left{ . . . \right}
```

Hai lệnh `\left`, `\right` chỉ có thể được sử dụng ở bên trong lệnh và môi trường viết toán học. 

```latex
\[\left{ . . . \right}\]
```

Áp dụng các điều trên vào lại ví dụ . . ., ta được :

```tex
\documentclass{article}

\usepackage{amsmath} % 

\begin{document}

\[ 
	\mathrm{H}^2 
	= \left ( \frac{\dot{a}}{a} \right)^2 % . . .
	= \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}
\]

\end{document}
```

Kết quả cho ra được lúc này sẽ là: 

$$
\mathrm{H}^2 = \left( \frac{\dot{a}}{a} \right)^2 = \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}
$$

>[!WARNING]
>Nếu như người dùng đã viết lệnh `\left` mà thiếu lệnh `\right`, thì hệ thống LaTeX sẽ báo lỗi **Missing \right. inserted.** 

Giả sử, người dùng viết thiếu lệnh `\right` vào trước dấu `)`: 

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[ 
\text{H}^2 
= \left( \frac{\dot{a}}{a})^2 %  
= \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}
\]
\end{document}
```

(? . . . Ảnh báo lỗi)

>[!WARNING]
>Nếu như người dùng đã viết lệnh `\right` mà viết thiếu lệnh `\left`, thì hệ thống LaTeX sẽ báo lỗi **Extra \right** 

Giả sử người dùng viết thiếu lệnh `\left` vào trước dấu `)`: 

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[ 
\text{H}^2 
= ( \frac{\dot{a}}{a})^2 \right) %  
= \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}
\]
\end{document}
```

(? . . . Ảnh báo lỗi)

>[!WARNING]
>Nếu như người dùng cố ý hoán đổi vị trí xuất hiện trước sau của hai lệnh `\left` và `\right`, nghĩa là lệnh `\right` được viết trước lệnh `\left`, thì hệ thống sẽ báo hai lỗi là **Missing \right inserted** và **Extra \right** cùng lúc. 

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[ 
\text{H}^2 
= \right( \frac{\dot{a}}{a} \left)^2  % 
= \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}
\]
\end{document}
```

(? . . . Ảnh báo lỗi) 

Vì hệ thống lúc này đang hiểu lệnh `\right` ở dòng . . . đang thiếu lệnh `\left` nên sẽ báo lỗi ở chú ý . . .. Còn lệnh `\left` ở dòng . . .  đang thiếu lệnh `\right` nên hệ thống sẽ báo lỗi ở chú ý . . . .

Các chú ý trên cũng được áp dụng tương tự với tất cả các dấu ngoặc khác. 

Một cách khác để chỉnh các dấu ngoặc,  bằng các lệnh thủ công sau: 

```latex
\big \Big \bigg \Bigg
```
. . .  

```latex
\[
\text{H}^2 = \bigg( \frac{\dot{a}}{a} \bigg)^2 = \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}
\]
```

Kết quả lúc này nhận được cũng sẽ tương tự với việc người dùng sử dụng hai lệnh `\left` và `\right` lần lượt vào trước mỗi bên dấu ngoặc tròn `()` của phân số $\dfrac{\dot{a}}{a}$: 

$$
\text{H}^2 = \Big( \frac{\dot{a}}{a} \Big)^2 = \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}
$$

Nhược điểm của cách này nằm ở việc người dùng . . . .(? nhược điểm của cách này là gì ? vì sao ?). Tuy vậy, các lệnh `\big`, `\Big`, `\biggg`, `\Bigg` rất hữu ích trong việc người dùng sử dụng chúng để canh chỉnh dấu ngoặc trong khi viết . . . (? viết gì) vào trong kí hiệu [đạo hàm](), . . . có thể thay thế rất tốt hai lệnh `\left` và `\right`.  

<div align="center">

<img src="./images/Friedmann.jpg" alt="Friedmann" width="60%">

Nhà vũ trụ học và nhà toán học người Nga Alexander Friedmann

</div>

---

### 3. Cú pháp dấu ngoặc một bên 

#### Ý thứ nhất: Lệnh `\left`, `\right`: 

Trong nhiều trường hợp viết toán học như biểu diễn hệ phương trình, điều kiện xét hàm số,  $\dots vv \dots$ , người dùng sẽ cần viết một dấu ngoặc lớn mở ở bên trái nhưng lại không có ở bên phải.

Hoặc ngược lại là người dùng sẽ cần một dấu ngoặc lớn mở ở bên phải nhưng lại không có ở bên trái như khi gom nhiều điều kiện giả thiết độc lập trong chứng minh hình học/đại số để suy ra một kết luận chung, hoặc khi định nghĩa hàm số phân nhánh theo chiều ngược $\dots vv \dots$

Để xử lý cấu trúc này, người dùng vẫn sẽ dùng cặp lệnh `\left` và `\right`, nhưng ở phía không cần hiển thị dấu ngoặc nhọn, người dùng hãy thay ký hiệu dấu ngoặc bằng một dấu chấm `.` 

Trường hợp 1 với việc hiển thị dấu ngoặc lớn mở ở bên trái nhưng không có ở bên phải ta có:

```latex
\left \{
. . . 
\right.
```

Trường hợp 2 với việc hiển thị dấu ngoặc lớn mở ở bên phải nhưng không có ở bên trái ta có:

```latex
\left.
. . .
\right \}
```

Và bên trong lệnh của cả hai trường hợp đó, người dùng cần thêm môi trường `matrix` sau

```latex
\begin{matrix} 
. . . 
\end{matrix}
```

Ví dụ . . . với hệ hệ phương trình Lotka-Volterra: 

```tex
\documentclass{article}
\usepackage{amsmath} % Để viết phân số
\begin{document}
\[
    \left\{
        \begin{matrix}
            \dfrac{dx}{dy} = \alpha x - \beta xy \\
            \dfrac{dx}{dy} = \delta xy - \gamma y
        \end{matrix}
    \right.
\]
\end{document}
```

Kết quả hiển thị: 

$$
    \left\{
        \begin{matrix}
            \dfrac{dx}{dy} = \alpha x - \beta xy \\
            \dfrac{dx}{dy} = \delta xy - \gamma y
        \end{matrix}
    \right.
$$

. . . (? tăng khoảng cách giữa hai ptr của hệ trên với 1em)

```tex
    \begin{matrix}
        \dfrac{dx}{dy} = \alpha x - \beta xy \\[1em]
        \dfrac{dx}{dy} = \delta xy - \gamma y
    \end{matrix}
```

Đầy đủ lại đoạn mã: 

```tex
\documentclass{article}
\usepackage{amsmath} % Để viết phân số
\begin{document}
\[
    \left\{
        \begin{matrix}
            \dfrac{dx}{dy} = \alpha x - \beta xy \\[1em]
            \dfrac{dx}{dy} = \delta xy - \gamma y
        \end{matrix}
    \right.
\]
\end{document}
```

Kết quả hiện thị lúc này: 

$$
    \left\{
        \begin{matrix}
            \dfrac{dx}{dy} = \alpha x - \beta xy \\[1em]
            \dfrac{dx}{dy} = \delta xy - \gamma y
        \end{matrix}
    \right.
$$


<div align="center">

<img src="/images/Lotka-Volterra.jpg" alt="Lotka-Volterra" width="70%">

Nhà toán học người . . .  Alfred J. Lotka vầ nhà toán học người . . .  Vito Volterra 

</div>

---

#### Ý thứ hai: Khắc phục lệnh `\left` và `\right` khi viết cho dãy số Fibonacci 

##### Ý thứ hai chấm một: Môi trường `array`

Tuy vậy, khi sử dụng cách viết dấu ngoặc một bên trên với dãy số Fibonacci được xác định bởi hệ thức truy hồi tuyến tính: 

```latex
\documentclass{article}
\begin{document}
\[
\left\{
    \begin{matrix}
		u_1 = 1 \\ 
		u_2 = 1 \\ 
		u_{n} = u_{n-1} + u_{n-2}, \ \forall n \geq 3  
    \end{matrix}
\right.
\]
\end{document}
```

Kết quả hiển thị bên trong trang latex: 

$$
\left\{
    \begin{matrix}
		u_1 = 1 \\ 
		u_2 = 1 \\ 
		u_{n} = u_{n-1} + u_{n-2}, \ \forall n \geq 3  
    \end{matrix}
\right.
$$

Ta thấy, kết quả cho ra được đã xuất hiện một dấu ngoặc nhọn lớn duy nhất che phủ ở bên trái của hệ phương trình trên. Tuy vậy, chúng được căn chỉnh . . . (? nêu vấn đề và giải thích vì sao)

Để khắc phục được điều này, người dùng có thể liên hệ đến môi trường `array` ở bài học [chèn bảng]().

```tex
\documentclass{article}
\begin{document}
\[
\left\{
  \begin{array}{l}
		u_1 = 1 \\ 
		u_2 = 1 \\ 
		u_{n} = u_{n-1} + u_{n-2}, \ \forall n \geq 2  
  \end{array}
\right.
\]
\end{document}
```

$$
\left\{
  \begin{array}{l}
		u_1 = 1 \\ 
		u_2 = 1 \\ 
		u_{n} = u_{n-1} + u_{n-2}, \ \forall n \geq 2  
  \end{array}
\right.
$$

tuy vậy sẽ có một khoảng trống do . . . (? do gì gây ra, vì sao)

```tex
\documentclass{article}
\begin{document}
\[
\left\{
\begin{array}{@{}l}
		u_1 = 1 \\ 
		u_2 = 1 \\ 
		u_{n} = u_{n-1} + u_{n-2}, \ \forall n \geq 2  
  \end{array}
\right.
\]
\end{document}
```

$$
\left\{
\begin{array}{@{}l}
		u_1 = 1 \\ 
		u_2 = 1 \\ 
		u_{n} = u_{n-1} + u_{n-2}, \ \forall n \geq 2  
  \end{array}
\right.
$$

---

##### Ý thứ hai chấm hai: Môi trường `cases` khắc phục cho môi trường `array`

Tuy vậy hai cách trên khá rườm rà và không cần thiết. Vì vậy, hãy sử dụng môi trường mới là `cases` để viết dấu ngoặc một bên trái với công thức truy hồi tuyến tính dãy Fibonacci một cách nhanh chóng:

```latex
\begin{cases}
. . .
\end{cases}
```

Trước đó, người dùng nhớ hãy khai báo package `amsmath`, thì mới sử dụng được môi trường `cases`.  

Viết lại ví dụ . . . trên bằng môi trường `cases`: 

```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
\begin{cases} % không cần phải thêm môi trường matrix 
	u_1 = 1 \\ 
	u_2 = 1 \\ 
	u_{n+1} = u_n + u_{n-1}, \forall n \geq 2  
\end{cases}
\]
\end{document}
```

Kết quả hiển thị vẫn sẽ tương tự với kết quả ta có được ở trên (? viết lỗi nhóe). 

$$
\begin{cases} 
	u_1 = 1 \\ 
	u_2 = 1 \\ 
	u_{n+1} = u_n + u_{n-1}, \forall n \geq 2  
\end{cases}
$$

<div align="center">

<img src="/images/Fibonacci.jpg" alt="Fibonacci" width="70%">

Nhà toán học người Ý Fibonacci

</div>

---

#### Ý thứ ba: Khắc phục môi trường `cases` bằng môi trường `dcases`

Khi dụng môi trường `cases` để viết giả thuyết Riemann sau:

```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
	\begin{cases} 
	\zeta(s) 
	= 
	\sum_{n=1}^{\infty} \frac{1}{n^s} & \text{khi } \text{Re}(s) > 1 \\[1.5em]
	2^s \pi^{s-1} \sin\left(\frac{\pi s}{2}\right) \Gamma(1-s) \zeta(1-s) & \text{khi } \text{Re}(s) < 1
	\end{cases}
\]
\end{document}
```

$$
\zeta(s) 
= 
\begin{cases}
\sum_{n=1}^{\infty} \frac{1}{n^s} & \text{khi } \text{Re}(s) > 1 \\[1.5em]
2^s \pi^{s-1} \sin\left(\frac{\pi s}{2}\right) \Gamma(1-s) \zeta(1-s) & \text{khi } \text{Re}(s) < 1
\end{cases}
$$

Ta thấy phân số và kí hiệu tổng phải sử dụng thêm lệnh `displaystyle` ở lệnh `sum` và lệnh `frac` lúc này phải để là `dfrac` nhằm canh chiều cao lại (? viết lại đoạn này): 

$$
\zeta(s) 
= 
\begin{cases}
\displaystyle\sum_{n=1}^{\infty} \frac{1}{n^s} & \text{khi } \text{Re}(s) > 1 \\[1.5em]
2^s \pi^{s-1} \sin\left(\dfrac{\pi s}{2}\right) \Gamma(1-s) \zeta(1-s) & \text{khi } \text{Re}(s) < 1
\end{cases}
$$

Để khắc phục được điều này, ta sẽ sử dụng môi trường `dcases` như bản nâng cấp của môi trường `cases`. 

Để sử dụng được môi trường này, trước tiên người dùng nhớ cần phải khai báo package `mathtools`, sau đó chỉ cần viết lại phần toán học đó vào môi trường `dcases`: 

```tex
\documentclass{article}
\usepackage{mathtools}
\begin{document}
\[
\zeta(s) 
= 
\begin{dcases}
    \sum_{n=1}^{\infty} \frac{1}{n^s} & \text{khi } \text{Re}(s) > 1 \\
    2^s \pi^{s-1} \sin\left(\frac{\pi s}{2}\right) \Gamma(1-s) \zeta(1-s) & \text{khi } \text{Re}(s) < 1
\end{dcases}
\]
\end{document}
```

$$
\zeta(s) 
= 
\begin{dcases}
    \sum_{n=1}^{\infty} \frac{1}{n^s} & \text{khi } \text{Re}(s) > 1 \\
    2^s \pi^{s-1} \sin\left(\frac{\pi s}{2}\right) \Gamma(1-s) \zeta(1-s) & \text{khi } \text{Re}(s) < 1
\end{dcases}
$$

<div align="center">

<img src="/images/Riemann.jpg" alt="Riemann" width="70%">

Nhà toán học người Đức Riemann

</div>

### Ý thứ tư: Viết ví dụ về dấu ngoặc lớn hiển thị chỉ ở bên phải:

Quay trở lại với 

. . . (viết tiếp ví dụ với dấu ngoặc lớn hiển thị ở bên phải mà ko có ở bên trái) 

Tham khảo: https://gemini.google.com/app/4475fd095760fba9?hl=vi   

### Ý thứ năm: Sử dụng lệnh `\big` để căn chỉnh dấu ngoặc

. . . 

```latex
\big( \Big( \bigg( \Bigg( 
```

$\big( \Big( \bigg( \Bigg($ 

```latex
\big) \Big) \bigg) \Bigg) 
```

$\big) \Big) \bigg) \Bigg)$

. . .  (? đang viết dang dở ở phần lecture notes)

Khi viết tập hợp các số hữu tỉ $\mathbb{Q}$ được biểu diễn bằng cách chỉ rõ tính chất đặc trưng của mỗi phần tử:  

```latex
\documentclass{article}
\usepackage{amssymb}
\begin{document}
\[\mathbb{Q} = \left\{\frac{a}{b}|a, b \in \mathbb{Z}, b \ne 0 \right\}\]
\end{document}
```

$$\mathbb{Q} = \left\{\frac{a}{b}|a, b \in \mathbb{Z}, b \ne 0 \right\}$$

Người dùng có thể thấy rằng, tuy hai bên dấu ngoặc nhọn đã được . . . (? điều gì tự động căn chỉnh) tự động căn chỉnh bởi hai lệnh lần lượt là `\left` và `\right`, nhưng [kí hiệu]() `|` không được tự động co giãn sao cho phù hợp với kích thước chiều cao của phân số $\dfrac{a}{b}$.  

Để khắc phục được điều này, người dùng chỉ cần thêm lệnh 

```latex
\middle
```

vào trước dấu `|` đó. 

```latex
\documentclass{article}
\usepackage{amssymb}
\begin{document}
\[\mathbb{Q} = \left\{\frac{a}{b} \middle|a, b \in \mathbb{Z}, b \ne 0 \right\}\]
\end{document}
```

$$\mathbb{Q} = \left\{\frac{a}{b} \middle|a, b \in \mathbb{Z}, b \ne 0 \right\}$$

Lệnh `\middle` này chỉ được sử dụng trong việc giúp các kí hiệu nhằm mục đích phân cách . . . (?) có thể được tự động co giãn chiêu cao sao cho phù hợp, vừa vặn kích thước với cặp dấu ngoặc bao quanh các phân số (như ở ví dụ trên), tích phân, tổng chuỗi, ma trận, căn thức, ..vv.. 

>[!WARNING]
>Lệnh `\middle` không thể được hoạt động một cách độc lập.  Để sử dụng được lệnh này, chúng cần được đặt vào trong hai lệnh là `\left` và `\right`. Nếu không, thì hệ thống sẽ báo lỗi **Extra \middle.**  

Giả sử, nếu ta bỏ hai lệnh `\left` và `\right` ở hai bên dấu ngoặc nhọn: 
 
```latex
\documentclass{article}
\usepackage{amssymb}
\begin{document}
\[\mathbb{Q} = \{\frac{a}{b} \middle|a, b \in \mathbb{Z}, b \ne 0\]
\end{document}
```

(? Ảnh báo lỗi)

>[!WARNING]
> Ngay sau lệnh `\middle` là phải có các kí hiệu có khả năng co giãn với chiều cao tương ứng . . .(? với gì đó). Nếu không, hệ thống sẽ báo lỗi **Missing delimiter (. inserted).**

Nếu người dùng thay kí hiệu `|` bằng kí hiệu nằm ngang như $\rightarrow$ (? chắc phải làm một ví dụ mới)

```latex
\documentclass{article}
\usepackage{amssymb}
\begin{document}
\[\mathbb{Q} = \left\{\frac{a}{b} \middle \rightarrow a, b \in \mathbb{Z}, b \ne 0 \right\}\]
\end{document}
```

$$
\mathbb{Q} = \left\{\frac{a}{b} \middle \rightarrow a, b \in \mathbb{Z}, b \ne 0 \right\} 
$$

Việc người viết thay kí hiệu `|` bằng $\rightarrow$ ở ví dụ này không thật sự có ý nghĩa về mặt toán học, tuy vậy điều người viết muốn trình bày là ở chú ý . . . (? viết như c), người dùng có thể thấy các kí hiệu nằm ngang như $\rightarrow$ sẽ bị hệ thống lỗi. (? trình bày lại) 

--- 

## Tài liệu tham khảo: 

. . .

---

## Footnote:

. . .