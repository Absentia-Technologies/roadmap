# AI-Enabled Video Chat Application - System Design

## 1. Project Overview

### 1.1 Application Description
A full-stack web application similar to claude.ai that allows users to:
- Chat with LLMs (text conversations)
- Upload videos
- Ask questions about uploaded videos
- Enhance videos

### 1.2 Core Features (MVP)
- [ ] User authentication (NextAuth.js)
- [ ] Video upload to S3
- [ ] Chat interface with video context
- [ ] Video Q&A using Microsoft DVD framework
- [ ] Natural language enhancement detection (OpenAI function calling)
- [ ] Video enhancement via Modal endpoints (your custom models)
- [ ] Real-time chat streaming

### 1.3 User Flow (Primary)
1. User logs in
2. User uploads a video
3. Video is processed by DVD framework (video understanding)
4. User chats with the video (ask questions)
5. User can request enhancements naturally ("it's too dark", "make it brighter")
6. OpenAI detects enhancement intent and calls Modal endpoints
7. Enhanced video is generated and displayed

### 1.3 Technologies Available
- **Frontend Framework:** Next.js (T3 Stack)
- **Backend Framework:** Next.js API Routes + tRPC (T3 Stack)
- **Database:** NeonDB (Serverless Postgres)
- **ORM:** Prisma (T3 Stack)
- **Authentication:** NextAuth.js (T3 Stack)
- **Deployment:** Vercel
- **LLM API:** OpenAI (GPT-4 with function calling for enhancement detection)
- **Video Understanding:** Microsoft DVD (Deep Video Detection) Framework
- **Video Enhancement:** Custom models on Modal (your moat)
- **Cloud Services:** AWS S3 (video storage only, keep it simple)
- **Styling:** Tailwind CSS (T3 Stack)

---

## 2. High-Level Architecture

### 2.1 Architecture Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                        VERCEL                                │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Next.js Application (T3)               │     │
│  │  ┌──────────────┐      ┌──────────────────┐       │     │
│  │  │   Frontend   │      │   API Routes     │       │     │
│  │  │  (React/UI)  │◄────►│    (tRPC)        │       │     │
│  │  └──────────────┘      └──────────────────┘       │     │
│  │                               │                     │     │
│  └───────────────────────────────┼─────────────────────┘     │
└────────────────────────────────┼─┼───────────────────────────┘
                                 │ │
            ┌────────────────────┼─┼────────────────────┐
            │                    │ │                    │
            ▼                    ▼ ▼                    ▼
     ┌──────────┐         ┌──────────────┐      ┌──────────┐
     │  NeonDB  │         │   AWS S3     │      │  OpenAI  │
     │ Postgres │         │    Bucket    │      │   API    │
     │  (Prisma)│         │ (videos)     │      │ (GPT-4)  │
     └──────────┘         └──────────────┘      └────┬─────┘
                                 ▲                    │
                                 │         Function Calling
                                 │                    │
                          ┌──────┴────────────────────▼──────┐
                          │           MODAL                  │
                          │  ┌────────────┐  ┌────────────┐ │
                          │  │ DVD API    │  │Enhancement │ │
                          │  │ (Python)   │  │  Models    │ │
                          │  │            │  │            │ │
                          │  │- Analysis  │  │- Low Light │ │
                          │  │- ReAct     │  │- Derain    │ │
                          │  │  Agent     │  │- Desnow    │ │
                          │  │- OpenAI    │  │- Sharpen   │ │
                          │  │  Backend   │  │- Dehaze    │ │
                          │  │            │  │- YOLO      │ │
                          │  └────────────┘  └────────────┘ │
                          │                                  │
                          │  Both read/write to S3 ────────┘ │
                          └──────────────────────────────────┘

Data Flow:
1. User uploads video → S3 (presigned URL)
2. Next.js → Modal DVD API: "Analyze video"
3. DVD downloads from S3, analyzes, returns results
4. User chats → OpenAI (with DVD context)
5. OpenAI detects enhancement → function call
6. Next.js → Modal Enhancement API
7. Modal downloads from S3, enhances, uploads back to S3
8. User sees enhanced video
```

### 2.2 Architecture Pattern
- [X] **Serverless (Vercel + NeonDB)**
- Integration with external services (Modal, DVD)

**Decision:** Full serverless architecture on Vercel. Keep AWS usage minimal (S3 only for video storage). This reduces operational complexity and costs for MVP.

---

## 3. Frontend

### 3.1 Technology Stack
- **Framework:** Next.js 14+ (App Router)
- **UI Library:** Tailwind CSS + shadcn/ui components
- **State Management:** React hooks + tRPC for server state
- **Routing:** Next.js App Router
- **Video Player:** HTML5 video player or react-player
- **File Upload:** react-dropzone or similar
- **Real-time:** Streaming with OpenAI SDK or fetch streams

### 3.2 Key Components
```
app/
├── (auth)/
│   ├── login/
│   └── signup/
├── (dashboard)/
│   ├── layout.tsx (authenticated layout)
│   ├── page.tsx (video list/dashboard)
│   └── video/[id]/
│       └── page.tsx (video chat interface)
└── components/
    ├── video-upload.tsx
    ├── chat-interface.tsx
    ├── video-player.tsx
    ├── message-list.tsx
    └── enhancement-indicator.tsx
