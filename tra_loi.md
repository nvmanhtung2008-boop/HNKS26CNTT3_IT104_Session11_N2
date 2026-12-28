## 1. Chiều cao phần đầu trang (`.site-header`)

- Ở 390 px: 168 px
- Ở 768 px: 113.6 px
- Ở 1024 px: 72 px
- Ở 1280 px: 72 px

## 2. Bề rộng nhỏ nhất để ba khối nằm gọn một hàng

- Bề rộng nhỏ nhất đo được: <số px đo được> px.
- Lý do khác 768 px: Mốc `@media (min-width: 768px)` chỉ đổi `.site-header` sang `flex-direction: row` kèm `flex-wrap: wrap`, chứ không ép cứng cả ba khối lên một hàng. Ở đúng 768 px, tổng bề rộng tự nhiên của ba khối cộng với `gap` và `padding` hai bên của `.site-header` vẫn lớn hơn 768 px nên Flexbox tự động đẩy khối thứ ba xuống dòng. Cả ba khối chỉ nằm gọn trên một hàng khi bề rộng khung nhìn đạt ít nhất bằng tổng kích thước đó.