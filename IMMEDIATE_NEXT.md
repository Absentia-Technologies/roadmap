# Immediate Next Steps - Complete Setup Guide

**Date Created:** 2025-11-08
**Estimated Time:** 4-6 hours total
**Goal:** Set up all infrastructure needed to start building features

---

## 📋 Overview

This guide walks you through setting up:
1. AWS S3 (video storage) - **1-2 hours**
2. NeonDB (database) - **30 minutes**
3. OpenAI API - **15 minutes**
4. Test your setup - **30 minutes**

Modal services deployment will be covered separately as it requires your ML models.

---

# Part 1: AWS S3 Setup (1-2 hours)

## Prerequisites
- AWS account (create at https://aws.amazon.com if you don't have one)
- Credit card for AWS (they offer free tier)

---

## Step 1: Create AWS Account (if needed)

1. Go to https://aws.amazon.com
2. Click "Create an AWS Account"
3. Follow the signup process:
   - Email address
   - Password
   - Account name (can be anything, e.g., "video-chat-app")
   - Contact information
   - Payment method (required, but we'll use free tier)
   - Phone verification
   - Choose "Basic Support - Free"

---

## Step 2: Sign in to AWS Console

1. Go to https://console.aws.amazon.com
2. Sign in with your AWS account credentials
3. You should see the AWS Management Console

---

## Step 3: Create S3 Bucket

### 3.1 Navigate to S3

1. In the AWS Console, search for "S3" in the top search bar
2. Click on "S3" to open the S3 console
3. Click the orange "Create bucket" button

### 3.2 Configure Bucket Settings

**Basic Configuration:**
- **Bucket name:** `video-chat-app-videos-prod` (must be globally unique, so add your name/number if taken)
  - Example: `video-chat-app-videos-prod-john-123`
  - ⚠️ **IMPORTANT:** Save this name, you'll need it later
- **AWS Region:** Choose `us-east-1` (US East N. Virginia)
  - Or choose the region closest to your users
  - ⚠️ **IMPORTANT:** Save this region, you'll need it later

**Object Ownership:**
- Leave as "ACLs disabled (recommended)"

**Block Public Access settings:**
- ✅ **KEEP ALL BOXES CHECKED** (Block all public access)
- This is correct - we'll use presigned URLs for secure access

**Bucket Versioning:**
- Select "Enable"
- This helps prevent accidental deletions

**Tags (Optional):**
- Skip for now, or add:
  - Key: `project`, Value: `video-chat-app`
  - Key: `environment`, Value: `production`

**Default encryption:**
- Select "Server-side encryption with Amazon S3 managed keys (SSE-S3)"
- Leave "Bucket Key" enabled

**Advanced settings:**
- Leave Object Lock disabled

### 3.3 Create the Bucket

1. Click "Create bucket" at the bottom
2. You should see a success message
3. Your bucket is now created!

---

## Step 4: Configure CORS for the Bucket

### 4.1 Open Bucket Settings

1. Click on your bucket name in the list
2. Go to the "Permissions" tab
3. Scroll down to "Cross-origin resource sharing (CORS)"
4. Click "Edit"

### 4.2 Add CORS Configuration

Paste this JSON:

```json
[
  {
    "AllowedHeaders": [
      "*"
    ],
    "AllowedMethods": [
      "GET",
      "PUT",
      "POST",
      "DELETE"
    ],
    "AllowedOrigins": [
      "http://localhost:3000",
      "https://*.vercel.app"
    ],
    "ExposeHeaders": [
      "ETag"
    ],
    "MaxAgeSeconds": 3000
  }
]
```

**What this does:**
- Allows your Next.js app (localhost and Vercel) to upload directly to S3
- Allows GET, PUT, POST, DELETE operations
- Exposes the ETag header (needed for uploads)

### 4.3 Save CORS Configuration

1. Click "Save changes"
2. You should see "Successfully edited cross-origin resource sharing (CORS)"

---

## Step 5: Create IAM User for Programmatic Access

### 5.1 Navigate to IAM

1. In the AWS Console search bar, type "IAM"
2. Click on "IAM" (Identity and Access Management)
3. In the left sidebar, click "Users"
4. Click "Create user" button

### 5.2 Configure User Details

**Step 1: Specify user details**
- **User name:** `video-app-s3-user`
- Click "Next"

**Step 2: Set permissions**
- Select "Attach policies directly"
- In the search box, type "S3"
- ✅ Check the box for **"AmazonS3FullAccess"**
  - ⚠️ Note: For production, you should create a custom policy with limited permissions (see Section 5.4)
  - For now, this is fine for development
- Click "Next"

**Step 3: Review and create**
- Review the settings
- Click "Create user"

### 5.3 Create Access Keys

1. Click on the user name `video-app-s3-user` you just created
2. Click the "Security credentials" tab
3. Scroll down to "Access keys"
4. Click "Create access key"
5. Select use case: "Application running outside AWS"
6. Check the confirmation box
7. Click "Next"
8. Add description tag (optional): "Video chat app S3 access"
9. Click "Create access key"

### 5.4 **CRITICAL: Save Your Credentials**

You'll see:
- **Access key ID:** (starts with AKIA...)
- **Secret access key:** (long string, only shown once)

⚠️ **SAVE THESE IMMEDIATELY:**

```
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
```

**Download the CSV file** or copy both values to a secure location.

⚠️ **YOU CANNOT VIEW THE SECRET KEY AGAIN!** If you lose it, you'll need to create new keys.

Click "Done" when you've saved them.

---

## Step 6: (Optional) Create Custom IAM Policy for Better Security

Instead of `AmazonS3FullAccess`, create a policy with minimal permissions:

### 6.1 Create Custom Policy

1. In IAM, go to "Policies" in the left sidebar
2. Click "Create policy"
3. Click the "JSON" tab
4. Paste this policy (replace `YOUR-BUCKET-NAME` with your actual bucket name):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::YOUR-BUCKET-NAME",
        "arn:aws:s3:::YOUR-BUCKET-NAME/*"
      ]
    }
  ]
}
```

5. Click "Next"
6. Policy name: `VideoAppS3Policy`
7. Description: "Minimal S3 permissions for video chat app"
8. Click "Create policy"

### 6.2 Attach Policy to User

1. Go back to IAM → Users → `video-app-s3-user`
2. Click "Permissions" tab
3. Click "Add permissions" → "Attach policies directly"
4. Search for `VideoAppS3Policy`
5. Check the box and click "Add permissions"
6. Remove the `AmazonS3FullAccess` policy:
   - Click the X next to it
   - Confirm removal

---

## Step 7: Test S3 Access (Optional but Recommended)

### 7.1 Install AWS CLI (if not installed)

**macOS:**
```bash
brew install awscli
```

**Linux:**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

**Windows:**
Download from: https://aws.amazon.com/cli/

### 7.2 Configure AWS CLI

```bash
aws configure
```

Enter when prompted:
- **AWS Access Key ID:** (paste your AKIA... key)
- **AWS Secret Access Key:** (paste your secret key)
- **Default region name:** `us-east-1` (or your chosen region)
- **Default output format:** `json`

### 7.3 Test Upload

```bash
# Create a test file
echo "Hello S3!" > test.txt

