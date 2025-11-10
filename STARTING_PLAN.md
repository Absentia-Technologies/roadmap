# Starting Plan - AI Video Chat Application

**Goal:** Build a full-stack application where users can upload videos, chat with them using AI, and enhance them with custom models.

**Strategy:** Build and test each component in isolation before integration. Start with the riskiest/most uncertain components first (Modal services), then work backwards to the frontend.

---

## 📊 Current Progress Status

**Last Updated:** 2025-11-08

### ✅ Completed Phases:
- **Phase 2: T3 Application Setup** - COMPLETED ✅
  - T3 Stack app created in `frontend app/` folder
  - All dependencies installed and configured
  - Next.js 14.2.21 + React 18.3.1 (Node 18 compatible)
  - tRPC, Prisma, NextAuth.js, Tailwind CSS configured
  - Environment variables template created
  - Prisma schema fully defined
  - Dev server tested successfully

### 🔄 Next Steps:
1. **Phase 0 & 1: Infrastructure & Modal Services** (recommended to do first)
   - Set up AWS S3, NeonDB, Modal
   - Deploy DVD API and Enhancement API on Modal

2. **Phase 3: Backend Services** (Days 6-7)
   - Build S3, DVD, Modal, OpenAI service clients
   - Create utility functions for video processing

3. **Phase 4: tRPC Routers** (Days 8-9)
   - Video router (upload, list, get)
   - Chat router (with streaming)
   - Enhancement router

4. **Phase 5: Frontend** (Days 10-12)
   - UI components
   - Pages and layouts

### 📁 Project Location:
- **Frontend App:** `/home/me/Desktop/system/frontend app/`
- **Documentation:** `/home/me/Desktop/system/*.md`

---

## Phase 0: Infrastructure & Prerequisites (Day 1-2)

### 0.1 AWS S3 Setup
**Purpose:** Storage for original and enhanced videos

**Steps:**
1. Create S3 bucket
   - Name: `{your-app-name}-videos-prod`
   - Region: `us-east-1`
   - Block all public access: YES
   - Enable versioning: YES

2. Configure CORS
   ```json
   [
     {
       "AllowedHeaders": ["*"],
       "AllowedMethods": ["PUT", "POST", "GET"],
       "AllowedOrigins": ["http://localhost:3000", "https://*.vercel.app"],
       "ExposeHeaders": ["ETag"]
     }
   ]
   ```

3. Create IAM user for programmatic access
   - User name: `video-app-s3-user`
   - Attach inline policy (see SYSTEM_DESIGN.md section 8.3)
   - Save credentials: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`

4. Test S3 access
   ```bash
   # Install AWS CLI
   aws configure

   # Test upload
   echo "test" > test.txt
   aws s3 cp test.txt s3://{bucket-name}/test.txt

   # Test presigned URL
   aws s3 presign s3://{bucket-name}/test.txt
   ```

**Output:**
- ✅ Working S3 bucket
- ✅ IAM credentials
- ✅ Verified CORS configuration

**Time:** 1-2 hours

---

### 0.2 NeonDB Setup
**Purpose:** Serverless Postgres database

**Steps:**
1. Sign up at neon.tech
2. Create new project: `video-chat-app`
3. Create database: `production`
4. Copy connection string
   - Format: `postgresql://user:pass@ep-xxx.neon.tech/dbname`
5. Test connection
   ```bash
   psql "postgresql://user:pass@..."
   ```

**Output:**
- ✅ Database connection string
- ✅ Verified connection works

**Time:** 30 minutes

---

### 0.3 Modal Setup
**Purpose:** Host DVD and enhancement services

**Steps:**
1. Install Modal
   ```bash
   pip install modal
   ```

2. Create Modal account at modal.com

3. Authenticate
   ```bash
   modal setup
   ```

4. Create Modal secrets
   ```bash
   # OpenAI secret (for DVD)
   modal secret create openai-secret OPENAI_API_KEY=sk-...

   # AWS secret (for S3 access from Modal)
   modal secret create aws-secret \
     AWS_ACCESS_KEY_ID=... \
     AWS_SECRET_ACCESS_KEY=... \
     AWS_S3_BUCKET_NAME=your-bucket-name \
     AWS_REGION=us-east-1
   ```

**Output:**
- ✅ Modal CLI working
- ✅ Secrets configured

**Time:** 30 minutes

---

## Phase 1: Build Modal Services (Day 2-4)

**Why first?** These are the most uncertain components and external dependencies. Build and test them standalone before integrating with Next.js.

---

### 1.1 Clone and Setup Microsoft DVD
**Purpose:** Get DVD framework code ready for deployment

**Steps:**
1. Clone DVD repository
   ```bash
   cd /path/to/modal_services
   git clone https://github.com/microsoft/Deep-Video-Detection.git dvd-repo
   cd dvd-repo
   ```

2. Install dependencies locally (for testing)
   ```bash
   pip install -r requirements.txt
   ```

3. Test DVD locally
   ```bash
   # Configure dvd/config.py
   # Set OPENAI_API_KEY

   # Download a test video
   wget https://sample-videos.com/video123/mp4/720/big_buck_bunny_720p_1mb.mp4

   # Test DVD
   python local_run.py big_buck_bunny_720p_1mb.mp4 "What happens in this video?"
   ```

4. Verify output format
   - Check that you get message list
   - Test `extract_answer()` function works

**Output:**
- ✅ DVD runs locally
- ✅ Understand output format
- ✅ Verified with test video

**Time:** 2-3 hours

---

### 1.2 Build DVD Modal API Wrapper
**Purpose:** Expose DVD as REST API endpoint

**Component:** `modal_services/dvd_api.py`

**Steps:**

1. Create project structure
   ```bash
   mkdir -p modal_services/utils
   cd modal_services
   ```

