![AddUser](assets/AddUser.png)  

## 功能  
1. Admin 可以新增使用者。  
2. 預設密碼為: titaner。  
3. 新建成功後跳出 alert，讓 Admin 確認結果。  

## 說明  
1. 每個欄位都是必填，並且有指定格式，若不符合則跳出警告訊息。  
```js
const accountReg = /^\w{5,12}$/
const emailReg = /^[-\w.]+@([-\w]+\.)+[-\w]{2,4}$/
const nameReg = /.{1,30}/
```

## 手動測試通過項目  
- [x] 任一欄位空值，送出按鈕 disable。  
- [x] 任一欄位不符合格式，跳出錯誤訊息。  
- [x] submit 處理完成前，送出按鈕 disable。  