# Upload to your bucket (replace with your bucket name)
aws s3 cp test.txt s3://video-chat-app-videos-prod/test/test.txt

# List files
aws s3 ls s3://video-chat-app-videos-prod/test/

# Download back
aws s3 cp s3://video-chat-app-videos-prod/test/test.txt downloaded.txt

# Check contents
cat downloaded.txt
# Should output: Hello S3!

# Clean up
rm test.txt downloaded.txt
aws s3 rm s3://video-chat-app-videos-prod/test/test.txt
```

If all commands succeed, your S3 is working! ✅

---

## Step 8: Update Your .env File

In your `frontend app/.env` file, update these values:

```bash
# AWS S3
AWS_REGION="us-east-1"  # Or your chosen region
AWS_ACCESS_KEY_ID="AKIA..."  # Your access key
AWS_SECRET_ACCESS_KEY="..."  # Your secret key
AWS_S3_BUCKET_NAME="video-chat-app-videos-prod"  # Your bucket name
```

⚠️ **NEVER commit the .env file to Git!** It's already in .gitignore.

---

# Part 2: NeonDB Setup (30 minutes)

## Step 1: Create NeonDB Account

1. Go to https://neon.tech
2. Click "Sign Up" (free tier available)
3. Sign up with GitHub, Google, or email
4. Verify your email if required

---

## Step 2: Create a New Project

1. After login, you'll see the Neon dashboard
2. Click "Create Project" or "New Project"

### 2.1 Project Configuration

- **Project name:** `video-chat-app`
- **Database name:** `video_chat_db` (or leave default `neondb`)
- **Region:** Choose closest to your users
  - Example: `US East (Ohio)` or `EU Central (Frankfurt)`
- **Postgres version:** Use default (latest, currently 16)

Click "Create Project"

---

## Step 3: Get Connection String

1. After project creation, you'll see the connection details
2. Click on "Connection string" or "Connect"
3. You'll see something like:

```
postgresql://username:password@ep-xxx-xxx.us-east-2.aws.neon.tech/neondb?sslmode=require
```

4. **Copy this entire string**
5. Store it securely - you'll need it for the .env file

**Alternative formats available:**
- **Pooled connection** (recommended for serverless): Has `-pooler` in hostname
- **Direct connection:** Regular connection

For Next.js/Vercel, use the **pooled connection**.

---

## Step 4: Update .env File

In `frontend app/.env`, update:

```bash
# Database
DATABASE_URL="postgresql://username:password@ep-xxx.us-east-2.aws.neon.tech/neondb?sslmode=require"
```

⚠️ Replace with your actual connection string from Neon.

---

## Step 5: Run Database Migration

Now that you have a database URL, initialize your database:

```bash
cd "frontend app"

