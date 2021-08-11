# PayME OpenEWallet SDK – Server Document

## **I. Giới thiệu**

PayME OpenEWallet SDK là một nền tảng cung cấp Ví và các chức năng liên quan cho các đối tác của PayME tích hợp vào ứng dụng của đối tác.

**Thuật ngữ**

**PayME Transaction - Mã giao dịch PAYME**

PayME Transaction (viết tắt transaction) là một mã giao dịch Ví PayME tạo ra để định danh cho một giao dịch. Mã giao dịch này là duy nhất trên toàn hệ thống Ví PayME

**Partner Transaction - Mã giao dịch đối tác**

Partner Transaction (viết tắt partnerTransaction) là mã giao dịch đối tác gửi qua PayME để tiến hành thanh toán, mã giao dịch này cần là duy nhất trên mỗi merchantId và cũng là đối ứng 1 – 1 với transaction

## **II. Các tính năng chính**

**1. Thanh toán và IPN về cho đối tác**

**• Mô tả luồng xử lý**

![](https://github.com/PayME-Tech/Guide/blob/main/FlowServer.png?raw=true)

- Step 1 : Đối tác tiến hành giao dịch thông qua cổng thanh toán PayME, hoặc tạo QR thanh toán theo cấu trúc payME cung cấp
- Step 2 : Người dùng mở app đối tác đã tích hợp PayME SDK để quét QR của Cổng thanh toán PayME hoặc tự tạo ở bước 1
- Step 3: Người dùng chọn phương thức thanh toán do SDK cung cấp và tiến hành thanh toán
- Step 4 : Sau khi giao dịch thanh toán kết thúc, hệ thống Ví PayME sẽ thực hiện gọi IPN về **IPN URL** đã config trước của đối tác ở mục Thông tin kết nối

**• Chi tiết**

**METHOD:**
 **POST**

**URL:**
 **IPN URL** đã config trước của đối tác ở mục Thông tin kết nối trên trang quản lý merchant.

**IPN Payload: (Ví dụ)**

```json
{
  "type": "PAYMENT",
  "data": {
    "accountId": 5046656722,
    "appId": 4,
    "transaction": "9161204797",
    "orderId": "123456", // ID của đơn hàng
    "storeId": 4,
    "amount": 20000, // Số tiền thanh toán
    "state": "SUCCEEDED", // enum ['SUCCEEDED', 'FAILED'] Trạng thái của giao dịch
  },
  "checksum": "fb8a77fc6fb41cd3caff8feb9236fdce"
}
```

**Trong đó:**

| **Key**  | **Type**    | **Required** | **Mô Tả**                                     | **Ghi chú**                            |
| -------- | ----------- | ------------ | --------------------------------------------- | -------------------------------------- |
| type     | String      | YES          | Loại giao dịch                                | ‘PAYMENT' đối với giao dịch thanh toán |
| data     | Json Object | YES          | Dữ liệu về thông tin thanh toán               | Xem cấu trúc ở bên dưới                |
| checksum | String      | YES          | Chuỗi MD5 bảo toàn tính toàn vẹn của dữ liệu | Cách kiểm tra chuỗi MD5 ở bên dưới    |

**Cấu trúc trường** **data** **(dữ liệu về thông tin thanh toán):**

| **Key**     | **Type** | **Required** | **Mô Tả**                                                    | **Ghi chú**                                             |
| ----------- | -------- | ------------ | ------------------------------------------------------------ | ------------------------------------------------------- |
| accountId   | BigInt   | YES          | ID của account PayME                                         |                                                         |
| appId       | BigInt   | YES          | ID application của đối tác trong hệ thống PayME              |                                                         |
| transaction | String   | YES          | Mã định danh giao dịch (duy nhất với mỗi loại giao dịch) được sinh ra từ hệ thống của PayME |                                                         |
| orderId     | String   | YES          | OrderID khởi tạo giao dịch                                   | có trong lúc tạo QR                                     |
| storeId     | Int      | YES          | StoreID tạo đơn hàng                                         | Có trong lúc tạo QR                                     |
| amount      | Int      | YES          | Số tiền thực thu của giao dịch                               | Có thể cao hơn số input trong TH thu thêm phí giao dịch |
| state       | String   | YES          | Trạng thái của giao dịch                                     | enum ['SUCCEEDED', 'FAILED']                 |

**Cách kiểm tra tính toàn vẹn của dữ liệu:**
 Chuỗi checksum được tạo ra bằng cách thực hiện **băm MD5** dữ liệu (xem ví dụ phía dưới) cùng với secretKey được config từ đối tác.

*Ví dụ:*

```javascript
checksum = MD5("{\"type\":\"PAYMENT\",\"data\":{\"accountId\":5046656722,\"appId\":1,\"transaction\":\"9161204797\",\"orderId\":1,\"storeId\":1,\"amount\":10000,\"state\":\"SUCCEEDED\"}}" + secretKey)
```
Tham khảo đối chiếu thêm tại : https://www.md5hashgenerator.com/
**• Phản hồi từ phía đối tác**

Đối tác thực hiện phản hồi lại **HTTP request** trên với mã **HTTP 200** và dữ liệu theo định dạng JSON theo cấu trúc sau:

| **Key** | **Type** | **Required** | **Mô Tả**                                                 | **Ghi chú**                                                  |
| ------- | -------- | ------------ | --------------------------------------------------------- | ------------------------------------------------------------ |
| code    | Int      | YES          | giá trị là 1000 nếu đối tác ghi nhận giao dịch thành công | Nếu giá trị khác 1000 (Hoặc phản hồi mã **HTTP** khác 200), hệ thống PayME sẽ thực hiện lại **HTTP request** trên tối đa **5** lần nữa đến khi nhận được giá trị là 1000 (mỗi lần thử lại cách nhau **5** giây) |

Ví dụ:

```json
{
 "code": 1000
}
```



- Trong trường hợp đối tác phản hồi không thành công, PayME sẽ tiến hành gọi lại giao dịch sau 5 giây, tối đa 5 lần.
- Nếu sau 5 lần gọi lại vẫn không có phản hồi từ đối tác, payME sẽ ngưng IPN giao dịch, đối tác sẽ gọi lại API tra cứu kết quả giao dịch của Cổng Thanh Toán để lấy kết quả nều cần thiết