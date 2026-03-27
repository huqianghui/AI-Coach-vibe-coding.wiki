# Phase 08: Voice Avatar Demo Integration

> Auto-generated from [`.planning/phases/08-voice-avatar-demo-integration`](../blob/main/.planning/phases/08-voice-avatar-demo-integration)  
> Last synced: 2026-03-27

## Context & Decisions

# Phase 08: Voice & Avatar Demo Integration - Context

**Gathered:** 2026-03-27
**Status:** Ready for planning

<domain>
## Phase Boundary

Integrate Azure Voice Live API (GPT-4o Realtime) with Azure AI Avatar into the AI Coach platform, enabling real-time voice-based coaching sessions where MRs talk to a digital HCP avatar. Reference implementation: https://github.com/huqianghui/Voice-Live-Agent-With-Avadar (previously demoed to customer, not yet integrated with the platform).

</domain>

<decisions>
## Implementation Decisions

### Voice Architecture
- **D-01:** Use Azure Voice Live API (unified real-time pipeline) as the voice engine — single WebSocket carries mic audio → Azure STT+LLM+TTS in one round trip. This matches the demo repo approach using `rt-client` SDK.
- **D-02:** Backend acts as token broker — FastAPI endpoint issues short-lived Entra ID tokens for Azure Voice Live API. Frontend connects directly to Azure using the token. No API keys exposed in browser.
- **D-03:** Install `rt-client` SDK (Microsoft OpenAI Realtime Audio SDK v0.5.2+) in the React frontend for WebSocket protocol handling.
- **D-04:** Voice Live API is region-limited (eastus2, swedencentral). Admin must configure a supported region.

### Avatar Rendering
- **D-05:** Avatar display is toggleable — user can switch between embedded view (avatar in coaching page alongside chat) and full-screen immersive mode (large avatar, floating transcript, minimal controls).
- **D-06:** When avatar is unavailable but voice works, show audio-only mode with animated waveform visualization in the avatar area. Voice interaction continues without visual avatar.
- **D-07:** Avatar video delivered via WebRTC (RTCPeerConnection). ICE servers provided dynamically by Azure. H.264 video track rendered in `<video>` element.

### Session Integration
- **D-08:** Add session mode field (text/voice/avatar) to coaching sessions. User selects mode at session start. All modes share the same session model, scoring, and reports. Mode recorded in analytics.
- **D-09:** Full speech transcription — all voice input/output transcribed in real-time and stored as session messages. Same data model as text sessions. Enables scoring, review, and audit trail.
- **D-10:** Graceful fallback chain: avatar+voice → voice-only → text-only. If Azure Voice Live unavailable, fall back to text mode. If Avatar unavailable but Voice Live works, fall back to audio-only with waveform.

### Admin Configuration
- **D-11:** Extend existing Azure Config page (Phase 07) with Voice Live and Avatar sections. Fields: Voice Live endpoint, API key, region; Avatar endpoint, API key, avatar character ID, voice name.
- **D-12:** Connection testing for Voice Live and Avatar services follows the same pattern as existing Azure OpenAI/Speech test buttons.

### Claude's Discretion
- Audio format details (sample rate, bit depth, channels — follow rt-client defaults: 24kHz, 16-bit PCM, mono)
- Exact waveform visualization implementation (Web Audio API AnalyserNode)
- Component decomposition of the monolithic demo `chat-interface.tsx` into reusable hooks
- WebRTC connection management and reconnection strategy
- Exact UI layout proportions for embedded vs full-screen mode
- Loading/connecting state animations

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Reference Implementation
- `https://github.com/huqianghui/Voice-Live-Agent-With-Avadar` — Demo repo with Azure Voice Live API + Avatar integration. Key files: `src/app/chat-interface.tsx` (core component), `src/lib/audio.ts` (audio handling). Uses `rt-client` SDK for WebSocket protocol.

### Existing Platform Code
- `backend/app/services/agents/avatar/base.py` — BaseAvatarAdapter interface (create_session, send_text, close_session, is_available)
- `backend/app/services/agents/avatar/azure.py` — Stub Azure Avatar adapter (currently returns is_available=False). Needs real implementation.
- `backend/app/services/agents/stt/base.py` — BaseSTTAdapter interface
- `backend/app/services/agents/tts/base.py` — BaseTTSAdapter interface
- `backend/app/services/agents/registry.py` — AdapterRegistry singleton for provider management
- `backend/app/services/connection_tester.py` — Connection testing patterns for Azure services
- `backend/app/api/azure_config.py` — Azure config admin API routes
- `frontend/src/pages/admin/azure-config.tsx` — Azure Config admin page (extend with Voice Live/Avatar sections)
- `frontend/src/pages/user/conference-session.tsx` — Conference session page (audio/video patterns reference)

### Project Requirements
- `docs/requirements.md` — COACH-04 (voice STT), COACH-05 (TTS), COACH-07 (Avatar), EXT-04 (Voice Live API), PLAT-05 (voice mode configurable)

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- **Adapter pattern**: STT/TTS/Avatar base classes + registry. Voice Live may need a new unified adapter type or wrap multiple adapters.
- **Azure config service**: `backend/app/services/config_service.py` + Fernet encryption for API keys. Extend for Voice Live settings.
- **Connection tester**: `backend/app/services/connection_tester.py` pattern for validating Azure service connectivity.
- **Conference components**: `frontend/src/components/conference/` has audio-related UI patterns (conference-stage, audience panel).
- **Session model**: `backend/app/models/session.py` — existing session lifecycle supports extension with mode field.
- **Azure config page**: `frontend/src/pages/admin/azure-config.tsx` — extend with new service sections.

### Established Patterns
- **Pluggable adapters**: All AI services use base class + concrete implementations + registry discovery
- **Admin config persistence**: Fernet-encrypted DB storage, PUT/GET/test API pattern
- **SSE streaming**: Used for text coaching chat — voice sessions use WebSocket instead
- **TanStack Query hooks**: Frontend data fetching pattern for config/sessions

### Integration Points
- **Backend**: New token broker endpoint (`/api/v1/voice-live/token`), extend config service, extend session model with mode
- **Frontend**: New voice session page/component, extend azure-config page, extend session creation with mode selector
- **Database**: Alembic migration to add session mode field, Voice Live config entries

</code_context>

<specifics>
## Specific Ideas

- "这是一个整体最重要的功能，需要好好设计性能和体验" — This is the most important feature overall, needs careful design for performance and experience.
- Reference repo: https://github.com/huqianghui/Voice-Live-Agent-With-Avadar — previously demoed to customer, approach is validated but needs production hardening and platform integration.
- "让端到端，不同模式都能很好的表现" — End-to-end, all modes (text/voice/avatar) should perform well.
- Decompose the monolithic `chat-interface.tsx` from the demo into clean React hooks: `useVoiceLiveSession`, `useAvatarStream`, reuse existing `AudioHandler`.

</specifics>

<deferred>
## Deferred Ideas

- GPT Realtime API (non-Azure) as alternative voice backend — future phase if needed for non-Azure deployments
- Voice recording export/download for training review
- Multi-language voice switching within a single session
- Proactive event manager (from demo repo) — automated greetings and inactivity detection

</deferred>

---

*Phase: 08-voice-avatar-demo-integration*
*Context gathered: 2026-03-27*

## Plans (4)

| # | Plan File | Status |
|---|-----------|--------|
| 08-01 | 08-01-PLAN.md | Complete |
| 08-02 | 08-02-PLAN.md | Complete |
| 08-03 | 08-03-PLAN.md | Complete |
| 08-04 | 08-04-PLAN.md | Complete |

## Research

<details><summary>Click to expand research notes</summary>

# Phase 08: Voice & Avatar Demo Integration - Research

**Researched:** 2026-03-27
**Domain:** Azure Voice Live API (GPT-4o Realtime), Azure AI Avatar (WebRTC), real-time voice coaching
**Confidence:** MEDIUM-HIGH

## Summary

Phase 08 integrates the validated Voice-Live-Agent-With-Avatar demo into the AI Coach platform. The demo uses the `rt-client` SDK (v0.5.2, a Microsoft fork of the OpenAI Realtime Audio SDK) to establish a single WebSocket connection to Azure Voice Live API, which handles STT + LLM + TTS in one round trip. Avatar video is delivered over WebRTC using ICE servers provided dynamically by the Azure service. The frontend connects directly to Azure using short-lived tokens issued by the backend (token broker pattern).

The primary complexity is decomposing the monolithic `chat-interface.tsx` (1200+ lines) from the demo into clean, reusable React hooks and components that integrate with the existing coaching session lifecycle. The backend changes are relatively lightweight: a token broker endpoint, session model extension with a `mode` field, config service extension for Voice Live settings, and transcription persistence. The frontend carries the bulk of complexity: WebSocket audio streaming, WebRTC avatar video, audio worklet processing, and three-mode graceful fallback (avatar+voice, voice-only, text-only).