# Generate Prisma Client
npx prisma generate

# Create initial migration
npx prisma migrate dev --name init

# This will:
# 1. Create the database schema
# 2. Create all tables (User, Video, Message, Enhancement, etc.)
# 3. Apply all relationships and indexes
```

You should see output like:
```
✔ Generated Prisma Client
✔ Migration applied
```

---

## Step 6: Verify Database (Optional)

Open Prisma Studio to view your database:

```bash
npx prisma studio
```

This opens http://localhost:5555 where you can:
- See all your tables
- View/edit data
- Verify the schema is correct

---

## Step 7: Test Database Connection

Create a quick test file:

```bash
# In frontend app directory
cat > test-db.js << 'EOF'
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

async function main() {
  console.log('Testing database connection...')

  // Try to count users
  const count = await prisma.user.count()
  console.log(`✅ Connected! User count: ${count}`)
}

main()
  .catch((e) => {
    console.error('❌ Database connection failed:', e)
    process.exit(1)
  })
  .finally(async () => {
    await prisma.$disconnect()
  })
EOF

# Run test
node --input-type=module test-db.js

# Clean up
rm test-db.js
```

If you see "✅ Connected!", your database is working!

---

# Part 3: OpenAI API Setup (15 minutes)

## Step 1: Create OpenAI Account

1. Go to https://platform.openai.com
2. Sign up or log in
3. Verify your email and phone number

---

## Step 2: Add Payment Method

1. Go to https://platform.openai.com/account/billing
2. Click "Add payment method"
3. Add your credit card
4. Set up billing preferences (optional):
   - Set usage limits to avoid surprises
   - Recommended: Set a monthly limit of $20-50 for development

---

## Step 3: Create API Key

1. Go to https://platform.openai.com/api-keys
2. Click "Create new secret key"
3. Name it: `video-chat-app-dev`
4. **Permissions:** Leave as default (All)
5. Click "Create secret key"

### 3.1 Save Your API Key

⚠️ **SAVE THIS IMMEDIATELY** - you won't see it again:

```
OPENAI_API_KEY=sk-proj-...
```

Copy it to a secure location.

---

## Step 4: Update .env File

In `frontend app/.env`:

```bash
# OpenAI
OPENAI_API_KEY="sk-proj-..."
```

---

## Step 5: Test OpenAI Connection (Optional)

Create a test file:

```bash
cd "frontend app"

cat > test-openai.js << 'EOF'
import OpenAI from 'openai'

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY
})

async function main() {
  console.log('Testing OpenAI connection...')

  const completion = await openai.chat.completions.create({
    model: 'gpt-4',
    messages: [{ role: 'user', content: 'Say "Hello from OpenAI!" in exactly 5 words.' }],
    max_tokens: 20
  })

  console.log('✅ Response:', completion.choices[0].message.content)
}

main()
  .catch((e) => {
    console.error('❌ OpenAI connection failed:', e.message)
    process.exit(1)
  })
EOF

# Run test
node --input-type=module test-openai.js

# Clean up
rm test-openai.js
```

If you see a response, OpenAI is working! ✅

---

# Part 4: Final .env Configuration

Your complete `frontend app/.env` file should now look like this:

```bash
# Database
DATABASE_URL="postgresql://username:password@ep-xxx.neon.tech/neondb?sslmode=require"

# NextAuth
NEXTAUTH_SECRET="development-secret-change-in-production"
NEXTAUTH_URL="http://localhost:3000"

# AWS S3
AWS_REGION="us-east-1"
AWS_ACCESS_KEY_ID="AKIA..."
AWS_SECRET_ACCESS_KEY="..."
AWS_S3_BUCKET_NAME="video-chat-app-videos-prod"

# OpenAI
OPENAI_API_KEY="sk-proj-..."

