# Phase 24: 1 Session Skill Agent Focus Skill Instruction Agent Session 

> Auto-generated from [`.planning/phases/24-1-session-skill-agent-focus-skill-instruction-agent-session-`](../blob/main/.planning/phases/24-1-session-skill-agent-focus-skill-instruction-agent-session-)  
> Last synced: 2026-07-27

## Context & Decisions

# Phase 24: 用户评估模块重构 - Context

**Gathered:** 2026-05-13
**Status:** Ready for planning

<domain>
## Phase Boundary

两大核心改进：
1. **Session 中 Skill Focus** — 在培训 session 过程中，Agent 动态聚焦当前 Skill SOP 内容，通过 session 级 instruction 注入（不修改 Agent 定义），有效性仅限当前培训 session。包括 SOP 进度跟踪和分级偏题处理。
2. **Session 后评估重构** — 统一使用 Azure Content Understanding 评估所有维度（替代现有 LLM scoring_engine）。内容评估走 CU（transcript JSON 输入），语音评估走 CU（音频输入）。分层合并为综合评分。

</domain>

<decisions>
## Implementation Decisions

### Session 级 Instruction 注入机制
- **D-01:** 使用 Azure Foundry Thread 级 `additional_instructions` 注入 Skill Focus 指令。创建 conversation thread 时传入，仅影响当前 thread，Agent 定义不变。
- **D-02:** 注入内容为 Skill SOP 全文 + Focus 约束指令。将完整 Skill SOP 内容放入 additional_instructions，附加"仅围绕此 SOP 内容讨论"的约束。
- **D-03:** Thread ID 绑定保证运行时隔离（新 session = 新 thread），同时在 DB 中记录每个 session 的 `focus_instruction` 快照，便于审计和重放。

### Skill Focus 指令设计
- **D-04:** 分级偏题处理 — 轻微偏离（仍与产品/治疗领域相关）用温和引导回 SOP；完全无关话题（闲聊天气等）用硬性阻断（"我们今天专注于 XX 主题"）。
- **D-05:** 动态 SOP 进度感知 — 后端跟踪当前 SOP 步骤，每次 run 的 additional_instructions 包含"当前应在步骤 X，应引导用户讨论 XX"提示。
- **D-06:** SOP 进度跟踪方式 — 每次用户发消息后，用 LLM 分析对话历史与 SOP 步骤的匹配度，确定当前所在步骤。每次 run 会多一个 LLM 调用判断进度。

### Azure CU 统一评估
- **D-07:** 完全替代现有 LLM scoring_engine.py — 所有评分（内容+语音）统一走 Azure Content Understanding。废弃 scoring_engine 的 LLM 评分 prompt 逻辑。
- **D-08:** 评估维度从 ScoringRubric 动态读取 — 复用 Phase 21 的 Rubric 动态维度系统。Rubric 中同时定义内容维度和语音维度。
- **D-09:** Rubric 保存时预创建 CU Custom Analyzer — 管理员保存 Rubric 时同步创建/更新对应的 CU Analyzer（包含 fieldSchema 和评分 prompt）。Session 结束时直接调用已有 analyzer。
- **D-10:** 分开两次 CU 调用 — 内容评估传 transcript JSON 给 CU content analyzer；语音评估传音频文件给 CU voice analyzer。结果分别返回后合并。

### 评分合并策略
- **D-11:** 分层合并 — 先分别计算内容维度总分和语音维度总分，再按大类权重（如内容 60% + 语音 40%）加权合并为综合分。
- **D-12:** 大类权重在 ScoringRubric 中配置 — 扩展 Rubric 模型新增 `content_weight` 和 `voice_weight` 字段（默认 60:40），管理员可按 Rubric 自定义。

### 多模式评估策略
- **D-13:** 纯文本 session — 仅做内容评估（输入为对话 messages），无语音评估。最终评分仅含内容维度。
- **D-14:** 语音/数字人 session — CU 重新转录音频获得 transcript 用于内容评估，同时音频文件用于语音评估。双维度评分。
- **D-15:** 文本内容覆盖率是核心指标 — 无论何种模式，key messages 是否完整传递都必须评估。语音 session 通过 CU 转录后同样检查内容覆盖完整性。
- **D-16:** 语音转文本统一用 CU 重新转录 — 不依赖会话中的实时 transcript（Voice Live 的实时转录），确保评估质量一致性。

### Claude's Discretion
- CU Custom Analyzer 的具体 fieldSchema 定义
- SOP 进度判断 LLM prompt 的具体设计
- Focus 指令的具体措辞模板
- 分级偏题处理的边界判定逻辑
- DB 中 focus_instruction 快照的存储格式
- CU Analyzer 创建/更新的具体 API 调用实现
- 评分结果延迟展示的 UI 处理（loading 状态）
- 旧 scoring_engine 代码的迁移/废弃策略

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Skill 注入与管理
- `backend/app/services/skill_manager.py` — SkillManager.compose_instructions() 实现，Skill 加载和注入模式
- `backend/app/services/prompt_builder.py` — build_skill_augmented_instructions() 当前 Skill 注入入口
- `backend/app/services/agent_sync_service.py:710-770` — 当前 agent 创建时 Skill 注入流程