**Primary recommendation:** Use the `rt-client` v0.5.2 tgz from the reference repo (it is a patched fork with Avatar/Voice Live extensions not published to npm). Backend acts purely as token broker and transcript storage -- no audio passes through the backend server.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions
- **D-01:** Use Azure Voice Live API (unified real-time pipeline) as the voice engine -- single WebSocket carries mic audio to Azure STT+LLM+TTS in one round trip. Uses `rt-client` SDK.
- **D-02:** Backend acts as token broker -- FastAPI endpoint issues short-lived Entra ID tokens for Azure Voice Live API. Frontend connects directly to Azure using the token. No API keys exposed in browser.
- **D-03:** Install `rt-client` SDK (Microsoft OpenAI Realtime Audio SDK v0.5.2+) in the React frontend for WebSocket protocol handling.
- **D-04:** Voice Live API is region-limited (eastus2, swedencentral). Admin must configure a supported region.
- **D-05:** Avatar display is toggleable -- user can switch between embedded view (avatar in coaching page alongside chat) and full-screen immersive mode (large avatar, floating transcript, minimal controls).
- **D-06:** When avatar is unavailable but voice works, show audio-only mode with animated waveform visualization in the avatar area. Voice interaction continues without visual avatar.
- **D-07:** Avatar video delivered via WebRTC (RTCPeerConnection). ICE servers provided dynamically by Azure. H.264 video track rendered in `<video>` element.
- **D-08:** Add session mode field (text/voice/avatar) to coaching sessions. User selects mode at session start. All modes share the same session model, scoring, and reports. Mode recorded in analytics.
- **D-09:** Full speech transcription -- all voice input/output transcribed in real-time and stored as session messages. Same data model as text sessions. Enables scoring, review, and audit trail.
- **D-10:** Graceful fallback chain: avatar+voice -> voice-only -> text-only. If Azure Voice Live unavailable, fall back to text mode. If Avatar unavailable but Voice Live works, fall back to audio-only with waveform.
- **D-11:** Extend existing Azure Config page (Phase 07) with Voice Live and Avatar sections. Fields: Voice Live endpoint, API key, region; Avatar endpoint, API key, avatar character ID, voice name.
- **D-12:** Connection testing for Voice Live and Avatar services follows the same pattern as existing Azure OpenAI/Speech test buttons.

### Claude's Discretion
- Audio format details (sample rate, bit depth, channels -- follow rt-client defaults: 24kHz, 16-bit PCM, mono)
- Exact waveform visualization implementation (Web Audio API AnalyserNode)
- Component decomposition of the monolithic demo `chat-interface.tsx` into reusable hooks
- WebRTC connection management and reconnection strategy
- Exact UI layout proportions for embedded vs full-screen mode
- Loading/connecting state animations

### Deferred Ideas (OUT OF SCOPE)
- GPT Realtime API (non-Azure) as alternative voice backend -- future phase if needed for non-Azure deployments
- Voice recording export/download for training review
- Multi-language voice switching within a single session
- Proactive event manager (from demo repo) -- automated greetings and inactivity detection
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| COACH-04 | User can use voice input (Azure Speech STT) -- speech recognized and sent as text to AI HCP (zh-CN + en-US) | Voice Live API handles STT internally; rt-client SDK provides `input_audio_transcription` with `azure-fast-transcription` model; transcripts exposed via `transcriptChunks()` async iterator |
| COACH-05 | AI HCP responses are spoken via Azure Speech TTS -- natural-sounding voices in Chinese and English | Voice Live API handles TTS internally; voice configured via `Voice` type (AzureStandardVoice with DragonHD or multilingual voices); audio delivered via `audioChunks()` iterator |
| COACH-07 | Azure AI Avatar renders digital human visual for HCP as configurable premium option -- falls back to TTS-only when disabled or unavailable | Avatar config passed in `SessionUpdateParams.avatar`; ICE servers returned in session response; WebRTC peer connection renders H.264 video; fallback to waveform visualization when avatar unavailable |
| EXT-04 | Azure Voice Live API as unified premium voice+avatar path | rt-client v0.5.2 provides `RTClient.configure()` with unified session config including voice, avatar, turn detection, echo cancellation, noise suppression; `RTClient.connectAvatar()` establishes WebRTC |
| PLAT-05 | Voice interaction mode (STT/TTS vs GPT Realtime vs Voice Live) configurable per deployment and per session | Session model `mode` field (text/voice/avatar); admin config page stores Voice Live endpoint/key; feature toggle `feature_voice_live_enabled` gates availability; fallback chain handles unavailability |
</phase_requirements>

## Project Constraints (from CLAUDE.md)

- **Async everywhere**: All backend functions must be `async def`
- **Pydantic v2** schemas with `model_config = ConfigDict(from_attributes=True)`
- **Service layer** holds business logic, routers only handle HTTP
- **Route ordering**: Static paths before parameterized `/{id}`
- **Create returns 201**, Delete returns 204
- **TanStack Query hooks** per domain, no inline `useQuery` in components
- **`@/` path alias** for all imports
- **`cn()` utility** for conditional classes
- **Alembic migration** for ALL schema changes -- NEVER modify schema without migration
- **`server_default`** in migrations for SQLite compatibility with existing rows
- **Conventional commits**: `feat:`, `fix:`, `docs:`, `test:`, `ci:`
- **Pre-commit**: ruff check + ruff format + pytest (backend); tsc -b + build (frontend)
- **i18n**: All UI text via react-i18next, zh-CN and en-US
- **No raw SQL** -- use SQLAlchemy ORM or Alembic migrations
- **>=95% test coverage** maintained

## Standard Stack

### Core (Frontend -- Voice/Avatar)
| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| rt-client | 0.5.2 (local tgz) | Azure Voice Live API WebSocket SDK | Official Microsoft SDK (patched fork) with Avatar support; handles WebSocket protocol, audio streaming, transcription. Not published to npm -- use tgz from reference repo |
| Web Audio API (built-in) | Browser native | Audio capture, worklet processing, playback | Required by rt-client AudioHandler; 24kHz sample rate, 16-bit PCM mono |
| RTCPeerConnection (built-in) | Browser native | WebRTC for Avatar video stream | Avatar video delivered via WebRTC; ICE servers from Azure; H.264 codec |

### Core (Backend -- Token Broker)
| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| azure-identity | >=1.16.0 | Entra ID token generation for Voice Live API | Standard Azure SDK for generating access tokens with `https://cognitiveservices.azure.com/.default` scope |
| httpx | >=0.27.0 (already installed) | HTTP calls for token and connection testing | Already in project deps |

### Supporting
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| AudioWorklet processor | Custom JS | Mic audio capture at 24kHz | Loaded as `/audio-processor.js` in public dir; processes raw Float32 to Int16 PCM |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| rt-client (local tgz) | Raw WebSocket implementation | rt-client handles the complex protocol (session config, audio framing, response iteration, avatar SDP exchange). Hand-rolling would be 500+ lines of fragile code |
| azure-identity for tokens | Direct REST token endpoint | azure-identity handles token refresh, caching, and multiple auth flows. But adds a Python dependency. Alternative: use `httpx` to call the Entra token endpoint directly if azure-identity install is undesirable |
| WebRTC for avatar | No alternative | Azure Avatar service delivers video exclusively via WebRTC |

**Installation:**
```bash
# Frontend: copy rt-client tgz from reference repo
cp path/to/rt-client-0.5.2.tgz frontend/
cd frontend && npm install ./rt-client-0.5.2.tgz

# Backend: add azure-identity for token broker
cd backend && pip install azure-identity
# Or use httpx REST call to avoid extra dependency (see token broker pattern below)
```

## Architecture Patterns

### Recommended Project Structure
```
backend/
  app/
    api/
      voice_live.py          # Token broker endpoint + transcript persistence
    services/
      voice_live_service.py  # Token generation, config validation
    schemas/
      voice_live.py          # TokenResponse, VoiceLiveConfig schemas
frontend/
  src/
    hooks/
      use-voice-live.ts      # RTClient lifecycle: connect, configure, disconnect
      use-avatar-stream.ts   # WebRTC peer connection, video element management
      use-audio-handler.ts   # AudioHandler wrapper: recording, playback, waveform
    components/
      voice/
        voice-session.tsx     # Main voice session container (mode selector, fallback)
        avatar-view.tsx       # Video element + waveform fallback
        voice-controls.tsx    # Mic button, connect/disconnect, mode toggle
        voice-transcript.tsx  # Real-time transcript display overlay
        waveform-viz.tsx      # Animated waveform for audio-only mode
        index.ts              # Barrel exports
    types/
      voice-live.ts           # TypeScript types for rt-client integration
  public/
    audio-processor.js        # AudioWorklet processor (from reference repo)
```

