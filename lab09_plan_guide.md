# Kế hoạch & Hướng dẫn thực hiện Lab 9 (Phạm vi C1–H2)

Tài liệu này phân chia công việc và hướng dẫn thực hiện chi tiết phần **C1 đến H2** của **Lab 9 — Containers, CI & Deployment** cho nhóm 7 thành viên trên repository `assistant_core_lab`, dựa trên tài liệu yêu cầu `CSC10014_2026_Lab09_Docker_CI_Deployment_Tutorial.docx.pdf` và trạng thái thực tế của repo hiện tại.

---

## 1. Phạm vi & Quy tắc bắt buộc

1. **Phạm vi công việc:** Chỉ thực hiện các hạng mục từ **`C1` đến `H2`**:
   * **`C1`, `C2` (Part C):** `Dockerfile`, `Dockerfile.ui`, `.dockerignore`, `requirements-ui.txt`.
   * **`C3` (Part D):** `compose.yaml` (API + UI + named volume `assistant-data`).
   * **`C4` (Part E):** `.github/workflows/ci.yml` + bật required status checks trên `main`.
   * **Team Integration:** Chạy `docker compose up --build` từ fresh clone bởi thành viên không viết Docker files, điền `worksheets/deployment_evidence.md` và gắn tag `v0.9-deploy`.
   * **`H1` (Homework):** Mô phỏng release lỗi trên PR và điền `worksheets/failed_release.md`.
   * **`H2` (Homework):** Đọc tài liệu và viết 2 câu reflection về *Twelve-Factor App*.
   * **Không thực hiện** phần `D1–D4` (`practice/hello-docker/`) và **không thực hiện** phần Bonus deploy staging.
2. **Bảo toàn thư mục `lab09/`:**
   * `lab09/` là tài nguyên giảng viên cung cấp. Chỉ được **copy file/code từ `lab09/` ra thư mục gốc** của repo.
   * **Tuyệt đối không thêm, không sửa** file trong `lab09/`, và **không `git add` / commit** thư mục `lab09/` hay file PDF đề bài lên GitHub.
3. **Quy trình PR & Review (mỗi người 1 PR riêng):**
   * Thứ tự thành viên: **Duy → Tâm → Trung Anh → Hùng → Bội Anh → Đạt → Quỳnh**.
   * Quy tắc review: người đứng trước review PR của người đứng sau theo danh sách:
     * **Duy** review PR của **Tâm**
     * **Tâm** review PR của **Trung Anh**
     * **Trung Anh** review PR của **Hùng**
     * **Hùng** review PR của **Bội Anh**
     * **Bội Anh** review PR của **Đạt**
     * **Đạt** review PR của **Quỳnh**
     * **Quỳnh** review PR của **Duy** *(khép vòng tròn review khi bật branch protection)*
4. **Gắn tag cuối cùng:** **Duy** chịu trách nhiệm gắn tag `v0.9-deploy` sau khi toàn bộ 7 PR đã merge vào `main`.

---

## 2. Hiện trạng repo `assistant_core_lab` cần lưu ý

Qua kiểm tra repo hiện tại (`main` tại commit `d3c0176`):

1. **Thư mục `lab09/` chỉ tồn tại trên working directory của nhánh `lab09/sources`** — nó chưa được commit vào bất kỳ branch nào (cả `main` lẫn `lab09/sources` đều cùng commit `d3c0176`). Nếu clone mới hoặc checkout `main`, sẽ **không có** thư mục `lab09/`. Vì vậy:
   * **Tất cả thành viên phải tạo nhánh từ `lab09/sources`** (nơi đã có `lab09/` trong working directory), **không phải từ `main`**.
   * Khi mở PR, chọn **base branch là `main`** (target merge vào `main`).
   * Khi cần cập nhật code mới nhất từ `main` về nhánh cá nhân, dùng `git merge main` hoặc `git rebase main` thay vì checkout `main` rồi tạo nhánh mới (vì sẽ mất thư mục `lab09/`).
2. **Các file Lab 9 chưa có ở thư mục gốc repo** (cần copy dần từ `lab09/starter/` và `lab09/worksheets/` qua các PR):
   * `Dockerfile`, `Dockerfile.ui`, `.dockerignore`, `requirements-ui.txt`
   * `compose.yaml`
   * `.github/workflows/ci.yml`
   * `scripts/check_lab9.py`, `docs/runbook.md`
   * `worksheets/deployment_evidence.md`, `worksheets/failed_release.md`