```

### 3.3 Pages/Views (MVP)
1. **Login/Signup** - NextAuth.js authentication
2. **Dashboard** - List of uploaded videos
3. **Video Chat Interface** - Main feature
   - Video player (left or top)
   - Chat interface (right or bottom)
   - Upload button
   - Enhancement status indicator

---

## 4. Backend (Next.js API + tRPC)

### 4.1 Technology Stack
- **Runtime:** Node.js (Vercel serverless functions)
- **Framework:** Next.js API Routes
- **API Layer:** tRPC (type-safe APIs)
- **Authentication:** NextAuth.js
- **ORM:** Prisma
- **Validation:** Zod (T3 stack default)

### 4.2 tRPC Router Structure
```typescript
// server/api/routers/
├── auth.ts          // Authentication
├── video.ts         // Video upload, list, get
├── chat.ts          // Chat messages, streaming
└── enhancement.ts   // Enhancement status, trigger
```

### 4.3 Key tRPC Procedures

#### 4.3.1 Video Router
```typescript
// video.uploadUrl - Get presigned S3 URL for upload
// video.create - Save video metadata after upload
// video.list - Get user's videos
// video.get - Get specific video with chat history
// video.analyze - Trigger DVD framework analysis
```

#### 4.3.2 Chat Router
```typescript
// chat.send - Send message and stream OpenAI response
// chat.history - Get conversation history
```

#### 4.3.3 Enhancement Router
```typescript
// enhancement.trigger - Call Modal endpoint
// enhancement.status - Check enhancement job status
// enhancement.complete - Mark enhancement as complete
```

### 4.4 Core Services/Modules

```
server/
├── api/
│   ├── routers/
│   │   ├── video.ts
│   │   ├── chat.ts
│   │   └── enhancement.ts
│   ├── trpc.ts (tRPC setup)
│   └── root.ts (root router)
├── services/
│   ├── s3.ts (AWS S3 operations - presigned URLs, upload/download)
│   ├── openai.ts (OpenAI integration with function calling)
│   ├── dvd.ts (DVD Modal API client)
│   ├── modal.ts (Modal enhancement API client)
│   ├── video.ts (Video processing orchestration)
│   └── enhancement-handler.ts (Map function calls to Modal endpoints)
└── lib/
    ├── prisma.ts (Prisma client)
    └── auth.ts (NextAuth config)
```

#### Key Service Functions

**s3.ts**
```typescript
- generatePresignedUploadUrl(key, contentType)
- generatePresignedDownloadUrl(key, expiresIn)
- deleteObject(key)
```

**dvd.ts**
```typescript
- analyzeVideo(s3Url, questions[])
  → POST to Modal DVD service
  → Returns analysis results
```

**modal.ts**
```typescript
- enhanceVideo(s3Url, enhancementType, intensity)
  → POST /api/enhance
  → Returns { job_id, status }
- getEnhancementStatus(jobId)
  → GET /api/enhance/{jobId}
  → Returns { status, enhanced_url }
- analyzeConditions(s3Url)
  → POST /api/analyze-conditions
  → Returns detected issues (low_light, blur, etc.)
```

**openai.ts**
```typescript
- streamChatCompletion(messages, tools, onFunctionCall)
  → Handles streaming + function calling
  → Executes callbacks when functions are called
```

**enhancement-handler.ts**
```typescript
- handleEnhancement(functionName, args, videoId)
  → Maps OpenAI function calls to Modal API calls
  → Creates Enhancement records in DB
  → Returns job tracking info