2. Create `utils/s3_helper.py`
   ```python
   import boto3
   import os
   from urllib.parse import urlparse

   def download_from_s3(s3_url, local_path):
       """Download file from S3 to local path"""
       s3 = boto3.client('s3')
       parsed = urlparse(s3_url)
       bucket = parsed.netloc.split('.')[0]
       key = parsed.path.lstrip('/')
       s3.download_file(bucket, key, local_path)
       return local_path

   def upload_to_s3(local_path, bucket, key):
       """Upload file to S3"""
       s3 = boto3.client('s3')
       s3.upload_file(local_path, bucket, key)
       return f"s3://{bucket}/{key}"
   ```

3. Create `dvd_api.py` (see MODAL_DEPLOYMENT.md for full code)
   - Define Modal app
   - Create image with dependencies
   - Mount DVD code
   - Implement `/analyze` endpoint
   - Implement quality analysis function

4. Test locally with Modal dev mode
   ```bash
   modal serve dvd_api.py
   ```

5. Test endpoint with curl
   ```bash
   # Upload test video to S3 first
   aws s3 cp big_buck_bunny.mp4 s3://your-bucket/test/bunny.mp4

   # Get S3 URL
   TEST_URL=$(aws s3 presign s3://your-bucket/test/bunny.mp4)

   # Test DVD API
   curl -X POST http://localhost:8000/analyze \
     -H "Content-Type: application/json" \
     -d "{
       \"video_url\": \"$TEST_URL\",
       \"questions\": [
         \"Describe what happens in this video\",
         \"Analyze the technical quality\"
       ]
     }"
   ```

6. Verify response format
   ```json
   {
     "results": [
       {"question": "...", "answer": "..."}
     ],
     "detected_issues": ["low_light"],
     "trace": [...],
     "status": "completed"
   }
   ```

7. Deploy to Modal production
   ```bash
   modal deploy dvd_api.py
   ```

8. Get production URL
   ```bash
   modal app list
   # Copy the URL for dvd_api
   ```

9. Test production endpoint
   ```bash
   curl -X POST https://your-modal-app--analyze-video.modal.run/analyze \
     -H "Content-Type: application/json" \
     -d "{...}"
   ```

**Output:**
- ✅ `modal_services/dvd_api.py` deployed
- ✅ Production URL: `https://...--analyze-video.modal.run`
- ✅ Tested with real video
- ✅ Returns structured analysis

**Time:** 4-6 hours

---

### 1.3 Build Enhancement Models Modal API
**Purpose:** Expose video enhancement models as REST API

**Component:** `modal_services/enhancement_api.py`

**Prerequisites:** Your enhancement models code ready

**Steps:**

1. Organize your enhancement model code
   ```bash
   modal_services/
   ├── enhancement_models/
   │   ├── __init__.py
   │   ├── low_light.py
   │   ├── derain.py
   │   ├── desnow.py
   │   ├── sharpen.py
   │   ├── dehaze.py
   │   └── yolo_detect.py
   └── enhancement_api.py
   ```

2. Create unified interface for each model
   ```python
   # enhancement_models/__init__.py
   from .low_light import enhance as enhance_low_light
   from .derain import enhance as enhance_derain
   from .desnow import enhance as enhance_desnow
   from .sharpen import enhance as enhance_sharpen
   from .dehaze import enhance as enhance_dehaze
   from .yolo_detect import detect as detect_objects

   ENHANCEMENT_MAP = {
       "low_light": enhance_low_light,
       "derain": enhance_derain,
       "desnow": enhance_desnow,
       "sharpen": enhance_sharpen,
       "dehaze": enhance_dehaze
   }
   ```

3. Create `utils/video_processing.py`
   ```python
   import cv2
   import os
   import subprocess

   def extract_frames(video_path, output_dir, fps=None):
       """Extract frames from video using ffmpeg"""
       os.makedirs(output_dir, exist_ok=True)

       if fps:
           cmd = f"ffmpeg -i {video_path} -vf fps={fps} {output_dir}/frame_%06d.jpg"
       else:
           cmd = f"ffmpeg -i {video_path} -qscale:v 2 {output_dir}/frame_%06d.jpg"

       subprocess.run(cmd, shell=True, check=True)
       return output_dir

   def recombine_frames(frames_dir, output_path, fps=30):
       """Recombine frames into video using ffmpeg"""
       cmd = (
           f"ffmpeg -framerate {fps} -i {frames_dir}/frame_%06d.jpg "
           f"-c:v libx264 -pix_fmt yuv420p {output_path}"
       )
       subprocess.run(cmd, shell=True, check=True)
       return output_path

   def get_video_fps(video_path):
       """Get FPS of video"""
       cap = cv2.VideoCapture(video_path)
       fps = cap.get(cv2.CAP_PROP_FPS)
       cap.release()
       return fps
   ```

4. Create `enhancement_api.py` (see MODAL_DEPLOYMENT.md for full code)
   - Define Modal app
   - Create GPU image with PyTorch, OpenCV
   - Mount enhancement models code
   - Implement `/enhance` endpoint with:
     - Download from S3
     - Extract frames
     - Enhance each frame
     - Recombine
     - Upload to S3
   - Implement `/enhance/{job_id}` status endpoint
   - Implement `/health` endpoint

5. Test locally with a single frame first
   ```python
   # test_enhancement.py
   from enhancement_models import enhance_low_light
   import cv2

   # Test with single image
   img = cv2.imread('test_frame.jpg')
   enhanced = enhance_low_light(img, intensity=0.7)
   cv2.imwrite('enhanced_frame.jpg', enhanced)
   print("✓ Enhancement works on single frame")
   ```

6. Test locally with Modal dev mode
   ```bash
   modal serve enhancement_api.py
   ```