### 评分系统（将被重构）
- `backend/app/services/scoring_service.py` — 当前评分编排服务
- `backend/app/services/scoring_engine.py` — LLM 评分 prompt 构建（将被 CU 替代）
- `backend/app/services/voice_scoring_service.py` — 当前语音评分 mock 实现
- `backend/app/models/scoring_rubric.py` — ScoringRubric 模型（动态维度）

### Azure Content Understanding
- `backend/app/services/agents/adapters/azure_content.py` — 现有 CU adapter（文档分析，需扩展为语音/文本评估）

### Session 服务
- `backend/app/services/session_service.py` — Session 生命周期管理
- `backend/app/api/sessions.py:308-329` — 当前音频上传和语音评分触发逻辑
- `backend/app/models/session.py` — Session 模型（voice_score_status 字段）

### Phase 21 评分重构
- `.planning/phases/21-scoring-criteria-refactor/21-CONTEXT.md` — Rubric 作为评分唯一权威来源的决策

### Phase 23 统一会话
- `.planning/phases/23-complete-training-session-with-digital-human-full-implementa/23-CONTEXT.md` — 双维度评分、异步评价、音频存储的决策

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `SkillManager.compose_instructions()` — Skill 内容注入 agent instructions 的成熟模式
- `load_skill_for_scenario()` — 从 DB 加载 Scenario 关联 Skill 的逻辑
- `VoiceScoringBackend` Protocol — 可插拔的语音评分后端接口
- `save_voice_score_details()` — 评分结果保存到 ScoreDetail 的模式
- `AzureContentUnderstandingAdapter` — CU REST API 的 submit-then-poll 模式
- `ScoringRubric` model — 已有 `dimensions` JSON 字段支持动态维度

### Established Patterns
- 异步后台任务模式：`trigger_voice_scoring()` 使用独立 DB session 的 durable task
- 可插拔后端 Protocol 模式：`VoiceScoringBackend` Protocol + Factory
- Agent sync with skill: `build_skill_augmented_instructions()` → `SkillManager.compose_instructions()`
- Session 状态机: created → in_progress → completed → scored
- ScoreDetail category 区分: 'content' vs 'voice'

### Integration Points
- Session 创建时：需新增 Thread 创建 + additional_instructions 注入
- 每次用户消息后：需新增 LLM 进度判断 + 更新 run 的 additional_instructions
- Session 结束时：需替换 scoring_engine 调用为两次 CU 调用
- Rubric 保存时：需新增 CU Analyzer 同步创建/更新
- ScoringRubric 模型：需新增 content_weight/voice_weight 字段
- CoachingSession 模型：需新增 focus_instruction 字段

</code_context>

<specifics>
## Specific Ideas

- 文本内容覆盖完整性是最重要的评估指标 — 无论什么模式，key messages 传递情况必须评估
- 语音 session 统一用 CU 重新转录音频（不用实时 transcript），保证评估质量一致
- Agent 定义（Azure Foundry 上的 agent）完全不修改，Skill Focus 指令仅通过 Thread 级 additional_instructions 注入
- SOP 进度是动态的，通过 LLM 分析对话确定当前步骤，agent 回复时已知"当前应在步骤 X"

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope

</deferred>

---

*Phase: 24-1-session-skill-agent-focus-skill-instruction-agent-session-*
*Context gathered: 2026-05-13*

## Plans (5)

| # | Plan File | Status |
|---|-----------|--------|
| 24-01 | 24-01-PLAN.md | Complete |
| 24-02 | 24-02-PLAN.md | Complete |
| 24-03 | 24-03-PLAN.md | Complete |
| 24-04 | 24-04-PLAN.md | Complete |
| 24-05 | 24-05-PLAN.md | Complete |

## Research

<details><summary>Click to expand research notes</summary>

# Phase 24: Session Skill Focus & CU-Based Evaluation - Research

**Researched:** 2026-05-13
**Domain:** Azure AI Foundry Agent SDK (additional_instructions) + Azure Content Understanding (custom analyzers for scoring)
**Confidence:** MEDIUM-HIGH

## Summary

Phase 24 addresses two distinct but complementary enhancements: (1) injecting Skill SOP instructions at the thread-run level so the Agent dynamically focuses on the current Skill's content during a training session without modifying the Agent definition, and (2) replacing the current LLM-based scoring_engine with Azure Content Understanding custom analyzers for both content and voice evaluation.

The Azure AI Foundry Agent SDK (`azure-ai-projects>=2.0.1`, already installed) supports `additional_instructions` as a parameter on `runs.create_and_process()`, which appends to the agent's base instructions for that specific run. This is confirmed by the official quickstart documentation. For the Voice Live agent mode, the equivalent mechanism must be verified against the Voice Live SDK's session configuration.

Azure Content Understanding (CU) provides custom analyzers with configurable `fieldSchema` that can define "generate" fields for scoring and evaluation. It supports audio inputs (with transcription + diarization) and document/text inputs. The submit-then-poll async pattern already exists in the codebase (`AzureContentUnderstandingAdapter`).

