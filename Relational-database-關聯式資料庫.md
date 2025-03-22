## 正規化
![image](https://github.com/user-attachments/assets/053c2087-a83f-414d-963c-98540c200bef)

### 正規化步驟
先把資料儲存在資料表內（未正規化的資料表）
![image](https://github.com/user-attachments/assets/c77ab9b8-dbfb-4ddd-a352-998328a0675f)

未符合第一正規化造成的問題
單一個欄位內有超過1個以上的值。
欄位長度無法確定（可能很多，也可能很少），必須預留空間，造成儲存空間的浪費。
![image](https://github.com/user-attachments/assets/ae145427-aed8-4575-b4b0-fb418705d033)


### 第一正規化（1NF）
定義
1. 要排除重複群的出現，要求每一列資料的欄位值都只能是單一值（基元值）。
2. 沒有任何兩筆以上的資料完全重複。
3. 資料表中需有主鍵（唯一值），其他所有欄位都相依於主鍵。
4. 同一張資料表內，不建議用多個欄位表達同一個事情（如下圖）。

![image](https://github.com/user-attachments/assets/d68d7a12-d110-493a-b951-da40008f53e6)

作法
1. 確認是否有重複表達的欄位。
2. 將欄位內重複的資料分別存為不同的Data Row資料。

### 回到選課表
![image](https://github.com/user-attachments/assets/88dedccc-19e3-46da-a7d8-8de10bd59b5e)


可以將學號&課程代碼組合成唯一值（Key），透過學號&課程代碼，可以修改成績。

### 第二正規化（2NF）
定義
1. 符合1NF。
2. 消除「部分功能相依」，每一個非鍵欄位必須完全相依主鍵（學號=>學生，課程=>學分…），通常「主鍵有多個欄位」組成時會發生「部分功能相依」。
作法
1. 檢查是否存在「部分功能相依」（可從多個欄位組成的主鍵開始檢查）。
2. 將「部分功能相依」的欄位分割出去，另外組成新的資料表。
### 回到選課表
![image](https://github.com/user-attachments/assets/a76533d4-6dde-4ccd-9a4c-f5c507117ead)

主鍵是由「學號」與「課程代碼」組成：

* 姓名、性別，相依於 「學號」
* 課程名稱、學分數、必選修、老師編號、老師姓名，相依於「課程代碼」
存在「部分功能相依」，需要將部分功能相依欄位分割（2NF），以下為分割後結果
![image](https://github.com/user-attachments/assets/7f15dc2d-c501-4927-8560-2b5a802b16ac)

發現「重複的資料」，因為需符合1NF，所以將重複的資料去除
![image](https://github.com/user-attachments/assets/34d6c87a-742a-4aa0-8f10-eb767c1b4236)


紅底的欄位為「主鍵」
### 第三正規化（3NF）
定義
1. 符合2NF。
2. 各欄位之間沒有存在「遞移相依」的關係，也就是與「主鍵」無關的相依性。

作法
1. 檢查是否存在「遞移相依」的欄位。
2. 將「遞移相依」的欄位分割出去，另外組成新的資料表。
將有遞移相依的欄位分割出去
1. 檢查是否存在遞移相依（Transitive dependency）或「間接相依」（與主鍵無關的相依性）。

![image](https://github.com/user-attachments/assets/0503a18d-b5cb-458d-93b8-ebd4183f6b7c)
![image](https://github.com/user-attachments/assets/7478d8b9-9a52-4315-a68b-32239ea3b06e)

* 「老師編號」相依於「課程代碼」而且「老師姓名」相依於「老師編號」，所以「老師姓名」與「課程編號」（主鍵）為無關的相依。
* 「老師姓名」與主鍵存在著「遞移相依」的關係。
分割欄位
![image](https://github.com/user-attachments/assets/a0fd93e8-1cdd-48cf-a061-235181eeff58)

### 正規化結果
![image](https://github.com/user-attachments/assets/20178c77-d746-4e7d-b4d1-966d684d6ffc)

## SQL JOINS
![image](https://github.com/user-attachments/assets/d3f1b32c-7b4b-42e8-9b9d-5b4a8f76d718)



Reference: 
* https://www.runoob.com/sql/sql-join.html
* https://blog.build-school.com/2022/07/22/%E8%B3%87%E6%96%99%E5%BA%AB%E6%AD%A3%E8%A6%8F%E5%8C%96%E7%AD%86%E8%A8%98/
* https://www.learncomputerscienceonline.com/entity-relationship-diagram/