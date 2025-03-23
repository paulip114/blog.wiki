## 適用於檔案系統的資料結構
### 🌳 N-ary Tree 概念
* 每個節點可以有 0 到 N 個子節點。

* 非常適合表現像：

    * 檔案系統（每個資料夾可以有很多子資料夾/檔案）

    * 組織圖

    * 分類樹（像是產品分類、物種分類）

    * 範例（檔案系統）：

```pgsql
Root
├── Documents
│   ├── Work
│   └── Personal
├── Downloads
├── Pictures
│   ├── Vacation
│   └── Family
```
這種結構就是典型的 N-ary Tree（這邊 N 不固定）

太好了！來，我幫你用 TypeScript 寫一個簡單的 **N-ary Tree 結構**，模擬一個簡單的檔案系統。這個範例會包括：

- 節點類別（`FileNode`）
- 加入子節點的方法（`addChild`）
- 遍歷顯示整棵樹的方法（`printTree`）

---

### 📁 N-ary Tree 範例：模擬檔案系統（TypeScript）

```ts
// 節點類別，代表檔案或資料夾
class FileNode {
  name: string;
  isFolder: boolean;
  children: FileNode[] = [];

  constructor(name: string, isFolder: boolean = true) {
    this.name = name;
    this.isFolder = isFolder;
  }

  // 加入子節點
  addChild(child: FileNode): void {
    if (!this.isFolder) {
      throw new Error("Cannot add child to a file.");
    }
    this.children.push(child);
  }

  // 遞迴印出整棵樹
  printTree(indent: string = ""): void {
    console.log(`${indent}${this.isFolder ? "📁" : "📄"} ${this.name}`);
    for (const child of this.children) {
      child.printTree(indent + "  ");
    }
  }
}
```

### 🚀 使用範例

```ts
// 建立 root 資料夾
const root = new FileNode("root");

// 建立資料夾和檔案
const documents = new FileNode("Documents");
const pictures = new FileNode("Pictures");
const resume = new FileNode("resume.pdf", false);
const photo = new FileNode("vacation.jpg", false);

// 建立樹狀結構
root.addChild(documents);
root.addChild(pictures);
documents.addChild(resume);
pictures.addChild(photo);

// 印出整棵樹
root.printTree();
```

### 🖨️ 輸出結果

```
📁 root
  📁 Documents
    📄 resume.pdf
  📁 Pictures
    📄 vacation.jpg
```

這樣你就有了一個簡單的 N-ary Tree 結構，用來模擬檔案系統。  


### 之前的做法
用 ParentId 作爲連接