**Primary recommendation:** Build a `SkillFocusService` for constructing dynamic additional_instructions per run, and a `CUEvaluationService` that creates/manages custom analyzers from ScoringRubric dimensions and invokes them for scoring.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions
- **D-01:** Use Azure Foundry Thread-level `additional_instructions` for Skill Focus injection. Thread creation passes it in, only affects current thread. Agent definition unchanged.
- **D-02:** Injection content = full Skill SOP text + Focus constraint instructions.
- **D-03:** Thread ID binding guarantees isolation (new session = new thread). DB records `focus_instruction` snapshot per session for audit/replay.
- **D-04:** Graded off-topic handling -- mild deviation (still related to product/therapeutic area) gets gentle redirect; completely unrelated topics get hard block.
- **D-05:** Dynamic SOP progress awareness -- backend tracks current SOP step, each run's additional_instructions includes "currently should be at step X" hint.
- **D-06:** SOP progress tracking via LLM -- after each user message, LLM analyzes conversation vs SOP steps to determine current step. Extra LLM call per message.
- **D-07:** Fully replace existing LLM scoring_engine.py -- all scoring (content + voice) via Azure Content Understanding.
- **D-08:** Evaluation dimensions read dynamically from ScoringRubric (Phase 21 system).
- **D-09:** Rubric save pre-creates CU Custom Analyzer -- admin saves Rubric = sync creates/updates corresponding CU Analyzer with fieldSchema and scoring prompts.
- **D-10:** Two separate CU calls -- content evaluation (transcript JSON input) + voice evaluation (audio input). Results merged.
- **D-11:** Layered merge -- content dimensions total + voice dimensions total, weighted by category (e.g., content 60% + voice 40%).
- **D-12:** Category weights in ScoringRubric -- new `content_weight` and `voice_weight` fields (default 60:40), admin-configurable per Rubric.
- **D-13:** Text-only sessions -- only content evaluation, no voice. Final score = content only.
- **D-14:** Voice/digital human sessions -- CU re-transcribes audio for content eval + audio used for voice eval. Dual-dimension scoring.
- **D-15:** Text content coverage (key messages delivery) is the core metric regardless of mode.
- **D-16:** Voice transcription unified via CU re-transcription (not real-time VL transcript), ensuring evaluation quality consistency.

### Claude's Discretion
- CU Custom Analyzer fieldSchema definition specifics
- SOP progress judgment LLM prompt design
- Focus instruction wording templates
- Off-topic boundary detection logic
- DB focus_instruction snapshot storage format
- CU Analyzer create/update API implementation details
- Score result loading UI (loading state)
- Legacy scoring_engine deprecation/migration strategy

### Deferred Ideas (OUT OF SCOPE)
None
</user_constraints>

## Standard Stack

### Core
| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| azure-ai-projects | >=2.0.1 | Agent SDK: thread runs with additional_instructions | Already installed; official MS SDK for Foundry Agent Service [VERIFIED: pyproject.toml] |
| httpx | (existing) | CU REST API calls (custom analyzer CRUD + analyze) | Already used in AzureContentUnderstandingAdapter [VERIFIED: codebase] |
| openai | (existing) | LLM calls for SOP progress tracking | Already used for scoring_engine LLM calls [VERIFIED: codebase] |

### Supporting
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| azure-ai-contentunderstanding | latest | Python SDK for CU (alternative to raw REST) | Optional -- raw httpx REST is already established pattern |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Raw httpx for CU | azure-ai-contentunderstanding SDK | SDK adds dependency but provides type safety; raw REST matches existing adapter pattern and avoids new dep |
| LLM for SOP progress | Rule-based keyword matching | LLM is more accurate for semantic step matching but adds latency/cost per message |

**Installation:**
```bash
# No new packages needed -- all dependencies already installed
pip install azure-ai-projects>=2.0.1  # Already in pyproject.toml
```

## Architecture Patterns

### Recommended Project Structure
```
backend/app/services/
├── skill_focus_service.py       # NEW: Skill Focus instruction composition + SOP progress tracking
├── cu_evaluation_service.py     # NEW: CU analyzer CRUD + scoring orchestration (replaces scoring_engine.py)
├── scoring_service.py           # MODIFIED: call cu_evaluation_service instead of scoring_engine
├── scoring_engine.py            # DEPRECATED: keep as fallback during transition, then remove
├── voice_scoring_service.py     # MODIFIED: delegate to cu_evaluation_service for voice
├── skill_manager.py             # EXISTING: compose_instructions() reused for focus text
└── session_service.py           # MODIFIED: add focus_instruction snapshot on create
```

### Pattern 1: Thread-Level additional_instructions Injection
**What:** Pass `additional_instructions` to `runs.create_and_process()` or equivalent. Appends to agent instructions for that run only.
**When to use:** Every time a message is processed in agent mode.
**Example:**
```python
# Source: Azure AI Foundry Agents quickstart (official docs)
# For text-based sessions (via AIProjectClient SDK):
run = project_client.agents.runs.create_and_process(
    thread_id=thread.id,
    agent_id=agent.id,
    additional_instructions=focus_instruction,  # Skill SOP + progress hint
)

# For SSE text sessions (via chat completions adapter):
# Prepend focus_instruction to the system prompt in CoachRequest.scenario_context
```
[VERIFIED: learn.microsoft.com/en-us/azure/ai-services/agents/quickstart - Python example shows additional_instructions on create_and_process]

