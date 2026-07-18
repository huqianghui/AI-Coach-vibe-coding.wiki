# Phase 22: Scenarios

> Auto-generated from [`.planning/phases/22-scenarios`](../blob/main/.planning/phases/22-scenarios)  
> Last synced: 2026-07-18

## Context & Decisions

# Phase 22: Scenarios 模块二次重构 - Context

**Gathered:** 2026-05-06
**Status:** Ready for planning

<domain>
## Phase Boundary

对 Scenarios 模块进行二次重构：Editor 全页化、I18N 完整化、元数据改为标签系统、状态机完善、关联关系强化、全局硬编码消除。同时对整个前端进行 I18N 审计和硬编码枚举可配置化。

</domain>

<decisions>
## Implementation Decisions

### D-01: Editor 全页化 — 对齐 HCP Editor 风格
- 废弃当前 Dialog 弹窗编辑模式，改为独立路由全页面编辑器
- 路由：`/admin/scenarios/new` 和 `/admin/scenarios/:id`
- 布局：单页 + Tabs（基本信息 / 关联配置 / 评分规则），左上角返回按钮
- 使用 `useParams` + `useNavigate`，表单保存后返回列表页
- 参考 `frontend/src/pages/admin/hcp-profile-editor.tsx` 的架构

### D-02: I18N 全局审计
- 扫描所有前端页面和组件，找出所有硬编码文本（英文/中文混写）
- 确保 `en-US` 和 `zh-CN` 两套 locale JSON 完整对应，无遗漏
- 消除代码中直接写死的文本（如 "Name *", "Select product", "Configure scenario details"）
- 所有用户可见文本必须通过 `useTranslation` 的 `t()` 函数获取
- 范围：全部前端模块（不仅限 Scenarios），按模块分批执行

### D-03: 元数据 → 标签系统
- 删除 `product` 和 `therapeutic_area` 固定字段
- 替换为 `tags` 标签系统（预定义 + 自定义）
- 管理员可预定义标签分类（如"产品"、"治疗领域"、"场景类型"）
- 用户创建 Scenario 时从预定义标签选择，也可添加自定义标签
- 数据库：Scenario 模型的 product/therapeutic_area 列迁移为 tags JSON 数组或关联表

### D-04: 状态机完善 — draft → active → archived
- 三态线性流转：draft → active → archived
- archived 状态：不可编辑，可查看、可克隆
- 列表页需要支持按状态筛选（包括 archived）
- 归档操作需要确认对话框

### D-05: Skill 关联强化 — 变为必选
- `skill_id` 从 nullable 改为 NOT NULL（必选）
- 版本锁定保持不变（`skill_version_id` 指向 published version）
- Skill 必须处于 published 状态才可关联（archived 不可选）
- 新建 Scenario 时必须选择一个 published 的 Skill
- Alembic 迁移：现有无 skill 的 Scenario 需要处理（可能需要管理员手动补全或设默认值）

### D-06: 全局硬编码消除 — 数据库配置表
- 全局扫描所有模块中的硬编码枚举值（PRODUCTS、THERAPEUTIC_AREAS、SPECIALTIES、difficulty 等）
- 新建数据库表（如 `system_enums` 或 `config_options`）存储可配置枚举
- 管理员通过 Admin UI 维护枚举值（CRUD）
- 前端从 API 动态获取枚举列表，不再硬编码数组
- 后端提供枚举管理 API（按 category 分组）

### D-07: 工作方式约束
- 一个功能做完 → 全部 testcase 覆盖 → E2E Playwright 测试 → 提交代码 → 开始下一个功能
- 不允许跨功能并行开发，严格串行交付

### Claude's Discretion
- Tags 表设计细节（单表 JSON vs 关联表 vs 多态标签）
- 数据库迁移策略（现有 product/therapeutic_area 数据如何转换为 tags）
- 现有无 Skill 关联的 Scenario 的迁移处理策略
- 系统枚举表的具体 schema 设计
- Tab 内的具体字段分组和布局细节
- E2E 测试的具体覆盖场景

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Scenario 模块（当前实现）
- `backend/app/models/scenario.py` — Scenario ORM 模型，当前字段结构
- `backend/app/schemas/scenario.py` — Pydantic schemas (Create/Update/Response)
- `backend/app/services/scenario_service.py` — CRUD + skill pin + agent resync 逻辑
- `backend/app/api/scenarios.py` — API 路由
- `frontend/src/pages/admin/scenarios.tsx` — 列表页（需重构为路由跳转）
- `frontend/src/components/admin/scenario-editor.tsx` — 当前 Dialog 编辑器（将废弃）
- `frontend/src/components/admin/scenario-table.tsx` — 表格组件
- `frontend/src/types/scenario.ts` — TypeScript 类型定义
- `frontend/src/hooks/use-scenarios.ts` — TanStack Query hooks
- `frontend/src/api/scenarios.ts` — API 客户端

### 参考实现（全页编辑器模式）
- `frontend/src/pages/admin/hcp-profile-editor.tsx` — HCP 全页编辑器（对标模板）
- `frontend/src/pages/admin/skill-editor.tsx` — Skill 编辑器

### I18N 系统
- `frontend/src/i18n/index.ts` — i18n 配置（命名空间列表）
- `frontend/public/locales/en-US/admin.json` — 英文 admin 翻译
- `frontend/public/locales/zh-CN/admin.json` — 中文 admin 翻译

### 关联实体
- `backend/app/models/scoring_rubric.py` — ScoringRubric 模型
- `backend/app/services/rubric_service.py` — Rubric CRUD
- `backend/app/models/skill.py` — Skill 模型（status: draft/published/archived）
- `frontend/src/hooks/use-rubrics.ts` — Rubric hooks
- `frontend/src/hooks/use-skills.ts` — Skills hooks (usePublishedSkills)

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `hcp-profile-editor.tsx`: 全页编辑器参考模板（Tabs + Form + useParams）
- `useRubrics` / `usePublishedSkills` hooks: 已有的关联数据获取
- `ObjectionList` 组件: 可复用的列表编辑组件
- `ScenarioTable`: 表格组件（需适配 archived 状态显示）
- i18n HttpBackend + LanguageDetector: 已配置的国际化基础设施