```

---

## 5. AI/ML Components

### 5.1 LLM Integration (OpenAI)
- **Provider:** OpenAI
- **Model:** GPT-4 (or GPT-4-turbo for cost efficiency)
- **Key Features:**
  - Function calling (to detect enhancement requests)
  - Streaming responses
  - Context management with video understanding

### 5.2 OpenAI Function Calling Setup
OpenAI will act as the orchestrator that:
1. Understands user questions about the video (uses DVD context)
2. Detects enhancement requests naturally from conversation
3. Proactively suggests enhancements based on video analysis
4. Calls appropriate functions to trigger Modal endpoints

```typescript
// Complete function definitions for all enhancement types
const tools = [
  {
    type: "function",
    function: {
      name: "enhance_low_light",
      description: "Enhance dark or poorly lit videos by brightening and improving visibility",
      parameters: {
        type: "object",
        properties: {
          videoId: { type: "string" },
          intensity: {
            type: "number",
            description: "Enhancement intensity from 0.0 to 1.0",
            minimum: 0,
            maximum: 1
          }
        },
        required: ["videoId"]
      }
    }
  },
  {
    type: "function",
    function: {
      name: "enhance_derain",
      description: "Remove rain effects and water droplets from video",
      parameters: {
        type: "object",
        properties: {
          videoId: { type: "string" },
          intensity: { type: "number", minimum: 0, maximum: 1 }
        },
        required: ["videoId"]
      }
    }
  },
  {
    type: "function",
    function: {
      name: "enhance_desnow",
      description: "Remove snow effects from video",
      parameters: {
        type: "object",
        properties: {
          videoId: { type: "string" },
          intensity: { type: "number", minimum: 0, maximum: 1 }
        },
        required: ["videoId"]
      }
    }
  },
  {
    type: "function",
    function: {
      name: "enhance_sharpen",
      description: "Improve video clarity and sharpness for blurry videos",
      parameters: {
        type: "object",
        properties: {
          videoId: { type: "string" },
          intensity: { type: "number", minimum: 0, maximum: 1 }
        },
        required: ["videoId"]
      }
    }
  },
  {
    type: "function",
    function: {
      name: "enhance_dehaze",
      description: "Remove fog, haze, or mist from video to improve visibility",
      parameters: {
        type: "object",
        properties: {
          videoId: { type: "string" },
          intensity: { type: "number", minimum: 0, maximum: 1 }
        },
        required: ["videoId"]
      }
    }
  },
  {
    type: "function",
    function: {
      name: "analyze_video_conditions",
      description: "Analyze video quality issues and suggest appropriate enhancements",
      parameters: {
        type: "object",
        properties: {
          videoId: { type: "string" }
        },
        required: ["videoId"]
      }
    }
  }
]
```

#### Proactive Enhancement Suggestions
System prompt should include:
```
When a new video is analyzed, review the technical quality analysis from DVD.
If you detect issues like:
- Low lighting → Suggest low_light enhancement
- Rain/water → Suggest derain
- Snow → Suggest desnow
- Blur → Suggest sharpen
- Fog/haze → Suggest dehaze

Proactively mention: "I notice [issue] in this video. Would you like me to enhance it?"
```

### 5.3 Video Understanding (Microsoft DVD)
- **Framework:** Microsoft DVD (Deep Video Detection) - Python library
- **Status:** Available as Python library (needs API wrapper)
- **Technology:** ReAct agent with OpenAI backend
- **Processing Time:** ~1 minute per video
- **Integration Strategy:** Deploy as REST API on Modal

#### DVD Service Architecture
```python
# Deploy on Modal as REST API alongside enhancement models
from flask import Flask, jsonify, request
from dvd.dvd_core import DVDCoreAgent
from dvd.utils import extract_answer

@app.route('/analyze', methods=['POST'])
def analyze_video():
    # Input: { "video_url": "s3://...", "question": "Describe this video" }
    video_url = request.json['video_url']
    question = request.json.get('question', 'Describe what happens in this video')

    # Initialize DVD agent
    agent = DVDCoreAgent(video_db_path, caption_file, max_iterations=3)

    # Run analysis
    messages = agent.run(question)

    return jsonify({
        'answer': extract_answer(messages[-1]),
        'trace': messages,  # Full reasoning trace
        'status': 'completed'
    })
```

#### Initial Video Analysis Questions
When video is uploaded, automatically ask DVD:
1. "Describe what happens in this video in detail"
2. "What objects and people are visible in this video?"
3. "Analyze the technical quality of this video (lighting, clarity, weather conditions)"

Store results in `videos.dvdAnalysis` JSONB field for chat context.

### 5.4 Video Enhancement (Modal - Your Moat)
- **Deployment:** Modal (model serving + DVD service)
- **Status:** Models implemented, need API endpoints
- **Processing:** ffmpeg pipeline (MP4 → frames → enhance → recombine)

#### Available Enhancement Types
1. **Low Light Enhancement** - Brighten dark videos
2. **Deraining** - Remove rain effects
3. **Desnowing** - Remove snow effects
4. **Sharpening** - Improve clarity and sharpness
5. **Dehazing** - Remove fog/haze
6. **Object Detection** - YOLO-based detection

#### Modal API Endpoints
```python
# modal_api/
├── dvd_service.py         # DVD analysis API
├── enhancement_service.py # Video enhancement API
└── detection_service.py   # YOLO object detection

# Enhancement endpoint
POST /api/enhance
{
    "video_url": "s3://bucket/key",
    "enhancement_type": "low_light" | "derain" | "desnow" | "sharpen" | "dehaze",
    "intensity": 0.5,  // 0.0 to 1.0
    "detect_conditions": true  // Auto-detect what's needed
}

Response:
{
    "job_id": "xxx",
    "status": "processing",
    "estimated_time": 120  // seconds
}

# Check status
GET /api/enhance/{job_id}
{
    "status": "completed",
    "enhanced_url": "s3://bucket/enhanced.mp4",
    "original_url": "s3://bucket/original.mp4",
    "detected_conditions": ["low_light", "slight_haze"],
    "applied_enhancements": ["low_light"]
}
```

### 5.5 Integration Flow
```
User: "This video is too dark"
         ↓
