[原始資料連結](https://www.notion.so/achq/2022-12-AC-x-0f2b2e8ec8fa4e38b9e73964ed52b29e)  

- 有登入功能 (輸入帳號密碼登入)
    - 使用者直接從資料庫初始化(密碼預設 titaner)
    - 使用者要有修改密碼功能
    - 登入密碼錯誤 5 次上鎖
    - 一般使用者有按鈕可以打卡
- 出缺勤僅計算工作日(根據台灣行事曆)
- 上下班打卡機制 (考勤管理)
    - 早上上班打卡一次，晚上下班打卡一次，未滿 8 小時為缺勤
    - ~~多次打卡以當天最後一次打卡為準~~
        - `2022.12.15 原始 User story 描述更新`
        1. 第一次打卡是當成上班時間。
        2. 當天第二次打卡當成下班時間，若多次打卡，最後一次打卡當成下班時間。
        3. 當天若只打卡一次，一樣視作出勤異常。
    - 換日時間為上午五點 (GMT+8)
    - ~~GPS 驗證打卡 (只能在公司使用) - 如果 GPS 驗證，登入跟 QR code 都必須要在指定的公司地點附近 400 公尺內~~
        - `2022.12.29 原始 User story 描述更新`
            
            GPS 打卡功能: 在辦公室 400m 內就可以打卡 (在網頁/手機按一個按鈕即可)
            
    - ~~QR code 也可以打卡 - 意思是 QR code 會隨著**每個人、每天**變化，可以掃碼直接打卡~~
        - `2022.12.29 原始 User story 描述更新`
            
            QRcode 打卡：沒有定位需求，但 QRcode 須每天變化。並確保是在辦公室/某些地點才能取得 QRcode 碼打卡即可 (例如我進辦公室時用手機掃一個公司螢幕上的 QR 碼)
            
- (加分項) admin 要有後台可以看 (admin 帳號固定 admin / tiadmin)
    - HR 要是 admin 有不同功能，列出缺勤使用者的帳號
    - admin 可以清除缺勤狀態，改為出勤
    - 有通知功能給 admin 有人帳號上鎖
    - 有通知功能給 admin 今天未打卡的人有誰 (optional)

### **UI and UX Requirements**

- Design the UX by yourself. Please take it as a product you would actually use.
    - **Provide a usable UI (with sensible UX design). We will not judge on how pretty the UI is, as long as the overall product is functional.**
- You may use a HTML and/or CSS framework to assist you with the design.

### **Technical Requirements**

- You must use `NodeJS` ,`Vue 3` ,`MySQL` to develop your application.
    - Vue 3 composition API **must** be used
- Edge cases should be considered in your code
    - For example, what if the user attempts to check-in multiple times a day?
- Project must be hosted on GitHub / GitLab, and publicly accessible
- You are required to use Git
    - Write meaningful commit messages
    - Split into meaningful tasks on your own, and we will also check the commit logs

```markdown
2022.12.12 Kickoff 提問補充

1. Q: 有看到指定前端框架，是否須以「前後分離」進行開發？
	 Ans: Yes 

2. Q: 專案是否需要部署？是否有限制部署工具？
	 Ans: Yes, 需要部署。無限制平台工具，AWS, GCP, Fly.io 都可以。
```

### **Bonus Requirements (Not required, but will add points)**

- Unit test
- Integration test
- Optional - Continuous Integration