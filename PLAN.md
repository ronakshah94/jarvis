# Jarvis: Email-Based Personal Assistant

## Overview

An AI personal assistant that lives in email. You email it instructions (or forward threads with "claude instructions"), and it replies with help - research, recommendations, drafting replies, summarization, and more. It remembers facts about you over time and can search the web and Google Maps for live data.

---

## MVP Scope

### In Scope
- Dedicated Gmail address via Google Workspace (custom domain)
- Free-form natural language instructions
- "claude instructions" marker for forwarded threads
- Always asks clarifying questions rather than assuming
- Multi-turn context within email threads
- Long-term memory (facts only) across threads, updated via natural language
- Web search for research tasks
- Google Maps/Places for location-based queries (restaurants, etc.)
- Polling for new emails (Cloud Scheduler)
- Whitelist of allowed sender emails
- Response time: minutes to an hour
- On failure: send error email

### Out of Scope (for MVP)
- Document/attachment handling
- Transactions or purchases
- Emailing third parties
- Preferences system
- Push notifications (real-time)
- Calendar integration
- Actions (making reservations, etc.)

---

## Architecture

```
┌─────────────────┐         ┌─────────────────────────────────────────────┐
│  Cloud          │         │              Cloud Run Service              │
│  Scheduler      │────────▶│                                             │
│  (every N min)  │         │  ┌─────────┐  ┌──────────┐  ┌───────────┐  │
└─────────────────┘         │  │ Email   │  │ Message  │  │ Thread    │  │
                            │  │ Poller  │─▶│ Parser   │─▶│ Context   │  │
┌─────────────────┐         │  └─────────┘  └──────────┘  └───────────┘  │
│  Gmail API      │◀───────▶│                     │                      │
│  (Workspace)    │         │                     ▼                      │
└─────────────────┘         │  ┌─────────────────────────────────────┐   │
                            │  │         LLM Orchestrator            │   │
┌─────────────────┐         │  │  (Claude API + Tool Calling)        │   │
│  Firestore      │◀───────▶│  └─────────────────────────────────────┘   │
│  (Memories)     │         │                     │                      │
└─────────────────┘         │        ┌────────────┼────────────┐         │
                            │        ▼            ▼            ▼         │
┌─────────────────┐         │  ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  Secret Manager │────────▶│  │ Web      │ │ Google   │ │ Memory   │   │
│  (API Keys)     │         │  │ Search   │ │ Maps     │ │ Manager  │   │
└─────────────────┘         │  └──────────┘ └──────────┘ └──────────┘   │
                            └─────────────────────────────────────────────┘
```

### GCP Services Used
- **Cloud Run**: Main service hosting
- **Cloud Scheduler**: Triggers polling (e.g., every 5 minutes)
- **Firestore**: Memory storage (facts about the user)
- **Secret Manager**: API keys, OAuth tokens, whitelist

---

## Components

### 1. Email Poller
- Triggered by Cloud Scheduler (e.g., every 5 minutes)
- Connects to Gmail API using OAuth2
- Fetches unread emails from whitelisted senders only
- Marks emails as read after processing

### 2. Message Parser
- Extracts the user's instructions from email body
- For forwarded threads: looks for "claude instructions" marker and extracts instructions following it
- Strips email signatures, quoted replies, etc.

### 3. Thread Context Manager
- Uses Gmail thread ID to maintain conversation context
- Stores recent messages in the thread for multi-turn conversations
- Allows follow-ups like "actually make it 4 restaurants instead"

### 4. Memory Manager
- **Storage**: Firestore collection of facts (e.g., `{fact: "User lives in San Francisco", created: timestamp}`)
- **Retrieval**: Relevant memories fetched and injected into LLM context
- **Updates**: LLM detects when user shares a fact ("I'm vegetarian now") or wants to forget something ("forget that I live in SF")
- Memories are scoped to the user (important for future multi-user support)

### 5. Tool System

| Tool | Purpose | Implementation |
|------|---------|----------------|
| **Web Search** | Research, current events, general questions | Google Custom Search API or SerpAPI |
| **Google Maps/Places** | Restaurant recommendations, location queries | Google Places API |
| **Memory** | Store/retrieve/update facts about user | Firestore read/write |

### 6. LLM Orchestrator
- Claude API (claude-sonnet-4-20250514 for MVP - good balance of speed/quality)
- System prompt defining personality, capabilities, and constraints
- Tool calling for web search, maps, memory operations
- Handles multi-step reasoning (search → synthesize → respond)

### 7. Email Sender
- Sends reply via Gmail API
- Maintains threading (replies to same thread)
- Plain text for MVP (HTML formatting later if needed)

---

## Security Model

| Concern | Mitigation |
|---------|------------|
| **Unauthorized access** | Whitelist of allowed sender emails, verified before any processing |
| **Credential storage** | All API keys and OAuth tokens in GCP Secret Manager |
| **Memory privacy** | Firestore security rules + memories scoped to user ID |
| **Email content** | Processed in memory only, not logged (except errors) |

### Whitelist Implementation
- Stored in Secret Manager or Firestore (not hardcoded)
- Checked against the `From` header of incoming emails
- Emails from non-whitelisted senders are ignored (no reply, no processing)

---

## User Interaction Examples