OpenAI GPT-4 (with function calling enabled)
         ↓
Detects enhancement intent
         ↓
Calls function: enhance_video_brightness(videoId, "brighten", 70)
         ↓
Next.js API receives function call
         ↓
Calls Modal endpoint with video S3 URL
         ↓
Modal processes video with your model
         ↓
Returns enhanced video URL
         ↓
Store in DB and notify user
         ↓
User sees: "You're right, let me brighten it up" + enhanced video
```

---

## 6. Video Processing Pipeline (Simplified for MVP)

### 6.1 Upload Flow
```
1. User clicks upload in Next.js UI
2. Frontend calls tRPC: video.uploadUrl(filename, contentType)
3. Backend generates presigned S3 URL (15 min expiry)
4. Frontend uploads directly to S3 from browser
5. Frontend calls tRPC: video.create(s3Key, metadata)
6. Backend saves video record in NeonDB (status: "uploaded")
7. Backend triggers DVD analysis asynchronously
8. DVD processes video and returns understanding
9. Store DVD results in video.analysis JSON field
10. Update status to "ready"
```

### 6.2 DVD Analysis Flow (Async)
```
1. Video upload completes → status: UPLOADED
2. Backend triggers DVD analysis job (Modal API)
   POST /dvd/analyze
   {
     "video_url": "https://s3.../video.mp4",
     "questions": [
       "Describe what happens in this video in detail",
       "What objects and people are visible?",
       "Analyze the technical quality: lighting, clarity, weather conditions"
     ]
   }
3. Update video status: ANALYZING
4. DVD processes (~1 minute):
   - Downloads video from S3
   - Extracts frames
   - ReAct agent analyzes with OpenAI
   - Returns structured answers
5. Receive DVD response:
   {
     "description": "A person walking in a park...",
     "objects": ["person", "trees", "bench"],
     "quality_analysis": "Low lighting, slight blur, no weather effects",
     "detected_issues": ["low_light", "slight_blur"],
     "trace": [/* full message trace */]
   }
6. Store in NeonDB: videos.dvdAnalysis (JSONB)
7. Update status: READY
8. Frontend polls or receives webhook notification
9. AI can now proactively suggest enhancements based on detected_issues
```

### 6.3 Chat/Q&A Flow
```
1. User asks: "What happens at 2:30 in the video?"
2. Frontend sends message via tRPC: chat.send(videoId, message)
3. Backend retrieves:
   - Video metadata
   - DVD analysis results
   - Previous conversation history
4. Build OpenAI messages with context:
   - System prompt with video understanding
   - Chat history
   - User question
5. Call OpenAI with streaming + function calling enabled
6. Stream response back to frontend
7. Save messages in DB
```

### 6.4 Enhancement Flow (Natural Language)

#### Scenario 1: User-Requested Enhancement
```
1. User: "It's too dark in the video"
2. Frontend sends to tRPC: chat.send(videoId, message)
3. Backend calls OpenAI with:
   - User message
   - Video context (DVD analysis)
   - Function calling enabled
4. OpenAI detects intent → calls: enhance_low_light(videoId, 0.7)
5. Backend receives function call in tRPC handler
6. Backend calls Modal API:
   POST https://your-modal-app.modal.run/api/enhance
   {
     "video_url": "https://s3.../original.mp4",
     "enhancement_type": "low_light",
     "intensity": 0.7
   }
7. Modal returns: { "job_id": "xxx", "status": "processing" }
8. Backend creates Enhancement record in DB:
   - status: PROCESSING
   - modalJobId: "xxx"
9. Backend streams OpenAI response: "I'm brightening the video now..."
10. Backend polls Modal or receives webhook:
    GET /api/enhance/xxx
    { "status": "completed", "enhanced_url": "s3://.../enhanced.mp4" }
11. Update Enhancement record: status: COMPLETED, enhancedS3Key
12. Send message to chat: "Enhancement complete! Here's the brightened video."
13. Frontend displays side-by-side: original vs enhanced
```

#### Scenario 2: AI-Suggested Enhancement (Proactive)
```
1. Video analysis completes with detected_issues: ["low_light"]
2. User opens video chat
3. AI first message:
   "I've analyzed your video. I noticed the lighting is quite dark.
   Would you like me to enhance it?"
4. User: "Yes, please"
5. → Follow enhancement flow (steps 3-13 above)
```

#### Scenario 3: Condition Analysis Request
```
1. User: "What can you improve about this video?"
2. OpenAI calls: analyze_video_conditions(videoId)
3. Backend checks dvdAnalysis.detected_issues or calls Modal condition detection
4. Returns: ["low_light", "slight_blur"]
5. AI responds: "I can enhance the lighting and sharpen the video for better clarity.
   Would you like me to apply these improvements?"