### Pattern 1: Token Broker (Backend)
**What:** Backend generates short-lived Azure Entra ID tokens so the frontend can connect directly to Voice Live API without exposing API keys.
**When to use:** Every voice session initiation.
**Example:**
```python
# Source: Reference repo VoiceLiveAgent-README.md + Azure docs
# backend/app/api/voice_live.py

@router.post("/voice-live/token")
async def get_voice_live_token(
    db: AsyncSession = Depends(get_db),
    user: User = Depends(get_current_user),
) -> dict:
    """Issue a short-lived token for Voice Live API connection."""
    config = await config_service.get_config(db, "azure_voice_live")
    if config is None:
        raise AppException(status_code=503, code="VOICE_LIVE_NOT_CONFIGURED",
                          message="Voice Live API not configured")

    api_key = await config_service.get_decrypted_key(db, "azure_voice_live")

    # Option A: Return API key directly (simpler, for API key auth)
    # Option B: Exchange for Entra ID token (more secure, for managed identity)
    return {
        "endpoint": config.endpoint,
        "token": api_key,  # or entra_token
        "region": config.region,
        "avatar_endpoint": avatar_config.endpoint if avatar_config else None,
        "avatar_character": config.model_or_deployment or "Lisa-casual-sitting",
        "voice_name": voice_config_value or "zh-CN-XiaoxiaoMultilingualNeural",
    }
```

### Pattern 2: RTClient Lifecycle Hook (Frontend)
**What:** Custom React hook wrapping the rt-client SDK connection lifecycle.
**When to use:** Voice session component mounts.
**Example:**
```typescript
// Source: Reference repo chat-interface.tsx handleConnect/startResponseListener
// frontend/src/hooks/use-voice-live.ts

export function useVoiceLive(options: VoiceLiveOptions) {
  const clientRef = useRef<RTClient | null>(null);
  const [isConnected, setIsConnected] = useState(false);
  const [isConnecting, setIsConnecting] = useState(false);

  const connect = useCallback(async (tokenData: TokenResponse) => {
    setIsConnecting(true);
    try {
      const client = new RTClient(
        new URL(tokenData.endpoint),
        { key: tokenData.token },
        { modelOrAgent: "gpt-4o-realtime-preview", apiVersion: "2025-05-01-preview" }
      );

      const session = await client.configure({
        modalities: ["text", "audio"],
        voice: { type: "azure-standard", name: tokenData.voice_name },
        input_audio_transcription: {
          model: "azure-fast-transcription",
          language: options.language,
        },
        turn_detection: { type: "server_vad" },
        instructions: options.systemPrompt,
        avatar: tokenData.avatar_endpoint ? {
          character: tokenData.avatar_character,
          video: { codec: "h264", crop: { top_left: [560, 0], bottom_right: [1360, 1080] } },
        } : undefined,
        input_audio_noise_reduction: { type: "azure_deep_noise_suppression" },
      });

      clientRef.current = client;
      setIsConnected(true);
      return session; // Contains avatar.ice_servers if avatar enabled
    } finally {
      setIsConnecting(false);
    }
  }, [options]);

  // ... disconnect, sendAudio, sendTextMessage, events iterator
}
```

### Pattern 3: WebRTC Avatar Connection (Frontend)
**What:** Establish WebRTC peer connection for avatar video using ICE servers from session response.
**When to use:** After RTClient.configure() returns avatar session with ICE servers.
**Example:**
```typescript
// Source: Reference repo chat-interface.tsx getLocalDescription/setupPeerConnection
// frontend/src/hooks/use-avatar-stream.ts

export function useAvatarStream(videoRef: RefObject<HTMLDivElement>) {
  const pcRef = useRef<RTCPeerConnection | null>(null);

  const connect = useCallback(async (
    iceServers: RTCIceServer[],
    rtClient: RTClient
  ) => {
    const pc = new RTCPeerConnection({ iceServers });

    // Receive avatar video and audio tracks
    pc.ontrack = (event) => {
      const el = document.createElement(event.track.kind) as HTMLMediaElement;
      el.id = event.track.kind;
      el.srcObject = event.streams[0];
      el.autoplay = true;
      videoRef.current?.appendChild(el);
    };

    pc.addTransceiver("video", { direction: "sendrecv" });
    pc.addTransceiver("audio", { direction: "sendrecv" });

    // SDP offer/answer exchange
    const offer = await pc.createOffer();
    await pc.setLocalDescription(offer);
    await new Promise(r => setTimeout(r, 2000)); // Wait for ICE gathering

    const answer = await rtClient.connectAvatar(
      pc.localDescription as RTCSessionDescription
    );
    await pc.setRemoteDescription(answer as RTCSessionDescriptionInit);

    pcRef.current = pc;
  }, [videoRef]);

  // ... disconnect, clearVideo
}
```

### Pattern 4: Session Mode Extension
**What:** Extend the coaching session model with a `mode` field and integrate with existing lifecycle.
**When to use:** Session creation. Mode determines which UI components render.
**Example:**
```python
# Alembic migration
# Add mode column to coaching_sessions
op.add_column("coaching_sessions", sa.Column(
    "mode", sa.String(20), server_default="text", nullable=False
))
```

### Pattern 5: Transcript Persistence via Backend API
**What:** Voice sessions generate transcripts via rt-client `transcriptChunks()`. Frontend periodically flushes transcript segments to the backend session messages API.
**When to use:** During and after voice sessions for scoring and audit trail.
**Example:**
```typescript
// Frontend sends transcript batches
const flushTranscript = async (
  sessionId: string,
  role: "user" | "assistant",
  content: string
) => {
  await apiClient.post(`/api/v1/sessions/${sessionId}/messages`, {
    role,
    content,
    source: "voice_transcript",
  });
};
```

### Anti-Patterns to Avoid
- **Routing audio through the backend:** Voice Live API is designed for direct browser-to-Azure WebSocket. Proxying audio through FastAPI adds latency and defeats the purpose of sub-1s realtime interaction.
- **Storing API keys in frontend:** Use the token broker pattern. Even for development, the frontend should request a token from the backend.
- **Synchronous audio processing:** All audio capture and playback must use AudioWorklet (not deprecated ScriptProcessorNode). The reference repo correctly uses AudioWorkletNode.
- **Hardcoding avatar character or voice:** These should come from admin config (D-11). The reference repo hardcodes defaults like `Lisa-casual-sitting` -- platform should read from config.
- **Single monolithic voice component:** The reference repo's `chat-interface.tsx` is 1200+ lines. Decompose into hooks (useVoiceLive, useAvatarStream, useAudioHandler) and components (VoiceControls, AvatarView, WaveformViz).

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| WebSocket protocol for Voice Live API | Custom WebSocket framing, event parsing, audio base64 encoding | `rt-client` SDK (RTClient class) | The SDK handles complex protocol negotiation, session configuration, audio chunk streaming, response iteration, avatar SDP exchange. 800+ lines of protocol code |
| Audio capture at 24kHz mono | Custom MediaStream processing | `AudioHandler` class from reference repo + AudioWorklet processor | Handles sample rate conversion, Float32-to-Int16, streaming chunks, playback queue, timeline recording |
| WebRTC SDP exchange for Avatar | Manual SDP offer/answer creation | `RTClient.connectAvatar()` + standard RTCPeerConnection | The SDK handles SDP formatting. Use standard WebRTC API for peer connection lifecycle |
| Token refresh/caching | Custom timer-based token refresh | Azure Identity SDK `DefaultAzureCredential` or simple API-key-based auth | For MVP, API key auth via token broker is sufficient. Entra ID adds complexity without immediate benefit |

**Key insight:** The rt-client SDK and AudioHandler class from the reference repo encapsulate hundreds of lines of protocol-specific code that would be extremely error-prone to rewrite. Copy and adapt rather than rewrite from scratch.

## Common Pitfalls

### Pitfall 1: Region Limitation
**What goes wrong:** Voice Live API only works in `eastus2` and `swedencentral`. Configuring a different region silently fails or returns cryptic WebSocket errors.
**Why it happens:** Azure Voice Live API is in preview with limited regional availability.
**How to avoid:** Validate region in the admin config page before saving. Show a warning if region is not `eastus2` or `swedencentral`. Include region validation in connection tester.
**Warning signs:** WebSocket connection fails immediately after `new RTClient(...)`. Error message mentions "resource not found" or similar.

### Pitfall 2: AudioWorklet Not Loaded
**What goes wrong:** `AudioHandler.initialize()` fails because the audio worklet processor file is not served.
**Why it happens:** The reference repo uses Next.js `public/` directory. In Vite, static files go in `public/` but the path handling differs.
**How to avoid:** Place `audio-processor.js` in `frontend/public/` and load via `this.context.audioWorklet.addModule("/audio-processor.js")`. Verify the file is accessible at the URL in development and production (nginx).
**Warning signs:** Console error: "DOMException: The user aborted a request" or "Failed to load module script".

### Pitfall 3: WebRTC ICE Gathering Timeout
**What goes wrong:** Avatar video never appears because ICE candidates are not gathered before the SDP offer is sent.
**Why it happens:** The reference repo uses a `setTimeout(2000)` hack to wait for ICE gathering. In slow networks this may not be enough; in fast networks it's wasted time.
**How to avoid:** Wait for `iceGatheringState === "complete"` event instead of a fixed timeout. Implement proper ICE gathering with a Promise wrapper and a 5-second maximum timeout.
**Warning signs:** Avatar connection succeeds but video element stays black.