### Established Patterns
- 全页编辑器: `useParams` 获取 ID → `useForm` + `zodResolver` → Tabs 分区 → 保存后 navigate 回列表
- TanStack Query hooks per domain: `use-scenarios.ts`, `use-hcp-profiles.ts`
- 状态筛选: `Select` + query params 模式（已有 draft/active 筛选）
- Alembic batch operations for SQLite (Gotcha #1)

### Integration Points
- Router: 需要注册 `/admin/scenarios/:id` 路由
- Scenario model: 需要 Alembic 迁移（删 product/therapeutic_area, 加 tags, skill_id NOT NULL）
- Admin sidebar: 场景管理链接不变
- 关联查询: `selectinload(Scenario.hcp_profile)` → 可能需要 eager load tags

</code_context>

<specifics>
## Specific Ideas

- Editor 对齐 HCP Profile Editor 的交互风格，保持一致性
- 标签系统用于替代固定字段分类，更灵活
- 全局硬编码扫描应覆盖 `PRODUCTS`, `THERAPEUTIC_AREAS`, `SPECIALTIES`, `DIFFICULTIES` 等所有前端硬编码数组
- 一个功能完整交付（含测试）后再开始下一个，确保质量

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope

</deferred>

---

*Phase: 22-scenarios*
*Context gathered: 2026-05-06*

## Plans (12)

| # | Plan File | Status |
|---|-----------|--------|
| 22-01 | 22-01-PLAN.md | Complete |
| 22-02 | 22-02-PLAN.md | Complete |
| 22-03 | 22-03-PLAN.md | Complete |
| 22-04 | 22-04-PLAN.md | Complete |
| 22-05 | 22-05-PLAN.md | Complete |
| 22-06 | 22-06-PLAN.md | Complete |
| 22-07 | 22-07-PLAN.md | Pending |
| 22-08 | 22-08-PLAN.md | Pending |
| 22-09 | 22-09-PLAN.md | Pending |
| 22-10 | 22-10-PLAN.md | Pending |
| 22-11 | 22-11-PLAN.md | Pending |
| 22-12 | 22-12-PLAN.md | Pending |

## Research

<details><summary>Click to expand research notes</summary>

# Phase 22: Scenarios 模块二次重构 - Research

**Researched:** 2026-05-06
**Domain:** Frontend full-page editor refactor, backend schema migration, i18n audit, tag system, state machine
**Confidence:** HIGH

## Summary

Phase 22 is a comprehensive refactoring of the Scenarios module with six interconnected work streams: (1) migrating the dialog-based editor to a full-page editor matching HCP Profile Editor pattern, (2) full frontend i18n audit, (3) replacing fixed `product`/`therapeutic_area` fields with a flexible tags system, (4) extending the state machine to include `archived`, (5) making `skill_id` NOT NULL, and (6) eliminating hardcoded enums via a database configuration table.

The codebase already has clear patterns for all of these — the HCP Profile Editor provides the full-page template, Alembic batch operations are standard for SQLite migrations, and the i18n infrastructure is fully configured. The primary risks are data migration (existing scenarios without skills, converting product/therapeutic_area to tags) and ensuring the i18n audit is truly comprehensive across all modules.

**Primary recommendation:** Execute serially in this order: (1) State machine (lowest risk, small diff), (2) Tags system + migration (backend first), (3) Skill NOT NULL + migration, (4) Full-page editor (frontend), (5) I18N audit (systematic sweep), (6) Global enum config table. Each feature fully tested before proceeding.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions
- D-01: Editor 全页化 — 对齐 HCP Editor 风格. Routes: `/admin/scenarios/new` and `/admin/scenarios/:id`. Single page + Tabs (基本信息 / 关联配置 / 评分规则). Back button top-left. Use `useParams` + `useNavigate`.
- D-02: I18N 全局审计 — All frontend pages/components. Both en-US and zh-CN must be complete. Eliminate ALL hardcoded text.
- D-03: 元数据 → 标签系统 — Delete product/therapeutic_area. Replace with tags (预定义 + 自定义). Admin can predefine tag categories.
- D-04: 状态机完善 — draft -> active -> archived. Archived = read-only, can clone. List page filters include archived.
- D-05: Skill 关联强化 — skill_id NOT NULL. Only published skills can be associated. Existing scenarios without skills need migration handling.
- D-06: 全局硬编码消除 — Database config table for all enums. Admin UI for CRUD. Frontend fetches dynamically.
- D-07: 工作方式约束 — One feature complete (with tests) before starting next. Strictly serial delivery.

### Claude's Discretion
- Tags table design (single JSON vs relation table vs polymorphic tags)
- Data migration strategy (how to convert product/therapeutic_area to tags)
- Migration handling for scenarios without skill_id
- System enum table schema design
- Tab field grouping and layout details within the editor
- E2E test coverage scenarios

### Deferred Ideas (OUT OF SCOPE)
None
</user_constraints>

## Current State Analysis

### Backend Model & Schema

**Current `Scenario` model fields** (`backend/app/models/scenario.py`):
| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| name | String(255) | NOT NULL | |
| description | Text | default="" | |
| product | String(255) | NOT NULL | To be removed (D-03) |
| therapeutic_area | String(255) | default="" | To be removed (D-03) |
| mode | String(20) | default="f2f" | f2f / conference |
| difficulty | String(20) | default="medium" | |
| status | String(20) | default="draft" | Currently only draft/active (D-04 adds archived) |
| hcp_profile_id | String(36) | FK, NOT NULL, indexed | |
| key_messages | Text | default="[]" | JSON array stored as string |
| skill_id | String(36) | FK, nullable, SET NULL | To become NOT NULL (D-05) |
| skill_version_id | String(36) | FK, nullable, SET NULL | Pins to published version |
| rubric_id | String(36) | FK, NOT NULL | Every scenario must have rubric |
| pass_threshold | int | default=70 | |
| created_by | String(36) | FK, NOT NULL | |

**Relationships:** hcp_profile, rubric, skill, skill_version

**Pydantic schemas** (`backend/app/schemas/scenario.py`):
- `ScenarioCreate`: Requires name, product, hcp_profile_id, rubric_id. skill_id optional.
- `ScenarioUpdate`: All fields optional (partial update).
- `ScenarioResponse`: Full model with datetime fields.

[VERIFIED: codebase read]

### Backend Service & API

**Service layer** (`backend/app/services/scenario_service.py`):
- `create_scenario`: Validates HCP profile exists, serializes key_messages to JSON, validates+pins skill version, triggers agent resync
- `get_scenarios`: Paginated list with optional status/mode/search filters, eager-loads HCP profile
- `get_scenario`: Single fetch with eager-load, 404 if not found
- `update_scenario`: Partial update, re-validates skill on change, triggers agent resync
- `delete_scenario`: Hard delete
- `clone_scenario`: Copies all fields, sets status=draft, appends "(Copy)" to name

**API routes** (`backend/app/api/scenarios.py`):
- `POST /scenarios` — Create (admin only, 201)
- `GET /scenarios` — List with filters (admin only)
- `GET /scenarios/active` — Active scenarios for users (authenticated)
- `GET /scenarios/{id}` — Single (authenticated)
- `PUT /scenarios/{id}` — Update (admin only)
- `DELETE /scenarios/{id}` — Delete (admin only, 204)
- `GET /scenarios/{id}/skill` — Get associated skill info
- `POST /scenarios/{id}/clone` — Clone (admin only, 201)

**Key pattern:** Static route `/active` placed BEFORE `/{scenario_id}` (Gotcha #3 compliance).

[VERIFIED: codebase read]

### Frontend Editor (Current Dialog-based)

**File:** `frontend/src/components/admin/scenario-editor.tsx`

**Structure:**
- `Dialog` component with `sm:max-w-2xl max-h-[90vh] overflow-y-auto`
- `react-hook-form` with `zodResolver` for validation
- Form fields in single scrollable column (no tabs)
- Hardcoded constants: `PRODUCTS` (5 items), `THERAPEUTIC_AREAS` (4 items)
- Dependencies: `useHcpProfiles()`, `usePublishedSkills()`, `useRubrics()`
- Sub-components: `ObjectionList` for key messages, `SkillStatusBadge` for archived skill warning

**Hardcoded text in editor:**
- "Name *", "Product *", "Description", "Therapeutic Area", "Assigned HCP *"
- "Mode", "Difficulty", "Skill", "Configure scenario details and scoring rubric"
- "Select product", "Select area", "Select HCP", "Select skill (optional)"
- "No skill", "No published skills available", "This skill is archived"
- Radio labels: "f2f", "conference", "easy", "medium", "hard"

[VERIFIED: codebase read]

### Frontend List Page

**File:** `frontend/src/pages/admin/scenarios.tsx`

**Structure:**
- Status filter (All / Active / Draft) — needs to add "Archived"
- Create button opens dialog (to be changed to navigate)
- `ScenarioTable` component for display
- Delete confirmation dialog
- Clone handler

**ScenarioTable** (`scenario-table.tsx`):
- Columns: Name, Product, HCP (with avatar), Mode, Difficulty, Status, Actions
- Sortable by name/product/difficulty
- Client-side pagination (10 per page)
- Actions dropdown: Edit, Clone, Delete
- Hardcoded column headers: "Name", "Product", "HCP", "Mode", "Difficulty", "Status", "Actions"
- Hardcoded pagination: "Previous", "Next", "Page X of Y"

[VERIFIED: codebase read]

### Reference: HCP Profile Editor Pattern

**File:** `frontend/src/pages/admin/hcp-profile-editor.tsx`

**Key patterns to replicate:**
1. **Route-based:** Uses `useParams<{ id: string }>()` — `id` presence determines new vs edit
2. **Lazy-loaded:** Router entry uses `lazy(() => import(...))`
3. **Route registration:** `hcp-profiles/new` and `hcp-profiles/:id` and `hcp-profiles/:id/edit`
4. **Layout:**
   - Back button (`ArrowLeft` icon) → `navigate("/admin/hcp-profiles")`
   - Title area with context (new/edit + name)
   - Save button in header (not footer)
   - `Form` component wraps entire `Tabs` (state persists across tab switches)
5. **Tabs:** Uses `Tabs/TabsList/TabsTrigger/TabsContent` from shadcn
6. **Form:** `useForm` + `zodResolver`, `Form` context wrapper, `FormField/FormItem/FormLabel/FormControl/FormMessage`
7. **Data loading:** `useHcpProfile(id)` — shows loading spinner if not new and still loading
8. **Submission:** Create → navigate to list. Update → navigate to list.
9. **Cards:** Each section wrapped in `Card/CardHeader/CardTitle/CardContent`

**Hardcoded constants found in HCP editor:**
- `SPECIALTIES` array (9 items)
- `DIFFICULTIES` array (3 items)
- Multiple hardcoded labels: "Name *", "Specialty *", "Hospital", "Title", "Difficulty", "Select specialty"

[VERIFIED: codebase read]

### Router Pattern

**File:** `frontend/src/router/index.tsx`

**Pattern for new routes:**
```typescript
// 1. Add lazy import at top
const ScenarioEditorPage = lazy(() => import("@/pages/admin/scenario-editor"));

// 2. Add route entries under AdminRoute > /admin children
{ path: "scenarios", element: <SuspensePage><ScenariosPage /></SuspensePage> },
{ path: "scenarios/new", element: <SuspensePage><ScenarioEditorPage /></SuspensePage> },
{ path: "scenarios/:id", element: <SuspensePage><ScenarioEditorPage /></SuspensePage> },
```

Current scenarios route is just: `{ path: "scenarios", element: <SuspensePage><ScenariosPage /></SuspensePage> }`

[VERIFIED: codebase read]

### I18N Current Coverage

**i18n infrastructure:** Fully configured with `i18next-http-backend` + `LanguageDetector` + `react-i18next`. Namespaces: common, auth, nav, dashboard, training, coach, admin, scoring, analytics, conference, skill, voice, meta-skill.

**admin.json coverage for scenarios:**
- en-US: `scenarios.*` section has 18 keys (title, createButton, save, etc.)
- zh-CN: `scenarios.*` section mirrors en-US with Chinese translations

**Gaps found (hardcoded text needing i18n):**

In `scenario-editor.tsx`:
- "Name *", "Product *", "Description", "Therapeutic Area", "Assigned HCP *", "Mode", "Difficulty", "Skill"
- "Configure scenario details and scoring rubric"
- "Select product", "Select area", "Select HCP", "Select skill (optional)"
- "No skill", "No published skills available", "This skill is archived"

In `scenario-table.tsx`:
- Column headers: "Name", "Product", "HCP", "Mode", "Difficulty", "Status", "Actions"
- Action items: "Edit", "Clone", "Delete"
- Pagination: "Previous", "Next", "Page X of Y"

In `hcp-profile-editor.tsx`:
- "Name *", "Specialty *", "Hospital", "Title", "Difficulty", "Select specialty"
- Tab labels use i18n but some form labels do not

In `hcp-editor.tsx`:
- Same SPECIALTIES/DIFFICULTIES constants duplicated

In `reports.tsx`:
- Hardcoded product values: "Zanubrutinib", "Tislelizumab", "Pamiparib"
- Some BU filters use i18n defaultValues but product values are raw strings

[VERIFIED: codebase grep + read]

### Hardcoded Enums Found

| Location | Constant | Values |
|----------|----------|--------|
| `scenario-editor.tsx:37` | PRODUCTS | Tislelizumab, Zanubrutinib, Pamiparib, Lifirafenib, Ociperlimab |
| `scenario-editor.tsx:45` | THERAPEUTIC_AREAS | Oncology, Hematology, Immunology, Solid Tumors |
| `hcp-profile-editor.tsx:44` | SPECIALTIES | Oncology, Hematology, Immunology, Neurology, Cardiology, Endocrinology, Dermatology, Gastroenterology, General Practice |
| `hcp-profile-editor.tsx:56` | DIFFICULTIES | easy, medium, hard |
| `hcp-editor.tsx:32` | SPECIALTIES | Same 9 items (DUPLICATE) |
| `hcp-editor.tsx:44` | DIFFICULTIES | Same 3 items (DUPLICATE) |
| `reports.tsx:207-209` | (inline) | Zanubrutinib, Tislelizumab, Pamiparib |
| `reports.tsx:167-175` | (inline) | Oncology, Hematology, Immunology (BU filter) |

**Additional hardcoded values:**
- `scenario.mode`: "f2f" / "conference" — used in multiple places
- `scenario.status`: "draft" / "active" — used in service, schemas, table
- `scenario.difficulty`: "easy" / "medium" / "hard" — used in schema, editor, table

[VERIFIED: codebase grep]

### Alembic Migration Pattern

**Key patterns observed:**
1. **Batch operations for SQLite** (Gotcha #1): All `ALTER TABLE` wrapped in `with op.batch_alter_table(...) as batch_op:`
2. **`render_as_batch=True`** configured in `alembic/env.py` for both offline and online modes
3. **Column additions:** `batch_op.add_column(sa.Column(...))`
4. **Foreign key management:** Named constraints, `ondelete="SET NULL"` or `"CASCADE"`
5. **Server defaults:** `server_default=sa.text("NULL")` or `sa.text("'value'")`
6. **Table creation:** `op.create_table(...)` for new tables (no batch needed)

**For this phase, migrations needed:**
- Remove `product` column, remove `therapeutic_area` column
- Add `tags` column (Text, JSON array) or create `scenario_tags` table
- Add `status` support for "archived" (no schema change needed — just string value)
- Change `skill_id` from nullable to NOT NULL (requires handling existing NULLs)

[VERIFIED: codebase read]

## Key Findings

### Dependencies & Integration Points

1. **Scoring Feedback page** (`/user/scoring/:sessionId`): Displays scenario product/mode — will need adaptation if product is removed
2. **Training page** (`/user/training`): Shows scenarios with product info for MR selection
3. **Conference session**: References scenario mode
4. **Agent sync service**: Triggers on skill assignment change — no change needed
5. **Coaching session model**: References `scenario_id` — no schema change needed
6. **Reports/Analytics**: Filter by product/BU — will need to use tags or different grouping
7. **`GET /scenarios/active`**: Public endpoint used by MR training flow — must maintain response compatibility or update consumer

### Risk Areas

1. **skill_id NOT NULL migration**: Existing scenarios with `skill_id=NULL` will fail constraint. Strategy needed:
   - Option A: Require admin to manually assign skills before migration
   - Option B: Create a "default" skill and assign to orphans
   - Option C: Two-step migration (add constraint in code first, migration later)
   
2. **product/therapeutic_area removal**: These fields are used in:
   - Frontend display (scenario cards, tables, filters)
   - Backend service (no filter by product currently, but future analytics might)
   - Test fixtures (many tests reference "Tislelizumab", "Oncology")
   - Reports page (product filter dropdown)

3. **API contract breaking change**: Removing `product`/`therapeutic_area` from response and adding `tags` is a breaking change. All frontend consumers must be updated atomically.

4. **i18n completeness**: The audit scope is "all frontend modules" — this is large. Risk of missing edge cases in test files, error messages, and conditional renders.

### Reusable Patterns

1. **Full-page editor template**: Copy from `hcp-profile-editor.tsx` — routing, tabs, form, save flow
2. **TanStack Query hooks**: Follow `use-scenarios.ts` pattern for new endpoints
3. **ObjectionList component**: Already used for key_messages, reusable for tags input
4. **Badge styling**: `DIFFICULTY_STYLES` in scenario-table.tsx for status/tag badges
5. **Alembic batch_alter_table**: Standard pattern in all existing migrations
6. **ServiceConfig model**: Pattern for DB-stored configuration (adapt for enum management)

## Architecture Patterns

### Recommended Project Structure for New Files

```
backend/
├── app/models/system_enum.py          # New: SystemEnum model
├── app/schemas/system_enum.py         # New: Pydantic schemas
├── app/services/system_enum_service.py # New: CRUD service
├── app/api/system_enums.py            # New: API routes
├── alembic/versions/
│   ├── xxx_add_system_enums_table.py
│   ├── xxx_scenario_tags_migration.py
│   └── xxx_skill_id_not_null.py

frontend/
├── src/pages/admin/scenario-editor.tsx  # New: Full-page editor
├── src/types/system-enum.ts             # New: TypeScript types
├── src/api/system-enums.ts              # New: API client
├── src/hooks/use-system-enums.ts        # New: TanStack Query hooks
```

### Pattern: System Enum Table Design

```python
# Recommended schema for system_enums table
class SystemEnum(Base, TimestampMixin):
    __tablename__ = "system_enums"
    
    category: Mapped[str] = mapped_column(String(50), nullable=False, index=True)
    # e.g., "product", "therapeutic_area", "specialty", "difficulty"
    value: Mapped[str] = mapped_column(String(255), nullable=False)
    label_en: Mapped[str] = mapped_column(String(255), nullable=False)
    label_zh: Mapped[str] = mapped_column(String(255), default="")
    sort_order: Mapped[int] = mapped_column(default=0)
    is_active: Mapped[bool] = mapped_column(default=True)
    
    __table_args__ = (
        UniqueConstraint("category", "value", name="uq_system_enum_category_value"),
    )
```

### Pattern: Scenario Tags (JSON Array Approach)

```python
# In Scenario model — simplest approach, avoids join table
tags: Mapped[str] = mapped_column(Text, default="[]")  # JSON array of strings
```

Alternative: Many-to-many with a `Tag` model and junction `scenario_tags` table. This allows better querying but adds complexity. Given the existing pattern of JSON arrays for `key_messages`, the JSON approach is consistent.

### Pattern: State Machine Validation

```python
# In scenario_service.py
VALID_TRANSITIONS: dict[str, set[str]] = {
    "draft": {"active"},
    "active": {"archived"},
    # No transitions FROM archived (except clone creates a new draft)
}

async def transition_scenario_status(
    db: AsyncSession, scenario_id: str, new_status: str
) -> Scenario:
    scenario = await get_scenario(db, scenario_id)
    allowed = VALID_TRANSITIONS.get(scenario.status, set())
    if new_status not in allowed:
        bad_request(f"Cannot transition from {scenario.status} to {new_status}")
    scenario.status = new_status
    await db.flush()
    await db.refresh(scenario)
    return scenario
```

### Anti-Patterns to Avoid
- **Direct status string assignment without validation**: Always go through the transition function
- **Removing DB columns before frontend is updated**: Deploy frontend changes first, then migration
- **Hardcoding new enum values**: All new enums must come from system_enums table
- **Inline tags storage without index considerations**: JSON columns can't be efficiently queried in SQLite; keep tag search in-memory or add a separate index table later

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Form validation | Manual validation | zod + react-hook-form + zodResolver | Already in use, proven pattern |
| State management | Custom state machine lib | Simple dict + validation function | Small enough, Skill model already demonstrates this |
| Tag input UI | Custom tag picker from scratch | Adapt ObjectionList or use cmdk/command palette | Existing components handle list editing |
| i18n extraction | Manual file scanning | grep + systematic page-by-page audit | Comprehensive grep catches what manual review misses |
| Migration rollback | Custom data backup | Alembic downgrade() | Standard tooling |

## Common Pitfalls

### Pitfall 1: SQLite ALTER COLUMN Limitations
**What goes wrong:** Attempting to change nullable=True to nullable=False on an existing column with NULL values
**Why it happens:** SQLite doesn't support ALTER COLUMN directly; batch mode recreates the table
**How to avoid:** (1) UPDATE all NULL values FIRST, (2) THEN alter column in batch mode
**Warning signs:** Migration fails with "NOT NULL constraint failed"

### Pitfall 2: Breaking API Contract
**What goes wrong:** Removing `product`/`therapeutic_area` from response while frontend still expects them
**Why it happens:** Backend and frontend deployed out of sync
**How to avoid:** Add `tags` field first (additive), update frontend consumers, THEN remove old fields
**Warning signs:** TypeScript compile errors, 500 errors from Pydantic validation

### Pitfall 3: i18n Key Mismatches
**What goes wrong:** en-US has a key that zh-CN doesn't, or vice versa
**Why it happens:** Adding keys to one file but forgetting the other
**How to avoid:** Always add keys to BOTH locale files simultaneously. Run a diff check.
**Warning signs:** Fallback text showing in UI, `defaultValue` props masking missing keys

### Pitfall 4: Test Fixtures Referencing Removed Fields
**What goes wrong:** Tests fail because they create scenarios with `product: "Tislelizumab"`
**Why it happens:** Test data mirrors old schema
**How to avoid:** Update all test fixtures AFTER schema migration, grep for removed field names
**Warning signs:** pytest/vitest failures mentioning "unexpected field"

### Pitfall 5: Eager-load Chain for Tags
**What goes wrong:** N+1 queries when displaying scenario list with tags
**Why it happens:** If using a join table for tags, forgetting `selectinload`
**How to avoid:** Use JSON array in column (no join needed) OR add `selectinload(Scenario.tags)` to list query
**Warning signs:** Slow list page, many SQL queries in logs

## Recommendations

### Suggested Implementation Order

Based on dependency analysis and risk minimization:

1. **D-04: State machine** (draft -> active -> archived)
   - Smallest change, no schema migration needed (status is already a string field)
   - Add `VALID_TRANSITIONS` dict to service
   - Add `archived` to frontend status filter
   - Block edits on archived scenarios
   - Add archive confirmation dialog

2. **D-06: System enums table** (foundation for D-03)
   - Create `system_enums` model + migration
   - CRUD service + API
   - Seed with current hardcoded values (products, therapeutic_areas, specialties, difficulties)
   - Build admin management UI

3. **D-03: Tags system** (depends on D-06 for predefined tags)
   - Add `tags` column to Scenario model (JSON array)
   - Write data migration: convert existing product/therapeutic_area to tags
   - Keep old columns temporarily (additive change)
   - Update frontend to use tags
   - Remove old columns in follow-up migration

4. **D-05: Skill NOT NULL** (data migration risk)
   - First: audit which scenarios have NULL skill_id
   - Migration: either (a) require admin action first, or (b) assign a sentinel/default skill
   - Alter column to NOT NULL
   - Update frontend: make skill required in form validation

5. **D-01: Editor full-page** (biggest frontend change)
   - Create `scenario-editor.tsx` page component
   - Register new routes in router
   - Implement Tabs layout (基本信息 / 关联配置 / 评分规则)
   - Use new system_enums API for dynamic dropdowns
   - Update scenarios list page to navigate instead of open dialog
   - Remove old dialog-based editor

6. **D-02: I18N global audit** (sweep, best done after editor is stable)
   - Systematic module-by-module scan
   - Add missing keys to both locale files
   - Replace all hardcoded text with t() calls
   - Verify no defaultValue props remain in production code

### Migration Strategy

**For product/therapeutic_area -> tags:**
```python
# Data migration step
def upgrade():
    # 1. Add tags column
    with op.batch_alter_table("scenarios") as batch_op:
        batch_op.add_column(sa.Column("tags", sa.Text(), server_default="[]"))
    
    # 2. Migrate data: combine product + therapeutic_area into tags JSON
    conn = op.get_bind()
    scenarios = conn.execute(sa.text("SELECT id, product, therapeutic_area FROM scenarios"))
    for row in scenarios:
        tags = []
        if row.product:
            tags.append(f"product:{row.product}")
        if row.therapeutic_area:
            tags.append(f"area:{row.therapeutic_area}")
        conn.execute(
            sa.text("UPDATE scenarios SET tags = :tags WHERE id = :id"),
            {"tags": json.dumps(tags), "id": row.id}
        )
    
    # 3. Drop old columns (in a SEPARATE migration after frontend is updated)
```

**For skill_id NOT NULL:**
```python
def upgrade():
    # 1. Check for NULL skill_ids
    conn = op.get_bind()
    nulls = conn.execute(sa.text("SELECT COUNT(*) FROM scenarios WHERE skill_id IS NULL")).scalar()
    if nulls > 0:
        # Option: fail migration with helpful message
        raise Exception(f"{nulls} scenarios have no skill_id. Assign skills first via admin UI.")
    
    # 2. Alter column
    with op.batch_alter_table("scenarios") as batch_op:
        batch_op.alter_column("skill_id", nullable=False)
```

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | JSON array for tags is preferable to a join table given existing key_messages pattern | Architecture Patterns | Medium — if complex tag queries needed later, would need refactor |
| A2 | System enum values use category+value composite key | Architecture Patterns | Low — standard pattern, easy to adjust |
| A3 | Reports page product filter can be adapted to use tags or system_enums | Risk Areas | Medium — may need additional reports refactoring |

## Open Questions

1. **Existing scenarios with NULL skill_id**
   - What we know: Some scenarios may exist without skills (created before skill feature)
   - What's unclear: How many? Is there a "default skill" to assign?
   - Recommendation: Add admin UI warning/batch-assign before running NOT NULL migration

2. **Tag display format in MR-facing pages**
   - What we know: Product was prominently displayed in scenario cards
   - What's unclear: How should tags appear in training selection UI?
   - Recommendation: Show as badges, filter by tag category

3. **Reports page dependency on product field**
   - What we know: Reports page has hardcoded product filter (Zanubrutinib, Tislelizumab, Pamiparib)
   - What's unclear: Should reports use tags for filtering, or system_enums directly?
   - Recommendation: Use system_enums API for product filter, derive from scenario tags for analytics

## Project Constraints (from CLAUDE.md)

- **Async everywhere**: All DB operations async, AsyncSession
- **Pydantic v2**: `model_config = ConfigDict(from_attributes=True)`
- **Route ordering**: Static paths before parameterized (`/active` before `/{id}`)
- **Create returns 201**, Delete returns 204
- **Service layer** = business logic, routers = HTTP only
- **No raw SQL** in application code (OK in Alembic migrations)
- **NEVER modify schema without Alembic migration**
- **npm ci** not npm install
- **TypeScript strict: true** — no `any`, no unused variables
- **TanStack Query hooks** per domain
- **Conventional commits**: feat:, fix:, docs:, test:
- **Pre-commit**: ruff check + ruff format + pytest (backend), tsc -b + build (frontend)
- **Alembic env.py must import all models** (add new SystemEnum model)

## Sources

### Primary (HIGH confidence)
- Codebase direct reads: scenario model, schemas, service, API, frontend components, router, i18n config, migrations
- All file paths verified via Read tool

### Secondary (MEDIUM confidence)
- Architecture recommendations based on established patterns in the same codebase (HCP editor, Skill model VALID_TRANSITIONS, ServiceConfig table)

### Tertiary (LOW confidence)
- None — all findings from direct codebase analysis

## Metadata

**Confidence breakdown:**
- Current state analysis: HIGH — direct file reads
- Architecture patterns: HIGH — derived from existing codebase patterns
- Migration strategy: MEDIUM — data migration specifics depend on current DB state
- Pitfalls: HIGH — observed from existing gotcha list and migration history

**Research date:** 2026-05-06
**Valid until:** 2026-06-06 (stable internal codebase, no external dependency drift)

</details>

## Verification

<details><summary>Click to expand verification report</summary>

# Phase 22: Scenarios Module Refactor Verification Report

**Phase Goal:** Scenarios module second refactor -- Editor full-page, I18N complete, metadata to tags system, state machine enhancement, skill association enforcement, global hardcoded elimination
**Verified:** 2026-05-06T10:30:00Z
**Status:** gaps_found
**Re-verification:** No -- initial verification

## Goal Achievement

### Observable Truths

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | State machine enforces draft -> active -> archived transitions via dedicated endpoint | FAILED | Backend has no VALID_TRANSITIONS, no transition endpoint, no archived enforcement. Frontend types lack "archived" status. |
| 2 | System enums table replaces all hardcoded frontend constants with DB-driven values | FAILED | Entire system_enums module missing (model, service, API, frontend hooks, admin page) |
| 3 | Scenario model uses tags JSON array instead of product/therapeutic_area columns | FAILED | Backend model still has product/therapeutic_area. Tags field absent from model, schemas, and frontend types. Migration file exists but code was reverted. |
| 4 | skill_id is NOT NULL on Scenario model with RESTRICT on delete | FAILED | Model still has nullable skill_id with SET NULL. Migration file exists but code contradicts it. |
| 5 | Full-page route-based scenario editor replaces Dialog editor | PARTIAL | Full-page editor exists at pages/admin/scenario-editor.tsx with correct routes registered. BUT old Dialog editor still exists at components/admin/scenario-editor.tsx and scenarios.tsx still imports and uses it. |
| 6 | I18N audit eliminates all hardcoded text from frontend | PARTIAL | Plan 06 succeeded for non-scenario pages (reports, rubrics, settings, users, hcp-editor). BUT scenario module files (table, list page) retain hardcoded text. New editor uses defaultValue fallbacks because locale keys were never added. |

**Score:** 2/6 truths verified (partial credit for truths 5 and 6 which are partially achieved)

### Required Artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `backend/app/models/scenario.py` | tags column, skill_id NOT NULL, no product/therapeutic_area | STUB | Still has old schema (product, therapeutic_area, nullable skill_id) |
| `backend/app/services/scenario_service.py` | VALID_TRANSITIONS, transition_status(), tags serialization | STUB | No state machine logic, still references product/therapeutic_area in clone |
| `backend/app/api/scenarios.py` | /transition endpoint, tags in ScenarioOut | STUB | Old ScenarioOut with product field, no transition endpoint |
| `backend/app/schemas/scenario.py` | tags field, required skill_id, no status in Update | STUB | Old schema with product, nullable skill_id, status in Update |
| `backend/app/models/system_enum.py` | SystemEnum ORM model | MISSING | File does not exist |
| `backend/app/services/system_enum_service.py` | CRUD service | MISSING | File does not exist |
| `backend/app/api/system_enums.py` | API router | MISSING | File does not exist |
| `backend/alembic/versions/s22b_scenario_tags_migration.py` | Tags data migration | VERIFIED | File exists with correct upgrade/downgrade logic |
| `backend/alembic/versions/s22c_skill_id_not_null.py` | Skill NOT NULL migration | VERIFIED | File exists with pre-check and alter column |
| `frontend/src/pages/admin/scenario-editor.tsx` | Full-page editor with tabs | VERIFIED | 672-line component with tabs, form, tag picker, skill selector |
| `frontend/src/router/index.tsx` | scenarios/new and scenarios/:id routes | VERIFIED | Both routes registered with lazy import |
| `frontend/src/types/scenario.ts` | tags: string[], skill_id: string, status includes archived | STUB | Still has old types (product, therapeutic_area, nullable skill_id, no archived) |
| `frontend/src/components/admin/scenario-table.tsx` | Tags column, archived styling, navigate on edit | STUB | Still shows Product column, hardcoded text, no archived handling |
| `frontend/src/pages/admin/scenarios.tsx` | Navigate to routes, no Dialog usage | STUB | Still uses Dialog-based ScenarioEditor import |
| `frontend/src/components/admin/scenario-editor.tsx` | DELETED (old Dialog editor) | EXISTS (should not) | Old Dialog editor still present |
| `frontend/src/hooks/use-scenarios.ts` | useTransitionScenarioStatus hook | STUB | Hook not present |
| `frontend/src/pages/admin/system-enums.tsx` | Admin enum management page | MISSING | File does not exist |
| `frontend/src/hooks/use-system-enums.ts` | useSystemEnums hook | MISSING | File does not exist |

### Key Link Verification

| From | To | Via | Status | Details |
|------|----|-----|--------|---------|
| scenario-editor.tsx (page) | router | lazy import + route registration | WIRED | Routes at scenarios/new and scenarios/:id registered |
| scenario-editor.tsx (page) | useScenario hook | import + useScenario(id) | WIRED | Hook call present and functional |
| scenarios.tsx (list page) | scenario-editor.tsx (page) | navigate("/admin/scenarios/new") | NOT_WIRED | List page still uses Dialog pattern, does not navigate |
| scenario-table.tsx | scenario-editor.tsx (page) | useNavigate to /:id | NOT_WIRED | Table still uses onEdit callback, no useNavigate |
| scenarios.tsx | transition API | useTransitionScenarioStatus | NOT_WIRED | Hook does not exist |
| scenario model | tags column | ORM mapped_column | NOT_WIRED | Model lacks tags field |
| scenario model | skill_id NOT NULL | ORM mapped_column nullable=False | NOT_WIRED | Model still nullable=True |

### Data-Flow Trace (Level 4)

| Artifact | Data Variable | Source | Produces Real Data | Status |
|----------|--------------|--------|-------------------|--------|
| scenario-editor.tsx (page) | scenario | useScenario(id) -> API | Yes (existing API works) | FLOWING (for existing fields) |
| scenario-editor.tsx (page) | tags | form.watch("tags") | Hardcoded PREDEFINED_TAGS constant | STATIC -- no system_enums API |
| scenario-table.tsx | scenarios | useScenarios -> API | Yes (existing product field) | FLOWING (but for wrong schema) |

### Behavioral Spot-Checks

| Behavior | Command | Result | Status |
|----------|---------|--------|--------|
| Backend has transition endpoint | grep "transition" backend/app/api/scenarios.py | Not found | FAIL |
| System enums model exists | ls backend/app/models/system_enum.py | Not found | FAIL |
| Scenario model has tags field | grep "tags" backend/app/models/scenario.py | Not found | FAIL |
| Full-page editor file exists | ls frontend/src/pages/admin/scenario-editor.tsx | Found (672 lines) | PASS |
| Routes registered | grep "scenarios/:id" frontend/src/router/index.tsx | Found | PASS |
| Old editor deleted | ls frontend/src/components/admin/scenario-editor.tsx | Still exists | FAIL |

### Requirements Coverage

No formal requirements mapped to phase 22 in REQUIREMENTS.md (phase was added ad-hoc).

### Anti-Patterns Found

| File | Line | Pattern | Severity | Impact |
|------|------|---------|----------|--------|
| frontend/src/pages/admin/scenario-editor.tsx | 46-49 | PREDEFINED_TAGS hardcoded constant | Warning | Tags come from constants, not system_enums API |
| frontend/src/pages/admin/scenario-editor.tsx | 315-328 | Hardcoded mode/difficulty radio arrays | Warning | Not driven by system_enums |
| frontend/src/pages/admin/scenario-editor.tsx | 27 occurrences | defaultValue in t() calls | Warning | Locale keys not in JSON files |
| frontend/src/pages/admin/scenarios.tsx | 22 | Import of deleted component (ScenarioEditor from Dialog) | Blocker | List page uses old Dialog flow |
| frontend/src/components/admin/scenario-table.tsx | 88-121 | Hardcoded English text in column headers | Warning | I18N incomplete |
| frontend/src/components/admin/scenario-table.tsx | 192-203 | Hardcoded "Edit"/"Clone"/"Delete" text | Warning | I18N incomplete |
| backend/app/models/scenario.py | 17-18 | product/therapeutic_area columns (should be removed) | Blocker | Schema contradicts planned migration |
| backend/app/models/scenario.py | 27-29 | skill_id nullable=True (should be NOT NULL) | Blocker | Schema contradicts planned migration |
| backend/alembic/versions/s22b_scenario_tags_migration.py | 20 | down_revision: "ed6e59a95958" | Warning | May conflict with migration chain |
| backend/alembic/versions/s22c_skill_id_not_null.py | 16 | down_revision: "q20a_add_dry_run_tables" | Warning | Both migrations have different down_revisions -- chain conflict |

### Human Verification Required

1. **Full-page editor renders correctly**
   - **Test:** Navigate to /admin/scenarios/new in browser
   - **Expected:** Editor page loads with 3 tabs (Basic Info, Linked Config, Scoring Rules), back button, save button
   - **Why human:** Requires running dev server to verify React rendering and routing

2. **Language switching works for cleaned pages**
   - **Test:** Switch language to zh-CN on admin reports, rubrics, settings pages
   - **Expected:** All text displays in Chinese with no raw i18n keys visible
   - **Why human:** i18n runtime behavior requires browser execution and visual inspection

### Gaps Summary

**Root Cause:** The phase execution used worktree agents that had conflicts. Plans 01-05 made changes but subsequent plans (or manual operations) reverted critical files. The final restore commit (`68e315d`) recovered only the full-page editor component, routes, migrations, and planning files -- but did NOT restore changes to:

- Backend model/schema/service/API (still in pre-phase-22 state)
- Frontend types (still in pre-phase-22 state)
- Frontend scenario-table and scenarios list page (still uses old patterns)
- Old Dialog editor (should be deleted but still exists)
- System enums module (entire module missing)

**What survived:**
1. Full-page scenario editor component (pages/admin/scenario-editor.tsx) -- GOOD
2. Router registration for /admin/scenarios/new and /admin/scenarios/:id -- GOOD
3. Migration files (s22b tags, s22c skill NOT NULL) -- GOOD but disconnected from model
4. Plan 06 i18n cleanup on non-scenario pages (reports, rubrics, settings, users, hcp-editor, login, dashboard) -- GOOD

**What was lost (must be re-implemented):**
1. Backend state machine (D-04): VALID_TRANSITIONS, transition endpoint, archived guard
2. Backend tags migration code in model/schema/service (D-03)
3. Backend skill_id NOT NULL in model/schema (D-05)
4. System enums entire module (D-06)
5. Frontend type updates (tags, archived, required skill_id)
6. Scenario table updates (tags column, archived styling, navigate on edit)
7. Scenarios list page wiring (use routes instead of Dialog)
8. Delete old Dialog editor
9. I18n keys for scenario module in locale JSON files

**Migration chain issue:** The two surviving migrations (s22b, s22c) have different `down_revision` values and may conflict with the current Alembic HEAD. They need to be verified against the current migration chain before running.

---

_Verified: 2026-05-06T10:30:00Z_
_Verifier: Claude (gsd-verifier)_

</details>

