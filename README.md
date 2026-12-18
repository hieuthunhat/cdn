# cdn

Ảnh tĩnh dùng làm CDN, phục vụ qua [jsDelivr](https://www.jsdelivr.com/) từ repo public này.

## URL

```
https://cdn.jsdelivr.net/gh/hieuthunhat/cdn@<ref>/images/<đường-dẫn>
```

- `@<commit-sha>`: URL bất biến, cache vĩnh viễn. Dùng cái này cho production.
- `@main`: luôn trỏ bản mới nhất, nhưng jsDelivr cache tới ~12 giờ. Muốn làm mới ngay thì gọi
  `https://purge.jsdelivr.net/gh/hieuthunhat/cdn@main/images/<đường-dẫn>`.

Dự phòng khi jsDelivr lỗi: `https://raw.githubusercontent.com/hieuthunhat/cdn/main/images/<đường-dẫn>` (không phải CDN, có rate limit).

## Thêm ảnh

```bash
bin/add <file>... [--to <thư-mục-con>]
```

Script chép file vào `images/<thư-mục-con>/`, commit, push rồi in ra URL (bản pin theo commit và bản `@main`).

Ví dụ:

```bash
bin/add ~/Desktop/logo.png --to brand
# https://cdn.jsdelivr.net/gh/hieuthunhat/cdn@<sha>/images/brand/logo.png
```

## Quy ước

- Tên file: chữ thường, gạch ngang, không dấu, không khoảng trắng (`banner-tet-2027.webp`). Script tự chuẩn hoá tên.
- Ưu tiên `webp`/`avif`, nén trước khi đưa lên. Mỗi file nên dưới 20 MB (giới hạn của jsDelivr).
- Không xoá hay ghi đè ảnh đang được dùng: URL pin theo commit vẫn sống, nhưng URL `@main` sẽ gãy. Muốn thay ảnh thì đặt tên mới.
- Repo là **public**: không đưa ảnh riêng tư hay có thông tin nhạy cảm.