### Pitfall 4: Audio Playback Queue Desync
**What goes wrong:** Audio chunks play out of order or overlap, causing garbled speech.
**Why it happens:** The AudioHandler uses `nextPlayTime` scheduling. If the playback queue is not properly cleared on interruption (user starts speaking), old chunks continue playing.
**How to avoid:** Call `stopStreamingPlayback()` before starting new playback. The reference repo handles this correctly in `handleInputAudio` -- preserve this pattern.
**Warning signs:** Audio glitches, overlapping speech, or delayed responses.

### Pitfall 5: Session Transcript Gaps
**What goes wrong:** Scored session is missing portions of the conversation because voice transcripts were not persisted.
**Why it happens:** Voice sessions generate transcripts asynchronously via `transcriptChunks()`. If the session ends before all transcripts are flushed to the backend, data is lost.
**How to avoid:** Flush transcripts on each completed turn (user speech done, assistant response done). On session end, wait for all pending transcript writes before calling the end-session API.
**Warning signs:** Scoring report references conversation segments that are not in the stored messages.

### Pitfall 6: CORS and WebSocket Upgrade
**What goes wrong:** Browser blocks WebSocket connection to Azure Voice Live API.
**Why it happens:** The rt-client SDK connects directly from browser to Azure's WebSocket endpoint. This is a cross-origin request.
**How to avoid:** Azure Voice Live API handles CORS on their end -- no action needed. However, if using a custom proxy, ensure WebSocket upgrade is not stripped. The token broker pattern avoids this by having the frontend connect directly to Azure.
**Warning signs:** WebSocket connection rejected with CORS error.

### Pitfall 7: Missing audio-processor.js for AudioWorklet
**What goes wrong:** The `AudioHandler` class uses `AudioWorkletNode` with a processor registered via `addModule("/audio-processor.js")`. This file must exist in the public directory.
**Why it happens:** The reference repo includes this file in Next.js `public/`. It needs to be ported to the Vite project's `public/` directory.
**How to avoid:** Copy the AudioWorklet processor from the reference repo. The processor converts Float32 audio data to the format expected by rt-client.
**Warning signs:** AudioHandler.initialize() throws "Module not found" or "Worklet not registered".

## Code Examples

### AudioWorklet Processor (must be in public/audio-processor.js)
```javascript
// Source: Reference repo (inferred from AudioHandler usage pattern)
class AudioRecorderProcessor extends AudioWorkletProcessor {
  constructor() {
    super();
    this.isRecording = false;
    this.port.onmessage = (e) => {
      if (e.data.command === 'START_RECORDING') this.isRecording = true;
      if (e.data.command === 'STOP_RECORDING') this.isRecording = false;
    };
  }

  process(inputs) {
    if (this.isRecording && inputs[0] && inputs[0][0]) {
      this.port.postMessage({
        eventType: 'audio',
        audioData: inputs[0][0], // Float32Array
      });
    }
    return true;
  }
}
registerProcessor('audio-recorder-processor', AudioRecorderProcessor);
```

### Token Broker Endpoint (Backend)
```python
# Source: D-02 decision + reference repo /config endpoint pattern
# backend/app/api/voice_live.py

from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession
from app.dependencies import get_current_user, get_db
from app.models.user import User
from app.services import config_service
from app.utils.exceptions import AppException

router = APIRouter(prefix="/voice-live", tags=["voice-live"])

@router.post("/token")
async def get_voice_live_token(
    db: AsyncSession = Depends(get_db),
    user: User = Depends(get_current_user),
) -> dict:
    """Issue credentials for direct browser-to-Azure Voice Live connection."""
    vl_config = await config_service.get_config(db, "azure_voice_live")
    if not vl_config or not vl_config.is_active:
        raise AppException(
            status_code=503,
            code="VOICE_LIVE_NOT_CONFIGURED",
            message="Voice Live API is not configured",
        )

    api_key = await config_service.get_decrypted_key(db, "azure_voice_live")

    # Also fetch avatar config if available
    avatar_config = await config_service.get_config(db, "azure_avatar")
    avatar_key = ""
    if avatar_config and avatar_config.is_active:
        avatar_key = await config_service.get_decrypted_key(db, "azure_avatar")

    return {
        "endpoint": vl_config.endpoint,
        "token": api_key,
        "region": vl_config.region,
        "model": vl_config.model_or_deployment or "gpt-4o-realtime-preview",
        "avatar_enabled": bool(avatar_config and avatar_config.is_active and avatar_key),
        "avatar_character": avatar_config.model_or_deployment if avatar_config else "Lisa-casual-sitting",
    }
```

### Session Mode Extension (Alembic Migration)
```python
# backend/alembic/versions/xxxx_add_session_mode.py
def upgrade():
    op.add_column(
        "coaching_sessions",
        sa.Column("mode", sa.String(20), server_default="text", nullable=False),
    )

def downgrade():
    with op.batch_alter_table("coaching_sessions") as batch_op:
        batch_op.drop_column("mode")
```

### Voice Live Connection Config (Azure Config Extension)
```python
# Extend SERVICE_DISPLAY_NAMES in backend/app/api/azure_config.py
SERVICE_DISPLAY_NAMES = {
    # ... existing entries ...
    "azure_voice_live": "Azure Voice Live API",
    # azure_avatar already exists
}
```