### Example 1: Restaurant Recommendation
```
From: you@personal.com
To: jarvis@yourdomain.com
Subject: Date night this Saturday

Find me 2-3 Italian restaurants in Hayes Valley, SF.
Moderate price range, good for a date.
```

**Jarvis replies:**
```
Here are 3 Italian restaurants in Hayes Valley for date night:

1. **Locanda** - Contemporary Roman cuisine, romantic atmosphere...
2. **A Mano** - Handmade pasta, cozy setting...
3. **Chez Maman** - French-Italian bistro, intimate...

Would you like me to look up reservation availability for any of these?
(Note: I can't make reservations yet, but I can check availability info)
```

### Example 2: Email Drafting
```
From: you@personal.com
To: jarvis@yourdomain.com
Subject: Fwd: Project timeline question

---------- Forwarded message ----------
From: boss@company.com
...long email thread about project delays...

claude instructions: Draft a reply. Tone should be professional
but firm. Key point: we need 2 more weeks but can deliver
partial functionality by original date.
```

### Example 3: Memory Update
```
From: you@personal.com
To: jarvis@yourdomain.com
Subject: Quick note

By the way, we moved to Oakland last month. Update your memory.
```

**Jarvis replies:**
```
Got it! I've updated my memory:
- Removed: "Lives in San Francisco"
- Added: "Lives in Oakland (moved January 2026)"

I'll use Oakland as your default location for future recommendations.
```

---

## Setup Requirements

### Accounts & Services to Create

1. **Custom Domain**
   - Purchase from Cloudflare, Namecheap, Porkbun, etc. (~$10-15/year)
   - Required for Google Workspace

2. **Google Workspace Account**
   - Connect to custom domain
   - Dedicated email address (e.g., jarvis@yourdomain.com)
   - Enable Gmail API

3. **GCP Project**
   - Cloud Run (service hosting)
   - Cloud Scheduler (polling trigger)
   - Firestore (memory database)
   - Secret Manager (credentials)
   - Enable: Gmail API, Places API, Custom Search API

4. **Anthropic Account**
   - API key for Claude

---

## Implementation Phases

### Phase 1: Foundation
- [ ] Purchase custom domain
- [ ] Set up Google Workspace account and connect domain
- [ ] Create GCP project with required APIs enabled
- [ ] Set up OAuth2 for Gmail API (consent screen, credentials)
- [ ] Create Firestore database
- [ ] Set up Secret Manager with placeholder secrets
- [ ] Create basic Cloud Run service (hello world)
- [ ] Create Cloud Scheduler job pointing to service

### Phase 2: Email Pipeline
- [ ] Implement Gmail API integration (read inbox, send replies)
- [ ] Implement whitelist verification
- [ ] Implement message parser (extract instructions, handle forwards)
- [ ] Implement thread context tracking
- [ ] End-to-end test: receive email → echo it back as reply

### Phase 3: LLM Integration
- [ ] Set up Claude API integration
- [ ] Design system prompt (personality, capabilities, constraints)
- [ ] Implement basic request → LLM → response flow
- [ ] Test clarifying questions behavior
- [ ] Test multi-turn conversations within threads

### Phase 4: Tools
- [ ] Implement web search tool (Google Custom Search or SerpAPI)
- [ ] Implement Google Places tool
- [ ] Implement memory tool (store/retrieve/update facts)
- [ ] Wire tools into LLM orchestrator with tool calling

### Phase 5: Polish & Hardening
- [ ] Error handling (send error email on failure)
- [ ] Logging and monitoring (Cloud Logging)
- [ ] Rate limiting / abuse prevention
- [ ] Test edge cases (empty emails, very long threads, etc.)
- [ ] Documentation for maintenance (how to update whitelist, etc.)

---

## Success Criteria for MVP

The MVP is complete when:

1. You can email jarvis@yourdomain.com with a question and get a sensible reply
2. Forwarding an email with "claude instructions" results in a drafted reply
3. "Find me restaurants in X" returns real, current results from Google Maps
4. Asking a research question uses web search and returns useful info
5. Jarvis remembers facts you tell it across separate email threads
6. You can update/delete memories via natural language
7. Multi-turn conversations work within email threads
8. Emails from non-whitelisted addresses are ignored
9. Errors result in a reply saying something went wrong

---

## Estimated Costs (Monthly)

| Service | Estimate |
|---------|----------|
| Custom Domain | ~$1/month (amortized from ~$10-15/year) |
| Google Workspace | ~$6-12 |
| Cloud Run | ~$0-5 (likely free tier) |
| Cloud Scheduler | Free (up to 3 jobs) |
| Firestore | ~$0 (free tier likely sufficient) |
| Claude API | ~$5-20 (depends on usage) |
| Google Places API | ~$0-10 (depends on usage) |
| Web Search API | ~$0-5 |
| **Total** | **~$15-50/month** |

---

## Future Considerations (Post-MVP)

- **Push notifications**: Move from polling to Gmail push notifications for faster response
- **Actions**: Actually make reservations, send emails to others, calendar integration
- **Attachments**: Process PDFs, images, documents
- **Preferences system**: Persistent preferences beyond simple memories
- **Multi-user**: Support for family members or friends
- **Web UI**: View/edit memories, see conversation history outside email
- **Task history**: Remember past tasks, not just facts