### Pattern 2: CU Custom Analyzer Creation (REST API)
**What:** Create a custom analyzer with fieldSchema defining scoring dimensions as "generate" fields.
**When to use:** When admin saves/updates a ScoringRubric.
**Example:**
```python
# Source: Azure CU REST API docs (api-version=2025-11-01)
# PUT {endpoint}/contentunderstanding/analyzers/{analyzer_id}?api-version=2025-11-01
analyzer_body = {
    "description": f"Content scoring for rubric: {rubric.name}",
    "baseAnalyzerId": "prebuilt-callCenter",  # For audio; "prebuilt-document" for text
    "fieldSchema": {
        "fields": {
            "dimension_key_message": {
                "type": "object",
                "method": "generate",
                "description": "Score 0-100 for key message delivery. Criteria: ...",
                "valueObject": {
                    "score": {"type": "number", "method": "generate", "description": "Score 0-100"},
                    "strengths": {"type": "array", "method": "generate", "description": "List of strengths"},
                    "weaknesses": {"type": "array", "method": "generate", "description": "List of weaknesses"},
                    "suggestions": {"type": "array", "method": "generate", "description": "Improvement suggestions"}
                }
            }
            # ... more dimensions from rubric
        }
    }
}
```
[CITED: learn.microsoft.com/en-us/azure/ai-services/content-understanding/tutorial/create-custom-analyzer]

### Pattern 3: CU Submit-Then-Poll Analysis
**What:** Submit content for analysis, poll Operation-Location URL until Succeeded.
**When to use:** Post-session scoring (both content and voice).
**Example:**
```python
# Already implemented in AzureContentUnderstandingAdapter
# POST {endpoint}/contentunderstanding/analyzers/{analyzer_id}:analyze?api-version=2025-11-01
# Body: {"inputs": [{"url": "audio_blob_url"}]}  OR  {"inputs": [{"base64Source": "..."}]}
# Response: 202 with Operation-Location header
# Poll GET until status == "Succeeded"
# Result: {"contents": [{"fields": {...scoring dimensions...}}]}
```
[VERIFIED: codebase azure_content.py already implements this exact pattern]

### Pattern 4: SOP Progress Tracking via LLM
**What:** After each user message, call LLM to classify which SOP step the conversation is at.
**When to use:** Every user message during a focused session.
**Example:**
```python
# Lightweight classification prompt
SOP_PROGRESS_PROMPT = """Given the following SOP steps and conversation history,
determine which step the conversation is currently at.

## SOP Steps:
{sop_steps_numbered}

## Conversation so far:
{conversation_transcript}

Return ONLY the step number (integer). If conversation hasn't started the SOP yet, return 0.
If the conversation has completed all steps, return the last step number."""
```
[ASSUMED]

### Anti-Patterns to Avoid
- **Modifying Agent definition per session:** Agent definitions are shared across all users. Never mutate agent instructions -- use additional_instructions at run level.
- **Synchronous CU calls in request path:** CU analysis takes 30-120s. Always run as async background task.
- **Single monolithic scoring prompt:** Replacing one LLM scoring call with one CU call that does everything. Instead, use structured fieldSchema with per-dimension fields.
- **Tight coupling between focus service and voice live:** The focus mechanism should work identically regardless of session mode (text, voice, digital human).

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Audio transcription for scoring | Custom STT pipeline | CU prebuilt-callCenter analyzer | CU handles diarization, speaker roles, timestamps automatically |
| Scoring prompt engineering | Complex manual prompts | CU fieldSchema with "generate" fields | CU handles contextualization, confidence scores, source grounding |
| Agent instruction isolation | Custom thread management | Azure Agent SDK additional_instructions | Thread-level isolation is built into the SDK |
| Async job management | Custom queue system | asyncio.create_task with durable DB session pattern | Already established in voice_scoring_service.py |

**Key insight:** The CU service eliminates the need for hand-crafted scoring prompts (current scoring_engine.py). By defining dimensions as fieldSchema fields with descriptions and criteria, CU handles the prompt engineering internally and returns structured JSON with confidence scores.

## Common Pitfalls

### Pitfall 1: additional_instructions Scope Confusion
**What goes wrong:** Developers assume additional_instructions persists across all runs in a thread, or that it replaces agent instructions.
**Why it happens:** The parameter name is ambiguous about append vs. override semantics.
**How to avoid:** additional_instructions APPENDS to agent-level instructions for that single run only. Each new run needs the additional_instructions passed again. Test by verifying agent behavior without the parameter still works normally.
**Warning signs:** Agent behaves the same with and without additional_instructions = likely not being passed correctly.
[VERIFIED: Official quickstart shows it as run-level parameter, not thread-level persistent state]

### Pitfall 2: CU Analyzer Creation vs. Invocation Confusion
**What goes wrong:** Trying to create a new analyzer for each scoring invocation.
**Why it happens:** Conflating "analyzer definition" (schema) with "analyzer invocation" (actual analysis).
**How to avoid:** Create analyzers once when Rubric is saved (D-09). Invoke the pre-existing analyzer at scoring time. Store analyzer_id in ScoringRubric model.
**Warning signs:** Slow scoring due to analyzer creation overhead on every session end.

### Pitfall 3: CU API Version Mismatch
**What goes wrong:** Using older API version that doesn't support custom fieldSchema.
**Why it happens:** Copy-pasting from older examples.
**How to avoid:** Always use `api-version=2025-11-01` (GA version). The existing adapter already uses this.
**Warning signs:** 400 Bad Request with "fieldSchema not supported" errors.
[VERIFIED: Existing adapter uses 2025-11-01]