2. **`pyproject.toml` ở gốc thiếu khai báo `package-data`:**
   * `src/assistant_core/llm.py` đọc prompt từ `Path(__file__).parent / "prompts" / "answer_v1.txt"`.
   * Khi `Dockerfile` chạy `pip install --no-cache-dir --no-deps .` (cài đặt non-editable), nếu `pyproject.toml` không có `[tool.setuptools.package-data]` (`assistant_core = ["prompts/*.txt"]`) thì file `answer_v1.txt` sẽ bị thiếu trong container.
3. **`ruff check .` hiện tại có sẵn 5 lỗi trên `main`:**
   * `practice/check.py:45` — `E501` (dòng dài 138 > 120 ký tự)
   * `practice/test_school_repo.py:1` — `I001` (import chưa sắp xếp)
   * `scripts/migrate.py:7` — `I001` (import chưa sắp xếp)
   * `src/assistant_core/service.py:356` — `BLE001` (`except Exception:`)
   * `tests/test_service_rag.py:9` — `F401` (import thừa `typing.Any`)
   * Vì CI chạy `ruff check .` trước khi chạy test và build Docker (`needs: test`), cần dọn 5 lỗi này ở **PR #1** để toàn bộ PR phía sau không bị đỏ oan.
4. **Lưu ý khi chạy local:**
   * `scripts/check_lab9.py` dùng thư viện `yaml` (`PyYAML`), trong khi `requirements.txt` chưa có `pyyaml`. Nếu chạy trên máy cá nhân báo thiếu module `yaml`, cài bổ sung `pip install pyyaml` vào `.venv` (không cần sửa `requirements.txt` nếu không cần thiết, hoặc kiểm tra trên môi trường có sẵn PyYAML).
   * Không bao giờ commit file `.env` (đã được `.gitignore` chặn).
   * Nếu chạy thử `python redteam/run_redteam.py` ở local, script sẽ ghi đè `redteam/report.md`. Nếu không có chủ đích sửa file này, chạy `git checkout -- redteam/report.md` trước khi commit.

---

## 3. Sơ đồ phân công & Thứ tự thực hiện

```text
PR #1 (Duy: Nền repo & dọn ruff)            [Reviewer: Quỳnh]
  └─▶ PR #2 (Tâm: C1, C2 - Dockerfiles)     [Reviewer: Duy]
        └─▶ PR #3 (Trung Anh: C3 - Compose) [Reviewer: Tâm]
              └─▶ PR #4 (Hùng: C4 - CI)     [Reviewer: Trung Anh]
                    └─▶ Duy bật Branch Protection trên `main` (`test`, `docker`)
                          ├──▶ PR #5 (Bội Anh: Team Integration) [Reviewer: Hùng]
                          ├──▶ PR #6 (Đạt: H1 failed release)    [Reviewer: Bội Anh]
                          └──▶ PR #7 (Quỳnh: H2 reflection)      [Reviewer: Đạt]
                                └─▶ Duy gắn tag `v0.9-deploy` trên `main`
```

| PR | Thành viên | Nhánh gợi ý | Hạng mục | File tác động chính | Reviewer |
|---|---|---|---|---|---|
| **PR #1** | **Duy** | `chore/lab09-prep` | Nền cho `C1–C4` | `pyproject.toml`, `scripts/check_lab9.py`, `docs/runbook.md`, 5 file sửa `ruff` | **Quỳnh** |
| **PR #2** | **Tâm** | `feat/lab09-c1-c2-dockerfiles` | **C1, C2** | `Dockerfile`, `Dockerfile.ui`, `.dockerignore`, `requirements-ui.txt` | **Duy** |
| **PR #3** | **Trung Anh** | `feat/lab09-c3-compose` | **C3** | `compose.yaml` | **Tâm** |
| **PR #4** | **Hùng** | `ci/lab09-c4-github-actions` | **C4** | `.github/workflows/ci.yml` | **Trung Anh** |
| **PR #5** | **Bội Anh** | `docs/lab09-deployment-evidence` | **Team Integration** | `worksheets/deployment_evidence.md` | **Hùng** |
| **PR #6** | **Đạt** | `test/failed-release` | **H1** | `worksheets/failed_release.md` (+ ảnh minh chứng) | **Bội Anh** |
| **PR #7** | **Quỳnh** | `docs/lab09-h2-reflection` | **H2** | `worksheets/lab09_h2_reflection.md` | **Đạt** |