```

### 6.5 Key Simplifications for MVP
- No video transcoding (accept common formats only)
- No thumbnail generation yet (use video poster frame)
- Direct S3 upload from browser (no backend proxy)
- Async processing (user waits for "ready" status)
- Simple status polling or webhook from Modal

---

## 7. Data Storage

### 7.1 Prisma Schema (NeonDB)

```prisma
// prisma/schema.prisma

model User {
  id            String    @id @default(cuid())
  name          String?
  email         String?   @unique
  emailVerified DateTime?
  image         String?
  accounts      Account[]
  sessions      Session[]
  videos        Video[]
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
}

// NextAuth.js models (Account, Session, etc.)
// ... standard NextAuth schema ...

model Video {
  id              String      @id @default(cuid())
  userId          String
  user            User        @relation(fields: [userId], references: [id], onDelete: Cascade)

  // Video file info
  filename        String
  s3Key           String      @unique
  s3Bucket        String
  fileSize        Int
  duration        Float?
  contentType     String

  // Processing status
  status          VideoStatus @default(UPLOADED)

  // DVD analysis results (JSONB)
  dvdAnalysis     Json?

  // Chat messages
  messages        Message[]

  // Enhancements
  enhancements    Enhancement[]

  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt

  @@index([userId])
}

enum VideoStatus {
  UPLOADED
  ANALYZING
  READY
  FAILED
}

model Message {
  id          String   @id @default(cuid())
  videoId     String
  video       Video    @relation(fields: [videoId], references: [id], onDelete: Cascade)

  role        Role
  content     String   @db.Text

  // For function calls
  functionCall Json?

  createdAt   DateTime @default(now())

  @@index([videoId])
}

enum Role {
  USER
  ASSISTANT
  SYSTEM
  FUNCTION
}

model Enhancement {
  id                String            @id @default(cuid())
  videoId           String
  video             Video             @relation(fields: [videoId], references: [id], onDelete: Cascade)

  enhancementType   String            // "brightness", "quality", etc.
  parameters        Json              // Enhancement params

  status            EnhancementStatus @default(PENDING)

  // Result
  enhancedS3Key     String?
  modalJobId        String?           // Track Modal job

  createdAt         DateTime          @default(now())
  completedAt       DateTime?

  @@index([videoId])
}

enum EnhancementStatus {
  PENDING
  PROCESSING
  COMPLETED
  FAILED
}
```

### 7.2 Object Storage (AWS S3)

#### Single S3 Bucket (Simplified)
```
Bucket: {app-name}-videos-production

Structure:
├── uploads/
│   └── {userId}/{videoId}/original.mp4
└── enhanced/
    └── {userId}/{videoId}/{enhancementId}.mp4
```

#### S3 Configuration
- **Region:** us-east-1 (or closest to target users)
- **Versioning:** Enabled
- **Lifecycle:** Move to Glacier after 90 days (optional)
- **CORS:** Enabled for direct browser upload
- **Public Access:** Blocked (use presigned URLs only)

---

## 8. AWS Infrastructure (Minimal)

### 8.1 Selected AWS Services
- [X] **S3** - Video storage only
- [ ] CloudFront - (Optional for MVP, add later for video CDN)

### 8.2 Why Minimal AWS?
- **Vercel** handles all compute (Next.js functions)
- **NeonDB** handles database (Postgres)
- **Modal** handles ML model serving
- **DVD Framework** handles video understanding (external)

Only need S3 for:
1. Video file storage (too large for Vercel)
2. Presigned URLs for secure upload/download
3. Durable storage for original and enhanced videos

### 8.3 AWS Setup Required

#### S3 Bucket Setup
```bash
# Bucket name: {app-name}-videos-prod
# Region: us-east-1
# Block all public access: Yes
# Enable versioning: Yes
# Enable CORS for direct upload
```

#### CORS Configuration
```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["PUT", "POST", "GET"],
    "AllowedOrigins": ["https://your-app.vercel.app"],
    "ExposeHeaders": ["ETag"]
  }
]
```

#### IAM User/Role for Next.js
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::{bucket-name}/*"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::{bucket-name}"
    }
  ]
}
```

### 8.4 Environment Variables (Vercel)
```bash
# AWS S3
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=xxx
AWS_SECRET_ACCESS_KEY=xxx
AWS_S3_BUCKET_NAME=your-app-videos-prod

# Database (NeonDB)
DATABASE_URL=postgresql://user:pass@xxx.neon.tech/dbname

# NextAuth
NEXTAUTH_SECRET=xxx  # Generate: openssl rand -base64 32
NEXTAUTH_URL=https://your-app.vercel.app

# OpenAI (used by Next.js for chat orchestration)
OPENAI_API_KEY=sk-xxx

# Modal (both DVD and Enhancement APIs)
MODAL_DVD_API_URL=https://your-modal-app--dvd-api.modal.run
MODAL_ENHANCEMENT_API_URL=https://your-modal-app--enhance-api.modal.run
MODAL_API_KEY=xxx  # if authentication needed

# Video Constraints
MAX_VIDEO_SIZE_MB=500
MAX_VIDEO_DURATION_SECONDS=300  # 5 minutes
```

