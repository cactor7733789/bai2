# Phần 1 – Phát hiện lỗi (Admin, Middleware, CORS)

## Lỗi 1: `require_admin` sai điều kiện

```python
if current_user["role"] == "admin" or current_user["is_active"]:
    return current_user
```

Dùng `or` nên user thường mà còn active cũng lọt. Chỉ cần `is_active == True` là pass, không cần role admin.

**Chứng minh – TC1:**  
`DELETE /admin/courses/1` + `Authorization: Bearer user-token`  
- Mong đợi: 403  
- Thực tế: 200 (student01 xóa được khóa học)

---

## Lỗi 2: Middleware bắt buộc Authorization mọi request

```python
if "authorization" not in request.headers:
    return JSONResponse(status_code=401, ...)
```

Chạy trước route. Request nào thiếu header là 401 luôn, kể cả public endpoint.

**Chứng minh – TC2:**  
`GET /health` (không gửi token)  
- Mong đợi: 200 `{"status":"UP"}`  
- Thực tế: 401 Authorization header is required

---

## Lỗi 3: Middleware chặn OPTIONS (CORS preflight)

Preflight từ browser gửi `OPTIONS`, thường **không** có `Authorization`. Middleware ở trên trả 401 trước khi CORS middleware xử lý xong / trước khi request tới route → frontend báo CORS lỗi.

**Chứng minh – TC3:**  
`OPTIONS /courses`  
Header: `Origin: http://localhost:5173`, `Access-Control-Request-Method: GET`  
- Mong đợi: không đòi JWT, có CORS header phù hợp  
- Thực tế: middleware 401

Cách xử lý khi sửa: bỏ qua check auth khi `request.method == "OPTIONS"`, và whitelist path public như `/health`.

---

## Lỗi 4: CORS mở hết origin

```python
allow_origins=["*"],
allow_credentials=True,
```

Đề chỉ cho 2 FE: `http://localhost:3000` và `http://localhost:5173`. Dùng `*` là ai cũng gọi được API từ browser (và còn lệch best practice khi bật credentials).

**Chứng minh – TC4:**  
Request có `Origin: https://unknown-website.com`  
- Mong đợi: **không** có `Access-Control-Allow-Origin` cho origin đó  
- Thực tế code cũ: CORS cho `*` → origin lạ vẫn được chấp nhận theo cấu hình

---

## Ghi thêm (liên quan khi sửa)

- `locked-token`: user inactive — `get_current_user` hiện chỉ check token có trong dict, chưa chặn `is_active=False`. API bảo vệ cần 401/403 cho case này.
- Header `X-System-Name` gắn ở middleware — khi sửa vẫn giữ, nhưng phải để request hợp lệ đi tiếp (`call_next`) chứ không return 401 lung tung.

## Tóm lại 4 lỗi chính theo đề

1. `require_admin`: `or is_active` → user thường xóa course được.  
2. Middleware đòi Authorization global → `/health` 401.  
3. OPTIONS bị chặn vì thiếu auth header.  
4. `allow_origins=["*"]` thay vì chỉ 2 localhost FE.