> **Lưu ý về tách biệt vai trò (Team Integration — trang 16):** Đề bài yêu cầu *"A teammate who did **not** write the Docker files runs `docker compose up --build` from a fresh clone"*. Trong kế hoạch này, **Tâm** và **Trung Anh** viết Docker/Compose, còn **Bội Anh** kiểm thử độc lập và điền `deployment_evidence.md` — đảm bảo tuân thủ đúng yêu cầu.

---

## 4. Hướng dẫn thực hiện chi tiết từng thành viên

> **Thao tác chung trước khi bắt đầu mọi PR:**
> ```bash
> git checkout lab09/sources
> git pull origin main            # cập nhật code mới nhất từ main
> git checkout -b <ten-nhanh-cua-ban>
> ```
> Khi mở PR trên GitHub, chọn **base: `main`** (target merge vào `main`).
>
> **Thao tác chung trước khi `git add` & `git commit`:**
> Luôn chạy `git status` và kiểm tra kỹ để **không add** `lab09/`, `.env`, `*.db`, hay file `.pdf`.

---

### 4.1. PR #1 — Duy (Chuẩn bị nền repo cho Docker & CI)

* **Điều kiện bắt đầu:** Làm đầu tiên từ nhánh `lab09/sources` (nơi có thư mục `lab09/`).
* **Reviewer:** Quỳnh.

#### Các bước thực hiện
1. **Tạo nhánh:**
   ```bash
   git checkout lab09/sources
   git pull origin main
   git checkout -b chore/lab09-prep
   ```
2. **Copy `check_lab9.py` và `runbook.md` từ `lab09/starter/` (PowerShell):**
   ```powershell
   Copy-Item lab09\starter\scripts\check_lab9.py scripts\check_lab9.py
   Copy-Item lab09\starter\docs\runbook.md docs\runbook.md
   ```
3. **Cập nhật `pyproject.toml` để đóng gói `prompts/*.txt`:**
   Mở `pyproject.toml`, ngay sau mục `[tool.setuptools.packages.find]`, thêm:
   ```toml
   [tool.setuptools.package-data]
   assistant_core = ["prompts/*.txt"]
   ```
4. **Sửa 5 lỗi `ruff` hiện có trên `main`:**
   * Tự động sửa 3 lỗi import/unused import:
     ```bash
     python -m ruff check --fix practice/test_school_repo.py scripts/migrate.py tests/test_service_rag.py
     ```
   * Sửa lỗi `E501` tại `practice/check.py` (dòng 45) bằng cách tách chuỗi/lệnh `print(...)` xuống dưới 120 ký tự:
     ```python
     detail = "" if same else f"expected {want[:3]}{' ...' if len(want) > 3 else ''}, got {got[:3]}"
     print(f"{q:4} {'OK ' if same else 'NO '} {detail}")
     ```
   * Sửa lỗi `BLE001` tại `src/assistant_core/service.py` (dòng 356): đổi `except Exception:` thành `except (TypeError, ValueError):` (vẫn giữ nguyên fallback tương thích cho `Response`).
5. **Kiểm tra trước khi push:**
   ```bash
   python -m ruff check .
   python -m pytest -q
   python redteam/run_redteam.py
   python eval/compare_paths.py
   ```
   *(Nếu `redteam/report.md` bị thay đổi ngoài ý muốn sau khi chạy `run_redteam.py`, chạy `git checkout -- redteam/report.md`.)*
6. **Commit, push và mở PR #1:**
   ```bash
   git status
   git add pyproject.toml scripts/check_lab9.py docs/runbook.md practice/check.py practice/test_school_repo.py scripts/migrate.py src/assistant_core/service.py tests/test_service_rag.py
   git commit -m "chore(lab09): prep repo packaging, ruff fixes, and check_lab9 script"
   git push -u origin chore/lab09-prep
   ```
   Mở PR trên GitHub (base: **`main`**), gán **Quỳnh** làm Reviewer.