### Frontend Mode Selector Component
```typescript
// Source: D-08 decision
// frontend/src/components/voice/mode-selector.tsx
type SessionMode = "text" | "voice" | "avatar";

interface ModeSelectorProps {
  value: SessionMode;
  onChange: (mode: SessionMode) => void;
  voiceLiveAvailable: boolean;
  avatarAvailable: boolean;
}

export function ModeSelector({
  value, onChange, voiceLiveAvailable, avatarAvailable
}: ModeSelectorProps) {
  return (
    <div className="flex gap-2">
      <Button variant={value === "text" ? "default" : "outline"} onClick={() => onChange("text")}>
        {t("voice.mode.text")}
      </Button>
      <Button
        variant={value === "voice" ? "default" : "outline"}
        disabled={!voiceLiveAvailable}
        onClick={() => onChange("voice")}
      >
        {t("voice.mode.voice")}
      </Button>
      <Button
        variant={value === "avatar" ? "default" : "outline"}
        disabled={!avatarAvailable}
        onClick={() => onChange("avatar")}
      >
        {t("voice.mode.avatar")}
      </Button>
    </div>
  );
}
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Separate STT + LLM + TTS calls (3 round trips) | Azure Voice Live API (unified pipeline, single WebSocket) | 2025 Preview | Sub-1s latency vs 3-5s with separate calls |
| OpenAI Realtime API (gpt-4o-realtime-preview) | Azure Voice Live API with Azure-specific features | 2025-05 | Adds Azure voices (DragonHD), Avatar support, noise suppression, echo cancellation, Semantic VAD |
| Avatar via separate TURN server setup | Avatar integrated into Voice Live session config | rt-client v0.5.2 | Single `configure()` call handles both voice and avatar; ICE servers returned in session response |
| ScriptProcessorNode for audio capture | AudioWorkletNode (AudioWorklet API) | Chrome 66+ (2018) | Non-blocking audio processing, no main thread jank |

**Deprecated/outdated:**
- `@app.on_event("startup")` -- use `lifespan` context manager (already done in project)
- `ScriptProcessorNode` -- replaced by AudioWorklet; reference repo correctly uses AudioWorkletNode
- OpenAI Realtime API v2024-10-01 -- replaced by v2025-05-01-preview with enhanced features

## Open Questions

1. **rt-client tgz distribution**
   - What we know: The rt-client package is a patched fork (`rt-client-0.5.2.tgz`) not published to npm. The reference repo includes it as a local file.
   - What's unclear: Whether a newer version exists; whether it will be published to npm. The source repo is at `github.com/yulin-li/aoai-realtime-audio-sdk` branch `feature/voice-agent`.
   - Recommendation: Copy the tgz from the reference repo into the frontend directory and install via `npm install ./rt-client-0.5.2.tgz`. Pin the version. Check for updates periodically.

2. **Token broker: API key vs Entra ID token**
   - What we know: The reference repo supports both API key auth and Entra ID token auth. Voice Live API accepts either.
   - What's unclear: Whether the production deployment will use managed identity (Entra ID) or API key auth.
   - Recommendation: Start with API key auth (simpler -- admin enters key in config page, backend passes it to frontend via token endpoint). Architecture supports adding Entra ID token generation later by installing `azure-identity` and using `DefaultAzureCredential`.

3. **Audio-processor.js content**
   - What we know: The AudioHandler references `audio-recorder-processor` worklet. The reference repo serves this from Next.js public directory.
   - What's unclear: The exact file is not in the reference repo's Git contents (may be generated or in a different location).
   - Recommendation: Create a minimal AudioWorklet processor that captures Float32 audio and posts it to the main thread. The pattern is well-documented and the example above covers the needed functionality.

4. **Transcript batching strategy**
   - What we know: rt-client provides `transcriptChunks()` for both user and assistant speech. These are partial strings that build up progressively.
   - What's unclear: Optimal batching -- per-turn (after each VAD silence detection) vs periodic (every N seconds) vs on-complete (all at once).
   - Recommendation: Persist one message per completed turn. User speech: on `input_audio` item completion (provides full transcription). Assistant speech: on response completion (provides full transcript). This matches the existing text session message model.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| Node.js | Frontend build + dev | Yes | v23.11.0 | -- |
| Python 3.11+ | Backend API | Yes | 3.11.9 | -- |
| npm | Frontend package management | Yes | 11.8.0 | -- |
| rt-client SDK | Voice Live WebSocket | No (must install) | 0.5.2 (tgz) | Copy from reference repo |
| azure-identity | Entra token generation | No (optional) | -- | Use API key auth instead |
| WebRTC (browser) | Avatar video | Yes (browser native) | -- | -- |
| AudioWorklet (browser) | Audio capture | Yes (Chrome 66+) | -- | -- |

**Missing dependencies with no fallback:**
- `rt-client-0.5.2.tgz` must be copied from the reference repo to `frontend/`

**Missing dependencies with fallback:**
- `azure-identity` Python package -- use API key auth instead of Entra ID tokens for MVP

## Sources

### Primary (HIGH confidence)
- Reference repo `huqianghui/Voice-Live-Agent-With-Avadar` -- full source code analyzed: `chat-interface.tsx` (1200+ lines), `audio.ts` (AudioHandler class), `package.json` (rt-client v0.5.2 dependency)
- rt-client SDK source `yulin-li/aoai-realtime-audio-sdk` branch `feature/voice-agent` -- TypeScript models (756 lines) with full Avatar, Voice Live, noise suppression, echo cancellation types
- VoiceLiveAgent-README.md -- Architecture overview, setup instructions, region limitations, authentication requirements
- Avatar-README.md -- WebRTC connection flow, SDP exchange, video configuration

### Secondary (MEDIUM confidence)
- Existing codebase analysis: `backend/app/services/agents/avatar/azure.py` (stub), `backend/app/api/azure_config.py` (config patterns), `backend/app/services/connection_tester.py` (test patterns), `backend/app/models/session.py` (session model), `frontend/src/pages/admin/azure-config.tsx` (admin config page)
- Azure Voice Live API documentation references in READMEs (learn.microsoft.com links)

### Tertiary (LOW confidence)
- Azure Voice Live API production readiness and long-term support (currently in preview)
- Future npm publication of rt-client package

## Metadata

**Confidence breakdown:**
- Standard stack: MEDIUM-HIGH - rt-client SDK is confirmed from reference repo source; Azure Voice Live API is preview but customer-validated
- Architecture: HIGH - Reference implementation provides complete working code; decomposition patterns are well-understood React patterns
- Pitfalls: HIGH - Identified from direct analysis of reference repo code patterns and Azure documentation
- Token broker pattern: MEDIUM - API key approach is straightforward; Entra ID path may need refinement based on deployment requirements

**Research date:** 2026-03-27
**Valid until:** 2026-04-27 (30 days -- Azure Voice Live API is preview, may change)

</details>

## UI Specification

<details><summary>Click to expand UI spec</summary>

# Phase 8 -- UI Design Contract

> Visual and interaction contract for the Voice & Avatar Demo Integration phase: voice session mode selector, avatar video view with waveform fallback, voice controls, real-time transcript overlay, admin config extensions for Voice Live and Avatar, and three-mode graceful fallback chain (avatar+voice, voice-only, text-only). Generated by gsd-ui-researcher, verified by gsd-ui-checker.

---

## Design System

| Property | Value |
|----------|-------|
| Tool | manual shadcn/ui adaptation (no `components.json`) -- inherited from Phase 1 |
| Preset | not applicable -- components adapted from local Figma Make exports |
| Component library | Radix UI primitives via shadcn/ui wrappers |
| Icon library | lucide-react ^0.460.0 |
| Font | Inter (EN) + Noto Sans SC (CN), loaded via Google Fonts |

**Source:** Phase 1 UI-SPEC (established design system); no changes for Phase 8.

**Note:** Phase 8 introduces no new UI primitive dependencies from Radix/shadcn. All new voice and avatar components are compositions of existing primitives (Button, Dialog, ScrollArea, Switch, Tooltip, Card, Badge, Avatar, Skeleton) and project-specific components. The only new frontend dependency is `rt-client` v0.5.2 (Azure Voice Live SDK, installed from local tgz). No new Radix primitives or shadcn/ui base components are required.

---

## Spacing Scale

Declared values (inherited from Phase 1, multiples of 4):

| Token | Value | Usage |
|-------|-------|-------|
| xs | 4px | Icon gaps, inline padding, status indicator spacing |
| sm | 8px | Compact element spacing, mode selector button gaps |
| md | 16px | Default element spacing, panel internal padding, voice controls padding |
| lg | 24px | Section padding inside panels, avatar view internal padding |
| xl | 32px | Layout gaps between major panels |
| 2xl | 48px | Major section breaks |
| 3xl | 64px | Session header height (64px, matching existing coaching header) |

Exceptions:
- Avatar video area height (embedded mode): 280px (35 * 8px) -- taller than conference stage (200px) because avatar video is the primary visual element in voice sessions
- Avatar video area height (full-screen mode): `calc(100vh - 64px - 80px)` -- full viewport minus header (64px) and floating transcript bar (80px)
- Waveform visualization height: 120px (15 * 8px) -- fallback display area when avatar is unavailable
- Mode selector bar height: 48px (6 * 8px) -- pill-style segmented control for text/voice/avatar mode
- Floating transcript overlay height: 80px (10 * 8px) -- semi-transparent bar at bottom of full-screen avatar view
- Voice control bar height: 64px (8 * 8px) -- centered mic button with status indicators
- Mobile touch target minimum: 44px (WCAG 2.5.5 conformance, inherited)
- Mic button diameter: 56px (7 * 8px) -- larger than standard button for primary voice interaction affordance

**Source:** Phase 1 UI-SPEC spacing scale; CONTEXT.md D-05 (embedded vs full-screen); RESEARCH.md Pattern 2/3 (avatar/voice layout)

---

## Typography

| Role | Size | Weight | Line Height | CSS Variable |
|------|------|--------|-------------|--------------|
| Body | 16px (1rem) | 400 (normal) | 1.5 | `--text-base` / `--font-weight-normal` |
| Label | 16px (1rem) | 500 (medium) | 1.5 | `--text-base` / `--font-weight-medium` |
| Heading (h3) | 18px (1.125rem) | 500 (medium) | 1.5 | `--text-lg` / `--font-weight-medium` |
| Display (h1) | 24px (1.5rem) | 500 (medium) | 1.5 | `--text-2xl` / `--font-weight-medium` |

Font stack: `'Inter', 'Noto Sans SC', sans-serif`

**Phase 8 additions -- no new type roles, but specific usage rules:**
- Mode selector button text: `text-sm` (14px) at weight 500, uppercase
- Connection status text: `text-sm` (14px) at weight 400, `text-muted-foreground`
- Floating transcript text (full-screen mode): `text-base` (16px) at weight 400, white on semi-transparent dark background
- Floating transcript speaker name: `text-sm` (14px) at weight 500, colored per speaker
- Waveform label ("Listening..." / "Speaking..."): `text-sm` (14px) at weight 500, centered below waveform
- Voice status indicator text: `text-xs` (12px) at weight 500, uppercase, paired with dot indicator
- Admin config section headers (Voice Live / Avatar): `text-lg` (18px) at weight 500, matching existing Azure Config page

**Sizes declared (4 total, unchanged):** 16px, 18px, 20px, 24px
**Weights declared (2 total, unchanged):** 400 (normal), 500 (medium)

**Source:** Phase 1 UI-SPEC typography; existing conference component patterns (conference-stage, transcription-line)

---

## Color

### Primary Palette (Light Mode, inherited from Phase 1)

| Role | Value | Tailwind Class | Usage |
|------|-------|----------------|-------|
| Dominant (60%) | `#FFFFFF` | `bg-background` | Page background, mode selector container |
| Secondary (30%) | `#F8FAFC` / `#ECECF0` | `bg-muted` | Side panels background, transcript panel background |
| Accent (10%) | `#1E40AF` | `bg-primary` | Primary CTA buttons, active mode indicator, connect button |
| Destructive | `#EF4444` | `bg-destructive` | End session button, disconnect button, error states |

### Voice/Avatar-Specific Color Assignments