# Modal APIs (will be filled later after Modal deployment)
MODAL_DVD_API_URL=""
MODAL_ENHANCEMENT_API_URL=""
MODAL_API_KEY=""

# Video constraints
MAX_VIDEO_SIZE_MB="500"
MAX_VIDEO_DURATION_SECONDS="300"
```

---

# Part 5: Test Your Complete Setup

Run this comprehensive test:

```bash
cd "frontend app"

# Start the dev server
npm run dev
```

The server should start without errors at http://localhost:3000

**Check for:**
- ✅ No environment variable errors
- ✅ Database connection works
- ✅ Server starts successfully

If you see the homepage, everything is working! 🎉

---

# Part 6: What's Next After This Setup

Once you complete this setup, you'll be ready for:

## Next Immediate Steps:

### 1. Deploy Modal Services (4-6 hours)
This is the most complex part and requires:
- Your custom ML models (low light, derain, desnow, sharpen, dehaze)
- Microsoft DVD framework integration
- Python environment setup
- Modal account and deployment

**Refer to:** `MODAL_DEPLOYMENT.md` for detailed instructions

### 2. Build Backend Services (1-2 days)
With infrastructure ready, build:
- S3 service (`src/server/services/s3.ts`)
- DVD service client (`src/server/services/dvd.ts`)
- Modal service client (`src/server/services/modal.ts`)
- OpenAI service (`src/server/services/openai.ts`)

### 3. Build tRPC Routers (1-2 days)
Create API endpoints:
- Video router
- Chat router
- Enhancement router

### 4. Build Frontend (2-3 days)
Create UI components and pages

---

# Troubleshooting

## AWS S3 Issues

**Problem:** "Access Denied" when uploading
- **Solution:** Check IAM user has correct permissions
- Verify access keys are correct in .env
- Ensure CORS is configured

**Problem:** "Bucket name already taken"
- **Solution:** Bucket names are globally unique
- Add your name/number: `video-chat-app-videos-john-123`

## NeonDB Issues

**Problem:** "Connection timeout"
- **Solution:** Check your internet connection
- Verify the connection string is complete
- Make sure `?sslmode=require` is at the end

**Problem:** "Migration failed"
- **Solution:** Check DATABASE_URL is correct
- Ensure database exists
- Try: `npx prisma migrate reset` (⚠️ deletes all data)

## OpenAI Issues

**Problem:** "Incorrect API key"
- **Solution:** Regenerate API key
- Make sure there are no spaces in the .env value
- Check the key starts with `sk-proj-` or `sk-`

**Problem:** "Rate limit exceeded"
- **Solution:** Wait a few minutes
- Add payment method to increase limits
- Check usage at https://platform.openai.com/usage

---

# Checklist

Before proceeding to build features, verify:

- [ ] AWS S3 bucket created and CORS configured
- [ ] IAM user created with access keys saved
- [ ] Test file uploaded to S3 successfully
- [ ] NeonDB project created
- [ ] Database connection string obtained
- [ ] Prisma migration completed successfully
- [ ] All tables visible in Prisma Studio
- [ ] OpenAI API key created and saved
- [ ] All credentials added to `frontend app/.env`
- [ ] Dev server starts without errors
- [ ] No environment validation errors

---

# Security Reminders

⚠️ **CRITICAL SECURITY NOTES:**

1. **NEVER commit .env file to Git** - Already in .gitignore ✓
2. **NEVER share your AWS secret key** - Rotate if exposed
3. **NEVER share your OpenAI API key** - Regenerate if exposed
4. **NEVER share your database password** - Reset if exposed
5. **Set up billing alerts** on AWS and OpenAI to avoid surprises
6. **Use different credentials** for production vs development
7. **Rotate keys periodically** (every 90 days recommended)

---

# Cost Estimates

With this setup:

- **AWS S3:** ~$0.01-0.05/GB/month (free tier: 5GB free first 12 months)
- **NeonDB:** Free tier: 0.5GB storage, 100 hours compute/month
- **OpenAI:** Pay per token
  - GPT-4: ~$0.03/1K input tokens, ~$0.06/1K output tokens
  - Estimated: $5-20/month for development

**Total estimated monthly cost during development:** $5-25

---

# Support Resources

- **AWS Documentation:** https://docs.aws.amazon.com/s3/
- **NeonDB Documentation:** https://neon.tech/docs
- **OpenAI Documentation:** https://platform.openai.com/docs
- **Prisma Documentation:** https://www.prisma.io/docs

---

**Good luck with your setup! 🚀**

Once you complete this, you'll have all the infrastructure needed to start building the actual application features.