### Pitfall 4: SOP Progress LLM Call Latency
**What goes wrong:** User perceives significant delay between their message and HCP response because of the extra LLM call for progress tracking.
**Why it happens:** Sequential execution: progress check LLM call -> update additional_instructions -> HCP response LLM call.
**How to avoid:** Run the SOP progress check in parallel with early processing, or use a fast/cheap model (gpt-4.1-mini) for classification. The progress result is used in the NEXT run's additional_instructions, not the current one.
**Warning signs:** Response time doubles compared to non-focused sessions.

### Pitfall 5: Voice Session Audio URL Availability
**What goes wrong:** CU scoring fails because audio_url is a local file path or expired SAS token.
**Why it happens:** Audio storage may use local filesystem in dev, Azure Blob in production.
**How to avoid:** For CU analysis, audio must be accessible via a publicly-reachable URL or the same Azure resource. Use `base64Source` input as fallback for local storage.
**Warning signs:** CU returns "Failed to fetch input" errors.

### Pitfall 6: Rubric Weight Fields Migration
**What goes wrong:** Existing rubrics lack `content_weight`/`voice_weight` fields, causing NullPointerError during scoring.
**Why it happens:** New fields added without proper default handling.
**How to avoid:** Use server_default in Alembic migration (project convention for SQLite compat). Default to 60/40 as specified in D-12.
**Warning signs:** 500 errors on sessions using old rubrics.

## Code Examples

### Skill Focus Instruction Composition
```python
# Source: project pattern (skill_manager.py compose_instructions)
def compose_focus_instruction(
    skill_content: SkillContent,
    current_step: int,
    total_steps: int,
    sop_steps: list[str],
) -> str:
    """Build the additional_instructions for a focused session run."""
    parts = [
        "== SKILL FOCUS MODE ==",
        f"Skill: {skill_content.name} (v:{skill_content.version_id[:8]})",
        "",
        "## SOP Content (MUST stay within this scope):",
        skill_content.content,
        "",
        "## Current Progress:",
        f"Conversation is at step {current_step} of {total_steps}.",
        f"Current step topic: {sop_steps[current_step - 1] if current_step > 0 else 'Not started'}",
        f"Next expected: Guide user toward step {min(current_step + 1, total_steps)} content.",
        "",
        "## Focus Rules:",
        "1. ONLY discuss topics within the SOP content above.",
        "2. If user slightly deviates but stays in product/therapeutic domain, gently redirect.",
        "3. If user discusses completely unrelated topics, firmly state: 'Let us focus on [current topic].'",
        "4. Track which SOP steps have been covered and guide toward uncovered steps.",
    ]
    return "\n".join(parts)
```

### CU Custom Analyzer fieldSchema from Rubric Dimensions
```python
# Source: CU REST API pattern (fieldSchema structure from official docs)
def build_content_analyzer_schema(rubric_dimensions: list[dict]) -> dict:
    """Convert ScoringRubric dimensions to CU fieldSchema for content analysis."""
    fields = {}
    for dim in rubric_dimensions:
        dim_key = dim["name"].replace(" ", "_").lower()
        criteria_text = "; ".join(dim.get("criteria", []))
        fields[f"dim_{dim_key}"] = {
            "type": "object",
            "method": "generate",
            "description": (
                f"Evaluate the MR's performance on '{dim['name']}' (weight: {dim['weight']}%). "
                f"Criteria: {criteria_text}. "
                f"Score from 0-100 based on conversation evidence."
            ),
        }
    # Add overall summary field
    fields["feedback_summary"] = {
        "type": "string",
        "method": "generate",
        "description": "2-3 sentence overall assessment of MR performance across all dimensions.",
    }
    return {"fields": fields}
```

### CU Scoring Invocation (Content)
```python
# Source: Existing AzureContentUnderstandingAdapter pattern + CU docs
async def score_content_with_cu(
    endpoint: str,
    api_key: str,
    analyzer_id: str,
    transcript_json: str,
) -> dict:
    """Submit transcript to CU content analyzer and poll for results."""
    import base64
    
    url = f"{endpoint}/contentunderstanding/analyzers/{analyzer_id}:analyze?api-version=2025-11-01"
    headers = {"Ocp-Apim-Subscription-Key": api_key, "Content-Type": "application/json"}
    
    # Encode transcript as base64 for inline submission
    b64_content = base64.b64encode(transcript_json.encode()).decode()
    body = {"inputs": [{"base64Source": b64_content}]}
    
    async with httpx.AsyncClient(timeout=30.0) as client:
        response = await client.post(url, headers=headers, json=body)
        if response.status_code != 202:
            raise RuntimeError(f"CU submit failed: {response.status_code}")
        
        operation_url = response.headers["Operation-Location"]
        
        # Poll until complete (reuse existing bounded polling pattern)
        for _ in range(60):  # 120s max
            await asyncio.sleep(2)
            poll_resp = await client.get(operation_url, headers={"Ocp-Apim-Subscription-Key": api_key})
            result = poll_resp.json()
            if result["status"] == "Succeeded":
                return result["result"]["contents"][0]["fields"]
            if result["status"] in ("Failed", "Cancelled"):
                raise RuntimeError(f"CU analysis {result['status']}")
        
        raise RuntimeError("CU analysis timed out")
```

