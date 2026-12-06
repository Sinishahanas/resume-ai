# ResumeAI – AI-Powered Resume Analyzer & Job Matcher

ResumeAI is an AI-powered web application that analyzes resumes against job descriptions, identifies skill gaps, and generates tailored resumes to improve job relevance and ATS compatibility.

## Features

- **Resume Upload:** Upload PDF resumes (up to 5 MB).
- **AI Resume Analysis:** Analyze resumes against specific job descriptions.
- **Match Score:** Get an estimated resume-to-job match score.
- **Skill Gap Analysis:** Identify matched and missing skills.
- **Strengths & Improvements:** Receive AI-generated feedback and recommendations.
- **Tailored Resume Generation:** Generate a job-specific resume based on existing qualifications and experience.
- **PDF Download:** Download the generated tailored resume. *(Add once implemented.)*

## Tech Stack

- Next.js
- React.js
- TypeScript
- Tailwind CSS
- Google Gemini API
- Node.js
- PDF Parse

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Sinishahanas/resume-ai.git
   ```

2. Navigate to the project:
   ```bash
   cd resume-ai
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Create a `.env.local` file and add your Gemini API key:
   ```env
   GEMINI_API_KEY=your_api_key
   ```

5. Run the development server:
   ```bash
   npm run dev
   ```

6. Open [http://localhost:3000](http://localhost:3000).

## Important Note

ResumeAI uses AI to improve how existing qualifications and experience are presented. It is designed not to invent skills, qualifications, employment history, or projects.


This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