### 8.5 Modal Environment Variables
```bash
# For DVD service on Modal
OPENAI_API_KEY=sk-xxx  # DVD uses OpenAI internally
VIDEO_DATABASE_FOLDER=/tmp/videos

# For Enhancement service on Modal
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=xxx  # Same as Next.js (to access S3)
AWS_SECRET_ACCESS_KEY=xxx
AWS_S3_BUCKET_NAME=your-app-videos-prod
```

---

## 9. Security

### 9.1 Authentication & Authorization
- Method:
- Token Type: JWT / Session
- Token Storage:

### 9.2 API Security
- [ ] Rate limiting
- [ ] Input validation
- [ ] CORS configuration
- [ ] API key management (for LLM services)

### 9.3 Data Security
- [ ] Encryption at rest (S3)
- [ ] Encryption in transit (HTTPS/TLS)
- [ ] Secure video access (presigned URLs)
- [ ] Database encryption

### 9.4 Video Privacy
- [ ] User-specific video access
- [ ] Temporary public sharing (optional)
- [ ] Automatic expiration of processed frames

---

## 10. Scalability Considerations

### 10.1 Performance
- [ ] Video upload: Multipart upload for large files
- [ ] Video streaming: Adaptive bitrate (HLS/DASH)
- [ ] API caching: Redis/ElastiCache
- [ ] Database indexing: On user_id, conversation_id, video_id
- [ ] CDN for static assets and videos

### 10.2 Processing
- [ ] Async job processing for video tasks
- [ ] Queue system for video processing (SQS)
- [ ] Auto-scaling for compute resources
- [ ] Batch processing for frames

---

## 11. Cost Optimization

### 11.1 Strategies
- [ ] S3 lifecycle policies (move old videos to Glacier)
- [ ] Efficient video transcoding (only when needed)
- [ ] LLM token optimization (caching, summarization)
- [ ] Right-sizing compute resources
- [ ] Reserved instances for predictable workloads

### 11.2 Estimated Costs (Monthly)
**To be calculated:**
- Compute:
- Storage:
- Data Transfer:
- LLM API:
- Other Services:

---

## 12. Deployment Strategy

### 12.1 Environment Setup
- Development
- Staging
- Production

### 12.2 CI/CD Pipeline
- Source Control:
- CI/CD Tool:
- Testing Strategy:
- Deployment Method:

### 12.3 Infrastructure as Code
- Tool: (Terraform, CloudFormation, CDK)

---

## 13. Monitoring & Logging

### 13.1 Application Monitoring
- [ ] CloudWatch for AWS resources
- [ ] Application logs
- [ ] Error tracking
- [ ] Performance metrics

### 13.2 Key Metrics
- API response times
- Video processing duration
- LLM API latency
- User engagement
- Error rates

---

## 14. Development Phases

### 📊 Progress Status (Updated: 2025-11-08)

**Completed:**
- ✅ Week 1: T3 App Foundation (Project Setup)

**In Progress:**
- 🔄 Week 0: Infrastructure Setup (AWS, Modal, Database)

**Pending:**
- Week 1: Video Upload
- Week 2: DVD Integration & Chat
- Week 3: Enhancement Pipeline
- Week 4: Polish & Demo Prep

---

### Phase 1: MVP (Core Integration) - PRIORITY
**Goal:** Connect all existing components into working demo

#### Week 0: Infrastructure Setup
- [ ] **AWS Setup**
  - [ ] Create S3 bucket (with CORS config)
  - [ ] Create IAM user with S3 permissions
  - [ ] Test presigned URL generation locally

- [ ] **Modal Setup**
  - [ ] Deploy DVD wrapper API on Modal
  - [ ] Deploy Enhancement API on Modal
  - [ ] Test both APIs with curl/Postman
  - [ ] Verify S3 access from Modal

- [ ] **Database Setup**
  - [ ] Create NeonDB database
  - [ ] Get connection string

#### Week 1: T3 App Foundation
- [x] **Project Setup** ✅ COMPLETED 2025-11-08
  - [x] Initialize T3 app in `frontend app/` folder
  - [x] Set up Prisma schema (User, Video, Message, Enhancement)
  - [x] Configure NextAuth.js (Credentials provider)
  - [x] Add environment variables (.env, .env.example)
  - [x] Install all required dependencies:
    - Next.js 14.2.21, React 18.3.1
    - tRPC 11.7.1, Prisma 6.19.0
    - AWS SDK, OpenAI, react-dropzone
    - Tailwind CSS, TypeScript, ESLint
  - [x] Configure tRPC setup (server + client)
  - [x] Create Prisma client wrapper
  - [x] Test dev server successfully
  - [ ] Run initial migration: `npx prisma migrate dev` (pending DB connection)