### SOP Progress Detection
```python
# Source: project pattern (LLM call via openai)
async def detect_sop_step(
    conversation_history: list[dict],
    sop_steps: list[str],
    endpoint: str,
    api_key: str,
    deployment: str = "gpt-4o-mini",
) -> int:
    """Determine which SOP step the conversation is currently at."""
    from openai import AsyncAzureOpenAI
    
    steps_text = "\n".join(f"{i+1}. {step}" for i, step in enumerate(sop_steps))
    transcript = "\n".join(
        f"{'MR' if m['role'] == 'user' else 'HCP'}: {m['content']}"
        for m in conversation_history[-10:]  # Last 10 messages for efficiency
    )
    
    client = AsyncAzureOpenAI(azure_endpoint=endpoint, api_key=api_key, api_version="2024-06-01")
    response = await client.chat.completions.create(
        model=deployment,
        messages=[{
            "role": "user",
            "content": f"SOP Steps:\n{steps_text}\n\nConversation:\n{transcript}\n\n"
                       "Which step number is the conversation currently at? Return ONLY the integer."
        }],
        temperature=0,
        max_completion_tokens=10,
    )
    try:
        return int(response.choices[0].message.content.strip())
    except (ValueError, AttributeError):
        return 0
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| LLM scoring prompts (scoring_engine.py) | CU custom analyzers with fieldSchema | Phase 24 | Structured scoring with confidence scores, source grounding |
| Agent-level instruction modification | Thread-run additional_instructions | Phase 24 | Runtime isolation without agent definition changes |
| Mock voice scoring | CU audio analysis (prebuilt-callCenter base) | Phase 24 | Real voice quality evaluation with transcription |
| Static agent behavior | Dynamic SOP progress tracking | Phase 24 | Agent awareness of conversation flow state |

**Deprecated/outdated:**
- `scoring_engine.py` LLM prompt-based scoring: Replaced by CU custom analyzer approach
- `MockVoiceScoringBackend`: Replaced by real CU audio analyzer
- Static skill injection at agent creation: Supplemented by dynamic per-run injection

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | additional_instructions appends (not replaces) agent instructions | Architecture Patterns | If it replaces, need to include full agent instructions in every run |
| A2 | CU custom analyzer supports "generate" method with object-type fields for scoring dimensions | Architecture Patterns | If only flat string fields, need different schema design |
| A3 | CU can accept base64-encoded text/JSON as input (not just URLs) | Code Examples | If only URL inputs, need to upload transcript to Blob first |
| A4 | CU audio analyzer also provides transcript in response (for content eval from audio) | Architecture Patterns | If not, need separate transcription step before content scoring |
| A5 | gpt-4o-mini or equivalent fast model available for SOP progress classification | Common Pitfalls | If only gpt-4o available, progress check will be slower/costlier |
| A6 | Voice Live agent mode supports additional_instructions equivalent | Architecture Patterns | If not, focus injection only works for text-mode sessions through SDK runs |

## Open Questions (RESOLVED)

1. **Voice Live Agent Mode + additional_instructions**
   - What we know: Text-based agent runs support additional_instructions via SDK. Voice Live sessions connect directly from frontend to Azure.
   - What's unclear: Whether the Voice Live WebSocket connection supports passing additional_instructions. The VL SDK may handle this differently.
   - Recommendation: Investigate if `azure-ai-voicelive` SDK has an equivalent parameter. If not, the focus injection for voice sessions may need to be baked into the agent definition at session start (via create_version with temporary instructions).
   - **RESOLVED:** Text SSE mode uses system prompt prepend via `additional_instructions` (appended to scenario_context). Voice Live agent mode is deferred to runtime investigation -- if VL SDK does not support an equivalent parameter, the system falls back to text mode for focused sessions (per existing fallback pattern in codebase). Plans implement text-mode injection only; VL support is a runtime enhancement, not a blocker.

2. **CU Custom Analyzer for text/JSON content scoring**
   - What we know: CU clearly supports audio (prebuilt-callCenter) and documents (prebuilt-document). Text/JSON transcript is not a standard input type.
   - What's unclear: Whether transcript JSON can be submitted as a "document" (it should be able to since CU accepts various content types).
   - Recommendation: Test submitting a JSON transcript as plain text file input. If unsupported, format as markdown document.
   - **RESOLVED:** Submit transcript as base64-encoded JSON via `base64Source` input field in the analyze request body. Content type is set to `application/json`. This approach is implemented in Plan 03 (CUEvaluationService) using `base64.b64encode(transcript_json.encode()).decode()` for inline submission without requiring Blob upload.

3. **CU Analyzer ID persistence**
   - What we know: Analyzers are created via PUT request with a user-specified ID.
   - What's unclear: The exact lifecycle management (do analyzers expire? can they be updated in-place?).
   - Recommendation: Store `cu_content_analyzer_id` and `cu_voice_analyzer_id` in ScoringRubric model. Implement create-or-update pattern.
   - **RESOLVED:** Store `cu_content_analyzer_id` and `cu_voice_analyzer_id` as nullable String columns in the ScoringRubric model (Plan 01 migration). Use PUT for create-or-update pattern -- PUT with the same analyzer_id overwrites the existing definition (idempotent). Analyzer IDs are UUID-based (format: `rubric-{rubric_id}-content` / `rubric-{rubric_id}-voice`). Plan 03 implements the sync logic on Rubric save.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| azure-ai-projects | Agent SDK runs | Yes | >=2.0.1 | -- |
| httpx | CU REST API | Yes | (existing) | -- |
| openai | SOP progress LLM | Yes | (existing) | -- |
| Azure CU endpoint | Scoring | Config-dependent | -- | Mock fallback (existing pattern) |
| Azure Foundry Agent | additional_instructions | Config-dependent | -- | SSE text mode fallback |

**Missing dependencies with no fallback:**
- None (all packages already installed)

**Missing dependencies with fallback:**
- Azure CU endpoint not configured in dev: Use mock scoring fallback (existing `_generate_mock_scores`)
- Agent not synced for HCP: Use text-mode SSE with system prompt injection (existing pattern)

## Security Domain

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|-----------------|
| V2 Authentication | No | Existing JWT auth covers all endpoints |
| V3 Session Management | No | Existing session middleware |
| V4 Access Control | Yes | Admin-only for Rubric/Analyzer CRUD; user-only for own sessions |
| V5 Input Validation | Yes | Pydantic v2 schemas for all new fields; validate SOP content length |
| V6 Cryptography | No | CU API key stored encrypted (existing config_service pattern) |

### Known Threat Patterns for this stack

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|---------------------|
| Prompt injection via SOP content | Tampering | SOP content from admin-controlled Skill; not user-modifiable |
| Audio URL manipulation | Tampering | Validate audio_url points to same Azure storage account |
| CU Analyzer ID enumeration | Information Disclosure | Use UUID-based analyzer IDs, not sequential |
| Excessive LLM calls (SOP tracking) | Denial of Service | Rate limit per session; cap at max_messages per session |

## Sources

### Primary (HIGH confidence)
- [Azure AI Foundry Agents Quickstart](https://learn.microsoft.com/en-us/azure/ai-services/agents/quickstart) - Confirmed `additional_instructions` parameter on `runs.create_and_process()` with Python example
- [Azure Content Understanding Overview](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview) - GA service, custom analyzers, fieldSchema, audio/document support
- [Azure CU Audio Overview](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/audio/overview) - prebuilt-callCenter analyzer, transcription+diarization, custom field extraction from audio
- [Azure CU REST API Quickstart](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-rest-api) - API patterns, submit-poll, response structure
- Codebase: `backend/app/services/agents/adapters/azure_content.py` - Existing CU adapter with submit-poll pattern
- Codebase: `backend/app/services/scoring_engine.py` - Current LLM scoring (to be replaced)
- Codebase: `backend/app/services/voice_scoring_service.py` - Current mock voice scoring
- Codebase: `backend/app/services/skill_manager.py` - Skill instruction composition pattern
- Codebase: `backend/pyproject.toml` - azure-ai-projects>=2.0.1 confirmed

### Secondary (MEDIUM confidence)
- [Azure CU Custom Analyzer Tutorial](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/tutorial/create-custom-analyzer) - fieldSchema structure with extract/generate/classify methods

### Tertiary (LOW confidence)
- Voice Live SDK additional_instructions support - Not directly verified in docs; assumed based on Agent SDK pattern

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH - all packages already installed, APIs confirmed in official docs
- Architecture (Skill Focus): HIGH - additional_instructions confirmed with Python example in official quickstart
- Architecture (CU Scoring): MEDIUM - custom analyzer fieldSchema confirmed but exact scoring use case is novel
- Pitfalls: MEDIUM - based on API behavior documentation and codebase patterns

**Research date:** 2026-05-13
**Valid until:** 2026-06-13 (30 days - stable Azure GA APIs)

</details>

## UI Specification

<details><summary>Click to expand UI spec</summary>

# Phase 24 — UI Design Contract

> Visual and interaction contract for frontend changes. Generated by gsd-ui-researcher, verified by gsd-ui-checker.

---

## Phase UI Impact Assessment

**Classification: MINIMAL UI PHASE (backend-dominant)**

Phase 24 is primarily a backend refactoring phase. The two features are:

1. **Skill Focus (session-time instruction injection):** Entirely backend. Uses Azure Foundry `additional_instructions` at run level. The user sees the same conversation UI -- the agent simply behaves differently. **Zero frontend changes.**

2. **CU-based evaluation (replacing LLM scoring_engine):** Backend service replacement. The existing scoring UI already supports:
   - Dynamic dimensions via `DimensionBars`, `RadarChart`, `FeedbackCard`
   - Voice + content dual categories via `VoiceScoreSection` and `useCombinedScore`
   - Async scoring states (pending/processing/completed/failed)

**Genuine new UI elements (2 only):**
- Admin RubricEditor: Add content_weight / voice_weight category sliders (D-12)
- Scoring feedback: Show category subtotals (content subtotal + voice subtotal) before combined score

---

## Design System

| Property | Value |
|----------|-------|
| Tool | none (no components.json; Radix-based manual system) |
| Preset | not applicable |
| Component library | Radix UI primitives with forwardRef + cn() wrapper pattern |
| Icon library | lucide-react |
| Font | Inter (latin) + Noto Sans SC (CJK), weights 300-700 |

---

## Spacing Scale

Declared values (must be multiples of 4):

| Token | Value | Usage |
|-------|-------|-------|
| xs | 4px | Icon gaps, inline padding |
| sm | 8px | Compact element spacing |
| md | 16px | Default element spacing |
| lg | 24px | Section padding |
| xl | 32px | Layout gaps |
| 2xl | 48px | Major section breaks |
| 3xl | 64px | Page-level spacing |

Exceptions: none -- this phase adds only 2 small UI elements within existing layouts.

---

## Typography

| Role | Size | Weight | Line Height |
|------|------|--------|-------------|
| Body/Badge | 14px | 400 | 1.5 |
| Section Heading | 14px | 600 | 1.4 |

> Full project type scale (4 weights: 400/500/600/700) defined in index.css.
> This phase uses only 400 and 600.

---

## Color

| Role | Value | Usage |
|------|-------|-------|
| Dominant (60%) | #FFFFFF (--background) | Background, surfaces |
| Secondary (30%) | #F9FAFB (--muted) | Cards, sidebar, section backgrounds |
| Accent (10%) | #1E40AF (--primary) | Primary CTA buttons, active nav, slider thumbs |
| Destructive | #EF4444 (--destructive) | Delete rubric confirmation only |

Accent reserved for: Save Rubric button, weight slider active track, category weight total indicator when sum != 100%.

**Additional semantic colors used in scoring (existing):**
- `--strength` (#22C55E): Scores >= 80, strengths feedback
- `--weakness` (#F97316): Scores 60-79, warnings
- `--destructive` (#EF4444): Scores < 60, failed states

---

## Copywriting Contract

| Element | Copy |
|---------|------|
| Category weight section label (zh) | "评分类别权重" |
| Category weight section label (en) | "Score Category Weights" |
| Content weight label (zh) | "内容评估权重" |
| Content weight label (en) | "Content Evaluation Weight" |
| Voice weight label (zh) | "语音评估权重" |
| Voice weight label (en) | "Voice Evaluation Weight" |
| Category subtotal label (zh) | "内容得分 / 语音得分" |
| Category subtotal label (en) | "Content Score / Voice Score" |
| CU scoring processing (zh) | "正在使用 Azure Content Understanding 评估中..." |
| CU scoring processing (en) | "Evaluating with Azure Content Understanding..." |
| CU scoring failed (zh) | "评估失败，请稍后重试或联系管理员" |
| CU scoring failed (en) | "Evaluation failed. Please retry later or contact admin." |
| Text-only note (zh) | "纯文本会话，仅包含内容评估" |
| Text-only note (en) | "Text-only session, content evaluation only" |

---

## Component Changes (not new components)

### 1. RubricEditor Enhancement

**File:** `frontend/src/components/admin/rubric-editor.tsx`
**Change:** Add a "Category Weights" section below the existing dimensions list.

**Layout spec:**
```
[Existing dimensions list]
---
## Score Category Weights          <- new section heading, 14px semibold
[Content Weight]  [====slider====]  60%    <- Slider component, range 0-100
[Voice Weight]    [====slider====]  40%    <- Auto-calculated (100 - content_weight)
                                            <- Muted helper text: "语音会话适用"
