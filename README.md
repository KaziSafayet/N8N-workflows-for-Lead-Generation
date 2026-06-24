# LinkedIn Posting - B2B Lead Gen Engine (n8n Workflow)

An advanced B2B lead generation content engine built in **n8n** that automates trend research, audience pain point mapping, strategy curation, multi-format copywriting, and analytics optimization. 

This workflow implements the 12-layer audience intelligence architecture to attract high-value target client personas (Operations/Logistics Managers, CEOs, Data Analysts) looking for AI Automation, Power BI, and integration projects.

---

## 🚀 Key Features

*   **RSS Trend Discovery:** Dynamically reads feeds from top AI, automation, and industry sources.
*   **Gemini Trend Scoring:** Uses `gemini-1.5-flash` to score articles (0-100) based on popularity, growth, relevance, and competition. Filters out low-scoring topics.
*   **Persona Pain Point Mapping:** Translates trend topics into specific operational headaches for target roles (CEOs, Ops Managers, Data Analysts).
*   **Content Strategy Curation:** Automatically selects the best B2B angle (Framework, Case Study, Contrarian opinion, prediction) for engagement.
*   **Multi-Post Copywriter:** Generates three distinct post variations using `gemini-1.5-pro` (Thought Leadership, Contrarian, Story-based narrative) avoiding typical AI fluff.
*   **Predictive Engagement Scoring:** Scores drafts on curiosity, authority, emotion, shareability, and lead-gen potential. Attaches specific Lead Magnet CTAs (e.g. *Comment "AUTOMATE"*).
*   **Google Sheets Queue:** Automatically streams the highest-scoring post option to a Google Sheets queue for review.
*   **Post-to-LinkedIn Loop:** Enables simple toggle approval to publish to LinkedIn.
*   **Analytics Feedback Loop:** Triggers after 48 hours to fetch impressions, likes, comments, and shares, logging them into a learning feedback sheet for Gemini optimization.

---

## 🛠️ System Architecture

```mermaid
graph TD
    Trigger[Schedule Trigger] --> Feeds[RSS Feeds & Filtering]
    Feeds --> ScoringChain[Trend Scoring Chain]
    ScoringModel[Trend Scoring Model: gemini-1.5-flash] -.->|ai_languageModel| ScoringChain
    ScoringChain --> Parse[Parse & Filter Trend Score]
    Parse --> PainPointChain[Audience Pain Point Chain]
    PainPointModel[Audience Pain Point Model: gemini-1.5-flash] -.->|ai_languageModel| PainPointChain
    PainPointChain --> ContentStrategyChain[Content Strategy Chain]
    StrategyModel[Content Strategy Model: gemini-1.5-flash] -.->|ai_languageModel| ContentStrategyChain
    ContentStrategyChain --> PostGenChain[Multi-Post Ghostwriter Chain]
    PostGenModel[Multi-Post Model: gemini-pro] -.->|ai_languageModel| PostGenChain
    PostGenChain --> PredictorChain[Predictor & CTA Chain]
    PredictorModel[Predictor Model: gemini-1.5-flash] -.->|ai_languageModel| PredictorChain
    PredictorChain --> SheetsQueue[Google Sheets Queue]
```

---

## 📋 Setup & Deployment

### 1. Google Sheets Configuration
Create a Google Sheet and name three worksheets (tabs) as follows:

*   **`Drafts Queue`**: Add headers `trend_title`, `original_url`, `strategy`, `selected_version`, `score`, `post_content`, `visual_prompt`, `justification`, `created_at`, `status`, `share_id`
*   **`Feedback`**: Add headers `trend_title`, `post_content`, `likes`, `comments`, `shares`, `impressions`, `collected_at`
*   **`Strategy Insights`**: Add headers `trend_title`, `impressions`, `insights`, `created_at`

### 2. Configure Credentials in n8n
Import the workflow file (`linkedin_lead_gen_workflow.json`) into n8n and link your accounts:
1.  **Google Gemini:** Under `Google Gemini Chat Model` nodes, select/add your **Google Gemini (PaLM) API** credentials.
2.  **Google Sheets:** Select your Google Sheets credentials (pre-linked to document ID `1TwQ7WGxYOZotODgDntpVmnXC8Vfo2kKknC4r3Gog4A4`).
3.  **LinkedIn:** Select your LinkedIn developer credentials.

---

## 📂 File Structure

*   `linkedin_lead_gen_workflow.json` - Pushed JSON workflow config containing all nodes and expressions.
*   `sourcse` - List of RSS blog sources tracked by the workflow.
*   `lead-generation-centric-workflow .md` - Strategy brief documentation.
*   `.gitignore` - Prevents committing API tokens and session parameters.
