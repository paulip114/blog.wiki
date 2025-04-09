- 🎨 **前端**：Vue + TypeScript + Quasar
- 🛠️ **後端**：Node.js Express

---

## 🧪 整體測試策略架構

```
                使用者 (E2E Test)
                     ↓
             ┌───────────────┐
             │ 前端應用（Vue）│ ← Functional, Unit, Component
             └───────────────┘
                     ↓
           API 請求（Integration Test）
                     ↓
             ┌───────────────┐
             │ 後端 API (Node)│ ← Unit, Integration
             └───────────────┘
                     ↓
              資料庫、外部服務
```

---

## 🎨 前端（Vue + TS + Quasar）

### ✅ 1. **Unit Tests（單元測試）**
測試你 Vue component 的 method、computed、store logic（如 Pinia）。

- 工具建議：`Vitest`（更快更現代）或 `Jest`
- 搭配：`@vue/test-utils`

📦 範例：
```ts
import { mount } from '@vue/test-utils'
import MyComponent from '@/components/MyComponent.vue'

test('should emit event', () => {
  const wrapper = mount(MyComponent)
  wrapper.find('button').trigger('click')
  expect(wrapper.emitted()).toHaveProperty('submit')
})
```

---

### ✅ 2. **Component / Snapshot Tests**
驗證組件渲染是否正確，可加快對 UI 回歸的追蹤。

---

### ✅ 3. **End-to-End Test（E2E 測試）**
模擬使用者真實操作整個 App（點擊、表單、導覽等）

- 工具：`Playwright` 或 `Cypress`
- 可以模擬登入、填表、導航等

🧪 Playwright example:
```ts
test('should login and show dashboard', async ({ page }) => {
  await page.goto('http://localhost:9000')
  await page.fill('#email', 'test@example.com')
  await page.fill('#password', '123456')
  await page.click('button[type=submit]')
  await expect(page).toHaveURL('/dashboard')
})
```

---

## 🛠️ 後端（Node.js + Express 或其他框架）

### ✅ 1. **Unit Test**
- 測試純函式、controller 邏輯。
- 工具建議：`Vitest`, `Jest`, `Mocha`

📦 範例：
```ts
import { getUser } from '../controllers/user'
test('should return user by id', async () => {
  const req = { params: { id: '123' } }
  const res = { json: vi.fn() }
  await getUser(req, res)
  expect(res.json).toBeCalledWith(expect.objectContaining({ id: '123' }))
})
```

---

### ✅ 2. **Integration Test**
測試 API 路由 + DB + Service 整合（但不用跑整個前端）

- 工具：`supertest` 搭配 `Jest` / `Vitest`
- 可搭配測試資料庫（如 SQLite 或 Docker 版 MongoDB）

📦 範例：
```ts
import request from 'supertest'
import app from '../app'

test('GET /api/user/123', async () => {
  const res = await request(app).get('/api/user/123')
  expect(res.statusCode).toBe(200)
  expect(res.body.id).toBe('123')
})
```

---

## 🧪 全流程 End-to-End 測試

若要測試「**前端 + API + DB**」的整體流程，可以用 Playwright/Cypress：

- 前端點擊登入 → API 驗證 → DB 回傳 → 畫面顯示
- 可以模擬真實部署環境，最好在 CI/CD 上跑

---

## 🧰 工具總表

| 測試類型 | 前端工具 | 後端工具 |
|----------|----------|-----------|
| Unit | Vitest, Jest | Vitest, Jest, Mocha |
| Component | @vue/test-utils | N/A |
| Integration | Axios + MSW / mock server | Supertest + test DB |
| E2E | Cypress / Playwright | 連動 API |
| Coverage | `c8`, `nyc`, `vitest --coverage` | `nyc`, `c8` |

---

## 🚀 加入 CI/CD

建議把這些整合進 GitHub Actions / GitLab CI：
```yaml
# .github/workflows/test.yml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm ci
      - run: npm run test:unit
      - run: npm run test:e2e
```

---

## ✅ Bonus：測試優先順序建議（Test Pyramid）

```
          🔼 數量少 / 慢
      E2E Tests（Playwright）
     Integration Tests
    Unit Tests（快速、便宜）
          🔽 數量多 / 快
```