7. Test with small video (10 seconds)
   ```bash
   # Upload small test video to S3
   aws s3 cp small_test.mp4 s3://your-bucket/test/small.mp4

   # Get presigned URL
   TEST_URL=$(aws s3 presign s3://your-bucket/test/small.mp4)

   # Test enhancement
   curl -X POST http://localhost:8000/enhance \
     -H "Content-Type: application/json" \
     -d "{
       \"video_url\": \"$TEST_URL\",
       \"enhancement_type\": \"low_light\",
       \"intensity\": 0.7
     }"
   ```

8. Verify output
   - Job ID returned
   - Processing completes
   - Enhanced video uploaded to S3
   - Can download and view enhanced video

9. Deploy to Modal production
   ```bash
   modal deploy enhancement_api.py
   ```

10. Test production with all enhancement types
    ```bash
    # Test each: low_light, derain, desnow, sharpen, dehaze
    ```

**Output:**
- ✅ `modal_services/enhancement_api.py` deployed
- ✅ Production URL: `https://...--enhance-video.modal.run`
- ✅ All 6 enhancement types tested
- ✅ Verified S3 upload/download works

**Time:** 6-8 hours

---

### 1.4 Create Condition Detection Endpoint (Optional for MVP)
**Purpose:** Auto-detect video quality issues

**Component:** Add to `enhancement_api.py`

**Steps:**

1. Create simple heuristic detection
   ```python
   def detect_conditions(video_path):
       """Detect quality issues in video"""
       cap = cv2.VideoCapture(video_path)
       issues = []

       # Sample frames
       frames = []
       total_frames = int(cap.get(cv2.CAP_PROP_FRAME_COUNT))
       sample_indices = [0, total_frames//2, total_frames-1]

       for idx in sample_indices:
           cap.set(cv2.CAP_PROP_POS_FRAMES, idx)
           ret, frame = cap.read()
           if ret:
               frames.append(frame)

       cap.release()

       # Analyze brightness
       avg_brightness = sum(cv2.cvtColor(f, cv2.COLOR_BGR2GRAY).mean()
                           for f in frames) / len(frames)
       if avg_brightness < 80:
           issues.append("low_light")

       # Analyze blur (Laplacian variance)
       blur_scores = [cv2.Laplacian(cv2.cvtColor(f, cv2.COLOR_BGR2GRAY),
                                    cv2.CV_64F).var() for f in frames]
       avg_blur = sum(blur_scores) / len(blur_scores)
       if avg_blur < 100:
           issues.append("blur")

       # Could add more: haze detection, rain/snow detection, etc.

       return issues
   ```

2. Add endpoint
   ```python
   @app.function(...)
   @modal.web_endpoint(method="POST")
   async def analyze_conditions(request: dict):
       video_url = request["video_url"]
       # Download, analyze, return issues
       return {"detected_issues": issues}
   ```

3. Test

**Output:**
- ✅ Condition detection endpoint working
- ✅ Returns list of detected issues

**Time:** 2-3 hours

---

## Phase 2: Initialize T3 Application (Day 5) ✅ COMPLETED

### 2.1 Create T3 App ✅ COMPLETED
**Purpose:** Set up Next.js foundation

**Status:** ✅ **COMPLETED on 2025-11-08**

