# AI-CMO OS

Neural Network Marketing Automation for Indian SMBs. Create, approve, and publish AI-powered content across multiple platforms with vernacular language support.

## A - Z Overview

### A - AI Content Engine
Groq-powered neural content generation with support for 9 Indian languages (English, Hindi, Marathi, Tamil, Telugu, Bengali, Gujarati, Kannada, Malayalam).

### B - Brand Management
Create and manage multiple brands with industry-specific settings.

### C - Content Generation
AI-powered content generation with custom prompts and consistent output format.

### D - Dashboard
Central hub showing brand overview, quick stats, and recent content.

### E - Easy Setup
Create a brand in 30 seconds - just name + industry + language.

### F - Free Forever
Open source, no authentication, completely free to use.

### G - Groq Integration
Fast AI inference using Groq's free tier (14,400 requests/day).

### H - HuggingFace Integration
Text generation and image generation (Stable Diffusion XL).

### I - Indian Languages
Full vernacular support with 5 main Indian languages.

### J - Just-in-Time Content
Generate content on-demand with real-time context.

### K - Knowledge Base
Industry templates for quick content creation.

### L - Lightweight
Simple SQLite database, no complex setup.

### M - Multi-Platform Support
Instagram, Twitter/X, Facebook, LinkedIn, YouTube.

### N - No Login Required
Open access - anyone can use immediately.

### O - Open Source
MIT License - free to use and modify.

### P - Publishing Ready
Generate content → Publish to social platforms.

### Q - Quick Generation
Fast content generation with customizable prompts.

### R - Responsive UI
Modern cyberpunk-themed design with dark/light mode.

### S - Simple & Fast
Built for Indian SMBs who need results quickly.

### T - Templates
Industry-specific content templates.

### U - UI/UX
Clean, modern cyberpunk interface.

### V - Vernacular
Content in Indian languages by default.

### W - Web-Based
Access from any device with a browser.

### X - X (Twitter) Ready
Optimized content for Twitter/X.

### Y - YouTube Support
Generate video descriptions and shorts.

### Z - Zero Config
Just run and start creating content.

---

## Pages & Functionality

### 1. Home Page (`/`)
- Landing page with hero section
- Feature highlights
- Quick start buttons
- Get Started → Dashboard

### 2. Dashboard (`/dashboard`)
- Quick action cards (Generate, Brands)
- Stats overview (brands, content, published)
- Recent brands list
- Recent content list
- Welcome message for new users

### 3. Brands Page (`/brands`)
- List all brands with cards
- Add new brand button
- View brand details

### 4. Setup/Create Brand (`/setup`)
- Simple one-page form
- Brand name (required)
- Industry selection (required)
- Language selection (optional)
- Submit → Create brand

### 5. Content Generate (`/content/generate`)
- Select brand dropdown
- Content type selection
- Platform selection (IG, Twitter, YouTube, LinkedIn, FB)
- Language selection
- Custom prompt (optional)
- Generate button → AI creates content
- View generated content with hashtags

---

## AI Agents

### 1. Trend Agent (`/agents/trends`)
Discover trending topics in your industry and region.

### 2. Brand Agent (`/agents/brand/analyze`)
Analyze brand identity, tone of voice, and content pillars.

### 3. Risk Agent (`/agents/risk/check`)
Fact boundary system - check content for brand safety violations.

### 4. Engagement Agent (`/agents/engagement/optimize`)
Optimize content for better engagement on specific platforms.

### 5. Mentor Agent (`/agents/mentor/tips`, `/agents/mentor/ask`)
Get marketing guidance and tips for your industry.

---

## API Endpoints

### Brands
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/brands` | List all brands |
| POST | `/api/v1/brands` | Create new brand |
| GET | `/api/v1/brands/{id}` | Get brand details |
| PATCH | `/api/v1/brands/{id}` | Update brand |

### Content
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/content` | List content posts |
| POST | `/api/v1/content/generate` | Generate AI content |
| GET | `/api/v1/content/{id}` | Get content post |
| POST | `/api/v1/content/{id}/publish` | Publish content |

### AI Agents
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/agents/trends` | Get trending topics |
| GET | `/api/v1/agents/trends/analyze` | Analyze a trend |
| GET | `/api/v1/agents/brand/analyze` | Analyze brand |
| POST | `/api/v1/agents/risk/check` | Check content safety |
| GET | `/api/v1/agents/engagement/optimize` | Optimize engagement |
| GET | `/api/v1/agents/mentor/tips` | Get marketing tips |
| POST | `/api/v1/agents/mentor/ask` | Ask mentor a question |

### AI Services
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/ai/text` | Generate text (Groq) |
| POST | `/api/v1/ai/image` | Generate image (HuggingFace) |
| POST | `/api/v1/ai/image/enhanced` | Enhanced prompt + image |

---

## Tech Stack

### Backend
- **FastAPI** - Modern Python web framework
- **SQLAlchemy** - ORM for database
- **SQLite** - Local database
- **Groq** - AI text generation (Llama models)
- **HuggingFace** - Text & Image generation

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type safety
- **CSS Variables** - Theming (dark/light)
- **Lucide React** - Icons
- **Axios** - HTTP client

---

## Getting Started

### Prerequisites
```bash
Python 3.14+
Node.js 18+
```

### Backend Setup
```bash
cd backend
cp .env.example .env
# Add your API keys:
# - GROQ_API_KEY (get from console.groq.com)
# - HF_TOKEN (get from huggingface.co/settings/tokens)

pip install -r requirements.txt
python -m app.main
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

### Access
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Docs: http://localhost:8000/docs

---

## Environment Variables

### Backend (.env)
```
GROQ_API_KEY=your_groq_api_key
HF_TOKEN=your_huggingface_token
```

### Frontend (.env.local)
```
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
```

---

## Database Schema

### Brand
- id, name, industry, description
- primary_language, publish_mode
- approved_claims, forbidden_claims
- auto_approve_enabled
- created_at

### ContentPost
- id, brand_id, campaign_id
- content_type, platform, generated_text, generated_hashtags
- status (draft/pending_approval/approved/published)
- ai_model_used, api_cost

---

## Features

- [x] AI Content Generation (Groq Llama)
- [x] Multi-language Support (5 Indian languages)
- [x] Brand Management (simple create/list)
- [x] 5 Social Platforms (IG, Twitter, YouTube, LinkedIn, FB)
- [x] HuggingFace Image Generation (Stable Diffusion XL)
- [x] 5 AI Agents (Trend, Brand, Risk, Engagement, Mentor)
- [x] Custom Prompt Support
- [x] Consistent Output Format
- [x] Dark/Light Theme Toggle
- [x] No Authentication Required
- [x] Open Source
- [x] Free Forever

---

## Content Output Format

The AI generates content in a consistent 4-line format:

```
[HOOK - Attention grabbing line]
[OFFER - Brand + Product + Discount]
[LIFESTYLE - Benefit for customer]
[CTA - Call to action]

#Hashtag1 #Hashtag2 #Hashtag3 #Hashtag4
```

Example:
```
Nagpur, get ready for a shopping revolution!
D-Mart — Your one-stop shop for groceries and more at 20% OFF
From stocking up on essentials to celebrating life's special moments
Explore now
#DmartGrocery #NagpurShopping #Maharashtra #SaleAlert
```

---

## License

MIT License - Open source and free to use.

---

## Version

v1.1.0 - Content Generation Fixed + AI Agents Added
# CMO