| Element | Color | Token | Rationale |
|---------|-------|-------|-----------|
| Avatar video background | `#0F172A` (slate-900) | `bg-slate-900` | Dark backdrop for avatar video, matches existing conference stage pattern |
| Waveform visualization bars | `#1E40AF` | `bg-primary` | Primary accent, animated bars represent active voice connection |
| Waveform background (audio-only mode) | `#0F172A` (slate-900) | `bg-slate-900` | Same dark backdrop as avatar area for visual consistency |
| Mic button: idle | `#1E40AF` | `bg-primary text-primary-foreground` | Ready to record |
| Mic button: listening (active) | `#22C55E` | `bg-strength text-white` | Green = actively capturing audio, pulse animation |
| Mic button: processing (AI responding) | `#F97316` | `bg-weakness text-white` | Orange = AI is thinking/speaking, user should wait |
| Mic button: muted | `#717182` | `bg-muted-foreground text-white` | Gray = mic is muted |
| Connection status: connecting | `#F97316` | `text-weakness` | Orange dot + "Connecting..." text |
| Connection status: connected | `#22C55E` | `text-strength` | Green dot + "Connected" text |
| Connection status: disconnected | `#EF4444` | `text-destructive` | Red dot + "Disconnected" text |
| Connection status: error | `#EF4444` | `text-destructive` | Red dot + error message |
| Mode selector: active mode | `#1E40AF` on white | `bg-primary text-primary-foreground` | Selected mode button in segmented control |
| Mode selector: inactive mode | transparent | `text-muted-foreground hover:text-foreground` | Unselected mode button |
| Mode selector: disabled mode | transparent | `text-muted-foreground opacity-50 cursor-not-allowed` | Unavailable mode (e.g., avatar when not configured) |
| Floating transcript background | `rgba(0, 0, 0, 0.7)` | Custom class | Semi-transparent dark overlay for text readability on avatar video |
| Floating transcript text | `#FFFFFF` | `text-white` | White text on dark semi-transparent background |
| User transcript label | `#1E40AF` | `text-primary` | Distinguished as primary actor, matching conference pattern |
| Assistant transcript label | `#22C55E` | `text-strength` | Green for AI/HCP responses |

### Accent Reserved For (explicit list, Phase 8 additions)

Inherited from Phase 1 reserved list, plus:
7. Active mode in mode selector (text/voice/avatar segmented control)
8. Mic button idle state (primary call-to-action for voice)
9. Waveform visualization bars (active voice connection indicator)
10. "Connect" / "Start Voice Session" CTA button
11. Connection status: connected dot

NOT used for: avatar video container borders (use `--border`), transcript panel background (use `--muted`), admin config card borders (use `--border`).

**Source:** Phase 1 UI-SPEC color contract; CONTEXT.md D-05/D-06 (embedded/full-screen, waveform fallback); existing conference-stage.tsx dark avatar area pattern; existing chat-input.tsx recording state colors

---

## Layout Contract

### Voice Session Page -- Embedded Mode (Default)

The voice session page reuses the existing full-screen three-panel coaching layout from F2F training-session.tsx and conference-session.tsx, with the center panel's avatar area replaced by a live video element or waveform fallback.

```
+-------------------------------------------------------------------+
| Session Header (h=64px)                                            |
| [Timer] [Scenario Title] [Mode Badge] [Connection] [End Btn]     |
+-------------------+----------------------------+------------------+
| Scenario Panel    | Voice Stage (center)        | Hints Panel      |
| (w=240px,         | (flex-1, min-w=480px)       | (w=280px,        |
| collapsible)      |                             | collapsible)     |
|                   | +------------------------+  |                  |
| HCP Profile       | | Avatar/Waveform Area   |  | Key Messages     |
| ----------        | | (h=280px)              |  | [ ] Message 1    |
| Key Messages      | |                        |  | [x] Message 2    |
| [ ] Message 1    | | <video> element (avatar)|  | ----------       |
| [x] Message 2    | |  -- OR --               |  | Coaching Hints   |
| [ ] Message 3    | | Waveform + HCP name    |  | [hint text]      |
| ----------        | |  -- OR --               |  |                  |
| Scoring Criteria  | | Placeholder (text mode) |  |                  |
|                   | +------------------------+  |                  |
|                   |                             |                  |
|                   | Transcript Area             |                  |
|                   | (ScrollArea, auto-scroll)   |                  |
|                   | [User] Hello doctor...      |                  |
|                   | [HCP] Good morning...       |                  |
|                   |                             |                  |
|                   | +------------------------+  |                  |
|                   | | Voice Controls (h=64px)|  |                  |
|                   | | [Mute] [MIC BTN] [Kbd] |  |                  |
|                   | +------------------------+  |                  |
+-------------------+----------------------------+------------------+
```

### Voice Session Page -- Full-Screen Immersive Mode (Avatar)

Triggered by user toggle. Hides side panels, maximizes avatar video.

```
+-------------------------------------------------------------------+
| Session Header (h=64px, semi-transparent overlay)                  |
| [Timer] [Scenario] [Mode] [Embedded View] [Connection] [End]     |
+-------------------------------------------------------------------+
|                                                                   |
|                     Avatar Video (full viewport)                  |
|                     <video> element fills remaining space          |
|                     bg-slate-900 when no video                    |
|                                                                   |
|                                                                   |
|                                                                   |
+-------------------------------------------------------------------+
| Floating Transcript (h=80px, semi-transparent bg)                  |
| [HCP] "Good morning, what can I help you with?"                  |
+-------------------------------------------------------------------+
| Voice Controls (h=64px, centered)                                  |
| [Mute] [ MIC BUTTON (56px) ] [Keyboard] [Embedded View]         |
+-------------------------------------------------------------------+
```

### Mode Selector (Pre-Session)

Shown on the scenario selection page or session start dialog before a coaching session begins.

```
+-----------------------------------------------+
| Select Session Mode                            |
|                                                |
| +----------+ +----------+ +----------+        |
| |  Text    | |  Voice   | |  Avatar  |        |
| | (icon)   | | (icon)   | | (icon)   |        |
| | Default  | | (if avl) | | (if avl) |        |
| +----------+ +----------+ +----------+        |
|                                                |
| [disabled tooltip: "Voice Live not configured"]|
| [disabled tooltip: "Avatar not configured"]    |
+-----------------------------------------------+
```

### Admin Azure Config Page Extension

Extend the existing Azure Config page with two new service cards:

```
Existing cards:
  [Azure OpenAI] [Azure Speech STT] [Azure Speech TTS]
  [Azure AI Avatar] [Azure Content Understanding]
  [Azure OpenAI Realtime] [Azure Database]

New cards:
  [Azure Voice Live API]  -- icon: Phone (lucide)
    Fields: endpoint, api_key, region (dropdown: eastus2, swedencentral)
    Region validation: show warning badge if not eastus2 or swedencentral
    Test Connection button

Note: Azure AI Avatar card already exists. Voice Live uses Avatar config
for character/voice when avatar is enabled.
```

### Voice Stage (Center Panel) -- Sub-Areas

| Sub-Area | Height | Content |
|----------|--------|---------|
| Avatar/Waveform area | 280px (embedded), flexible (full-screen) | `<video>` element for WebRTC avatar, or waveform canvas for audio-only, or static HCP avatar fallback for text mode |
| Transcript area | flex-1 (fills remaining space) | ScrollArea with ChatBubble components showing real-time transcripts, auto-scrolls on new content |
| Voice controls | 64px | Centered mic button (56px diameter), mute toggle, keyboard input toggle, view mode toggle |

### Responsive Behavior

| Breakpoint | Behavior |
|------------|----------|
| Desktop (>=1024px) | Full 3-column layout: scenario panel + voice stage + hints panel |
| Tablet (640-1023px) | Side panels collapsed by default, voice stage fills width, controls remain visible |
| Mobile (<640px) | Single column: header, voice stage (full width with reduced avatar area height 200px), controls; side panels accessible via sheet/drawer overlay |

**Source:** CONTEXT.md D-05 (embedded vs full-screen); CONTEXT.md D-06 (waveform fallback); RESEARCH.md architecture patterns; existing training-session.tsx and conference-session.tsx layout patterns

---

## Copywriting Contract

All copy delivered via react-i18next `voice` namespace (new). English canonical copy below; Chinese translations in `public/locales/zh-CN/voice.json`.

### Voice Namespace (`voice.json`)