---

### 4.2. PR #2 — Tâm (`C1` & `C2`: Dockerfile cho API & UI)

* **Điều kiện bắt đầu:** Đợi **PR #1** merge vào `main`.
* **Reviewer:** Duy.

#### Các bước thực hiện
1. **Tạo nhánh từ `lab09/sources` (cập nhật code mới nhất từ `main`):**
   ```bash
   git checkout lab09/sources
   git pull origin main
   git checkout -b feat/lab09-c1-c2-dockerfiles
   ```
2. **Copy các file Docker từ `lab09/starter/` ra thư mục gốc (PowerShell):**
   ```powershell
   Copy-Item lab09\starter\Dockerfile Dockerfile
   Copy-Item lab09\starter\Dockerfile.ui Dockerfile.ui
   Copy-Item lab09\starter\.dockerignore .dockerignore
   Copy-Item lab09\starter\requirements-ui.txt requirements-ui.txt
   ```
3. **Hoàn thiện `Dockerfile` (2 phần `TODO C1` và `TODO C2`):**
   * Tại vị trí `# TODO C1` (**bắt buộc đặt trước `COPY src/ src/`** để tận dụng Docker layer cache):
     ```dockerfile
     COPY requirements.txt .
     RUN pip install --no-cache-dir -r requirements.txt
     ```
   * Tại vị trí `# TODO C2` (cuối file):
     ```dockerfile
     CMD ["uvicorn", "assistant_api.main:create_app", "--factory", "--host", "0.0.0.0", "--port", "8000"]
     ```
4. **Kiểm tra `.dockerignore`:** Đảm bảo có đủ `.env`, `.venv/`, `.git/`, `**/__pycache__/`, `*.db`, `tests/` để không đóng gói secrets hay database cục bộ vào image.
5. **Build và chạy kiểm thử bằng Docker:**
   * Đảm bảo đã có file `.env` ở local (nếu chưa có: `Copy-Item .env.example .env`).
   * Build & test API container:
     ```bash
     docker build -t study-assistant-api:0.9 .
     docker run --rm -d --name api-test -p 8000:8000 --env-file .env study-assistant-api:0.9
     curl -s http://localhost:8000/health
     docker stop api-test
     ```
     Kỳ vọng `/health` trả về `{"status":"ok","version":"1.0.0"}`.
   * Build thử UI image:
     ```bash
     docker build -f Dockerfile.ui -t study-assistant-ui:0.9 .
     ```
