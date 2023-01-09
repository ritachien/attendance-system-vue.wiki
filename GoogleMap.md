![google map](assets/GoogleMap.png)

## 功能  
1. 以使用者目前定位位置為中心，顯示目前位置地圖(預設在台北市府轉運站)。  
2. 用藍圈表示定位周遭 400 公尺範圍，如果代表可打卡地點的紅色地標出現，則表示進入可打卡範圍。  
3. 當使用者在 [ClockRecord](https://github.com/ritachien/attendance-system-vue/wiki/ClockRecord) 點選重新定位後，地圖會依新的定位位置重新渲染。  

## 強制重新渲染處理  
由於使用的地圖產生套件並沒有 deep watch，所以即使傳入的經緯度數值改變也不會重新渲染。這邊依照官方建議在父層處理元件時綁定 `key` 值，利用 `key` 值的變動，強制地圖重新渲染。  

## 手動測試通過項目  
- [x] 正確讀取 Google Map API key，並畫出地圖。  
- [x] 在 ClockRecord 元件按定位按鈕後，地圖會及時更新。  