- [ ] **Video Upload**
  - [ ] Create upload UI component (drag-drop)
  - [ ] Implement tRPC: `video.uploadUrl`
  - [ ] Implement presigned S3 URL generation
  - [ ] Direct browser-to-S3 upload with progress
  - [ ] Create tRPC: `video.create` (save metadata)
  - [ ] Video list page (dashboard)

#### Week 2: DVD Integration & Chat
- [ ] **DVD Integration**
  - [ ] Create `server/services/dvd.ts` client
  - [ ] Implement tRPC: `video.analyze`
  - [ ] Trigger DVD on upload complete
  - [ ] Handle async analysis (status polling)
  - [ ] Store results in `dvdAnalysis` field

- [ ] **Chat Interface**
  - [ ] Build chat UI component
  - [ ] Implement tRPC: `chat.send` with streaming
  - [ ] Display video player + chat side-by-side
  - [ ] Load DVD context into OpenAI messages
  - [ ] Save chat history to DB
  - [ ] Load chat history on page load

#### Week 3: Enhancement Pipeline
- [ ] **OpenAI Function Calling**
  - [ ] Define all 6 enhancement functions
  - [ ] Update `server/services/openai.ts`
  - [ ] Handle function call detection

- [ ] **Enhancement Execution**
  - [ ] Create `server/services/modal.ts` client
  - [ ] Create `enhancement-handler.ts`
  - [ ] Implement tRPC: `enhancement.trigger`
  - [ ] Create Enhancement DB records
  - [ ] Poll/webhook for completion
  - [ ] Display enhanced video side-by-side

- [ ] **Proactive Suggestions**
  - [ ] System prompt with suggestion logic
  - [ ] Auto-suggest on video ready
  - [ ] Condition analysis function

#### Week 4: Polish & Demo Prep
- [ ] **UX Improvements**
  - [ ] Loading states (video upload, analysis, enhancement)
  - [ ] Progress indicators
  - [ ] Error handling + user feedback
  - [ ] Responsive design (mobile-friendly)

- [ ] **Testing**
  - [ ] Test all enhancement types
  - [ ] Test with 5-minute videos
  - [ ] Test edge cases (large files, errors)
  - [ ] Performance optimization

- [ ] **Demo Preparation**
  - [ ] Prepare demo videos
  - [ ] Create demo script
  - [ ] Deploy to Vercel production

**Deliverable:** Working demo where user can:
1. Sign up / log in
2. Upload video (MP4, <500MB, <5min)
3. Wait for analysis (~1 min)
4. Chat with video using DVD context
5. Request enhancements naturally ("too dark")
6. See enhanced video side-by-side

### Phase 2: Polish & UX (After MVP Demo)
- [ ] Loading states and progress indicators
- [ ] Error handling and user feedback
- [ ] Video thumbnails
- [ ] Better chat UI (markdown, code blocks)
- [ ] Enhancement history view
- [ ] Responsive design

### Phase 3: Production Readiness
- [ ] Rate limiting (OpenAI, Modal API)
- [ ] Cost monitoring and alerts
- [ ] Video size/duration limits
- [ ] User quotas
- [ ] Analytics (PostHog, Mixpanel, or similar)
- [ ] Error tracking (Sentry)

### Phase 4: Scale & Optimize
- [ ] CloudFront CDN for videos
- [ ] Caching strategies
- [ ] Batch processing for multiple videos
- [ ] Webhook-based processing (vs polling)
- [ ] Multi-region support

---

## 15. Key Technical Decisions & Clarifications Needed

### 15.1 Technical Specifications (CONFIRMED)

#### 1. DVD Framework Integration
- **Type:** Python library/CLI (NOT REST API)
- **Deployment:** Need to wrap as REST API service or run as background worker
- **Backend:** Uses OpenAI for video analysis (ReAct agent)
- **Output Format:**
  ```python
  # Returns list of message dictionaries (conversation trace)
  messages = agent.run(question)
  final_answer = extract_answer(messages[-1])  # Plain text string
  ```
- **Processing Time:** ~1 minute average per video
- **Key Files:**
  - Core agent: `dvd/dvd_core.py:23`
  - CLI entry: `local_run.py:1`
  - Utils: `dvd/utils.py` (extract_answer function)

#### 2. Modal Enhancement Models (Your Moat)
- **Enhancement Types:**
  - Low light enhancement
  - Deraining
  - Desnowing
  - Sharpening
  - Dehazing
  - Object detection (YOLO)
- **Input Processing:**
  - ffmpeg pipeline: MP4 → frames → enhance → recombine → output MP4
  - Can accept S3 URLs or video files
- **Output Format:** TBD (likely S3 URL or direct file)
- **Processing Time:** Varies by video size/length (async required)

#### 3. Video Constraints (MVP)
- **Max File Size:** 500 MB
- **Max Duration:** 5 minutes
- **Supported Format:** MP4 only

#### 4. AI Enhancement Detection
- **Strategy:** Let OpenAI function calling handle natural language detection
- **Video Condition Analysis:**
  - AI should analyze video conditions (possibly with sklearn or CV techniques)
  - Suggest enhancements proactively based on detected issues
  - Examples: "I notice this video is quite dark, would you like me to enhance the lighting?"