6. **Chạy tự kiểm tra (`check_lab9.py`) & `ruff`:**
   ```bash
   python scripts/check_lab9.py
   python -m ruff check .
   ```
   Kiểm tra các dòng liên quan đến `Dockerfile` và `.dockerignore` đều báo `[ OK ]` (phần `compose.yaml` và `ci.yml` sẽ còn `[FAIL]` vì thuộc PR #3 và PR #4).
7. **Commit, push và mở PR #2:**
   ```bash
   git status
   git add Dockerfile Dockerfile.ui .dockerignore requirements-ui.txt
   git commit -m "feat(docker): add API/UI Dockerfiles and .dockerignore (C1, C2)"
   git push -u origin feat/lab09-c1-c2-dockerfiles
   ```
   Mở PR trên GitHub (base: **`main`**), gán **Duy** làm Reviewer.

---

### 4.3. PR #3 — Trung Anh (`C3`: Docker Compose — toàn hệ thống)

* **Điều kiện bắt đầu:** Đợi **PR #2** merge vào `main`.
* **Reviewer:** Tâm.

#### Các bước thực hiện
1. **Tạo nhánh từ `lab09/sources` (cập nhật code mới nhất từ `main`):**
   ```bash
   git checkout lab09/sources
   git pull origin main
   git checkout -b feat/lab09-c3-compose
   ```
2. **Copy `compose.yaml` từ `lab09/starter/` ra thư mục gốc:**
   ```powershell
   Copy-Item lab09\starter\compose.yaml compose.yaml
   ```
3. **Hoàn thiện `TODO C3` trong `compose.yaml`:**
   Thay thế đoạn comment `# TODO C3...` bằng cấu hình service `ui`:
   ```yaml
     ui:
       build:
         context: .
         dockerfile: Dockerfile.ui
       environment:
         ASSISTANT_API_URL: http://api:8000
       ports:
         - "8501:8501"
       depends_on:
         api:
           condition: service_healthy
   ```
   > **Lưu ý:** Phải dùng `http://api:8000` (tên service trong Compose), **không** dùng `localhost` hay `127.0.0.1` vì bên trong container UI, `localhost` chính là bản thân container UI.
4. **Chạy và kiểm chứng toàn hệ thống (Part D.3 & D.4):**
   * Đảm bảo có `.env` ở local (`Copy-Item .env.example .env` nếu chưa có).
   * Khởi chạy:
     ```bash
     docker compose up --build -d
     docker compose ps
     ```
     Kiểm tra `api` chuyển sang trạng thái `healthy` và `ui` đang chạy (`Up` / `Started`).
   * Mở trình duyệt `http://localhost:8501`, gửi 1 câu hỏi và bấm nút **👍** (feedback).
   * Kiểm chứng dữ liệu bền vững qua volume `assistant-data`:
     ```bash
     docker compose down
     docker compose up -d
     ```
     Gọi `GET /v1/feedback` với header `X-API-Key` khớp `API_ADMIN_KEY` trong `.env` (ví dụ qua `http://localhost:8000/docs` hoặc `curl`) để xác nhận feedback vừa gửi vẫn còn trong database.
   * Dọn dẹp sau khi test xong: `docker compose down` (chỉ dùng `down`, không dùng `down -v` nếu muốn giữ volume test).
5. **Kiểm tra bằng `check_lab9.py`:**
   ```bash
   python scripts/check_lab9.py
   ```
   Xác nhận tất cả mục của `Dockerfile`, `.dockerignore` và `compose.yaml` đều `[ OK ]`.
6. **Commit, push và mở PR #3:**
   ```bash
   git status
   git add compose.yaml
   git commit -m "feat(compose): add UI service and health-gated startup in compose.yaml (C3)"
   git push -u origin feat/lab09-c3-compose
   ```
   Mở PR trên GitHub (base: **`main`**), gán **Tâm** làm Reviewer.

---

### 4.4. PR #4 — Hùng (`C4`: GitHub Actions CI)

* **Điều kiện bắt đầu:** Đợi **PR #3** merge vào `main`.
* **Reviewer:** Trung Anh.

#### Các bước thực hiện
1. **Tạo nhánh từ `lab09/sources` (cập nhật code mới nhất từ `main`):**
   ```bash
   git checkout lab09/sources
   git pull origin main
   git checkout -b ci/lab09-c4-github-actions
   ```
2. **Tạo thư mục `.github/workflows` và copy `ci.yml` từ `lab09/starter/`:**
   ```powershell
   New-Item -ItemType Directory -Force -Path .github\workflows | Out-Null
   Copy-Item lab09\starter\.github\workflows\ci.yml .github\workflows\ci.yml
   ```
3. **Hoàn thiện `TODO C4` trong `.github/workflows/ci.yml`:**
   Ngay dưới bước `Lint` (`ruff check .`), thay thế dòng `# TODO C4...` bằng:
   ```yaml
         - name: Unit and integration tests
           run: pytest -q
   ```
   *(Lưu ý: đảm bảo file `.github/workflows/ci.yml` dùng line ending `LF` và thụt lề YAML đúng 2 khoảng trắng.)*
4. **Chạy tự kiểm tra toàn bộ Lab 9:**
   ```bash
   python scripts/check_lab9.py
   ```
   Yêu cầu kết quả cuối cùng phải báo: **`0 to fix`** (tất cả mục đều `[ OK ]`).
5. **Commit, push và mở PR #4:**
   ```bash
   git status
   git add .github/workflows/ci.yml
   git commit -m "ci: enable pytest step and full Docker smoke test workflow (C4)"
   git push -u origin ci/lab09-c4-github-actions
   ```
6. **Theo dõi CI trên GitHub:**
   * Mở PR #4 trên GitHub (**base: `main`**), vào tab **Checks** hoặc **Actions**.
   * Xác nhận cả 2 job **`test`** và **`docker`** đều chạy xanh (✅).
   * **Chụp ảnh màn hình CI xanh** (gửi cho nhóm / lưu làm minh chứng nộp LMS).
* **Reviewer:** **Trung Anh** review & approve, sau đó merge PR #4.

---

### 4.5. Cấu hình Branch Protection trên GitHub (Duy — ngay sau PR #4)

Trước khi bắt đầu PR #5, PR #6, PR #7, **Duy (Tech Lead)** thực hiện trên GitHub:
1. Vào repo GitHub → **Settings** → **Branches** (hoặc **Rules → Rulesets**).
2. Chọn rule bảo vệ nhánh **`main`**.
3. Bật **Require status checks to pass before merging** (và **Require branches to be up to date before merging** nếu cần).
4. Tìm và tích chọn 2 status check bắt buộc:
   * **`test`**
   * **`docker`**
5. Lưu thay đổi. Từ thời điểm này, bất kỳ PR nào lỗi lint, test, redteam, eval hoặc lỗi build Docker đều bị chặn không thể merge vào `main`.

---

### 4.6. PR #5 — Bội Anh (Team Integration — Kiểm thử độc lập & `deployment_evidence.md`)

* **Điều kiện bắt đầu:** Sau khi PR #4 đã merge và Duy đã bật branch protection trên `main`.
* **Reviewer:** Hùng.

#### Các bước thực hiện
1. **Clone mới hoàn toàn repo về một thư mục sạch khác** (tránh dùng thư mục đang code dở để chứng minh chạy được từ đầu trên máy khác):
   ```bash
   git clone <url-repo-cua-nhom> assistant_lab09_fresh
   cd assistant_lab09_fresh
   ```
2. **Tạo file `.env` cục bộ (không commit):**
   ```powershell
   Copy-Item .env.example .env
   ```
3. **Chạy hệ thống bằng Docker Compose & kiểm tra:**
   ```bash
   docker compose up --build -d
   docker compose ps
   ```
   * Chụp ảnh hoặc copy output của `docker compose up --build` và `docker compose ps` (thấy `api` là `healthy`).
   * Mở `http://localhost:8501`, hỏi 1 câu về quy chế/học phí và chụp ảnh câu trả lời trên UI.
   * Dừng container sau khi kiểm tra: `docker compose down`.
4. **Tạo nhánh và điền `worksheets/deployment_evidence.md`:**
   ```bash
   git checkout -b docs/lab09-deployment-evidence
   ```
   Copy mẫu worksheet từ `lab09/worksheets/deployment_evidence.md` (lấy từ thư mục làm việc có `lab09/` ở nhánh `lab09/sources`, hoặc tạo mới file `worksheets/deployment_evidence.md` trong thư mục clone theo đúng mẫu bảng 7 dòng bên dưới):
   * `docker compose up --build works on a teammate's laptop`: dán output/ảnh chụp.
   * `docker compose ps shows api healthy`: dán output `docker compose ps`.
   * `UI answers a question inside containers`: dán ảnh chụp/mô tả câu trả lời tại `localhost:8501`.
   * `CI green on the last PR`: dán link PR #4 và/hoặc ảnh chụp CI xanh.
   * `image tags used for this release (e.g. 0.9)`: ghi `study-assistant-api:0.9`, `study-assistant-ui:0.9` (và tag `v0.9-deploy`).
   * `where the secrets live (not in the repo!)`: ghi rõ `.env` cục bộ trên máy chạy (bị loại bởi `.gitignore` và `.dockerignore`) và GitHub Actions Secrets (nếu dùng LLM thật trên CI).
   * `(if deployed) public / staging URL`: ghi `N/A (scope C1-H2, không làm bonus staging)`.
   *(Nếu có đính kèm ảnh chụp, lưu ảnh vào `docs/evidence/lab09/` và link tương đối trong markdown, hoặc gắn link ảnh/PR trực tiếp).*
5. **Kiểm tra, commit, push và mở PR #5:**
   ```bash
   python scripts/check_lab9.py
   git status
   git add worksheets/deployment_evidence.md
   git commit -m "docs(lab09): add independent teammate deployment evidence"
   git push -u origin docs/lab09-deployment-evidence
   ```
   Mở PR #5 trên GitHub (**base: `main`**), gán **Hùng** làm Reviewer.
* **Reviewer:** **Hùng**.

---

### 4.7. PR #6 — Đạt (`H1`: Simulate a failed release)

* **Điều kiện bắt đầu:** Sau khi PR #4 đã merge và Duy đã bật branch protection trên `main` (có thể làm song song với PR #5 và PR #7).
* **Reviewer:** Bội Anh.

#### Các bước thực hiện (trong 1 PR duy nhất theo đúng quy tắc)
1. **Tạo nhánh từ `lab09/sources` (cập nhật code mới nhất từ `main`) với đúng tên nhánh gợi ý của worksheet:**
   ```bash
   git checkout lab09/sources
   git pull origin main
   git checkout -b test/failed-release
   ```
2. **Bước tạo lỗi có chủ đích (Commit 1 — làm CI đỏ):**
   Chọn 1 trong 3 cách theo `lab09/worksheets/failed_release.md` (khuyến nghị thêm 1 dòng `import os` không dùng ở đầu một file test để vừa nhanh vừa chắc chắn trigger lỗi ngay ở bước `Lint`, hoặc sửa 1 assertion trong test để trigger lỗi ở bước `Unit and integration tests`):
   ```bash
   git add <file-co-tinh-lam-hong>
   git commit -m "test(h1): intentionally break CI to simulate failed release"
   git push -u origin test/failed-release
   ```
3. **Mở PR #6 trên GitHub (base: `main`) và quan sát CI đỏ:**
   * Đợi GitHub Actions chạy xong và báo ❌ đỏ.
   * Kiểm tra:
     * Job nào fail? Step nào? (ví dụ: job `test`, step `Lint` hoặc `Unit and integration tests`).
     * Copy dòng lỗi chính trong log.
     * Kiểm tra job `docker` có chạy không? *(Không chạy vì `docker` có `needs: test` — chỉ chạy khi `test` pass).*
     * Kiểm tra nút **Merge pull request** có bị chặn do branch protection không? *(Có, không thể merge khi check bắt buộc chưa xanh).*
   * **Chụp ảnh màn hình lần chạy đỏ** (lưu ý ghi lại link run hoặc lưu ảnh vào `docs/evidence/lab09/h1_red.png`).
4. **Bước sửa lỗi & điền báo cáo (Commit 2 trên chính nhánh `test/failed-release` — làm CI xanh):**
   * Sửa lại lỗi vừa tạo ở Commit 1 (hoặc `git checkout HEAD~1 -- <file-vua-sua>`).
   * Copy `lab09/worksheets/failed_release.md` → `worksheets/failed_release.md`.
   * Điền đầy đủ 5 câu hỏi trong bảng của `worksheets/failed_release.md`, dẫn link commit fix và nhúng/đính kèm ảnh chụp **lần chạy đỏ** (`h1_red.png`) và **lần chạy xanh** (cập nhật ảnh xanh sau khi push).
   ```bash
   git add <file-da-sua> worksheets/failed_release.md docs/evidence/lab09/
   git commit -m "fix(h1): restore passing build and document failed release"
   git push
   ```
5. **Chờ CI chuyển sang xanh (✅):** Chụp ảnh **lần chạy xanh**; nếu cần nhúng ảnh xanh vào worksheet, push thêm 1 commit cập nhật ảnh và đợi CI xanh lại lần cuối.
* **Reviewer:** **Bội Anh**.

---

### 4.8. PR #7 — Quỳnh (`H2`: Reading & Reflection)

* **Điều kiện bắt đầu:** Sau khi PR #4 đã merge (có thể làm song song với PR #5, PR #6).
* **Reviewer:** Đạt.

#### Các bước thực hiện
1. **Đọc tài liệu (~20 phút):**
   * Docker — *Get started* (2 phần đầu)
   * GitHub Actions — *Quickstart*
   * *The Twelve-Factor App*: mục **V. Build, release, run** và **X. Dev/prod parity**.
2. **Tạo nhánh từ `lab09/sources` (cập nhật code mới nhất từ `main`):**
   ```bash
   git checkout lab09/sources
   git pull origin main
   git checkout -b docs/lab09-h2-reflection
   ```
3. **Tạo file `worksheets/lab09_h2_reflection.md`** trình bày ngắn gọn **2 câu** giải thích dự án tuân thủ một trong hai yếu tố trên. Ví dụ tham khảo ý tưởng (tự viết lại bằng văn phong của bạn):
   * *Theo hướng V. Build, release, run:* CI (`ci.yml`) tách rõ bước **Build** (đóng gói image theo `github.sha`), nhóm gắn **Release** tag (`v0.9-deploy` / `:0.9`) kết hợp cấu hình `.env` trên máy chạy, và bước **Run** chỉ khởi chạy từ image bất biến đó.
   * *Theo hướng X. Dev/prod parity:* Môi trường phát triển local và môi trường chạy độc lập đều dùng cùng một cặp Docker image (`Dockerfile`, `Dockerfile.ui`) với các dịch vụ giống nhau qua `compose.yaml`, chỉ khác tệp cấu hình `.env` nạp vào lúc runtime.
4. **Commit, push và mở PR #7:**
   ```bash
   git status
   git add worksheets/lab09_h2_reflection.md
   git commit -m "docs(lab09): add H2 Twelve-Factor App reflection"
   git push -u origin docs/lab09-h2-reflection
   ```
   Mở PR #7 trên GitHub (**base: `main`**), chờ CI xanh (✅) và gán **Đạt** review.
* **Reviewer:** **Đạt**.

---

## 5. Bước hoàn tất cuối cùng của Duy (`v0.9-deploy` & Nộp bài)

Sau khi **cả 7 PR** đã được review đúng chuỗi và merge vào `main` với CI xanh:

1. **Cập nhật nhánh `main` về máy và kiểm tra lần cuối:**
   ```bash
   git checkout main
   git pull origin main
   python scripts/check_lab9.py
   ```
   Xác nhận output là `0 to fix` và không có thay đổi nào trong thư mục `lab09/`.
2. **Gắn tag `v0.9-deploy` và push lên GitHub:**
   ```bash
   git tag -a v0.9-deploy -m "Lab 9 release (C1-H2)"
   git push origin v0.9-deploy
   ```
3. **Kiểm tra danh sách nộp lên LMS (trong phạm vi C1–H2):**
   * Link PR `C1–C4` kèm `check_lab9.py` đạt `0 to fix` và ảnh chụp CI xanh trên PR.
   * Link tag `v0.9-deploy` và `worksheets/deployment_evidence.md` (từ máy của Bội Anh).
   * Link PR `H1` (`worksheets/failed_release.md` + ảnh đỏ/xanh) và PR `H2` (`worksheets/lab09_h2_reflection.md`).

---

## 6. Xử lý sự cố thường gặp

| Vấn đề | Nguyên nhân / Cách xử lý |
|---|---|
| `Cannot connect to the Docker daemon` | Chưa mở Docker Desktop (Windows cần bật WSL 2). Mở Docker Desktop và chờ trạng thái *Running*. |
| `port is already allocated` (8000 / 8501) | Có terminal hoặc container khác đang chạy cùng cổng. Kiểm tra bằng `docker ps` rồi `docker stop <id>`, hoặc tắt server chạy trực tiếp bằng tay. |
| UI báo *"backend not reachable"* trong Compose | Kiểm tra `compose.yaml` xem `ASSISTANT_API_URL` đã là `http://api:8000` chưa (không dùng `localhost`). Kiểm tra `docker compose logs api`. |
| Mọi câu trả lời bị *"I don't know"* trong container | Kiểm tra `Dockerfile` đã có `COPY data/ data/` và `pyproject.toml` đã có `assistant_core = ["prompts/*.txt"]` chưa. |
| CI fail nhưng máy local pass | Quên commit file mới, thiếu package trong `requirements.txt`, hoặc chưa chạy `ruff check .` trước khi push. |
| Lỗi `ModuleNotFoundError: No module named 'yaml'` khi chạy `check_lab9.py` | Cài `pip install pyyaml` vào `.venv` đang dùng để chạy script. |
| Lỗi line ending Windows (`CRLF`) trong workflow/script | Dùng LF cho `.github/workflows/ci.yml` và các script `.sh`; có thể cấu hình `.gitattributes` với `* text=auto` nếu cần. |