| Element | Key | English Copy | Chinese Copy |
|---------|-----|-------------|--------------|
| **Primary CTA** | `voice.startSession` | **Start Voice Session** | **开始语音对话** |
| Page title | `voice.title` | Voice Coaching Session | 语音训练对话 |
| Mode: text | `voice.mode.text` | Text | 文字 |
| Mode: voice | `voice.mode.voice` | Voice | 语音 |
| Mode: avatar | `voice.mode.avatar` | Avatar | 数字人 |
| Mode selector label | `voice.modeSelector` | Session Mode | 对话模式 |
| Connect button | `voice.connect` | Connect | 连接 |
| Disconnect button | `voice.disconnect` | Disconnect | 断开连接 |
| Mute button | `voice.mute` | Mute | 静音 |
| Unmute button | `voice.unmute` | Unmute | 取消静音 |
| Keyboard input toggle | `voice.keyboardInput` | Type a message | 键入消息 |
| Full-screen toggle | `voice.fullScreen` | Full Screen | 全屏模式 |
| Embedded view toggle | `voice.embeddedView` | Embedded View | 嵌入视图 |
| Connection: connecting | `voice.status.connecting` | Connecting... | 连接中... |
| Connection: connected | `voice.status.connected` | Connected | 已连接 |
| Connection: disconnected | `voice.status.disconnected` | Disconnected | 已断开 |
| Connection: reconnecting | `voice.status.reconnecting` | Reconnecting... | 重新连接中... |
| Waveform: listening | `voice.listening` | Listening... | 正在聆听... |
| Waveform: speaking | `voice.speaking` | Speaking... | 正在说话... |
| Waveform: idle | `voice.idle` | Ready | 就绪 |
| Transcript label: user | `voice.transcript.user` | You | 你 |
| Transcript label: hcp | `voice.transcript.hcp` | Dr. {{name}} | {{name}} 医生 |
| Mode badge: text | `voice.modeBadge.text` | Text Mode | 文字模式 |
| Mode badge: voice | `voice.modeBadge.voice` | Voice Mode | 语音模式 |
| Mode badge: avatar | `voice.modeBadge.avatar` | Avatar Mode | 数字人模式 |

### Empty State Copy

| Element | Key | English Copy | Chinese Copy |
|---------|-----|-------------|--------------|
| Transcript empty (voice) | `voice.emptyTranscript` | Start speaking to begin the conversation. Your transcript will appear here. | 开始说话来开始对话。您的对话记录将显示在这里。 |
| Transcript empty (text) | `voice.emptyTranscriptText` | Type a message to begin the conversation. | 输入消息来开始对话。 |
| Avatar placeholder | `voice.avatarPlaceholder` | Avatar will appear when connected. | 数字人将在连接后显示。 |
| No voice config | `voice.notConfigured` | Voice mode is not available. Contact your admin to configure Azure Voice Live API. | 语音模式不可用。请联系管理员配置 Azure Voice Live API。 |
| No avatar config | `voice.avatarNotConfigured` | Avatar mode is not available. Voice-only mode will be used instead. | 数字人模式不可用。将使用纯语音模式。 |

### Error State Copy

| Element | Key | English Copy | Chinese Copy |
|---------|-----|-------------|--------------|
| Connection failed | `voice.error.connectionFailed` | Failed to connect to voice service. Check your network and try again. | 连接语音服务失败。请检查网络并重试。 |
| Microphone denied | `voice.error.micDenied` | Microphone access was denied. Please allow microphone access in your browser settings. | 麦克风访问被拒绝。请在浏览器设置中允许麦克风访问。 |
| Avatar failed | `voice.error.avatarFailed` | Avatar connection failed. Switching to voice-only mode. | 数字人连接失败。切换到纯语音模式。 |
| Token expired | `voice.error.tokenExpired` | Session token expired. Reconnecting... | 会话令牌已过期。正在重新连接... |
| Region unsupported | `voice.error.regionUnsupported` | Voice Live API is not available in the configured region. Supported regions: East US 2, Sweden Central. | Voice Live API 在配置的区域不可用。支持的区域：美国东部 2、瑞典中部。 |
| Audio worklet failed | `voice.error.audioWorkletFailed` | Audio system initialization failed. Please refresh the page. | 音频系统初始化失败。请刷新页面。 |
| WebRTC failed | `voice.error.webrtcFailed` | Video connection failed. Switching to voice-only mode. | 视频连接失败。切换到纯语音模式。 |

### Destructive Actions

| Action | Confirmation Approach | Copy |
|--------|----------------------|------|
| End Voice Session | Dialog confirmation (same pattern as F2F and conference) | Title: "End Voice Session" / Body: "Are you sure you want to end this voice coaching session? Your conversation will be scored and cannot be resumed." / Confirm: "End Session" (destructive button) / Cancel: "Continue Session" (outline button) |
| Disconnect (mid-session) | Inline confirmation (no dialog, button changes to "Confirm Disconnect?" for 3 seconds, then reverts) | Button text: "Disconnect" -> "Confirm?" -> reverts to "Disconnect" |

| Key | English Copy | Chinese Copy |
|-----|-------------|--------------|
| `voice.endSession` | End Session | 结束对话 |
| `voice.endSessionTitle` | End Voice Session | 结束语音对话 |
| `voice.endSessionConfirm` | Are you sure you want to end this voice coaching session? Your conversation will be scored and cannot be resumed. | 确定要结束此次语音训练对话吗？您的对话将被评分，且无法恢复。 |
| `voice.continueSession` | Continue Session | 继续对话 |

### Admin Config Copy (extend admin namespace)

| Key | English Copy | Chinese Copy |
|-----|-------------|--------------|
| `admin.voiceLive.name` | Azure Voice Live API | Azure Voice Live API |
| `admin.voiceLive.description` | Real-time voice coaching with GPT-4o Realtime | 使用 GPT-4o Realtime 的实时语音训练 |
| `admin.voiceLive.regionWarning` | Voice Live API is only available in East US 2 and Sweden Central regions. | Voice Live API 仅在美国东部 2 和瑞典中部区域可用。 |
| `admin.voiceLive.regionLabel` | Region | 区域 |

**Source:** CONTEXT.md D-05/D-06/D-08/D-10/D-11 (mode selector, fallback, admin config); existing coach/conference namespace patterns; i18n convention from CLAUDE.md

---

## Component Inventory (Phase 8)

### New Voice Components

| Component | Purpose | Location | Reuses |
|-----------|---------|----------|--------|
| `voice-session.tsx` | Main voice session container: mode detection, fallback chain, layout orchestration | `components/voice/` | Training-session.tsx page pattern, Dialog, Button |
| `avatar-view.tsx` | Avatar video element with WebRTC stream, dark background, HCP name overlay | `components/voice/` | `<video>` element, existing conference-stage dark area pattern |
| `waveform-viz.tsx` | Animated waveform visualization for audio-only mode (Web Audio API AnalyserNode, canvas) | `components/voice/` | Canvas element, design token colors |
| `voice-controls.tsx` | Centered mic button (56px), mute toggle, keyboard input toggle, view mode toggle | `components/voice/` | Button, Tooltip, TooltipTrigger, TooltipContent |
| `voice-transcript.tsx` | Real-time transcript display with speaker labels, auto-scroll, used in both embedded and floating modes | `components/voice/` | ScrollArea, ChatBubble pattern |
| `floating-transcript.tsx` | Semi-transparent transcript overlay for full-screen immersive mode | `components/voice/` | Custom positioned div, voice-transcript content |
| `mode-selector.tsx` | Segmented control for text/voice/avatar mode selection with availability detection | `components/voice/` | Button (variant toggle pattern from ChatInput), Badge, Tooltip |
| `connection-status.tsx` | Dot indicator + text showing voice connection state (connecting/connected/disconnected/error) | `components/voice/` | Badge pattern, dot indicator |
| `voice-session-header.tsx` | Header bar for voice session: timer, scenario title, mode badge, connection status, end button | `components/voice/` | Existing conference-header pattern, SessionTimer, Badge, Button |
| `index.ts` | Barrel exports for all voice components | `components/voice/` | -- |

### New Pages

| Page | Purpose | Location |
|------|---------|----------|
| `voice-session.tsx` | Voice coaching session page (full-screen, no UserLayout, routes from scenario selection) | `pages/user/` |

### Extended Existing Components

| Component | Extension | Location |
|-----------|-----------|----------|
| `azure-config.tsx` (admin page) | Add Voice Live service card entry to `AZURE_SERVICES` array and `SERVICE_KEY_MAP` | `pages/admin/` |

### Existing Components Reused Without Modification

| Component | Voice Session Usage |
|-----------|---------------------|
| `ChatBubble` | Transcript messages in embedded mode (sender="user" / sender="hcp") |
| `ScenarioPanel` (LeftPanel) | HCP profile, key messages, scoring criteria -- identical to F2F |
| `HintsPanel` (RightPanel) | Real-time coaching hints -- identical to F2F |
| `ChatInput` | Keyboard input fallback within voice sessions (when user toggles to type) |
| `SessionTimer` | Elapsed time display in session header |
| `Button`, `Dialog`, `ScrollArea`, `Avatar`, `Badge`, `Switch`, `Tooltip`, `Skeleton`, `Separator` | Various UI compositions |
| `ServiceConfigCard` | Admin config card template for Voice Live service |

### New Hooks

| Hook | Purpose | Location |
|------|---------|----------|
| `use-voice-live.ts` | RTClient lifecycle: connect, configure, disconnect, send audio, receive responses | `hooks/` |
| `use-avatar-stream.ts` | WebRTC peer connection, ICE handling, video track management | `hooks/` |
| `use-audio-handler.ts` | AudioHandler wrapper: mic capture, playback queue, waveform data extraction | `hooks/` |
| `use-voice-token.ts` | TanStack Query mutation for fetching voice session token from backend token broker | `hooks/` |