#### 5. MVP Scope (CONFIRMED)
- ✓ User registration required (NextAuth.js)
- ✓ Support multiple videos per user
- ✓ Persist chat history between sessions
- ✓ Per-video chat sessions (each video has its own conversation)

### 15.2 Architecture Decisions Based on Requirements

#### DVD Deployment Strategy
**Problem:** DVD is a Python library, but our stack is Next.js/TypeScript

**Options:**
1. **Separate Python Service (Recommended for MVP)**
   - Deploy DVD as a Flask/FastAPI REST API
   - Host on Modal alongside enhancement models
   - Next.js calls DVD API endpoint

2. **Background Worker Pattern**
   - Deploy DVD as a worker service
   - Use job queue (AWS SQS or Modal queue)
   - Process videos asynchronously

3. **Child Process (Not Recommended)**
   - Call Python from Node.js (messy, deployment issues on Vercel)

**Selected:** Option 1 - Separate Python REST API on Modal
- Co-locate with enhancement models (same platform)
- Clean separation of concerns
- Easier to scale independently

---

## 16. Implementation Roadmap

### 16.1 Pre-Development Setup (Day 1)
- [ ] Create AWS S3 bucket
- [ ] Set up NeonDB database
- [ ] Get all API keys ready (OpenAI, Modal, DVD)
- [ ] Create GitHub repo
- [ ] Set up Vercel project

### 16.2 Week 1: Foundation
- [ ] Initialize T3 app (`create-t3-app`)
- [ ] Set up Prisma schema and migrate
- [ ] Implement NextAuth
- [ ] Create basic layout and navigation
- [ ] S3 upload functionality

### 16.3 Week 2: Core Integration
- [ ] DVD framework integration
- [ ] OpenAI chat with streaming
- [ ] Chat UI with video player
- [ ] Video-to-chat context flow

### 16.4 Week 3: Enhancement Pipeline
- [ ] OpenAI function calling setup
- [ ] Modal API integration
- [ ] Enhancement trigger logic
- [ ] Display enhanced videos

### 16.5 Week 4: Polish & Demo
- [ ] UI/UX improvements
- [ ] Error handling
- [ ] Testing with real videos
- [ ] Demo preparation

---

## 17. File Structure (T3 Stack)

```
project-root/
├── prisma/
│   └── schema.prisma
├── public/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   └── signup/
│   │   ├── (dashboard)/
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx        # Video list
│   │   │   └── video/
│   │   │       └── [id]/
│   │   │           └── page.tsx # Video chat UI
│   │   ├── api/
│   │   │   └── auth/[...nextauth]/route.ts
│   │   ├── layout.tsx
│   │   └── page.tsx            # Landing
│   ├── components/
│   │   ├── ui/                 # shadcn components
│   │   ├── video-upload.tsx
│   │   ├── chat-interface.tsx
│   │   ├── video-player.tsx
│   │   └── message-list.tsx
│   ├── server/
│   │   ├── api/
│   │   │   ├── routers/
│   │   │   │   ├── video.ts
│   │   │   │   ├── chat.ts
│   │   │   │   └── enhancement.ts
│   │   │   ├── trpc.ts
│   │   │   └── root.ts
│   │   ├── services/
│   │   │   ├── s3.ts
│   │   │   ├── openai.ts
│   │   │   ├── dvd.ts
│   │   │   └── modal.ts
│   │   └── db.ts               # Prisma client
│   ├── lib/
│   │   ├── utils.ts
│   │   └── auth.ts
│   └── styles/
│       └── globals.css
├── .env
├── .env.example
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 18. Critical Integration Points

### 18.1 OpenAI Function Calling Example
```typescript
// server/services/openai.ts

const tools = [
  {
    type: "function",
    function: {
      name: "enhance_video_brightness",
      description: "Brighten or darken a video when user mentions lighting issues",
      parameters: {
        type: "object",
        properties: {
          videoId: { type: "string" },
          adjustment: {
            type: "string",
            enum: ["brighten", "darken"],
            description: "Direction of brightness adjustment"
          },
          intensity: {
            type: "number",
            description: "Intensity from 1-10"
          }
        },
        required: ["videoId", "adjustment"]
      }
    }
  }
]

// In chat handler, check for function calls and execute
```

### 18.2 Modal API Call Example
```typescript
// server/services/modal.ts

export async function enhanceVideo(
  videoS3Url: string,
  enhancementType: string,
  params: Record<string, any>
) {
  const response = await fetch(`${process.env.MODAL_API_URL}/enhance`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.MODAL_API_KEY}`
    },
    body: JSON.stringify({
      video_url: videoS3Url,
      enhancement_type: enhancementType,
      params
    })
  })

  return await response.json() // { job_id, status, enhanced_url? }
}
```

---

**Document Version:** 2.0
**Last Updated:** 2025-11-03
**Status:** Ready for Implementation - Pending Clarifications
