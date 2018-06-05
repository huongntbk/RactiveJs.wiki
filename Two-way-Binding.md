Html form là một phần rất quan trọng trong các ứng dụng web. Thông thường binding dữ liệu sẽ trực tiếp từ model ->view. Tuy nhiên RactiveJs cung cấp 2 cách binding các phần tử trong form:
Model->View
View->Model
ex:
<label>
  Enter your name:
  <input value='{{name}}'>
</label>

<p>Hello, {{name}}!</p>
- Nếu muốn update chỉ xảy ra với sự kiện change and blur thì có thể pass lazy: true đến tùy chọn khởi tạo ban đầu
- Nếu muốn disable two-way binding thì có thể set twoway: false