**What was built:**
- Created T3 Stack app manually in `frontend app/` folder
- Configured Next.js 14.2.21 (compatible with Node.js 18)
- Set up React 18.3.1
- Installed and configured all T3 Stack components:
  - TypeScript with strict mode
  - ESLint with TypeScript rules
  - Tailwind CSS with typography plugin
  - App Router structure
  - tRPC with React Query
  - Prisma ORM
  - NextAuth.js
  - Import alias @/*

**Installed packages:**
```json
"dependencies": {
  "@auth/prisma-adapter": "^2.11.1",
  "@aws-sdk/client-s3": "^3.927.0",
  "@aws-sdk/s3-request-presigner": "^3.927.0",
  "@prisma/client": "^6.19.0",
  "@t3-oss/env-nextjs": "^0.12.3",
  "@tanstack/react-query": "^5.90.7",
  "@trpc/client": "^11.7.1",
  "@trpc/next": "^11.7.1",
  "@trpc/react-query": "^11.7.1",
  "@trpc/server": "^11.7.1",
  "ai": "^5.0.89",
  "next": "^14.2.21",
  "next-auth": "^4.24.13",
  "openai": "^6.8.1",
  "react": "^18.3.1",
  "react-dom": "^18.3.1",
  "react-dropzone": "^14.3.8",
  "superjson": "^2.2.5",
  "tailwindcss": "^4.1.17",
  "zod": "^4.1.12"
}
```

**Configuration files created:**
- ✅ `tsconfig.json` - TypeScript configuration
- ✅ `next.config.js` - Next.js with Vercel optimization
- ✅ `tailwind.config.ts` - Tailwind with typography
- ✅ `postcss.config.cjs` - PostCSS for Tailwind
- ✅ `.eslintrc.cjs` - ESLint with TypeScript
- ✅ `.gitignore` - Git ignore rules

**Output:**
- ✅ T3 app created in `frontend app/` folder
- ✅ Dev server tested and running successfully at http://localhost:3000
- ✅ All dependencies installed and compatible

**Time:** Completed

---

### 2.2 Configure Environment Variables ✅ COMPLETED
**Purpose:** Set up all API keys and configs

**Status:** ✅ **COMPLETED on 2025-11-08**

**What was created:**
- Created `.env` file with all required variables (with placeholders)
- Created `.env.example` for team reference
- Set up `src/env.js` with type-safe environment validation using @t3-oss/env-nextjs

**Environment variables configured:**
```bash
# Database
DATABASE_URL="postgresql://..."

# NextAuth
NEXTAUTH_SECRET="development-secret-change-in-production"
NEXTAUTH_URL="http://localhost:3000"

# AWS S3
AWS_REGION="us-east-1"
AWS_ACCESS_KEY_ID=""
AWS_SECRET_ACCESS_KEY=""
AWS_S3_BUCKET_NAME=""

# OpenAI
OPENAI_API_KEY=""

# Modal APIs
MODAL_DVD_API_URL=""
MODAL_ENHANCEMENT_API_URL=""
MODAL_API_KEY=""

# Video constraints
MAX_VIDEO_SIZE_MB="500"
MAX_VIDEO_DURATION_SECONDS="300"
```

**Files created:**
- ✅ `.env` - Local environment variables (gitignored)
- ✅ `.env.example` - Template for team
- ✅ `src/env.js` - Type-safe environment validation with Zod

**Output:**
- ✅ Environment variables configured with proper structure
- ✅ Type-safe validation ready for runtime
- ✅ `.env.example` created for team reference

**Time:** Completed

---

### 2.3 Design Prisma Schema ✅ COMPLETED
**Purpose:** Define database structure

**Status:** ✅ **COMPLETED on 2025-11-08**

**Component:** `prisma/schema.prisma`

**What was created:**
Complete Prisma schema with all required models for the application:

**Models implemented:**
1. ✅ NextAuth models (User, Account, Session, VerificationToken)
2. ✅ Video model - with S3 keys, status tracking, DVD analysis
3. ✅ Message model - chat history with function call support
4. ✅ Enhancement model - tracking enhancement jobs

**Key features:**
   ```prisma
   model Video {
     id              String      @id @default(cuid())
     userId          String
     user            User        @relation(fields: [userId], references: [id], onDelete: Cascade)

     // File info
     filename        String
     s3Key           String      @unique
     s3Bucket        String
     fileSize        Int
     duration        Float?
     contentType     String

     // Processing
     status          VideoStatus @default(UPLOADED)
     dvdAnalysis     Json?       // DVD results

     // Relations
     messages        Message[]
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
   ```

4. Add Message model
   ```prisma
   model Message {
     id          String   @id @default(cuid())
     videoId     String
     video       Video    @relation(fields: [videoId], references: [id], onDelete: Cascade)

     role        Role
     content     String   @db.Text
     functionCall Json?   // For OpenAI function calls

     createdAt   DateTime @default(now())

     @@index([videoId])
     @@index([createdAt])
   }

   enum Role {
     USER
     ASSISTANT
     SYSTEM
     FUNCTION
   }
   ```

5. Add Enhancement model
   ```prisma
   model Enhancement {
     id                String            @id @default(cuid())
     videoId           String
     video             Video             @relation(fields: [videoId], references: [id], onDelete: Cascade)

     enhancementType   String
     parameters        Json
     status            EnhancementStatus @default(PENDING)

     enhancedS3Key     String?
     modalJobId        String?

     createdAt         DateTime          @default(now())
     completedAt       DateTime?

     @@index([videoId])
     @@index([status])
   }

   enum EnhancementStatus {
     PENDING
     PROCESSING
     COMPLETED
     FAILED
   }
   ```

6. Update User model to add relation
   ```prisma
   model User {
     // ... existing fields ...
     videos  Video[]
   }
   ```

**Enums defined:**
- VideoStatus: UPLOADED, ANALYZING, READY, FAILED
- Role: USER, ASSISTANT, SYSTEM, FUNCTION
- EnhancementStatus: PENDING, PROCESSING, COMPLETED, FAILED

**Indexes created:**
- Video: userId index for fast user queries
- Message: videoId and createdAt indexes
- Enhancement: videoId and status indexes

**Files created:**
- ✅ `prisma/schema.prisma` - Complete database schema ready for migration

**Next steps:**
- Database migration pending (requires DATABASE_URL to be configured)
- Run `npx prisma migrate dev --name init` once database is set up
- Run `npx prisma generate` to generate Prisma Client

**Output:**
- ✅ Prisma schema fully defined according to SYSTEM_DESIGN.md
- ✅ All models, relations, and indexes configured
- ✅ Ready for database migration

**Time:** Completed

---

## Phase 3: Build Backend Services (Day 6-7)

**Purpose:** Create service layer that talks to external APIs

---

### 3.1 Build S3 Service
**Purpose:** Handle S3 operations (presigned URLs, upload, download)

**Component:** `src/server/services/s3.ts`

**Steps:**

1. Create file
   ```bash
   mkdir -p src/server/services
   touch src/server/services/s3.ts
   ```

2. Implement service
   ```typescript
   import { S3Client, PutObjectCommand, GetObjectCommand } from "@aws-sdk/client-s3";
   import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

   const s3Client = new S3Client({
     region: process.env.AWS_REGION!,
     credentials: {
       accessKeyId: process.env.AWS_ACCESS_KEY_ID!,
       secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY!,
     },
   });

   const BUCKET = process.env.AWS_S3_BUCKET_NAME!;

   export async function generatePresignedUploadUrl(
     key: string,
     contentType: string
   ) {
     const command = new PutObjectCommand({
       Bucket: BUCKET,
       Key: key,
       ContentType: contentType,
     });

     const url = await getSignedUrl(s3Client, command, { expiresIn: 900 }); // 15 min
     return url;
   }

   export async function generatePresignedDownloadUrl(
     key: string,
     expiresIn = 3600
   ) {
     const command = new GetObjectCommand({
       Bucket: BUCKET,
       Key: key,
     });

     const url = await getSignedUrl(s3Client, command, { expiresIn });
     return url;
   }

   export function getS3Url(key: string) {
     return `https://${BUCKET}.s3.${process.env.AWS_REGION}.amazonaws.com/${key}`;
   }
   ```

3. Test with simple script
   ```typescript
   // scripts/test-s3.ts
   import { generatePresignedUploadUrl, generatePresignedDownloadUrl } from "../src/server/services/s3";

   async function test() {
     const key = `test/${Date.now()}.txt`;
     const uploadUrl = await generatePresignedUploadUrl(key, "text/plain");
     console.log("Upload URL:", uploadUrl);

     // Test upload
     const response = await fetch(uploadUrl, {
       method: "PUT",
       body: "Hello S3!",
       headers: { "Content-Type": "text/plain" }
     });

     console.log("Upload status:", response.status);

     // Test download
     const downloadUrl = await generatePresignedDownloadUrl(key);
     const content = await fetch(downloadUrl).then(r => r.text());
     console.log("Downloaded content:", content);
   }

   test();
   ```

**Output:**
- ✅ `src/server/services/s3.ts` created
- ✅ Can generate presigned URLs
- ✅ Tested upload and download

**Time:** 1 hour

---

### 3.2 Build DVD Service Client
**Purpose:** Call Modal DVD API

**Component:** `src/server/services/dvd.ts`

**Steps:**

1. Create file
   ```typescript
   // src/server/services/dvd.ts

   export interface DVDAnalysisResult {
     results: Array<{
       question: string;
       answer: string;
     }>;
     detected_issues: string[];
     trace: any[];
     status: string;
   }

   export async function analyzeVideo(
     videoUrl: string,
     questions: string[] = [
       "Describe what happens in this video in detail",
       "What objects and people are visible in this video?",
       "Analyze the technical quality of this video including lighting, clarity, and weather conditions"
     ]
   ): Promise<DVDAnalysisResult> {
     const response = await fetch(`${process.env.MODAL_DVD_API_URL}/analyze`, {
       method: "POST",
       headers: { "Content-Type": "application/json" },
       body: JSON.stringify({
         video_url: videoUrl,
         questions
       })
     });

     if (!response.ok) {
       throw new Error(`DVD analysis failed: ${response.statusText}`);
     }

     return response.json();
   }

   export function formatDVDContext(analysis: DVDAnalysisResult): string {
     // Format DVD analysis for OpenAI context
     const sections = analysis.results.map(r =>
       `Q: ${r.question}\nA: ${r.answer}`
     ).join('\n\n');

     return `VIDEO ANALYSIS:\n${sections}\n\nDETECTED ISSUES: ${analysis.detected_issues.join(', ')}`;
   }
   ```

2. Test with script
   ```typescript
   // scripts/test-dvd.ts
   import { analyzeVideo } from "../src/server/services/dvd";
   import { generatePresignedDownloadUrl } from "../src/server/services/s3";

   async function test() {
     // Assuming you have a test video in S3
     const videoKey = "test/bunny.mp4";
     const videoUrl = await generatePresignedDownloadUrl(videoKey);

     console.log("Analyzing video...");
     const result = await analyzeVideo(videoUrl);

     console.log("Results:", JSON.stringify(result, null, 2));
   }

   test();
   ```

**Output:**
- ✅ `src/server/services/dvd.ts` created
- ✅ Can call Modal DVD API
- ✅ Tested with real video

**Time:** 1 hour

---

### 3.3 Build Modal Enhancement Client
**Purpose:** Call Modal enhancement API

**Component:** `src/server/services/modal.ts`

**Steps:**

1. Create file
   ```typescript
   // src/server/services/modal.ts

   export type EnhancementType =
     | "low_light"
     | "derain"
     | "desnow"
     | "sharpen"
     | "dehaze";

   export interface EnhancementJob {
     job_id: string;
     status: "processing" | "completed" | "failed";
     enhanced_url?: string;
     enhanced_s3_key?: string;
     error?: string;
   }

   export async function triggerEnhancement(
     videoUrl: string,
     enhancementType: EnhancementType,
     intensity: number = 0.7
   ): Promise<EnhancementJob> {
     const response = await fetch(`${process.env.MODAL_ENHANCEMENT_API_URL}/enhance`, {
       method: "POST",
       headers: { "Content-Type": "application/json" },
       body: JSON.stringify({
         video_url: videoUrl,
         enhancement_type: enhancementType,
         intensity
       })
     });

     if (!response.ok) {
       throw new Error(`Enhancement failed: ${response.statusText}`);
     }

     return response.json();
   }

   export async function getEnhancementStatus(jobId: string): Promise<EnhancementJob> {
     const response = await fetch(
       `${process.env.MODAL_ENHANCEMENT_API_URL}/enhance/${jobId}`
     );

     if (!response.ok) {
       throw new Error(`Failed to get status: ${response.statusText}`);
     }

     return response.json();
   }
   ```

2. Test
   ```typescript
   // scripts/test-enhancement.ts
   import { triggerEnhancement, getEnhancementStatus } from "../src/server/services/modal";
   import { generatePresignedDownloadUrl } from "../src/server/services/s3";

   async function test() {
     const videoKey = "test/bunny.mp4";
     const videoUrl = await generatePresignedDownloadUrl(videoKey);

     console.log("Starting enhancement...");
     const job = await triggerEnhancement(videoUrl, "low_light", 0.7);
     console.log("Job started:", job.job_id);

     // Poll for completion
     let status = job;
     while (status.status === "processing") {
       await new Promise(r => setTimeout(r, 5000)); // Wait 5s
       status = await getEnhancementStatus(job.job_id);
       console.log("Status:", status.status);
     }

     console.log("Final result:", status);
   }

   test();
   ```

**Output:**
- ✅ `src/server/services/modal.ts` created
- ✅ Can trigger enhancements
- ✅ Can poll for status
- ✅ Tested with real video

**Time:** 1 hour

---

### 3.4 Build OpenAI Service with Function Calling
**Purpose:** Handle chat with streaming and function calling

**Component:** `src/server/services/openai.ts`

**Steps:**

1. Create function definitions
   ```typescript
   // src/server/services/openai.ts
   import OpenAI from "openai";

   const openai = new OpenAI({
     apiKey: process.env.OPENAI_API_KEY!,
   });

   export const ENHANCEMENT_FUNCTIONS: OpenAI.Chat.ChatCompletionTool[] = [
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
               maximum: 1,
             },
           },
           required: ["videoId"],
         },
       },
     },
     // ... add all 6 functions (low_light, derain, desnow, sharpen, dehaze, analyze_conditions)
   ];

   export async function* streamChatCompletion(
     messages: OpenAI.Chat.ChatCompletionMessageParam[],
     tools?: OpenAI.Chat.ChatCompletionTool[]
   ) {
     const stream = await openai.chat.completions.create({
       model: "gpt-4-turbo-preview",
       messages,
       tools,
       stream: true,
     });

     for await (const chunk of stream) {
       yield chunk;
     }
   }
   ```

2. Test
   ```typescript
   // scripts/test-openai.ts
   import { streamChatCompletion, ENHANCEMENT_FUNCTIONS } from "../src/server/services/openai";

   async function test() {
     const messages = [
       { role: "system" as const, content: "You are a helpful video assistant." },
       { role: "user" as const, content: "This video is too dark, can you fix it?" }
     ];

     console.log("Streaming response...");
     for await (const chunk of streamChatCompletion(messages, ENHANCEMENT_FUNCTIONS)) {
       const delta = chunk.choices[0]?.delta;

       if (delta?.content) {
         process.stdout.write(delta.content);
       }

       if (delta?.tool_calls) {
         console.log("\n\nFunction call detected:", delta.tool_calls);
       }
     }
   }

   test();
   ```

**Output:**
- ✅ `src/server/services/openai.ts` created
- ✅ Function calling setup
- ✅ Streaming works
- ✅ Can detect function calls

**Time:** 2 hours

---

## Phase 4: Build tRPC Routers (Day 8-9)

**Purpose:** Create type-safe API endpoints

---

### 4.1 Video Router
**Purpose:** Handle video uploads and listing

**Component:** `src/server/api/routers/video.ts`

**Steps:**

1. Create router
   ```typescript
   // src/server/api/routers/video.ts
   import { z } from "zod";
   import { createTRPCRouter, protectedProcedure } from "../trpc";
   import { generatePresignedUploadUrl, generatePresignedDownloadUrl } from "~/server/services/s3";
   import { analyzeVideo } from "~/server/services/dvd";

   export const videoRouter = createTRPCRouter({
     // Get presigned URL for upload
     getUploadUrl: protectedProcedure
       .input(z.object({
         filename: z.string(),
         contentType: z.string(),
         fileSize: z.number(),
       }))
       .mutation(async ({ ctx, input }) => {
         // Validate file size
         const maxSize = parseInt(process.env.MAX_VIDEO_SIZE_MB!) * 1024 * 1024;
         if (input.fileSize > maxSize) {
           throw new Error("File too large");
         }

         // Generate S3 key
         const key = `uploads/${ctx.session.user.id}/${Date.now()}-${input.filename}`;

         // Get presigned URL
         const uploadUrl = await generatePresignedUploadUrl(key, input.contentType);

         return { uploadUrl, key };
       }),

     // Create video record after upload
     create: protectedProcedure
       .input(z.object({
         filename: z.string(),
         s3Key: z.string(),
         fileSize: z.number(),
         duration: z.number().optional(),
         contentType: z.string(),
       }))
       .mutation(async ({ ctx, input }) => {
         const video = await ctx.db.video.create({
           data: {
             userId: ctx.session.user.id,
             filename: input.filename,
             s3Key: input.s3Key,
             s3Bucket: process.env.AWS_S3_BUCKET_NAME!,
             fileSize: input.fileSize,
             duration: input.duration,
             contentType: input.contentType,
             status: "UPLOADED",
           },
         });

         // Trigger DVD analysis asynchronously (don't await)
         triggerDVDAnalysis(video.id, input.s3Key).catch(console.error);

         return video;
       }),

     // List user's videos
     list: protectedProcedure
       .query(async ({ ctx }) => {
         return ctx.db.video.findMany({
           where: { userId: ctx.session.user.id },
           orderBy: { createdAt: "desc" },
         });
       }),

     // Get single video with messages
     get: protectedProcedure
       .input(z.object({ id: z.string() }))
       .query(async ({ ctx, input }) => {
         const video = await ctx.db.video.findUnique({
           where: { id: input.id, userId: ctx.session.user.id },
           include: {
             messages: {
               orderBy: { createdAt: "asc" },
             },
             enhancements: {
               orderBy: { createdAt: "desc" },
             },
           },
         });

         if (!video) throw new Error("Video not found");

         // Get presigned URL for video playback
         const videoUrl = await generatePresignedDownloadUrl(video.s3Key);

         return { ...video, videoUrl };
       }),
   });

   // Background job to analyze video
   async function triggerDVDAnalysis(videoId: string, s3Key: string) {
     // Update status
     await db.video.update({
       where: { id: videoId },
       data: { status: "ANALYZING" },
     });

     try {
       // Get video URL
       const videoUrl = await generatePresignedDownloadUrl(s3Key, 7200); // 2 hours

       // Analyze
       const analysis = await analyzeVideo(videoUrl);

       // Store results
       await db.video.update({
         where: { id: videoId },
         data: {
           status: "READY",
           dvdAnalysis: analysis as any,
         },
       });
     } catch (error) {
       await db.video.update({
         where: { id: videoId },
         data: { status: "FAILED" },
       });
       throw error;
     }
   }
   ```

2. Add to root router
   ```typescript
   // src/server/api/root.ts
   import { videoRouter } from "./routers/video";

   export const appRouter = createTRPCRouter({
     video: videoRouter,
   });
   ```

3. Test each procedure
   ```typescript
   // In your app or API route tester
   // 1. getUploadUrl
   // 2. create
   // 3. list
   // 4. get
   ```

**Output:**
- ✅ Video router created
- ✅ All procedures tested
- ✅ DVD analysis triggers on upload

**Time:** 3-4 hours

---

### 4.2 Chat Router
**Purpose:** Handle chat messages with streaming

**Component:** `src/server/api/routers/chat.ts`

**Steps:**

1. Create router with streaming
   ```typescript
   // src/server/api/routers/chat.ts
   import { z } from "zod";
   import { createTRPCRouter, protectedProcedure } from "../trpc";
   import { streamChatCompletion, ENHANCEMENT_FUNCTIONS } from "~/server/services/openai";
   import { formatDVDContext } from "~/server/services/dvd";
   import { observable } from "@trpc/server/observable";

   export const chatRouter = createTRPCRouter({
     send: protectedProcedure
       .input(z.object({
         videoId: z.string(),
         message: z.string(),
       }))
       .subscription(async function* ({ ctx, input }) {
         // Get video with analysis
         const video = await ctx.db.video.findUnique({
           where: { id: input.videoId, userId: ctx.session.user.id },
           include: { messages: true },
         });

         if (!video) throw new Error("Video not found");
         if (video.status !== "READY") throw new Error("Video not ready");

         // Save user message
         await ctx.db.message.create({
           data: {
             videoId: input.videoId,
             role: "USER",
             content: input.message,
           },
         });

         // Build messages for OpenAI
         const systemPrompt = `You are a helpful video analysis assistant.

         ${formatDVDContext(video.dvdAnalysis)}

         When you detect the user wants to enhance the video, use the appropriate function.
         If you detect issues in the video analysis, proactively suggest enhancements.`;

         const messages = [
           { role: "system" as const, content: systemPrompt },
           ...video.messages.map(m => ({
             role: m.role.toLowerCase() as "user" | "assistant",
             content: m.content,
           })),
           { role: "user" as const, content: input.message },
         ];

         // Stream response
         let fullResponse = "";
         let functionCall = null;

         for await (const chunk of streamChatCompletion(messages, ENHANCEMENT_FUNCTIONS)) {
           const delta = chunk.choices[0]?.delta;

           if (delta?.content) {
             fullResponse += delta.content;
             yield { type: "content", data: delta.content };
           }

           if (delta?.tool_calls) {
             functionCall = delta.tool_calls[0];
             yield { type: "function_call", data: functionCall };
           }
         }

         // Save assistant response
         await ctx.db.message.create({
           data: {
             videoId: input.videoId,
             role: "ASSISTANT",
             content: fullResponse,
             functionCall: functionCall as any,
           },
         });

         yield { type: "done" };
       }),
   });
   ```

2. Add to root router

3. Test streaming

**Output:**
- ✅ Chat router with streaming
- ✅ Messages saved to DB
- ✅ Function calls detected

**Time:** 3-4 hours

---

### 4.3 Enhancement Router
**Purpose:** Trigger and track enhancements

**Component:** `src/server/api/routers/enhancement.ts`

**Steps:**

1. Create router
   ```typescript
   // src/server/api/routers/enhancement.ts
   import { z } from "zod";
   import { createTRPCRouter, protectedProcedure } from "../trpc";
   import { triggerEnhancement, getEnhancementStatus } from "~/server/services/modal";
   import { generatePresignedDownloadUrl } from "~/server/services/s3";

   export const enhancementRouter = createTRPCRouter({
     trigger: protectedProcedure
       .input(z.object({
         videoId: z.string(),
         enhancementType: z.enum(["low_light", "derain", "desnow", "sharpen", "dehaze"]),
         intensity: z.number().min(0).max(1).default(0.7),
       }))
       .mutation(async ({ ctx, input }) => {
         // Get video
         const video = await ctx.db.video.findUnique({
           where: { id: input.videoId, userId: ctx.session.user.id },
         });

         if (!video) throw new Error("Video not found");

         // Get video URL
         const videoUrl = await generatePresignedDownloadUrl(video.s3Key);

         // Trigger enhancement
         const job = await triggerEnhancement(
           videoUrl,
           input.enhancementType,
           input.intensity
         );

         // Save enhancement record
         const enhancement = await ctx.db.enhancement.create({
           data: {
             videoId: input.videoId,
             enhancementType: input.enhancementType,
             parameters: { intensity: input.intensity },
             status: "PROCESSING",
             modalJobId: job.job_id,
           },
         });

         return enhancement;
       }),

     status: protectedProcedure
       .input(z.object({ id: z.string() }))
       .query(async ({ ctx, input }) => {
         const enhancement = await ctx.db.enhancement.findUnique({
           where: { id: input.id },
           include: { video: true },
         });

         if (!enhancement) throw new Error("Enhancement not found");
         if (enhancement.video.userId !== ctx.session.user.id) {
           throw new Error("Unauthorized");
         }

         // Check Modal status if still processing
         if (enhancement.status === "PROCESSING" && enhancement.modalJobId) {
           const jobStatus = await getEnhancementStatus(enhancement.modalJobId);

           if (jobStatus.status === "completed") {
             // Update DB
             await ctx.db.enhancement.update({
               where: { id: input.id },
               data: {
                 status: "COMPLETED",
                 enhancedS3Key: jobStatus.enhanced_s3_key,
                 completedAt: new Date(),
               },
             });

             // Get presigned URL
             const enhancedUrl = await generatePresignedDownloadUrl(jobStatus.enhanced_s3_key!);
             return { ...enhancement, status: "COMPLETED", enhancedUrl };
           }
         }

         return enhancement;
       }),
   });
   ```

2. Add to root router

3. Test

**Output:**
- ✅ Enhancement router created
- ✅ Can trigger enhancements
- ✅ Can check status
- ✅ Updates DB on completion

**Time:** 2-3 hours

---

## Phase 5: Build Frontend Components (Day 10-12)

### 5.1 Video Upload Component
**Component:** `src/components/video-upload.tsx`

**Steps:**

1. Install react-dropzone if not already
2. Create component with drag-drop
3. Integrate with tRPC `video.getUploadUrl` and `video.create`
4. Show upload progress
5. Handle errors
6. Test

**Time:** 3 hours

---

### 5.2 Video Player Component
**Component:** `src/components/video-player.tsx`

**Steps:**

1. Create HTML5 video player wrapper
2. Accept presigned URL as prop
3. Add controls
4. Responsive sizing
5. Test

**Time:** 2 hours

---

### 5.3 Chat Interface Component
**Component:** `src/components/chat-interface.tsx`

**Steps:**

1. Message list with scrolling
2. Input field
3. Send button
4. Loading states
5. Streaming message display
6. Test with tRPC subscription

**Time:** 4 hours

---

### 5.4 Video Chat Page
**Component:** `src/app/(dashboard)/video/[id]/page.tsx`

**Steps:**

1. Layout: video player + chat side-by-side
2. Load video data
3. Load chat history
4. Connect chat interface to tRPC
5. Handle enhancement triggers
6. Show enhanced video when ready
7. Responsive design

**Time:** 4 hours

---

### 5.5 Dashboard Page
**Component:** `src/app/(dashboard)/page.tsx`

**Steps:**

1. List user's videos
2. Show status (uploading, analyzing, ready)
3. Upload button
4. Link to video chat page
5. Test

**Time:** 2 hours

---

## Phase 6: Integration & Testing (Day 13-14)

### 6.1 End-to-End Flow Testing

**Test Scenario 1: Upload and Chat**
1. Sign up / log in
2. Upload video
3. Wait for analysis
4. Ask questions about video
5. Verify responses use DVD context

**Test Scenario 2: Enhancement Request**
1. Open video
2. Say "this video is too dark"
3. Verify OpenAI calls enhance_low_light function
4. Verify enhancement job triggered
5. Poll for completion
6. Verify enhanced video displayed

**Test Scenario 3: Proactive Suggestion**
1. Upload dark video
2. Wait for analysis
3. Open video
4. Verify AI suggests enhancement
5. Accept suggestion
6. Verify enhancement triggered

**Time:** 1 day

---

### 6.2 Error Handling & Edge Cases

Test:
- Video too large
- Video too long
- Invalid format
- DVD analysis fails
- Enhancement fails
- Network errors
- Session expiry

**Time:** 4 hours

---

### 6.3 Performance Optimization

- Add loading states everywhere
- Optimize DB queries (add indexes)
- Cache video URLs
- Lazy load components
- Code splitting

**Time:** 4 hours

---

## Phase 7: Deployment (Day 15)

### 7.1 Deploy to Vercel

1. Push to GitHub
2. Connect to Vercel
3. Add environment variables
4. Deploy
5. Test production

### 7.2 Monitor

- Check logs
- Test with real users
- Monitor costs (OpenAI, Modal, S3)

---

## Summary Timeline

| Phase | Duration | Components |
|-------|----------|------------|
| 0. Infrastructure | 1-2 days | AWS, NeonDB, Modal |
| 1. Modal Services | 2-3 days | DVD API, Enhancement API |
| 2. T3 App Init | 1 day | Project setup, Prisma |
| 3. Backend Services | 1-2 days | S3, DVD, Modal, OpenAI clients |
| 4. tRPC Routers | 1-2 days | Video, Chat, Enhancement APIs |
| 5. Frontend | 2-3 days | Components, Pages |
| 6. Integration & Testing | 1-2 days | E2E tests, fixes |
| 7. Deployment | 1 day | Vercel, monitoring |
| **Total** | **10-15 days** | **Full MVP** |

---

## Critical Path

```
Infrastructure Setup (required for everything)
    ↓
Modal Services (can work independently)
    ↓
T3 App + Database Schema (required for backend)
    ↓
Backend Services (required for tRPC)
    ↓
tRPC Routers (required for frontend)
    ↓
Frontend Components
    ↓
Integration & Testing
    ↓
Deployment
```

---

## Recommended Build Order

1. **Start with Modal services** - Most uncertain, test thoroughly in isolation
2. **Build backend services** - Test each with scripts before integrating
3. **Create tRPC routers** - Test with API client before building UI
4. **Build frontend** - Wire up to working backend
5. **Integrate and polish** - Make it production-ready

---

## Daily Checklist Template

Each day, mark off components as you complete them:

**Day 1:**
- [ ] AWS S3 bucket created and tested
- [ ] NeonDB database created
- [ ] Modal account setup and authenticated

**Day 2:**
- [ ] Microsoft DVD cloned and tested locally
- [ ] DVD Modal API wrapper created
- [ ] DVD Modal API deployed and tested

**Day 3:**
- [ ] Enhancement Modal API created
- [ ] All 6 enhancement types tested
- [ ] Enhancement Modal API deployed

... (continue for each day)

---

## Risk Mitigation

**Risk: Modal services don't work**
- Mitigation: Build and test these FIRST
- Have fallback: use simpler mock APIs initially

**Risk: DVD analysis too slow**
- Mitigation: Process async, show progress
- Consider: caching analysis results

**Risk: Enhancement costs too high**
- Mitigation: Add usage limits per user
- Monitor costs daily

**Risk: S3 costs**
- Mitigation: Lifecycle policies, delete old videos
- Compress videos before storage

---

## Next Steps After Reading This

1. Review this entire plan
2. Estimate time for each phase based on your experience
3. Set up infrastructure (Phase 0)
4. Start building Modal DVD API (Phase 1.1)
5. Work through sequentially, testing each component thoroughly before moving on

**Remember:** Build incrementally, test thoroughly at each step, and don't move forward until the current component works perfectly.