```

**Interaction contract:**
- Single Slider controls `content_weight` (0-100, step 5, default 60)
- `voice_weight` = 100 - `content_weight` (derived, not independently editable)
- Slider uses existing `<Slider>` component with `--primary` track color
- Below slider: muted text explaining voice weight only applies to voice/digital human sessions
- Spacing: 16px gap between section heading and sliders, 8px between the two weight rows

**Validation:**
- content_weight must be 0-100 (zod schema extension)
- No separate voice_weight validation needed (derived value)

### 2. Scoring Feedback Page Enhancement

**File:** `frontend/src/pages/user/scoring-feedback.tsx`
**Change:** Add category subtotal display between the overall score ring and the dimension breakdown.

**Layout spec (inserted after existing circular score ring, before 2-column grid):**
```
[Overall: 82/100]   [Content: 85/100 (60%)]   [Voice: 78/100 (40%)]
                     ^-- green if >=80          ^-- amber if 60-79
```

**Interaction contract:**
- Two small inline badges showing category subtotals, only when voice_score_status != "none"
- For text-only sessions (voice_score_status === "none"): show single badge "Content: 85/100" with muted "(text-only)" note
- Uses existing `Badge` component with variant based on score threshold
- Badge color logic: >= 80 use `--strength`, 60-79 use `--chart-3`, < 60 use `--destructive`
- Spacing: 8px gap between badges, 24px vertical gap from score ring above and grid below

**Data source:** `combinedReport.overall_score`, `combinedReport.voice_summary.overall_voice_score`, rubric `content_weight`/`voice_weight` from API response

### 3. Type Extension

**File:** `frontend/src/types/rubric.ts`
**Change:** Add fields to `Rubric`, `RubricCreate`, `RubricUpdate`:
```typescript
content_weight?: number;  // 0-100, default 60
voice_weight?: number;    // 0-100, default 40 (derived)
```

---

## Registry Safety

| Registry | Blocks Used | Safety Gate |
|----------|-------------|-------------|
| No registry | No new components | not applicable |

No new third-party UI components needed. All changes use existing Slider, Badge, and layout primitives already in the project.

---

## Checker Sign-Off

- [ ] Dimension 1 Copywriting: PASS
- [ ] Dimension 2 Visuals: PASS
- [ ] Dimension 3 Color: PASS
- [ ] Dimension 4 Typography: PASS
- [ ] Dimension 5 Spacing: PASS
- [ ] Dimension 6 Registry Safety: PASS

**Approval:** pending

</details>