### New TypeScript Types

| File | Contents | Location |
|------|----------|----------|
| `voice-live.ts` | `SessionMode`, `VoiceLiveToken`, `VoiceConnectionState`, `AudioState`, `TranscriptSegment`, voice hook option types | `types/` |

---

## Interaction States

### Voice Session Lifecycle States

| State | Visual | User Actions Available |
|-------|--------|----------------------|
| Mode Selection (pre-session) | Mode selector visible on scenario selection or session start. Text always available; Voice and Avatar show availability badges or disabled tooltips | Select mode, start session |
| Connecting | Connection status shows orange dot + "Connecting...", mic button disabled with Loader2 spinner, avatar area shows Skeleton placeholder, transcript empty | Wait, or cancel to fall back to text |
| Connected (idle) | Connection status shows green dot + "Connected", mic button pulses subtly to invite interaction, avatar shows idle animation or waveform shows flat line, "Ready" label | Speak into mic, or toggle to keyboard input |
| Listening (user speaking) | Mic button turns green with pulse animation, waveform shows active amplitude, transcript shows partial user text in real-time with typing cursor, avatar shows listening pose | Speak naturally; VAD detects end of speech automatically |
| Processing (AI responding) | Mic button turns orange, waveform shows AI speech amplitude, transcript shows streaming assistant text, avatar lip-syncs with audio response | Listen to response; can interrupt by speaking (barge-in via VAD) |
| Fallback: avatar failed | Toast notification "Avatar connection failed. Switching to voice-only mode.", avatar area transitions to waveform visualization (300ms fade), session continues | Continue voice interaction without avatar |
| Fallback: voice failed | Toast notification "Voice connection failed. Switching to text mode.", voice controls replaced by ChatInput, session continues as text-only | Type messages as in standard F2F session |
| Session ended | All controls disabled, "Session complete -- View Results" banner, connection auto-closed | Navigate to scoring page |
| Disconnected (unexpected) | Connection status shows red dot + "Disconnected", auto-reconnect attempt (up to 3 retries with 2s backoff), reconnecting spinner | Wait for reconnect, or end session |
| Error (unrecoverable) | Error toast with specific message (see error copy), fallback to text mode, error banner in avatar area | Switch to text mode, retry connection, or end session |

### Mic Button States

| State | Background | Icon | Animation | Label (screen reader) |
|-------|-----------|------|-----------|----------------------|
| Idle (ready) | `bg-primary` | Mic (lucide) | None | "Start speaking" |
| Listening | `bg-strength` | Mic (lucide) | Pulse ring animation (1.5s infinite, ring expands and fades) | "Listening, speak now" |
| AI Speaking | `bg-weakness` | Volume2 (lucide) | None | "AI is responding" |
| Muted | `bg-muted-foreground` | MicOff (lucide) | None | "Microphone muted" |
| Connecting | `bg-muted` | Loader2 (lucide) | Spin animation | "Connecting to voice service" |
| Disabled | `bg-muted opacity-50` | Mic (lucide) | None | "Voice not available" |

### Waveform Visualization States

| State | Visual |
|-------|--------|
| Idle | 5 bars at minimum height (4px), `bg-primary opacity-30` |
| Listening (user) | 5 bars animate based on mic input amplitude from AnalyserNode, `bg-primary`, bars oscillate at 60fps |
| Speaking (AI) | 5 bars animate based on playback audio amplitude, `bg-strength`, bars oscillate at 60fps |
| Disconnected | 5 bars at minimum height, `bg-muted-foreground opacity-30` |

### Avatar Video States

| State | Visual |
|-------|--------|
| Connecting | `bg-slate-900` with centered Skeleton circle (size-20) + "Connecting avatar..." text |
| Connected (idle) | `<video>` element showing avatar idle animation, HCP name below |
| Connected (speaking) | `<video>` element showing avatar with lip-sync, audio plays through avatar track |
| Failed | Transition (300ms fade) to waveform visualization, toast notification |
| Full-screen | `<video>` fills viewport height minus header and controls, overlaid floating transcript |

### Mode Selector States

| Mode | Available | Visual |
|------|-----------|--------|
| Text | Always | Active pill: `bg-primary text-primary-foreground`, MessageSquare icon |
| Voice | Only when Voice Live configured + connected | Active pill: `bg-primary text-primary-foreground`, Mic icon. Disabled: `opacity-50` + tooltip "Voice Live not configured" |
| Avatar | Only when Voice Live + Avatar configured + connected | Active pill: `bg-primary text-primary-foreground`, User icon. Disabled: `opacity-50` + tooltip "Avatar not configured" |

### Admin Config Region Validation

| State | Visual |
|-------|--------|
| Region = eastus2 or swedencentral | Normal input, green check icon after field |
| Region = other value | Orange warning badge below field: "Voice Live API is only available in East US 2 and Sweden Central regions." |
| Region = empty | Normal empty input, no warning |

---

## Accessibility Contract

Inherited from Phase 1, plus Phase 8 additions:

| Requirement | Implementation |
|-------------|----------------|
| Color contrast | All status colors meet WCAG AA for their usage. Green/orange mic states use white foreground (7:1+ ratio). Floating transcript white-on-black-70% meets 4.5:1 minimum. |
| Focus indicators | Mic button receives visible focus ring (3px `--ring` color). Mode selector buttons are focusable via tab. Keyboard input toggle allows tabbing into ChatInput. |
| Keyboard navigation | Tab order: mode selector -> transcript area -> voice controls (mic, mute, keyboard toggle) -> side panel toggles. Space/Enter activates mic button. Escape closes end-session dialog. |
| Screen reader | `role="region"` and `aria-label` on avatar area, transcript area, voice controls. `aria-live="polite"` on transcript for new messages. `aria-live="assertive"` on connection status changes. Mic button `aria-label` changes per state (see Mic Button States table). |
| Touch targets | Mic button: 56px diameter (exceeds 44px minimum). Mute, keyboard, view toggles: 44px minimum. Mode selector buttons: 44px height. |
| Media autoplay | Avatar video uses `autoplay` and `playsinline` attributes. Audio playback initiated only after user interaction (mic button click satisfies browser autoplay policy). |
| Audio indicators | Waveform visualization provides visual feedback for audio that would otherwise be invisible, supporting deaf and hard-of-hearing users during voice sessions. |

---

## Border Radius (Inherited)

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-sm` | 6px | Buttons, inputs, mode selector pills |
| `--radius-md` | 8px | Transcript cards, config cards |
| `--radius-lg` | 10px | Panel containers, avatar view container |
| `--radius-xl` | 14px | End session dialog |

Mic button uses `rounded-full` (50% radius) for circular shape.
Waveform bars use `rounded-full` for pill shapes.
Floating transcript overlay uses `rounded-t-lg` for top corners only.

---

## Shadows (Inherited)

| Token | Usage in Phase 8 |
|-------|-------------------|
| Card shadow (`0 1px 3px rgba(0,0,0,0.1)`) | Mode selector container, voice control bar in embedded mode |
| Elevated (`0 4px 6px -1px rgba(0,0,0,0.1)`) | End session dialog, floating transcript in full-screen mode |

---

## Registry Safety

| Registry | Blocks Used | Safety Gate |
|----------|-------------|-------------|
| shadcn official (manual adaptation) | No new UI primitives added in Phase 8 -- all components already present | not required |
| Third-party registries | none | not applicable |
| rt-client SDK (npm local tgz) | `rt-client-0.5.2.tgz` -- Microsoft OpenAI Realtime Audio SDK, patched fork | Source reviewed from reference repo. Not a UI component registry. Installed as npm dependency, not shadcn block. |

**Note:** Phase 8 creates new composite components (avatar-view, waveform-viz, voice-controls, etc.) but does not add any new Radix primitives or shadcn/ui base components. All new components are project-specific compositions of existing primitives. The `rt-client` SDK is a functional dependency (WebSocket protocol handler), not a UI component block.

---

## i18n Contract

| Namespace | Status | Files |
|-----------|--------|-------|
| `voice` | **New** | `public/locales/en-US/voice.json`, `public/locales/zh-CN/voice.json` |
| `admin` | **Extended** | Add `voiceLive.name`, `voiceLive.description`, `voiceLive.regionWarning`, `voiceLive.regionLabel` keys |
| `coach` | Unchanged | Session lifecycle copy reused (session.endSession, etc.) |
| `common` | Unchanged | Error/empty state patterns reused |

All user-facing text in voice components uses `useTranslation("voice")`. Admin config extensions use `useTranslation("admin")`.

---

## Dark Mode

Phase 8 does NOT implement dark mode. Dark tokens are preserved in CSS. The avatar video area and waveform visualization use `bg-slate-900` which is intentionally dark regardless of theme mode, matching the existing conference-stage and F2F center-panel patterns. The floating transcript overlay uses `rgba(0,0,0,0.7)` which is mode-independent.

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

