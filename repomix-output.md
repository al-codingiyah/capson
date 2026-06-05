This file is a merged representation of a subset of the codebase, containing specifically included files and files not matching ignore patterns, combined into a single document by Repomix.

# File Summary

## Purpose
This file contains a packed representation of a subset of the repository's contents that is considered the most important context.
It is designed to be easily consumable by AI systems for analysis, code review,
or other automated processes.

## File Format
The content is organized as follows:
1. This summary section
2. Repository information
3. Directory structure
4. Repository files (if enabled)
5. Multiple file entries, each consisting of:
  a. A header with the file path (## File: path/to/file)
  b. The full contents of the file in a code block

## Usage Guidelines
- This file should be treated as read-only. Any changes should be made to the
  original repository files, not this packed version.
- When processing this file, use the file path to distinguish
  between different files in the repository.
- Be aware that this file may contain sensitive information. Handle it with
  the same level of security as you would the original repository.

## Notes
- Some files may have been excluded based on .gitignore rules and Repomix's configuration
- Binary files are not included in this packed representation. Please refer to the Repository Structure section for a complete list of file paths, including binary files
- Only files matching these patterns are included: capstone_frontend
- Files matching these patterns are excluded: node_modules, .git
- Files matching patterns in .gitignore are excluded
- Files matching default ignore patterns are excluded
- Files are sorted by Git change count (files with more changes are at the bottom)

# Directory Structure
```
capstone_frontend/AGENTS.md
capstone_frontend/CLAUDE.md
capstone_frontend/eslint.config.mjs
capstone_frontend/next.config.ts
capstone_frontend/package.json
capstone_frontend/postcss.config.mjs
capstone_frontend/public/logo.svg
capstone_frontend/public/text-logo.svg
capstone_frontend/README.md
capstone_frontend/src/app/api/mock/budget/influencers/route.ts
capstone_frontend/src/app/api/mock/budget/strategies/route.ts
capstone_frontend/src/app/api/mock/budget/templates/route.ts
capstone_frontend/src/app/api/mock/campaigns/[id]/route.ts
capstone_frontend/src/app/api/mock/campaigns/messages/[creatorId]/route.ts
capstone_frontend/src/app/api/mock/campaigns/route.ts
capstone_frontend/src/app/api/mock/creators/route.ts
capstone_frontend/src/app/api/mock/creators/saved/route.ts
capstone_frontend/src/app/api/mock/dashboard/stats/route.ts
capstone_frontend/src/app/api/mock/fake-followers/route.ts
capstone_frontend/src/app/api/mock/invoices/[id]/route.ts
capstone_frontend/src/app/api/mock/messages/route.ts
capstone_frontend/src/app/api/mock/payment-methods/route.ts
capstone_frontend/src/app/api/mock/payments/route.ts
capstone_frontend/src/app/budget/page.tsx
capstone_frontend/src/app/campaigns/[id]/page.tsx
capstone_frontend/src/app/campaigns/page.tsx
capstone_frontend/src/app/dashboard/page.tsx
capstone_frontend/src/app/fake-followers/page.tsx
capstone_frontend/src/app/globals.css
capstone_frontend/src/app/layout.tsx
capstone_frontend/src/app/login/page.tsx
capstone_frontend/src/app/notifications/page.tsx
capstone_frontend/src/app/page.tsx
capstone_frontend/src/app/payment/detail/[id]/page.tsx
capstone_frontend/src/app/payment/invoice/[campaignId]/page.tsx
capstone_frontend/src/app/payment/page.tsx
capstone_frontend/src/app/payment/process/[id]/page.tsx
capstone_frontend/src/app/profile/page.tsx
capstone_frontend/src/app/saved-creators/page.tsx
capstone_frontend/src/app/search/page.tsx
capstone_frontend/src/components/budget/Step1InputData.tsx
capstone_frontend/src/components/budget/Step2Strategy.tsx
capstone_frontend/src/components/budget/Step3SmartMatching.tsx
capstone_frontend/src/components/budget/Step4Briefing.tsx
capstone_frontend/src/components/budget/StepIndicator.tsx
capstone_frontend/src/components/ChatModal.tsx
capstone_frontend/src/components/CreatorCard.tsx
capstone_frontend/src/components/EditProfileModal.tsx
capstone_frontend/src/components/fake-followers/AnalysisResultCard.tsx
capstone_frontend/src/components/fake-followers/AuthenticityScoreRing.tsx
capstone_frontend/src/components/fake-followers/FollowerBreakdownBar.tsx
capstone_frontend/src/components/fake-followers/RiskBadge.tsx
capstone_frontend/src/components/MessagesSection.tsx
capstone_frontend/src/components/payment/CampaignTabs.tsx
capstone_frontend/src/components/payment/EmptyState.tsx
capstone_frontend/src/components/payment/ErrorState.tsx
capstone_frontend/src/components/payment/InvoiceSummary.tsx
capstone_frontend/src/components/payment/LoadingSkeleton.tsx
capstone_frontend/src/components/payment/PaymentCard.tsx
capstone_frontend/src/components/payment/PaymentMethodAccordion.tsx
capstone_frontend/src/components/payment/PaymentRow.tsx
capstone_frontend/src/components/payment/ProgressBar.tsx
capstone_frontend/src/components/payment/SearchBar.tsx
capstone_frontend/src/components/payment/StatusBadge.tsx
capstone_frontend/src/components/PerformanceChart.tsx
capstone_frontend/src/components/RateCardModal.tsx
capstone_frontend/src/components/SavedCreators.tsx
capstone_frontend/src/components/Sidebar.tsx
capstone_frontend/src/components/StatCard.tsx
capstone_frontend/src/components/Topbar.tsx
capstone_frontend/src/config/api.ts
capstone_frontend/src/data/campaigns.json
capstone_frontend/src/data/dashboard.json
capstone_frontend/src/data/invoices.json
capstone_frontend/src/data/notifications.ts
capstone_frontend/src/data/paymentMethods.json
capstone_frontend/src/data/payments.json
capstone_frontend/src/data/search.json
capstone_frontend/src/hooks/useBudgetForm.ts
capstone_frontend/src/hooks/useCurrentUser.ts
capstone_frontend/src/hooks/useInvoice.ts
capstone_frontend/src/hooks/useManagedCampaigns.ts
capstone_frontend/src/hooks/useNotifications.ts
capstone_frontend/src/hooks/usePaymentMethods.ts
capstone_frontend/src/hooks/usePayments.ts
capstone_frontend/src/lib/axios.ts
capstone_frontend/src/lib/rateCardHelper.ts
capstone_frontend/src/repositories/CampaignRepository.ts
capstone_frontend/src/repositories/LocalCampaignRepository.ts
capstone_frontend/src/services/budgetService.ts
capstone_frontend/src/services/campaignService.ts
capstone_frontend/src/services/dashboardService.ts
capstone_frontend/src/services/fakeFollowersService.ts
capstone_frontend/src/services/invoiceService.ts
capstone_frontend/src/services/managedCampaignService.ts
capstone_frontend/src/services/paymentMethodService.ts
capstone_frontend/src/services/paymentService.ts
capstone_frontend/src/services/searchService.ts
capstone_frontend/src/types/campaign.ts
capstone_frontend/src/types/index.ts
capstone_frontend/src/types/managedCampaign.ts
capstone_frontend/src/types/notification.ts
capstone_frontend/tsconfig.json
```

# Files

## File: capstone_frontend/AGENTS.md
````markdown
<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->
````

## File: capstone_frontend/CLAUDE.md
````markdown
@AGENTS.md
````

## File: capstone_frontend/eslint.config.mjs
````javascript
import { defineConfig, globalIgnores } from "eslint/config";
import nextVitals from "eslint-config-next/core-web-vitals";
import nextTs from "eslint-config-next/typescript";

const eslintConfig = defineConfig([
  ...nextVitals,
  ...nextTs,
  // Override default ignores of eslint-config-next.
  globalIgnores([
    // Default ignores of eslint-config-next:
    ".next/**",
    "out/**",
    "build/**",
    "next-env.d.ts",
  ]),
]);

export default eslintConfig;
````

## File: capstone_frontend/next.config.ts
````typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  /* config options here */
};

export default nextConfig;
````

## File: capstone_frontend/package.json
````json
{
  "name": "capstone_frontend",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  },
  "dependencies": {
    "axios": "^1.16.1",
    "lucide-react": "^1.16.0",
    "next": "16.2.4",
    "react": "19.2.4",
    "react-dom": "19.2.4",
    "recharts": "^3.8.1"
  },
  "devDependencies": {
    "@tailwindcss/postcss": "^4",
    "@types/node": "^20.19.41",
    "@types/react": "^19.2.14",
    "@types/react-dom": "^19.2.3",
    "eslint": "^9",
    "eslint-config-next": "16.2.4",
    "tailwindcss": "^4",
    "typescript": "^5.9.3"
  }
}
````

## File: capstone_frontend/postcss.config.mjs
````javascript
const config = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};

export default config;
````

## File: capstone_frontend/public/logo.svg
````xml
<svg width="41" height="41" viewBox="0 0 41 41" fill="none" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<rect width="41" height="41" fill="url(#pattern0_2075_4)"/>
<defs>
<pattern id="pattern0_2075_4" patternContentUnits="objectBoundingBox" width="1" height="1">
<use xlink:href="#image0_2075_4" transform="scale(0.00283286)"/>
</pattern>
<image id="image0_2075_4" width="353" height="353" preserveAspectRatio="none" xlink:href="data:image/png;base64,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"/>
</defs>
</svg>
````

## File: capstone_frontend/public/text-logo.svg
````xml
<svg width="118" height="33" viewBox="0 0 118 33" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M7.06681e-06 -3.13476e-06H16.1955V4.72368H7.06681e-06V-3.13476e-06ZM7.06681e-06 23.6184V9.44736H11.8092V14.171H4.72369V23.6184H7.06681e-06ZM17.5293 23.6184V-3.13476e-06H22.253V23.6184H17.5293ZM23.5921 14.6772V6.74812H28.3157V14.6772C28.3157 17.5114 29.6991 18.8947 32.5333 18.8947H36.7509V6.74812H41.4746V23.6184H32.5333C26.5275 23.6184 23.5921 20.683 23.5921 14.6772ZM59.4847 17.2077H47.4393C48.1478 18.4224 49.4637 19.2321 50.9483 19.2321C51.7581 19.2321 52.5341 18.9622 53.1752 18.5236L57.1228 21.459C55.537 23.0111 53.3439 23.9558 50.9483 23.9558C46.0896 23.9558 42.1757 20.0419 42.1757 15.1833C42.1757 10.3246 46.0896 6.41071 50.9483 6.41071C55.8069 6.41071 59.7208 10.3246 59.7208 15.1833C59.7208 15.8581 59.6196 16.5666 59.4847 17.2077ZM47.4393 13.1588H54.4236C53.715 11.9442 52.4329 11.1344 50.9483 11.1344C49.4637 11.1344 48.1478 11.9442 47.4393 13.1588ZM78.9385 15.6894V23.6184H74.2148V15.6894C74.2148 12.8552 72.8314 11.4718 69.9972 11.4718H65.7797V23.6184H61.056V6.74812H69.9972C76.003 6.74812 78.9385 9.68355 78.9385 15.6894ZM85.8658 6.74812H97.0002V11.4718H85.8658C84.9548 11.4718 84.9548 12.8214 85.8658 12.8214H92.9514C100.374 12.8214 100.374 23.6184 92.9514 23.6184H81.817V18.8947H92.9514C93.8624 18.8947 93.8624 17.5451 92.9514 17.5451H85.8658C78.4429 17.5451 78.4429 6.74812 85.8658 6.74812ZM117.416 6.74812V15.1833C117.416 20.0082 113.468 23.9558 108.643 23.9558C103.818 23.9558 99.8708 20.0082 99.8708 15.1833V6.74812H104.595V15.1833C104.595 17.4101 106.417 19.2321 108.643 19.2321C110.87 19.2321 112.692 17.4101 112.692 15.1833V6.74812H117.416ZM112.692 23.9558H117.416C117.416 28.7807 113.468 32.7284 108.643 32.7284C103.818 32.7284 99.8708 28.7807 99.8708 23.9558H104.595C104.595 26.1827 106.417 28.0047 108.643 28.0047C110.87 28.0047 112.692 26.1827 112.692 23.9558Z" fill="white"/>
</svg>
````

## File: capstone_frontend/README.md
````markdown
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
````

## File: capstone_frontend/src/app/api/mock/budget/influencers/route.ts
````typescript
// FILE: src/app/api/mock/budget/influencers/route.ts

import { NextResponse } from "next/server";
import type { Influencer } from "@/types";

const influencers: Influencer[] = [
  {
    id: 1,
    name: "Arifah Machi",
    handle: "@arifahmachi",
    location: "Indonesia",
    category: "Gaming",
    tier: "Mikro",
    followers: "150K",
    followersRaw: 150000,
    engagement: "4.8%",
    avgViews: "32K",
    avatar: "https://i.pravatar.cc/80?img=47",
    akurasi: 90,
    verified: true,
  },
  {
    id: 2,
    name: "Dian Pratiwi",
    handle: "@dianpratiwi",
    location: "Jakarta",
    category: "Beauty",
    tier: "Mikro",
    followers: "120K",
    followersRaw: 120000,
    engagement: "5.2%",
    avgViews: "28K",
    avatar: "https://i.pravatar.cc/80?img=49",
    akurasi: 88,
    verified: true,
  },
  {
    id: 3,
    name: "Budi Santoso",
    handle: "@budisantoso",
    location: "Surabaya",
    category: "Tech",
    tier: "Mikro",
    followers: "200K",
    followersRaw: 200000,
    engagement: "3.9%",
    avgViews: "45K",
    avatar: "https://i.pravatar.cc/80?img=12",
    akurasi: 85,
    verified: false,
  },
  {
    id: 4,
    name: "Sari Dewi",
    handle: "@saridewi",
    location: "Bali",
    category: "Lifestyle",
    tier: "Mikro",
    followers: "180K",
    followersRaw: 180000,
    engagement: "4.1%",
    avgViews: "38K",
    avatar: "https://i.pravatar.cc/80?img=44",
    akurasi: 92,
    verified: true,
  },
  {
    id: 5,
    name: "Rizky Alam",
    handle: "@rizkyalam",
    location: "Bandung",
    category: "Food",
    tier: "Mikro",
    followers: "95K",
    followersRaw: 95000,
    engagement: "6.1%",
    avgViews: "22K",
    avatar: "https://i.pravatar.cc/80?img=15",
    akurasi: 87,
    verified: false,
  },
  {
    id: 6,
    name: "Mega Putri",
    handle: "@megaputri",
    location: "Medan",
    category: "Fashion",
    tier: "Mega",
    followers: "2.5M",
    followersRaw: 2500000,
    engagement: "2.3%",
    avgViews: "400K",
    avatar: "https://i.pravatar.cc/80?img=48",
    akurasi: 91,
    verified: true,
  },
  {
    id: 7,
    name: "Kevin Nano",
    handle: "@kevinnano",
    location: "Yogyakarta",
    category: "Travel",
    tier: "Nano",
    followers: "8K",
    followersRaw: 8000,
    engagement: "8.5%",
    avgViews: "5K",
    avatar: "https://i.pravatar.cc/80?img=13",
    akurasi: 83,
    verified: false,
  },
  {
    id: 8,
    name: "Layla Nano",
    handle: "@laylanano",
    location: "Semarang",
    category: "Health",
    tier: "Nano",
    followers: "12K",
    followersRaw: 12000,
    engagement: "7.8%",
    avgViews: "8K",
    avatar: "https://i.pravatar.cc/80?img=46",
    akurasi: 80,
    verified: false,
  },
];

export async function GET() {
  await new Promise((r) => setTimeout(r, 1000));
  return NextResponse.json(influencers);
}
````

## File: capstone_frontend/src/app/api/mock/budget/strategies/route.ts
````typescript
// FILE: src/app/api/mock/budget/strategies/route.ts

import { NextResponse } from "next/server";
import type { Strategy } from "@/types";

const strategies: Strategy[] = [
  {
    id: "micro-power",
    name: "Strategy Micro-Power",
    tagline: "Efisiensi Tinggi",
    daftarBelanja: {
      instagram: { video: 1, story: 1 },
      tiktok: { video: 1, story: 0 },
      boostCodeAds: 5000000,
      owningContent: null,
      yellowCart: false,
    },
    yangDiDapat: {
      alokasi: "50 Micro Influencers (10rb - 50rb followers).",
      feeInfluencer: 160000000,
      boostCode: 5000000,
      owningContent: null,
      yellowCart: null,
    },
    prediksiHasil: {
      reach: "3.500.000 orang",
      estSales: "4.500 Unit",
      roiProyeksi: "3.8",
    },
  },
  {
    id: "big-bang",
    name: "Strategy The Big Bang",
    tagline: "Viralitas Tinggi",
    daftarBelanja: {
      instagram: { video: 1, story: 1 },
      tiktok: { video: 1, story: 1 },
      boostCodeAds: 5000000,
      owningContent: 20000000,
      yellowCart: true,
    },
    yangDiDapat: {
      alokasi: "2 Mega + 8 Nano-Influencers",
      feeInfluencer: 180000000,
      boostCode: 5000000,
      owningContent: 20000000,
      yellowCart: 10000000,
    },
    prediksiHasil: {
      reach: "7.000.000 orang",
      estSales: "2000 - 5.500 Unit",
      roiProyeksi: "1.5 - 3.5",
    },
  },
];

export async function GET() {
  await new Promise((r) => setTimeout(r, 800));
  return NextResponse.json(strategies);
}
````

## File: capstone_frontend/src/app/api/mock/budget/templates/route.ts
````typescript
// FILE: src/app/api/mock/budget/templates/route.ts

import { NextResponse } from "next/server";
import type { BriefingTemplate } from "@/types";

const templates: BriefingTemplate[] = [
  {
    id: "tpl-001",
    namaBrand: "Brand A",
    namaTemplate: "Campaign Lebaran 2025",
    hashtags: "#LebaranBrandA #RamadhanSale",
    tagAccount: "@BrandA_Official",
    linkYellowCart: "https://shopee.co.id/brandA",
    draftSubmission: "2025-06-01",
    draftPost: "2025-06-10",
    dos: "Tampilkan produk dengan pencahayaan terang, gunakan musik trending",
    donts: "Jangan sebut kompetitor, jangan ada watermark lain",
    platform: {
      instagram: { video: 1, story: 1 },
      tiktok: { video: 1, story: 1 },
    },
  },
  {
    id: "tpl-002",
    namaBrand: "Brand B",
    namaTemplate: "Product Launch Juni",
    hashtags: "#BrandBLaunch",
    tagAccount: "@BrandB_ID",
    linkYellowCart: "",
    draftSubmission: "2025-06-05",
    draftPost: "2025-06-15",
    dos: "Review jujur, tampilkan packaging",
    donts: "Jangan edit berlebihan",
    platform: {
      tiktok: { video: 1, story: 0 },
    },
  },
  {
    id: "tpl-003",
    namaBrand: "Brand C",
    namaTemplate: "Awareness Campaign",
    hashtags: "#BrandCAwareness #GayaHidupSehat",
    tagAccount: "@BrandC",
    linkYellowCart: "",
    draftSubmission: "2025-07-01",
    draftPost: "2025-07-10",
    dos: "Fokus pada lifestyle, natural look",
    donts: "Jangan over-promote",
    platform: {
      instagram: { video: 1, story: 1 },
    },
  },
];

export async function GET() {
  await new Promise((r) => setTimeout(r, 600));
  return NextResponse.json(templates);
}

export async function POST(request: Request) {
  await new Promise((r) => setTimeout(r, 500));
  const body = await request.json();
  const newTemplate: BriefingTemplate = { ...body, id: `tpl-${Date.now()}` };
  return NextResponse.json(newTemplate, { status: 201 });
}
````

## File: capstone_frontend/src/app/api/mock/campaigns/[id]/route.ts
````typescript
import { NextRequest, NextResponse } from "next/server";
import data from "@/data/campaigns.json";

type Campaign = (typeof data.campaigns)[number];
type CampaignDetail =
  (typeof data.campaignDetails)[keyof typeof data.campaignDetails];

export async function GET(
  _req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
): Promise<NextResponse> {
  await new Promise((r) => setTimeout(r, 600));

  const { id } = await params;

  const campaign = data.campaigns.find(
    (c: Campaign) => c.id === id
  );

  if (!campaign) {
    return NextResponse.json(
      {
        message: "Campaign tidak ditemukan",
      },
      {
        status: 404,
      }
    );
  }

  // cari detail asli jika ada
  const detail =
    data.campaignDetails[
      id as keyof typeof data.campaignDetails
    ];

  // jika detail ada, pakai detail tersebut
  if (detail) {
    return NextResponse.json(detail);
  }

  // fallback sementara untuk mock
  const template =
    data.campaignDetails[
      "camp-001" as keyof typeof data.campaignDetails
    ] as CampaignDetail;

  return NextResponse.json({
    ...template,

    id: campaign.id,
    title: `${campaign.title} Campaign`,
    startDate: campaign.startDate,

    tracking: {
      ...template.tracking,
    },

    creators: template.creators.map((creator) => ({
      ...creator,
      id: creator.id + Number(campaign.id.replace("camp-", "")) * 100,
    })),
  });
}
````

## File: capstone_frontend/src/app/api/mock/campaigns/messages/[creatorId]/route.ts
````typescript
// ============================================================
// FILE: src/app/api/mock/campaigns/messages/[creatorId]/route.ts
// ============================================================
import { NextRequest, NextResponse } from "next/server";
import data from "@/data/campaigns.json";

type MessagesData = typeof data.messages;

export async function GET(
  _req: NextRequest,
  { params }: { params: Promise<{ creatorId: string }> }
): Promise<NextResponse> {
  await new Promise((r) => setTimeout(r, 400));
  const { creatorId } = await params;
  const messages = data.messages as MessagesData;
  const key = `creator-${creatorId}` as keyof MessagesData;
  const result = messages[key] ?? messages["creator-1"];
  return NextResponse.json(result);
}

export async function POST(
  req: NextRequest,
  { params }: { params: Promise<{ creatorId: string }> }
): Promise<NextResponse> {
  await new Promise((r) => setTimeout(r, 300));
  const { creatorId } = await params;
  const body = await req.json();
  const now = new Date();
  const newMessage = {
    id: Date.now(),
    role: "brand",
    text: body.text,
    time: now.toLocaleTimeString("id-ID", { hour: "2-digit", minute: "2-digit" }),
    date: now.toLocaleDateString("id-ID", { month: "long", day: "numeric" }),
    creatorId,
  };
  return NextResponse.json(newMessage, { status: 201 });
}
````

## File: capstone_frontend/src/app/api/mock/campaigns/route.ts
````typescript
// ============================================================
// FILE: src/app/api/mock/campaigns/route.ts
// ============================================================
import { NextResponse } from "next/server";
import data from "@/data/campaigns.json";

export async function GET(): Promise<NextResponse> {
  await new Promise((r) => setTimeout(r, 500));
  return NextResponse.json(data.campaigns);
}
````

## File: capstone_frontend/src/app/api/mock/creators/route.ts
````typescript
// ============================================================
// FILE: src/app/api/mock/creators/route.ts
// Mock API: GET /api/mock/creators
// Query params: ?q=&platform=&followers=&engagement=&niche=&page=&limit=
// ============================================================
import { NextRequest, NextResponse } from "next/server";
import data from "@/data/search.json";
import type { Creator } from "@/types";

export async function GET(req: NextRequest): Promise<NextResponse> {
  // Simulasikan network latency
  await new Promise((r) => setTimeout(r, 700));

  const { searchParams } = req.nextUrl;
  const q          = searchParams.get("q")?.toLowerCase() ?? "";
  const platform   = searchParams.get("platform") ?? "instagram"; // instagram | tiktok
  const followers  = searchParams.get("followers") ?? "";         // nano|micro|macro|mega
  const engagement = searchParams.get("engagement") ?? "";         // low|medium|high
  const niche      = searchParams.get("niche") ?? "";
  const page       = parseInt(searchParams.get("page") ?? "1", 10);
  const limit      = parseInt(searchParams.get("limit") ?? "6", 10);

  let results: Creator[] = data.creators;

  // --- Filter: keyword ---
  if (q) {
    results = results.filter(
      (c) =>
        c.name.toLowerCase().includes(q) ||
        c.handle.toLowerCase().includes(q) ||
        c.category.toLowerCase().includes(q) ||
        c.location.toLowerCase().includes(q)
    );
  }

  // --- Filter: platform (yt = TikTok alias, ig = Instagram) ---
  if (platform === "tiktok") {
    results = results.filter((c) => c.platformIcons.includes("tt"));
  } else {
    results = results.filter((c) => c.platformIcons.includes("ig"));
  }

  // --- Filter: niche / category ---
  if (niche) {
    results = results.filter((c) =>
      c.category.toLowerCase().includes(niche.toLowerCase())
    );
  }

  // --- Filter: followers tier ---
  const parseFollowers = (f: string): number => {
    const n = parseFloat(f.replace(/[^0-9.]/g, ""));
    if (f.includes("JT") || f.includes("M")) return n * 1_000_000;
    if (f.includes("K")) return n * 1_000;
    return n;
  };

  if (followers === "nano")  results = results.filter((c) => parseFollowers(c.followers) < 10_000);
  if (followers === "micro") results = results.filter((c) => { const n = parseFollowers(c.followers); return n >= 10_000 && n < 100_000; });
  if (followers === "macro") results = results.filter((c) => { const n = parseFollowers(c.followers); return n >= 100_000 && n < 1_000_000; });
  if (followers === "mega")  results = results.filter((c) => parseFollowers(c.followers) >= 1_000_000);

  // --- Filter: engagement rate ---
  const parseEng = (e: string): number => parseFloat(e.replace("%", ""));
  if (engagement === "low")    results = results.filter((c) => parseEng(c.engagement) < 1);
  if (engagement === "medium") results = results.filter((c) => { const n = parseEng(c.engagement); return n >= 1 && n < 3; });
  if (engagement === "high")   results = results.filter((c) => parseEng(c.engagement) >= 3);

  // --- Pagination ---
  const total = results.length;
  const start = (page - 1) * limit;
  const paged = results.slice(start, start + limit);

  return NextResponse.json({
    data: paged,
    meta: {
      total,
      page,
      limit,
      totalPages: Math.ceil(total / limit),
    },
  });
}
````

## File: capstone_frontend/src/app/api/mock/creators/saved/route.ts
````typescript
// ============================================================
// FILE: src/app/api/mock/creators/saved/route.ts
// ============================================================
import { NextResponse } from "next/server";
import data from "@/data/dashboard.json";

export async function GET(): Promise<NextResponse> {
  await new Promise((r) => setTimeout(r, 500));
  return NextResponse.json(data.savedCreators);
}
````

## File: capstone_frontend/src/app/api/mock/dashboard/stats/route.ts
````typescript
// ============================================================
// FILE: src/app/api/mock/dashboard/stats/route.ts
// ============================================================
import { NextResponse } from "next/server";
import data from "@/data/dashboard.json";

export async function GET(): Promise<NextResponse> {
  await new Promise((r) => setTimeout(r, 600));
  return NextResponse.json(data.stats);
}
````

## File: capstone_frontend/src/app/api/mock/fake-followers/route.ts
````typescript
import { NextRequest, NextResponse } from "next/server";

export interface FakeFollowersResult {
  name: string;
  handle: string;
  location: string;
  category: string;
  avatar: string;
  verified: boolean;
  platform: "instagram" | "tiktok" | "youtube";
  followers: string;
  following: string;
  posts: string;
  authenticityScore: number;
  riskLevel: "Low" | "Medium" | "High";
  fakeFollowersPct: number;
  suspiciousFollowersPct: number;
  realFollowersPct: number;
  engagementRate: string;
  avgLikes: string;
  avgComments: string;
}

const MOCK_DB: Record<string, FakeFollowersResult> = {
  default: {
    name: "Arifah Machi",
    handle: "@arifahmachi",
    location: "Indonesia",
    category: "Gaming",
    avatar: "https://i.pravatar.cc/120?img=47",
    verified: true,
    platform: "instagram",
    followers: "1.2JT",
    following: "842",
    posts: "394",
    authenticityScore: 92,
    riskLevel: "Low",
    fakeFollowersPct: 4,
    suspiciousFollowersPct: 4,
    realFollowersPct: 92,
    engagementRate: "5.8%",
    avgLikes: "62K",
    avgComments: "1.4K",
  },
  windah: {
    name: "Windah Basudara",
    handle: "@windahbasudara",
    location: "Bekasi, Indonesia",
    category: "Gaming",
    avatar: "https://i.pravatar.cc/120?img=12",
    verified: true,
    platform: "youtube",
    followers: "4JT",
    following: "210",
    posts: "1.2K",
    authenticityScore: 88,
    riskLevel: "Low",
    fakeFollowersPct: 7,
    suspiciousFollowersPct: 5,
    realFollowersPct: 88,
    engagementRate: "5.1%",
    avgLikes: "120K",
    avgComments: "8.3K",
  },
  raditya: {
    name: "Raditya Dika",
    handle: "@radityad",
    location: "Jakarta, Indonesia",
    category: "Entertainment",
    avatar: "https://i.pravatar.cc/120?img=11",
    verified: true,
    platform: "instagram",
    followers: "22.3JT",
    following: "1.1K",
    posts: "2.8K",
    authenticityScore: 61,
    riskLevel: "Medium",
    fakeFollowersPct: 24,
    suspiciousFollowersPct: 15,
    realFollowersPct: 61,
    engagementRate: "1.2%",
    avgLikes: "280K",
    avgComments: "4.5K",
  },
  suspicious: {
    name: "FakeInfluencer99",
    handle: "@fakeinfl99",
    location: "Unknown",
    category: "Lifestyle",
    avatar: "https://i.pravatar.cc/120?img=33",
    verified: false,
    platform: "tiktok",
    followers: "800K",
    following: "12.4K",
    posts: "42",
    authenticityScore: 28,
    riskLevel: "High",
    fakeFollowersPct: 55,
    suspiciousFollowersPct: 17,
    realFollowersPct: 28,
    engagementRate: "0.2%",
    avgLikes: "1.2K",
    avgComments: "48",
  },
};

function resolveProfile(url: string): FakeFollowersResult {
  const lower = url.toLowerCase();
  if (lower.includes("windah")) return MOCK_DB.windah;
  if (lower.includes("raditya")) return MOCK_DB.raditya;
  if (lower.includes("fake") || lower.includes("suspicious")) return MOCK_DB.suspicious;
  return MOCK_DB.default;
}

export async function GET(req: NextRequest) {
  const url = req.nextUrl.searchParams.get("url") ?? "";

  if (!url.trim()) {
    return NextResponse.json(
      { message: "Parameter `url` wajib diisi." },
      { status: 400 }
    );
  }

  // Simulasi network delay
  await new Promise((r) => setTimeout(r, 800 + Math.random() * 700));

  const result = resolveProfile(url);
  return NextResponse.json(result, { status: 200 });
}
````

## File: capstone_frontend/src/app/api/mock/invoices/[id]/route.ts
````typescript
import { NextRequest, NextResponse } from "next/server";
import data from "@/data/invoices.json";

function maybeError(): boolean {
  return Math.random() < 0.1;
}

export async function GET(
  _req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
): Promise<NextResponse> {
  await new Promise((r) => setTimeout(r, 500));
  if (maybeError()) {
    return NextResponse.json(
      { message: "Gagal mengambil invoice" },
      { status: 500 }
    );
  }
  const { id } = await params;
  const invoice = data.invoices.find((inv) => inv.id === id);
  if (!invoice) {
    return NextResponse.json({ message: "Invoice tidak ditemukan" }, { status: 404 });
  }
  return NextResponse.json(invoice);
}
````

## File: capstone_frontend/src/app/api/mock/messages/route.ts
````typescript
// ============================================================
// FILE: src/app/api/mock/messages/route.ts
// ============================================================
import { NextResponse } from "next/server";
import data from "@/data/dashboard.json";

export async function GET(): Promise<NextResponse> {
  await new Promise((r) => setTimeout(r, 400));
  return NextResponse.json(data.messages);
}
````

## File: capstone_frontend/src/app/api/mock/payment-methods/route.ts
````typescript
import { NextResponse } from "next/server";
import data from "@/data/paymentMethods.json";

export async function GET(): Promise<NextResponse> {
  await new Promise((r) => setTimeout(r, 300));
  return NextResponse.json(data.methods);
}
````

## File: capstone_frontend/src/app/api/mock/payments/route.ts
````typescript
import { NextResponse } from "next/server";
import data from "@/data/payments.json";

function maybeError(): boolean {
  return Math.random() < 0.1;
}

export async function GET(): Promise<NextResponse> {
  await new Promise((r) => setTimeout(r, 600));
  if (maybeError()) {
    return NextResponse.json(
      { message: "Gagal mengambil data pembayaran" },
      { status: 500 }
    );
  }
  return NextResponse.json(data.campaigns);
}
````

## File: capstone_frontend/src/app/budget/page.tsx
````typescript
"use client";
// ============================================================
// FILE: src/app/budget/page.tsx
// Budget Optimization wizard — 4 langkah.
//
// Perubahan dari versi sebelumnya:
//   - handleFinish: simpan campaign ke localStorage via
//     createCampaignFromBudgetForm, lalu redirect ke /campaigns.
//   - Tambah state: selectedInfluencers (dari Step3SmartMatching).
// ============================================================

import { useState, useEffect, useCallback } from "react";
import { useRouter } from "next/navigation";
import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import StepIndicator from "@/components/budget/StepIndicator";
import Step1InputData from "@/components/budget/Step1InputData";
import Step2Strategy from "@/components/budget/Step2Strategy";
import Step3SmartMatching from "@/components/budget/Step3SmartMatching";
import Step4Briefing from "@/components/budget/Step4Briefing";
import {
  fetchStrategies,
  fetchInfluencers,
  fetchBriefingTemplates,
  createBriefingTemplate,
} from "@/services/budgetService";
import { createCampaignFromBudgetForm } from "@/services/managedCampaignService";
import { notifyManagedCampaignsUpdated } from "@/hooks/useManagedCampaigns";
import { useBudgetForm, validateStep1 } from "@/hooks/useBudgetForm";
import type {
  Strategy,
  Influencer,
  BriefingTemplate,
  CampaignFormErrors,
} from "@/types";

export default function BudgetPage() {
  const router = useRouter();
  const { form, setForm, resetForm } = useBudgetForm();
  const [step, setStep] = useState(0);
  const [step1Errors, setStep1Errors] = useState<CampaignFormErrors>({});

  // Step 2 — Strategies
  const [strategies, setStrategies] = useState<Strategy[]>([]);
  const [strategiesLoading, setStrategiesLoading] = useState(false);
  const [strategiesError, setStrategiesError] = useState<string | null>(null);
  const [selectedStrategyId, setSelectedStrategyId] = useState<string | null>(null);

  // Step 3 — Influencers
  const [influencers, setInfluencers] = useState<Influencer[]>([]);
  const [influencersLoading, setInfluencersLoading] = useState(false);
  const [influencersError, setInfluencersError] = useState<string | null>(null);
  // Influencer yang dipilih user di Step 3
  const [selectedInfluencers, setSelectedInfluencers] = useState<Influencer[]>([]);

  // Step 4 — Templates
  const [templates, setTemplates] = useState<BriefingTemplate[]>([]);
  const [templatesLoading, setTemplatesLoading] = useState(false);
  const [templatesError, setTemplatesError] = useState<string | null>(null);

  const [generating, setGenerating] = useState(false);
  const [finishing, setFinishing] = useState(false);

  const loadStrategies = useCallback(async () => {
    setStrategiesLoading(true);
    setStrategiesError(null);
    try {
      const data = await fetchStrategies();
      setStrategies(data);
    } catch (e) {
      setStrategiesError(e instanceof Error ? e.message : "Gagal memuat strategi");
    } finally {
      setStrategiesLoading(false);
    }
  }, []);

  const loadInfluencers = useCallback(async () => {
    setInfluencersLoading(true);
    setInfluencersError(null);
    try {
      const data = await fetchInfluencers();
      setInfluencers(data);
    } catch (e) {
      setInfluencersError(e instanceof Error ? e.message : "Gagal memuat influencer");
    } finally {
      setInfluencersLoading(false);
    }
  }, []);

  const loadTemplates = useCallback(async () => {
    setTemplatesLoading(true);
    setTemplatesError(null);
    try {
      const data = await fetchBriefingTemplates();
      setTemplates(data);
    } catch (e) {
      setTemplatesError(e instanceof Error ? e.message : "Gagal memuat template");
    } finally {
      setTemplatesLoading(false);
    }
  }, []);

  useEffect(() => {
    if (step === 1 && strategies.length === 0) loadStrategies();
    if (step === 2 && influencers.length === 0) loadInfluencers();
    if (step === 3 && templates.length === 0) loadTemplates();
  }, [step, strategies.length, influencers.length, templates.length, loadStrategies, loadInfluencers, loadTemplates]);

  /**
   * Validasi Step 1 sebelum lanjut.
   */
  const handleGenerateStrategy = async () => {
    const errors = validateStep1(form);
    if (Object.keys(errors).length > 0) {
      setStep1Errors(errors);
      const firstErrorKey = Object.keys(errors)[0];
      const el = document.getElementById(`field-${firstErrorKey}`);
      if (el) el.focus();
      return;
    }
    setStep1Errors({});
    setGenerating(true);
    await new Promise((r) => setTimeout(r, 1200));
    setGenerating(false);
    setStep(1);
  };

  const handlePilihStrategy = (id: string) => {
    setSelectedStrategyId(id);
    setStep(2);
  };

  const selectedStrategy =
    strategies.find((s) => s.id === selectedStrategyId) ?? strategies[0];

  const handleSaveTemplate = async (data: Omit<BriefingTemplate, "id">) => {
    const newTpl = await createBriefingTemplate(data);
    setTemplates((prev) => [...prev, newTpl]);
  };

  /**
   * Selesai! Simpan campaign ke localStorage lalu navigasi ke /campaigns.
   * Briefing text diambil dari nama campaign (placeholder) karena Step4
   * saat ini tidak mengekspos teks briefing yang diketik user — ganti
   * ke versi yang meneruskan teks jika Step4Briefing diupgrade nanti.
   */
  const handleFinish = async () => {
    if (finishing) return;
    setFinishing(true);
    try {
      await createCampaignFromBudgetForm({
        form,
        selectedStrategy: selectedStrategy ?? null,
        selectedInfluencers,
        briefingText: `Briefing untuk kampanye "${form.namaCampaign}"`,
      });
      // Beritahu semua komponen yang listening
      notifyManagedCampaignsUpdated();
      // Reset wizard
      setStep(0);
      resetForm();
      setSelectedStrategyId(null);
      setSelectedInfluencers([]);
      // Navigasi ke halaman kampanye
      router.push("/campaigns");
    } catch (e) {
      console.error("Gagal membuat kampanye:", e);
      alert("Gagal menyimpan kampanye. Silakan coba lagi.");
    } finally {
      setFinishing(false);
    }
  };

  return (
    <div className="flex min-h-screen bg-gray-50 font-['Inter']">
      <Sidebar />

      <div className="flex-1 flex flex-col min-w-0">
        <Topbar />

        {/* Sticky Wizard */}
        <div className="sticky top-16 z-20 bg-gray-50 border-b border-gray-100 px-6 pt-4 pb-3">
          <div className="flex items-center gap-2 mb-3">
            <h1 className="text-xl font-bold text-gray-900">Budget Optimization</h1>
            {finishing && (
              <span className="text-sm text-blue-600 animate-pulse ml-2">
                Menyimpan kampanye…
              </span>
            )}
          </div>
          <StepIndicator currentStep={step} />
        </div>

        {/* Scrollable content */}
        <main className="flex-1 overflow-auto p-6 md:p-8">
          {step === 0 && (
            <Step1InputData
              form={form}
              errors={step1Errors}
              onChange={setForm}
              onNext={handleGenerateStrategy}
              loading={generating}
            />
          )}

          {step === 1 && (
            <Step2Strategy
              strategies={strategies}
              loading={strategiesLoading}
              error={strategiesError}
              form={form}
              onPilih={handlePilihStrategy}
            />
          )}

          {step === 2 && selectedStrategy && (
            <Step3SmartMatching
              strategy={selectedStrategy}
              influencers={influencers}
              loading={influencersLoading}
              error={influencersError}
              onBack={() => setStep(1)}
              onNext={(selected?: Influencer[]) => {
                // Step3SmartMatching mungkin meneruskan influencer terpilih.
                // Jika tidak, kita simpan semua influencer yang sudah di-fetch.
                if (selected && selected.length > 0) {
                  setSelectedInfluencers(selected);
                } else if (influencers.length > 0) {
                  setSelectedInfluencers(influencers.slice(0, 3));
                }
                setStep(3);
              }}
            />
          )}

          {step === 3 && (
            <Step4Briefing
              templates={templates}
              loading={templatesLoading}
              error={templatesError}
              onBack={() => setStep(2)}
              onFinish={handleFinish}
              onSaveTemplate={handleSaveTemplate}
            />
          )}
        </main>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/app/campaigns/[id]/page.tsx
````typescript
"use client";
// ============================================================
// FILE: src/app/campaigns/[id]/page.tsx
// Halaman detail campaign – Image 2,3,4,5,6,7 dari mockup
// Tab: Creators | Strategi | Content Review | Tracking
// ============================================================

import { useState, useEffect } from "react";
import { useParams, useRouter } from "next/navigation";
import {
  ArrowLeft,
  MoreHorizontal,
  Pencil,
  X,
  Send,
  Eye,
  Heart,
  MessageSquare,
} from "lucide-react";

const Instagram = (props: React.SVGProps<SVGSVGElement>) => (
  <svg
    xmlns="http://www.w3.org/2000/svg"
    width="24"
    height="24"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    strokeWidth="2"
    strokeLinecap="round"
    strokeLinejoin="round"
    {...props}
  >
    <rect width="20" height="20" x="2" y="2" rx="5" ry="5" />
    <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z" />
    <line x1="17.5" x2="17.51" y1="6.5" y2="6.5" />
  </svg>
);

import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import ChatModal from "@/components/ChatModal";
import { fetchCampaignDetail } from "@/services/campaignService";
import type {
  CampaignDetail,
  CampaignCreator,
  ContentGroup,
  ContentItem,
  ContentStatus,
  CreatorStatus,
} from "@/types/campaign";

// ── Helpers ──────────────────────────────────────────────────
type Tab = "creators" | "strategi" | "content" | "tracking";

const CREATOR_STATUS_MAP: Record<
  CreatorStatus,
  { bg: string; dot: string }
> = {
  Negosiasi: {
    bg: "bg-orange-100 text-orange-600 border-orange-200",
    dot: "bg-orange-500",
  },
  "Butuh direview": {
    bg: "bg-pink-100 text-pink-600 border-pink-200",
    dot: "bg-pink-500",
  },
  Posting: {
    bg: "bg-indigo-100 text-indigo-600 border-indigo-200",
    dot: "bg-indigo-500",
  },
  Selesai: {
    bg: "bg-green-100 text-green-600 border-green-200",
    dot: "bg-green-500",
  },
};

const CONTENT_STATUS_MAP: Record<
  ContentStatus,
  { bg: string; text: string }
> = {
  Revisi: { bg: "bg-red-500", text: "text-white" },
  "Perlu direview": { bg: "bg-blue-500", text: "text-white" },
  Disetujui: { bg: "bg-green-500", text: "text-white" },
};

function fmtRange() {
  const opts: Intl.DateTimeFormatOptions = {
    month: "long",
    day: "numeric",
    year: "numeric",
  };

  return `${new Date().toLocaleDateString(
    "en-US",
    opts
  )} - Today`;
}

// ── Skeleton ─────────────────────────────────────────────────
function Skeleton({ className }: { className?: string }) {
  return (
    <div
      className={`bg-gray-200 rounded-xl animate-pulse ${className ?? ""}`}
    />
  );
}

// ── Creators Tab ─────────────────────────────────────────────
function CreatorsTab({
  creators,
}: {
  creators: CampaignCreator[];
  campaignId: string;
}) {
  const [chatCreator, setChatCreator] = useState<CampaignCreator | null>(null);

  return (
    <>
      <div className="flex flex-col gap-3">
        {creators.map((c) => {
          const s = CREATOR_STATUS_MAP[c.status];
          return (
            <div
              key={c.id}
              className="bg-white rounded-2xl border border-gray-200 px-6 py-4 flex flex-wrap items-center gap-4"
            >
              {/* Avatar + Info */}
              <div className="flex items-center gap-3 flex-1 min-w-0">
                <img
                  src={c.avatar}
                  alt={c.name}
                  className="w-12 h-12 rounded-full object-cover shrink-0"
                />
                <div>
                  <div className="font-semibold text-gray-900 text-sm">
                    {c.name}
                  </div>
                  <div className="flex items-center gap-1 text-xs text-gray-500 mt-0.5">
                    <Instagram className="w-3 h-3" /> {c.handle}
                  </div>
                </div>
              </div>
              {/* Meta */}
              <div className="flex items-center gap-8 text-xs">
                <div>
                  <p className="font-semibold text-gray-700">Lokasi</p>
                  <p className="text-gray-500 mt-0.5">{c.location}</p>
                </div>
                <div>
                  <p className="font-semibold text-gray-700">Followers</p>
                  <p className="text-gray-500 mt-0.5">{c.followers}</p>
                </div>
                <div>
                  <p className="font-semibold text-gray-700">Status</p>
                  <span
                    className={`mt-0.5 inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full border text-xs font-medium ${s.bg}`}
                  >
                    <span
                      className={`w-1.5 h-1.5 rounded-full ${s.dot}`}
                    />
                    {c.status}
                  </span>
                </div>
              </div>
              {/* Chat button */}
              <button
                onClick={() => setChatCreator(c)}
                className="relative flex items-center gap-2 px-5 py-2 bg-blue-600 text-white text-sm font-semibold rounded-full hover:bg-blue-700 transition-colors whitespace-nowrap"
              >
                {c.hasUnread && (
                  <span className="absolute -top-1 -right-1 w-3 h-3 bg-red-500 rounded-full border-2 border-white" />
                )}
                Chat →
              </button>
            </div>
          );
        })}
      </div>

      {/* Chat Modal — reuse shared component */}
      {chatCreator && (
        <ChatModal
          creatorId={chatCreator.id}
          creatorName={chatCreator.name}
          creatorAvatar={chatCreator.avatar}
          creatorSub="Kreator | Gaming"
          onClose={() => setChatCreator(null)}
        />
      )}
    </>
  );
}

// ── Content Review Tab ───────────────────────────────────────
function ContentReviewTab({ groups }: { groups: ContentGroup[] }) {
  const [selected, setSelected] = useState<ContentItem | null>(null);
  const [showRevisi, setShowRevisi] = useState<boolean>(false);
  const [revisiText, setRevisiText] = useState<string>("");

  const fmt = (iso: string) =>
    new Date(iso).toLocaleDateString("id-ID", {
      day: "numeric",
      month: "long",
      year: "numeric",
    });

  return (
    <>
      <div className="flex flex-col gap-8">
        {groups.map((group) => (
          <div
            key={group.creator.id}
            className="bg-white rounded-2xl border border-gray-100 p-5"
          >
            {/* Creator header */}
            <div className="flex flex-wrap items-center gap-4 mb-5">
              <div className="flex items-center gap-3">
                <img
                  src={group.creator.avatar}
                  alt={group.creator.name}
                  className="w-12 h-12 rounded-full object-cover"
                />
                <div>
                  <div className="flex items-center gap-1.5">
                    <span className="font-bold text-gray-900 text-sm">
                      {group.creator.name}
                    </span>
                    {group.creator.verified && (
                      <span className="w-4 h-4 bg-blue-500 rounded-full flex items-center justify-center">
                        <svg
                          className="w-2.5 h-2.5 text-white"
                          fill="currentColor"
                          viewBox="0 0 20 20"
                        >
                          <path
                            fillRule="evenodd"
                            d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
                            clipRule="evenodd"
                          />
                        </svg>
                      </span>
                    )}
                  </div>
                  <p className="text-xs text-gray-400">
                    {group.creator.handle}
                  </p>
                  <p className="text-xs text-gray-400">
                    {group.creator.location} · {group.creator.category}
                  </p>
                </div>
              </div>
              <div className="flex items-center gap-6 ml-auto text-xs text-center">
                <div>
                  <p className="text-gray-400">Followers</p>
                  <p className="font-bold text-gray-900">
                    {group.creator.followers}
                  </p>
                </div>
                <div>
                  <p className="text-gray-400">Engagement</p>
                  <p className="font-bold text-gray-900">
                    {group.creator.engagement}
                  </p>
                </div>
                <div>
                  <p className="text-gray-400">Avg Views</p>
                  <p className="font-bold text-gray-900">
                    {group.creator.avgViews}
                  </p>
                </div>
              </div>
            </div>

            {/* Group items by date */}
            {Object.entries(
              group.items.reduce<Record<string, ContentItem[]>>(
                (acc, item) => {
                  (acc[item.date] ??= []).push(item);
                  return acc;
                },
                {}
              )
            ).map(([date, items]) => (
              <div key={date} className="mb-4">
                <p className="text-sm font-medium text-gray-600 mb-3">
                  {fmt(date)}
                </p>
                <div className="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-3">
                  {items.map((item) => {
                    const st = CONTENT_STATUS_MAP[item.status];
                    return (
                      <div
                        key={item.id}
                        onClick={() => setSelected(item)}
                        className="relative aspect-video rounded-xl overflow-hidden cursor-pointer group"
                      >
                        <img
                          src={item.thumbnailUrl}
                          alt=""
                          className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        />
                        <span
                          className={`absolute top-2 left-2 text-[10px] font-bold px-2 py-0.5 rounded-full ${st.bg} ${st.text}`}
                        >
                          {item.status}
                        </span>
                      </div>
                    );
                  })}
                </div>
              </div>
            ))}
          </div>
        ))}
      </div>

      {/* Preview Modal */}
      {selected && !showRevisi && (
        <div className="fixed inset-0 z-50 bg-black/40 flex items-center justify-center p-4">
          <div className="bg-white rounded-2xl shadow-2xl w-full max-w-2xl overflow-hidden">
            <div className="flex items-center justify-between px-5 py-4 border-b border-gray-100">
              <h3 className="font-semibold text-gray-900">Review Content</h3>
              <button
                onClick={() => setSelected(null)}
                className="p-1 hover:bg-gray-100 rounded-lg"
              >
                <X className="w-5 h-5 text-gray-500" />
              </button>
            </div>
            <div className="flex flex-col sm:flex-row gap-4 p-5">
              <div className="flex-1 aspect-video rounded-xl overflow-hidden bg-gray-100">
                <img
                  src={selected.thumbnailUrl}
                  alt=""
                  className="w-full h-full object-cover"
                />
              </div>
              <div className="flex-1 text-sm text-gray-700 whitespace-pre-line leading-relaxed">
                {selected.caption}
              </div>
            </div>
            <div className="flex justify-end gap-3 px-5 pb-5">
              <button
                onClick={() => setShowRevisi(true)}
                className="px-5 py-2 bg-yellow-400 text-white text-sm font-semibold rounded-xl hover:bg-yellow-500 transition-colors"
              >
                Ajukan Revisi
              </button>
              <button
                onClick={() => setSelected(null)}
                className="px-5 py-2 bg-blue-600 text-white text-sm font-semibold rounded-xl hover:bg-blue-700 transition-colors"
              >
                Setujui
              </button>
            </div>
          </div>
        </div>
      )}

      {/* Revisi Modal */}
      {showRevisi && (
        <div className="fixed inset-0 z-50 bg-black/40 flex items-center justify-center p-4">
          <div className="bg-white rounded-2xl shadow-2xl w-full max-w-md overflow-hidden">
            <div className="flex items-center justify-between px-5 py-4 border-b border-gray-100">
              <h3 className="font-semibold text-gray-900">Review Content</h3>
              <button
                onClick={() => {
                  setShowRevisi(false);
                  setSelected(null);
                }}
                className="p-1 hover:bg-gray-100 rounded-lg"
              >
                <X className="w-5 h-5 text-gray-500" />
              </button>
            </div>
            <div className="p-5">
              <textarea
                rows={8}
                placeholder="Masukkan detail revisi di sini"
                value={revisiText}
                onChange={(e) => setRevisiText(e.target.value)}
                className="w-full border border-gray-200 rounded-xl p-3 text-sm resize-none focus:outline-none focus:ring-2 focus:ring-blue-500"
              />
              <div className="flex justify-end mt-3">
                <button
                  onClick={() => {
                    setShowRevisi(false);
                    setSelected(null);
                    setRevisiText("");
                  }}
                  className="flex items-center gap-2 px-5 py-2 bg-blue-600 text-white text-sm font-semibold rounded-xl hover:bg-blue-700 transition-colors"
                >
                  Kirim <Send className="w-4 h-4" />
                </button>
              </div>
            </div>
          </div>
        </div>
      )}
    </>
  );
}

// ── Tracking Tab ─────────────────────────────────────────────
function TrackingTab({
  tracking,
}: {
  tracking: CampaignDetail["tracking"];
}) {
  const { stats, postedContent } = tracking;

  const StatBox = ({
    label,
    value,
    icon,
  }: {
    label: string;
    value: string | number;
    icon?: React.ReactNode;
  }) => (
    <div className="bg-blue-600 rounded-2xl p-5 text-white flex flex-col gap-1 min-w-[140px]">
      {icon && <div className="mb-1 text-white/80">{icon}</div>}
      <p className="text-white/80 text-xs font-medium">{label}</p>
      <p className="text-xl font-bold">{value}</p>
    </div>
  );

  return (
    <div className="flex flex-col gap-6">
      {/* Content stats */}
      <div>
        <p className="text-sm font-semibold text-gray-700 mb-3">Content</p>
        <div className="flex flex-wrap gap-3">
          <StatBox
            label="Creators posted"
            value={`${stats.creatorsPosted} out of ${stats.creatorsTotal}`}
          />
          <StatBox label="Content today" value={stats.contentToday} />
          <StatBox label="Total content" value={stats.totalContent} />
          <StatBox
            label="Event mode content"
            value={stats.eventModeContent}
          />
        </div>
      </div>

      {/* Awareness & Engagement */}
      <div>
        <p className="text-sm font-semibold text-gray-700 mb-3">
          Awareness & Engagement
        </p>
        <div className="flex flex-wrap gap-3">
          <StatBox
            label="Total engagement"
            value={stats.totalEngagement}
          />
          <StatBox label="Avg. ER%" value={stats.avgER} />
          <StatBox
            label="Est. Impressions"
            value={stats.estImpressions}
          />
          <StatBox label="Est. reach" value={stats.estReach} />
          <StatBox label="Total likes" value={stats.totalLikes} />
          <StatBox
            label="Total comments"
            value={stats.totalComments}
          />
          <StatBox label="Views" value={stats.views} />
        </div>
      </div>

      {/* Posted Content */}
      <div>
        <p className="text-sm font-semibold text-gray-700 mb-3">
          Content Posted
        </p>
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
          {postedContent.map((post) => (
            <div
              key={post.id}
              className="bg-white rounded-2xl border border-gray-200 overflow-hidden"
            >
              <div className="flex items-center gap-2 px-3 pt-3">
                <img
                  src={post.creatorAvatar}
                  alt=""
                  className="w-8 h-8 rounded-full object-cover"
                />
                <div>
                  <div className="flex items-center gap-1">
                    <span className="text-xs font-semibold text-gray-900">
                      {post.creatorName}
                    </span>
                    {post.verified && (
                      <span className="w-3.5 h-3.5 bg-blue-500 rounded-full flex items-center justify-center">
                        <svg
                          className="w-2 h-2 text-white"
                          fill="currentColor"
                          viewBox="0 0 20 20"
                        >
                          <path
                            fillRule="evenodd"
                            d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
                            clipRule="evenodd"
                          />
                        </svg>
                      </span>
                    )}
                  </div>
                  <p className="text-[10px] text-gray-400">
                    {post.creatorHandle}
                  </p>
                </div>
                <span className="ml-auto text-[10px] text-gray-400">
                  {post.timeAgo}
                </span>
              </div>
              <div className="relative mt-2 mx-2 mb-2 aspect-video rounded-xl overflow-hidden bg-gray-100">
                <img
                  src={post.thumbnailUrl}
                  alt=""
                  className="w-full h-full object-cover"
                />
                <div className="absolute bottom-0 left-0 right-0 px-3 py-2 bg-gradient-to-t from-black/60 to-transparent flex items-center gap-3 text-white text-[10px]">
                  <span className="flex items-center gap-1">
                    <Eye className="w-3 h-3" />
                    {post.views}
                  </span>
                  <span className="flex items-center gap-1">
                    <Heart className="w-3 h-3" />
                    {post.likes}
                  </span>
                  <span className="flex items-center gap-1">
                    <MessageSquare className="w-3 h-3" />
                    {post.comments}
                  </span>
                </div>
              </div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

// ── Main Page ─────────────────────────────────────────────────
export default function CampaignDetailPage() {
  const { id } = useParams<{ id: string }>();
  const router = useRouter();

  const [detail, setDetail] = useState<CampaignDetail | null>(null);
  const [loading, setLoading] = useState<boolean>(true);
  const [error, setError] = useState<string | null>(null);
  const [tab, setTab] = useState<Tab>("creators");
  const [platform, setPlatform] = useState<"all" | "ig" | "tt">("all");

  const load = async () => {
    if (!id) return;
    setLoading(true);
    setError(null);
    try {
      const data = await fetchCampaignDetail(id);
      setDetail(data);
    } catch (err: unknown) {
      setError(
        err instanceof Error ? err.message : "Gagal memuat detail campaign"
      );
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    load();
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [id]);

  const filteredCreators =
    detail?.creators.filter(
      (c) => platform === "all" || c.platform === platform
    ) ?? [];

  const TABS: { key: Tab; label: string }[] = [
    {
      key: "creators",
      label: `Creators (${detail?.creators.length ?? 0})`,
    },
    { key: "strategi", label: "Strategi" },
    {
      key: "content",
      label: `Content Review (${detail?.contentGroups.flatMap((g) => g.items).length ?? 0
        })`,
    },
    { key: "tracking", label: "Tracking" },
  ];

  return (
    <div className="flex min-h-screen bg-gray-50 font-['Inter']">
      <Sidebar />
      <div className="flex-1 flex flex-col min-w-0">
        <Topbar />

        <main className="flex-1 p-6 md:p-8 overflow-auto">
          {/* Page header */}
          <div className="flex flex-wrap items-center justify-between gap-3 mb-6">
            <div className="flex items-center gap-3">
              <button
                onClick={() => router.back()}
                className="p-1.5 hover:bg-gray-100 rounded-lg transition-colors"
              >
                <ArrowLeft className="w-5 h-5 text-gray-700" />
              </button>
              {loading ? (
                <Skeleton className="h-7 w-52" />
              ) : (
                <h1 className="text-xl font-bold text-gray-900">
                  {detail?.title}
                </h1>
              )}
            </div>
            {!loading && detail && (
              <span className="text-sm text-gray-500">
                {fmtRange(detail.startDate, detail.endDate)}
              </span>
            )}
          </div>

          {/* Error */}
          {error && (
            <div className="flex items-center gap-3 p-4 bg-red-50 border border-red-200 rounded-2xl text-red-600 text-sm mb-6">
              <span>⚠️ {error}</span>
              <button
                onClick={load}
                className="ml-auto px-3 py-1.5 bg-red-600 text-white rounded-lg text-xs"
              >
                Coba Lagi
              </button>
            </div>
          )}

          {/* Tab bar */}
          <div className="flex flex-wrap items-center justify-between gap-3 mb-5 border-b border-gray-200">
            <div className="flex gap-1">
              {TABS.map((t) => (
                <button
                  key={t.key}
                  onClick={() => setTab(t.key)}
                  className={`px-4 py-3 text-sm font-medium border-b-2 -mb-px transition-colors ${tab === t.key
                      ? "border-gray-900 text-gray-900"
                      : "border-transparent text-gray-400 hover:text-gray-600"
                    }`}
                >
                  {t.label}
                </button>
              ))}
            </div>
            <div className="flex items-center gap-2 pb-2">
              <button className="p-1 hover:bg-gray-100 rounded">
                <MoreHorizontal className="w-4 h-4 text-gray-500" />
              </button>

              <button className="p-1 hover:bg-gray-100 rounded">
                <Pencil className="w-4 h-4 text-gray-500" />
              </button>
            </div>
          </div>

          {/* Platform filter */}
          {(tab === "creators" || tab === "content") && (
            <div className="flex items-center gap-2 mb-5">
              {(["all", "ig", "tt"] as const).map((p) => (
                <button
                  key={p}
                  onClick={() => setPlatform(p)}
                  className={`w-9 h-9 rounded-full flex items-center justify-center text-xs font-bold transition-colors ${platform === p
                      ? "bg-gray-900 text-white"
                      : "bg-white border border-gray-200 text-gray-600 hover:bg-gray-50"
                    }`}
                >
                  {p === "all" ? "All" : p === "ig" ? "📷" : "🎵"}
                </button>
              ))}
            </div>
          )}

          {/* Tab content */}
          {loading ? (
            <div className="flex flex-col gap-3">
              {[1, 2, 3].map((i) => (
                <Skeleton key={i} className="h-24 w-full" />
              ))}
            </div>
          ) : detail ? (
            <>
              {tab === "creators" && (
                <CreatorsTab
                  creators={filteredCreators}
                  campaignId={id}
                />
              )}
              {tab === "strategi" && (
                <div className="bg-white rounded-2xl border border-gray-100 p-8 text-center text-gray-400 text-sm">
                  Strategi campaign akan ditampilkan di sini.
                </div>
              )}
              {tab === "content" && (
                <ContentReviewTab groups={detail.contentGroups} />
              )}
              {tab === "tracking" && (
                <TrackingTab tracking={detail.tracking} />
              )}
            </>
          ) : null}
        </main>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/app/campaigns/page.tsx
````typescript
"use client";
// ============================================================
// FILE: src/app/campaigns/page.tsx
// Halaman daftar campaign — merge managed campaigns (localStorage)
// + campaign mock API.
//
// Perubahan dari versi sebelumnya:
//   - Tampilkan managed campaigns dari localStorage (via useManagedCampaigns)
//     di atas campaign dari mock API.
//   - Tombol "+ New Campaign" → navigate ke /budget.
//   - Search & tab filter berlaku untuk kedua sumber data.
// ============================================================

import { useState, useEffect } from "react";
import Link from "next/link";
import { useRouter } from "next/navigation";
import { Eye, Heart, Share2, Search, Plus } from "lucide-react";
import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import { fetchCampaigns } from "@/services/campaignService";
import { useManagedCampaigns } from "@/hooks/useManagedCampaigns";
import type { Campaign, CampaignStatus } from "@/types/campaign";

// ── Status badge ────────────────────────────────────────────
const STATUS_MAP: Record<CampaignStatus, { dot: string; label: string }> = {
  Pending:  { dot: "bg-gray-400",  label: "Pending" },
  Berjalan: { dot: "bg-blue-500",  label: "Berjalan" },
  Selesai:  { dot: "bg-green-500", label: "Selesai" },
};

function StatusBadge({ status }: { status: CampaignStatus }) {
  const s = STATUS_MAP[status] ?? STATUS_MAP["Pending"];
  return (
    <span className="flex items-center gap-1.5 px-3 py-1 rounded-full border border-gray-200 text-sm text-gray-700">
      <span className={`w-2 h-2 rounded-full ${s.dot}`} />
      {s.label}
    </span>
  );
}

// ── Skeleton ────────────────────────────────────────────────
function CampaignSkeleton() {
  return (
    <div className="bg-white rounded-2xl border border-gray-200 px-6 py-5 flex items-center gap-4 animate-pulse">
      <div className="flex-1 space-y-2">
        <div className="h-4 bg-gray-200 rounded w-40" />
        <div className="h-3 bg-gray-200 rounded w-28" />
      </div>
      <div className="h-9 bg-gray-200 rounded-full w-28" />
    </div>
  );
}

// ── Unified row shape ────────────────────────────────────────
interface CampaignRow {
  id: string;
  title: string;
  status: CampaignStatus;
  startDate: string;
  creators: { id: number; avatar: string }[];
  views: number;
  likes: number;
  shares: number;
  /** true = berasal dari localStorage (managed), false = dari mock API */
  isManaged: boolean;
}

export default function CampaignsPage() {
  const router = useRouter();

  // Mock API campaigns
  const [apiCampaigns, setApiCampaigns] = useState<Campaign[]>([]);
  const [apiLoading, setApiLoading]     = useState(true);
  const [apiError, setApiError]         = useState<string | null>(null);

  // localStorage managed campaigns
  const {
    campaigns: managed,
    loading: managedLoading,
  } = useManagedCampaigns();

  const [search, setSearch] = useState("");
  const [tab, setTab]       = useState<"active" | "finished">("active");

  const loadApi = async () => {
    setApiLoading(true);
    setApiError(null);
    try {
      const data = await fetchCampaigns();
      setApiCampaigns(data);
    } catch (err: unknown) {
      setApiError(err instanceof Error ? err.message : "Gagal memuat campaign");
    } finally {
      setApiLoading(false);
    }
  };

  useEffect(() => { loadApi(); }, []);

  // Format tanggal: ISO → "Jun 12 2025"
  const fmt = (iso: string) =>
    new Date(iso).toLocaleDateString("en-US", {
      month: "short",
      day: "numeric",
      year: "numeric",
    });

  // ── Gabungkan dua sumber ke CampaignRow[] ──────────────────
  const managedRows: CampaignRow[] = managed.map((m) => ({
    id: m.id,
    title: m.campaignName,
    status: m.status,
    startDate: m.startDate,
    creators: m.influencers,
    views: m.views,
    likes: m.likes,
    shares: m.shares,
    isManaged: true,
  }));

  const apiRows: CampaignRow[] = apiCampaigns.map((c) => ({
    id: c.id,
    title: c.title,
    status: c.status,
    startDate: c.startDate,
    creators: c.creators,
    views: c.views,
    likes: c.likes,
    shares: c.shares,
    isManaged: false,
  }));

  // Managed tampil duluan (di atas)
  const allRows: CampaignRow[] = [...managedRows, ...apiRows];

  // Filter tab & search
  const filtered = allRows.filter((c) => {
    const matchTab    = tab === "active" ? c.status !== "Selesai" : c.status === "Selesai";
    const matchSearch = c.title.toLowerCase().includes(search.toLowerCase());
    return matchTab && matchSearch;
  });

  const activeCount   = allRows.filter((c) => c.status !== "Selesai").length;
  const finishedCount = allRows.filter((c) => c.status === "Selesai").length;

  const isLoading = apiLoading || managedLoading;

  return (
    <div className="flex min-h-screen bg-gray-50 font-['Inter']">
      <Sidebar />
      <div className="flex-1 flex flex-col min-w-0">
        <Topbar />

        <main className="flex-1 p-6 md:p-8 overflow-auto">
          <h1 className="text-2xl font-bold text-gray-900 mb-6">Campaign List</h1>

          {/* Tabs */}
          <div className="flex gap-6 border-b border-gray-200 mb-5">
            {(["active", "finished"] as const).map((t) => (
              <button
                key={t}
                onClick={() => setTab(t)}
                className={`pb-3 text-sm font-medium transition-colors border-b-2 -mb-px ${
                  tab === t
                    ? "border-gray-900 text-gray-900"
                    : "border-transparent text-gray-400 hover:text-gray-600"
                }`}
              >
                {t === "active" ? `Active (${activeCount})` : `Finished (${finishedCount})`}
              </button>
            ))}
          </div>

          {/* Search + New Campaign */}
          <div className="flex items-center gap-3 mb-5">
            <div className="relative max-w-xs flex-1">
              <Search className="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400" />
              <input
                type="text"
                placeholder="Search campaign by title"
                value={search}
                onChange={(e) => setSearch(e.target.value)}
                className="w-full pl-9 pr-4 py-2 border border-gray-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
              />
            </div>

            <button
              onClick={() => router.push("/budget")}
              className="flex items-center gap-1.5 px-4 py-2 bg-blue-600 text-white text-sm font-semibold rounded-full hover:bg-blue-700 transition-colors whitespace-nowrap"
            >
              <Plus className="w-4 h-4" />
              New Campaign
            </button>
          </div>

          {/* API Error */}
          {apiError && (
            <div className="flex items-center gap-3 p-4 bg-red-50 border border-red-200 rounded-2xl text-red-600 text-sm mb-4">
              <span>⚠️ {apiError}</span>
              <button
                onClick={loadApi}
                className="ml-auto px-3 py-1.5 bg-red-600 text-white rounded-lg text-xs hover:bg-red-700"
              >
                Coba Lagi
              </button>
            </div>
          )}

          {/* List */}
          <div className="flex flex-col gap-3">
            {isLoading
              ? [1, 2, 3, 4].map((i) => <CampaignSkeleton key={i} />)
              : filtered.length === 0
              ? (
                <div className="text-center py-20 text-gray-400 text-sm">
                  Tidak ada campaign ditemukan.{" "}
                  <button
                    onClick={() => router.push("/budget")}
                    className="text-blue-600 hover:underline"
                  >
                    Buat campaign baru?
                  </button>
                </div>
              )
              : filtered.map((c) => (
                <div
                  key={c.id}
                  className="bg-white rounded-2xl border border-gray-200 px-6 py-5 flex flex-wrap items-center gap-4"
                >
                  {/* Title + status + date */}
                  <div className="flex flex-col gap-2 flex-1 min-w-0">
                    <div className="flex items-center gap-3 flex-wrap">
                      <span className="font-bold text-gray-900">{c.title}</span>
                      <StatusBadge status={c.status} />
                      {c.isManaged && (
                        <span className="px-2 py-0.5 text-[10px] font-semibold bg-blue-50 text-blue-600 rounded-full border border-blue-100">
                          Managed
                        </span>
                      )}
                    </div>
                    <div className="flex items-center gap-3 flex-wrap">
                      <span className="text-xs text-gray-500">
                        Started {fmt(c.startDate)}
                      </span>
                      {/* Avatar stack */}
                      <div className="flex -space-x-2">
                        {c.creators.slice(0, 3).map((cr) => (
                          <img
                            key={cr.id}
                            src={cr.avatar}
                            alt=""
                            className="w-7 h-7 rounded-full border-2 border-white object-cover"
                          />
                        ))}
                        {c.creators.length > 3 && (
                          <span className="w-7 h-7 rounded-full border-2 border-white bg-gray-200 flex items-center justify-center text-[10px] font-bold text-gray-600">
                            +{c.creators.length - 3}
                          </span>
                        )}
                      </div>
                      {/* Stats */}
                      <div className="flex items-center gap-4 text-xs text-gray-600 ml-2">
                        <span className="flex items-center gap-1">
                          <Eye className="w-3.5 h-3.5" /> {c.views.toLocaleString()}
                        </span>
                        <span className="flex items-center gap-1">
                          <Heart className="w-3.5 h-3.5" /> {c.likes.toLocaleString()}
                        </span>
                        <span className="flex items-center gap-1">
                          <Share2 className="w-3.5 h-3.5" /> {c.shares.toLocaleString()}
                        </span>
                      </div>
                    </div>
                  </div>

                  {/* CTA — managed campaigns link ke detail page jika ada, atau back ke list */}
                  <Link
                    href={`/campaigns/${c.id}`}
                    className="px-5 py-2 bg-blue-600 text-white text-sm font-semibold rounded-full hover:bg-blue-700 transition-colors whitespace-nowrap"
                  >
                    Lihat detail →
                  </Link>
                </div>
              ))}
          </div>
        </main>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/app/dashboard/page.tsx
````typescript
"use client";
// ============================================================
// FILE: src/app/dashboard/page.tsx
// ============================================================

import { useState, useEffect } from "react";
import { useRouter } from "next/navigation";
import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import StatCard from "@/components/StatCard";
import PerformanceChart from "@/components/PerformanceChart";
import SavedCreators from "@/components/SavedCreators";
import MessagesSection from "@/components/MessagesSection";
import {
  fetchDashboardStats,
  fetchSavedCreators,
  fetchMessages,
} from "@/services/dashboardService";
import type { DashboardStats, Creator, Message } from "@/types";

// Impor ikon dari lucide-react
import {
  Megaphone,
  Users,
  BarChart3,
  CircleDollarSign,
  TrendingUp,
  AlertTriangle,
} from "lucide-react";

interface StatMeta {
  key: keyof DashboardStats;
  label: string;
  icon: "Megaphone" | "Users" | "BarChart3" | "CircleDollarSign" | "TrendingUp";
}

const STAT_META: StatMeta[] = [
  { key: "totalCampaigns", label: "Total Campaigns",  icon: "Megaphone"         },
  { key: "totalReach",     label: "Total Reach",      icon: "Users"             },
  { key: "engagementRate", label: "Engagement Rate",  icon: "BarChart3"         },
  { key: "budgetUsed",     label: "Budget Used",      icon: "CircleDollarSign"  },
  { key: "roi",            label: "ROI",              icon: "TrendingUp"        },
];

const IconMapper = {
  Megaphone:        <Megaphone        className="w-5 h-5 stroke-[1.5]" />,
  Users:            <Users            className="w-5 h-5 stroke-[1.5]" />,
  BarChart3:        <BarChart3        className="w-5 h-5 stroke-[1.5]" />,
  CircleDollarSign: <CircleDollarSign className="w-5 h-5 stroke-[1.5]" />,
  TrendingUp:       <TrendingUp       className="w-5 h-5 stroke-[1.5]" />,
};

function StatsSkeleton() {
  return (
    <>
      {STAT_META.map((_, i) => (
        <div
          key={i}
          className="flex-1 min-w-[140px] h-24 bg-blue-100 rounded-2xl animate-pulse"
        />
      ))}
    </>
  );
}

export default function DashboardPage() {
  const router = useRouter();

  const [stats,    setStats]    = useState<DashboardStats | null>(null);
  const [creators, setCreators] = useState<Creator[]>([]);
  const [messages, setMessages] = useState<Message[]>([]);

  const [statsLoading,    setStatsLoading]    = useState<boolean>(true);
  const [creatorsLoading, setCreatorsLoading] = useState<boolean>(true);
  const [messagesLoading, setMessagesLoading] = useState<boolean>(true);

  const [statsError,    setStatsError]    = useState<string | null>(null);
  const [creatorsError, setCreatorsError] = useState<string | null>(null);
  const [messagesError, setMessagesError] = useState<string | null>(null);

  const loadStats = async (): Promise<void> => {
    setStatsLoading(true);
    setStatsError(null);
    try {
      const data = await fetchDashboardStats();
      setStats(data);
    } catch (err: unknown) {
      setStatsError(
        err instanceof Error ? err.message : "Gagal memuat statistik"
      );
    } finally {
      setStatsLoading(false);
    }
  };

  const loadCreators = async (): Promise<void> => {
    setCreatorsLoading(true);
    setCreatorsError(null);
    try {
      const data = await fetchSavedCreators();
      setCreators(data);
    } catch (err: unknown) {
      setCreatorsError(
        err instanceof Error ? err.message : "Gagal memuat kreator"
      );
    } finally {
      setCreatorsLoading(false);
    }
  };

  const loadMessages = async (): Promise<void> => {
    setMessagesLoading(true);
    setMessagesError(null);
    try {
      const data = await fetchMessages();
      setMessages(data);
    } catch (err: unknown) {
      setMessagesError(
        err instanceof Error ? err.message : "Gagal memuat pesan"
      );
    } finally {
      setMessagesLoading(false);
    }
  };

  useEffect(() => {
    loadStats();
    loadCreators();
    loadMessages();
  }, []);

  return (
    <div className="flex min-h-screen bg-gray-50 font-['Inter']">
      <Sidebar />

      <div className="flex-1 flex flex-col min-w-0">
        <Topbar />

        <main className="flex-1 p-6 md:p-8 space-y-6 overflow-auto">
          {/* Welcome */}
          <div>
            <h1 className="text-2xl font-bold text-gray-900">
              Welcome back, Nike Indonesia
            </h1>
            <p className="text-gray-500 mt-1 text-sm">
              Track your campaigns, discover creators, and grow ROI today.
            </p>
            <div className="flex gap-3 mt-4">
              {/* ✅ FIX: tambahkan onClick dengan router.push ke route sidebar /search */}
              <button
                onClick={() => router.push("/search")}
                className="px-5 py-2 rounded-lg border border-blue-600 text-blue-600 text-sm font-medium hover:bg-blue-50 transition-colors"
              >
                Find Influencer
              </button>
              {/* ✅ FIX: tambahkan onClick dengan router.push ke route sidebar /budget */}
              <button
                onClick={() => router.push("/budget")}
                className="px-5 py-2 rounded-lg bg-blue-600 text-white text-sm font-medium hover:bg-blue-700 transition-colors"
              >
                New Campaign
              </button>
            </div>
          </div>

          {/* Stats */}
          <div className="flex flex-wrap gap-3">
            {statsLoading ? (
              <StatsSkeleton />
            ) : statsError ? (
              <div className="w-full p-4 bg-red-50 border border-red-200 rounded-2xl text-red-600 text-sm flex items-center gap-3">
                <AlertTriangle className="w-5 h-5 text-red-500 shrink-0" />
                <span>{statsError}</span>
                <button
                  onClick={loadStats}
                  className="ml-auto px-3 py-1.5 bg-red-600 text-white rounded-lg text-xs hover:bg-red-700 transition-colors"
                >
                  Coba Lagi
                </button>
              </div>
            ) : stats ? (
              STAT_META.map(({ key, label, icon }) => (
                <StatCard
                  key={key}
                  icon={IconMapper[icon]}
                  label={label}
                  value={stats[key]}
                />
              ))
            ) : null}
          </div>

          <h2 className="text-base font-bold text-gray-900">
            Your Performance Analytics
          </h2>

          {/* Chart + Saved Creators */}
          <div className="flex flex-col lg:flex-row gap-5">
            <PerformanceChart />
            <SavedCreators
              creators={creators}
              loading={creatorsLoading}
              error={creatorsError}
            />
          </div>

          {/* Messages */}
          <MessagesSection
            messages={messages}
            loading={messagesLoading}
            error={messagesError}
          />
        </main>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/app/fake-followers/page.tsx
````typescript
"use client";
import { useState } from "react";
import { Link2, Loader2, AlertCircle, RefreshCw } from "lucide-react";
import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import AnalysisResultCard from "@/components/fake-followers/AnalysisResultCard";
import { analyzeAccount } from "@/services/fakeFollowersService";
import type { FakeFollowersResult } from "@/types";

const COIN_COST = 15;

function ResultSkeleton() {
  return (
    <div className="w-full bg-white rounded-2xl border border-gray-200 shadow-sm overflow-hidden animate-pulse">
      <div className="flex flex-col md:flex-row gap-6 p-6 pb-5 border-b border-gray-100">
        <div className="flex items-center gap-4 flex-1">
          <div className="w-[72px] h-[72px] rounded-full bg-gray-200 shrink-0" />
          <div className="flex flex-col gap-2 flex-1">
            <div className="h-5 bg-gray-200 rounded-full w-40" />
            <div className="h-3 bg-gray-200 rounded-full w-24" />
            <div className="h-3 bg-gray-200 rounded-full w-32" />
          </div>
        </div>
        <div className="flex items-center gap-8">
          {[1,2,3].map((i) => (
            <div key={i} className="flex flex-col items-center gap-1">
              <div className="h-5 bg-gray-200 rounded-full w-14" />
              <div className="h-3 bg-gray-200 rounded-full w-16" />
            </div>
          ))}
        </div>
      </div>
      <div className="flex flex-col md:flex-row gap-6 p-6 border-b border-gray-100">
        <div className="w-36 h-36 rounded-full bg-gray-200 mx-auto md:mx-0" />
        <div className="flex-1 flex flex-col gap-4 justify-center">
          <div className="h-4 bg-gray-200 rounded-full w-32" />
          <div className="h-4 bg-gray-200 rounded-full w-full" />
          <div className="h-3 bg-gray-200 rounded-full w-3/4" />
        </div>
      </div>
      <div className="grid grid-cols-3 divide-x divide-gray-100">
        {[1,2,3].map((i) => (
          <div key={i} className="flex flex-col items-center py-4 gap-1">
            <div className="h-5 bg-gray-200 rounded-full w-16" />
            <div className="h-3 bg-gray-200 rounded-full w-24" />
          </div>
        ))}
      </div>
    </div>
  );
}

export default function FakeFollowersPage() {
  const [url, setUrl] = useState("");
  const [loading, setLoading] = useState(false);
  const [result, setResult] = useState<FakeFollowersResult | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [inputError, setInputError] = useState<string | null>(null);

  const handleAnalyze = async () => {
    if (!url.trim()) {
      setInputError("Masukkan link profil terlebih dahulu.");
      return;
    }
    const isValidUrl =
      url.includes("instagram.com") || url.includes("tiktok.com") ||
      url.includes("youtube.com") || url.includes("youtu.be") ||
      url.startsWith("http");
    if (!isValidUrl) {
      setInputError("Link tidak valid. Masukkan URL Instagram, TikTok, atau YouTube.");
      return;
    }
    setInputError(null);
    setError(null);
    setResult(null);
    setLoading(true);
    try {
      const data = await analyzeAccount(url.trim());
      setResult(data);
    } catch (err: unknown) {
      setError(err instanceof Error ? err.message : "Analisis gagal, coba lagi.");
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="flex min-h-screen bg-gray-50 font-['Inter']">
      <Sidebar />
      <div className="flex-1 flex flex-col min-w-0">
        <Topbar />
        <main className="flex-1 px-4 py-8 md:px-10 md:py-10 overflow-auto">
          <div className="text-center mb-8">
            <h1 className="text-2xl md:text-3xl font-bold text-gray-900">Fake Followers Detection</h1>
            <p className="text-gray-500 text-sm mt-1.5">
              Periksa keaslian audiens influencer sebelum melakukan kolaborasi.
            </p>
          </div>

          <div className="bg-white rounded-2xl border border-gray-200 shadow-sm p-5 mb-6">
            <div className="flex flex-col sm:flex-row gap-3">
              <div className="flex-1 relative">
                <div className="absolute inset-y-0 left-3 flex items-center pointer-events-none">
                  <Link2 className="w-4 h-4 text-gray-400" />
                </div>
                <input
                  type="url" value={url}
                  onChange={(e) => { setUrl(e.target.value); setInputError(null); }}
                  onKeyDown={(e) => e.key === "Enter" && handleAnalyze()}
                  placeholder="Paste Instagram / TikTok / YouTube profile link"
                  className={`w-full pl-9 pr-4 py-2.5 rounded-xl text-sm border outline-none transition-colors
                    ${inputError ? "border-red-400 bg-red-50" : "border-gray-200 bg-gray-50 focus:border-blue-400 focus:bg-white"}`}
                  disabled={loading}
                />
              </div>
              <button onClick={handleAnalyze} disabled={loading}
                className="flex items-center justify-center gap-2 px-5 py-2.5 bg-blue-600 hover:bg-blue-700 disabled:bg-blue-400 text-white font-semibold text-sm rounded-xl transition-colors shrink-0 cursor-pointer disabled:cursor-not-allowed">
                {loading ? (
                  <><Loader2 className="w-4 h-4 animate-spin" /> Menganalisis...</>
                ) : (
                  <>Analyze Account
                    <span className="flex items-center gap-1 bg-blue-500 rounded-full px-2 py-0.5 text-xs">
                      <span className="w-3.5 h-3.5 rounded-full bg-white/20 flex items-center justify-center text-[9px] font-bold">$</span>
                      {COIN_COST}
                    </span>
                  </>
                )}
              </button>
            </div>
            {inputError && (
              <p className="flex items-center gap-1.5 mt-2.5 text-xs text-red-600">
                <AlertCircle className="w-3.5 h-3.5 shrink-0" />{inputError}
              </p>
            )}
          </div>

          <div className="max-w-3xl mx-auto w-full">
            {loading && <ResultSkeleton />}
            {!loading && error && (
              <div className="flex flex-col items-center gap-4 py-16 text-center">
                <AlertCircle className="w-12 h-12 text-red-400" />
                <p className="text-sm text-gray-500">{error}</p>
                <button onClick={handleAnalyze}
                  className="flex items-center gap-2 px-5 py-2 bg-blue-600 text-white rounded-xl text-sm font-medium hover:bg-blue-700">
                  <RefreshCw className="w-4 h-4" /> Coba Lagi
                </button>
              </div>
            )}
            {!loading && result && (
              <div className="flex flex-col gap-4">
                <AnalysisResultCard data={result} />
                <div className="flex justify-center">
                  <button onClick={() => { setResult(null); setUrl(""); }}
                    className="text-sm text-gray-500 hover:text-blue-600 underline underline-offset-2">
                    Analisis akun lain
                  </button>
                </div>
              </div>
            )}
          </div>
        </main>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/app/globals.css
````css
/* FILE: src/app/globals.css */
@import "tailwindcss";

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background-color: #f9fafb;
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
::-webkit-scrollbar-track {
  background: transparent;
}
::-webkit-scrollbar-thumb {
  background: #d1d5db;
  border-radius: 99px;
}
````

## File: capstone_frontend/src/app/layout.tsx
````typescript
// ============================================================
// FILE: src/app/layout.tsx
// ============================================================

import type { Metadata } from "next";
import { Inter } from "next/font/google";
import "@/app/globals.css";


const inter = Inter({ subsets: ["latin"] });

export const metadata: Metadata = {
  title: "Fluensy — Influencer Marketing Platform",
  description: "Track campaigns, discover creators, and grow ROI.",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="id">
      <body className={inter.className}>{children}</body>
    </html>
  );
}
````

## File: capstone_frontend/src/app/login/page.tsx
````typescript
"use client";
// ============================================================
// FILE: src/app/login/page.tsx
// Halaman login — styling konsisten dengan dashboard Fluensy
// ============================================================

import { useState } from "react";
import { useRouter } from "next/navigation";
import { Eye, EyeOff, Lock, Mail } from "lucide-react";

export default function LoginPage() {
  const router = useRouter();
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [showPass, setShowPass] = useState(false);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleLogin = async (e: React.FormEvent) => {
    e.preventDefault();
    setError(null);

    if (!email.trim() || !password.trim()) {
      setError("Email dan password wajib diisi.");
      return;
    }

    setLoading(true);
    // Simulasi login — ganti dengan API call nyata
    await new Promise((r) => setTimeout(r, 800));

    // Mock: kredensial apapun diterima
    // Dalam production: verifikasi dengan backend, simpan token
    // localStorage.setItem("fluensy_token", token);

    setLoading(false);
    router.push("/dashboard");
  };

  return (
    <div className="min-h-screen bg-[#dde8f0] font-['Inter'] flex items-center justify-center p-4">
      <div className="w-full max-w-md">
        {/* Logo */}
        <div className="flex items-center justify-center gap-3 mb-8">
          <div className="w-10 h-10 flex items-center justify-center bg-sky-950 rounded-xl">
            <img
              src="/logo.svg"
              alt="Fluensy"
              className="w-8 h-8 object-contain"
              onError={(e) => {
                (e.currentTarget as HTMLImageElement).style.display = "none";
              }}
            />
          </div>
          <span className="text-sky-950 text-2xl font-bold tracking-tight">
            Fluensy
          </span>
        </div>

        {/* Card */}
        <div className="bg-white rounded-3xl shadow-sm border border-gray-100 p-8">
          <div className="mb-6">
            <h1 className="text-2xl font-bold text-gray-900">Masuk ke Akun</h1>
            <p className="text-sm text-gray-500 mt-1">
              Kelola campaign influencer Anda dengan mudah
            </p>
          </div>

          <form onSubmit={handleLogin} className="flex flex-col gap-4">
            {/* Email */}
            <div className="flex flex-col gap-1.5">
              <label className="text-sm font-semibold text-gray-700">
                Email
              </label>
              <div className="relative">
                <Mail className="absolute left-3.5 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400" />
                <input
                  type="email"
                  value={email}
                  onChange={(e) => setEmail(e.target.value)}
                  placeholder="nama@perusahaan.com"
                  className="w-full pl-10 pr-4 py-3 border border-gray-200 rounded-xl text-sm outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-100 transition-all"
                  disabled={loading}
                />
              </div>
            </div>

            {/* Password */}
            <div className="flex flex-col gap-1.5">
              <label className="text-sm font-semibold text-gray-700">
                Password
              </label>
              <div className="relative">
                <Lock className="absolute left-3.5 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400" />
                <input
                  type={showPass ? "text" : "password"}
                  value={password}
                  onChange={(e) => setPassword(e.target.value)}
                  placeholder="Masukkan password"
                  className="w-full pl-10 pr-11 py-3 border border-gray-200 rounded-xl text-sm outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-100 transition-all"
                  disabled={loading}
                />
                <button
                  type="button"
                  onClick={() => setShowPass(!showPass)}
                  className="absolute right-3.5 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600"
                  tabIndex={-1}
                >
                  {showPass ? (
                    <EyeOff className="w-4 h-4" />
                  ) : (
                    <Eye className="w-4 h-4" />
                  )}
                </button>
              </div>
            </div>

            {/* Error */}
            {error && (
              <p className="text-sm text-red-500 bg-red-50 px-4 py-2.5 rounded-xl">
                {error}
              </p>
            )}

            {/* Submit */}
            <button
              type="submit"
              disabled={loading}
              className="w-full py-3 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700 disabled:opacity-60 transition-colors mt-1"
            >
              {loading ? "Masuk..." : "Masuk"}
            </button>
          </form>

          <p className="text-center text-xs text-gray-400 mt-6">
            Belum punya akun?{" "}
            <span className="text-blue-600 font-medium cursor-pointer hover:underline">
              Hubungi tim Fluensy
            </span>
          </p>
        </div>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/app/notifications/page.tsx
````typescript
"use client";
// ============================================================
// FILE: src/app/notifications/page.tsx
// PERUBAHAN:
//   1. Hapus max-w-2xl — konten sekarang full width
//   2. Gunakan max-w-none / w-full agar memanfaatkan seluruh area
//   3. Card notifikasi tidak lagi terpotong di 672px
// ============================================================

import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import { useNotifications } from "@/hooks/useNotifications";
import { useRouter } from "next/navigation";
import type { Notification, NotificationType } from "@/types/notification";
import {
  Bell,
  CheckCheck,
  Megaphone,
  MessageSquare,
  CreditCard,
  FileEdit,
  Trophy,
  Rocket,
  HandCoins,
} from "lucide-react";

// ── Config per tipe notifikasi ─────────────────────────────────
const TYPE_CONFIG: Record<
  NotificationType,
  { icon: React.ElementType; bg: string; color: string; label: string }
> = {
  campaign_created:    { icon: Megaphone,     bg: "bg-blue-50",    color: "text-blue-600",    label: "Campaign" },
  creator_reply:       { icon: MessageSquare, bg: "bg-green-50",   color: "text-green-600",   label: "Pesan" },
  payment_success:     { icon: CreditCard,    bg: "bg-emerald-50", color: "text-emerald-600", label: "Pembayaran" },
  content_revision:    { icon: FileEdit,      bg: "bg-orange-50",  color: "text-orange-600",  label: "Konten" },
  campaign_completed:  { icon: Trophy,        bg: "bg-purple-50",  color: "text-purple-600",  label: "Campaign" },
  campaign_started:    { icon: Rocket,        bg: "bg-sky-50",     color: "text-sky-600",     label: "Campaign" },
  creator_negotiation: { icon: HandCoins,     bg: "bg-amber-50",   color: "text-amber-600",   label: "Negosiasi" },
};

function formatTimestamp(iso: string): string {
  const diff = Date.now() - new Date(iso).getTime();
  const mins  = Math.floor(diff / 60_000);
  const hours = Math.floor(diff / 3_600_000);
  const days  = Math.floor(diff / 86_400_000);
  if (mins < 1)   return "Baru saja";
  if (mins < 60)  return `${mins} menit lalu`;
  if (hours < 24) return `${hours} jam lalu`;
  if (days < 7)   return `${days} hari lalu`;
  return new Date(iso).toLocaleDateString("id-ID", {
    day: "numeric", month: "short", year: "numeric",
  });
}

// ── Notification Row ──────────────────────────────────────────
function NotifRow({
  notif,
  onRead,
  onClick,
}: {
  notif: Notification;
  onRead: (id: string) => void;
  onClick: (n: Notification) => void;
}) {
  const cfg = TYPE_CONFIG[notif.type];
  const Icon = cfg.icon;

  return (
    <div
      className={`relative flex items-start gap-4 px-5 py-4 rounded-2xl border transition-all cursor-pointer group ${
        notif.read
          ? "bg-white border-gray-100 hover:border-gray-200 hover:shadow-sm"
          : "bg-blue-50/60 border-blue-100 hover:border-blue-200 hover:shadow-sm"
      }`}
      onClick={() => onClick(notif)}
    >
      {/* Unread dot */}
      {!notif.read && (
        <span className="absolute top-4 right-4 w-2 h-2 bg-blue-500 rounded-full" />
      )}

      {/* Icon / Avatar */}
      {notif.avatarUrl ? (
        <img
          src={notif.avatarUrl}
          alt=""
          className="w-11 h-11 rounded-full object-cover shrink-0 mt-0.5"
        />
      ) : (
        <div
          className={`w-11 h-11 rounded-xl ${cfg.bg} flex items-center justify-center shrink-0 mt-0.5`}
        >
          <Icon className={`w-5 h-5 ${cfg.color}`} />
        </div>
      )}

      {/* Text content */}
      <div className="flex-1 min-w-0 pr-4">
        <div className="flex items-center gap-2 flex-wrap">
          <p className={`text-sm font-semibold ${notif.read ? "text-gray-700" : "text-gray-900"}`}>
            {notif.title}
          </p>
          <span className={`text-[10px] px-2 py-0.5 rounded-full font-medium ${cfg.bg} ${cfg.color}`}>
            {cfg.label}
          </span>
        </div>
        <p className="text-xs text-gray-500 mt-1 leading-relaxed line-clamp-2">
          {notif.message}
        </p>
        <p className="text-[11px] text-gray-400 mt-1.5 font-medium">
          {formatTimestamp(notif.timestamp)}
        </p>
      </div>

      {/* Mark as Read (hover) */}
      {!notif.read && (
        <button
          onClick={(e) => { e.stopPropagation(); onRead(notif.id); }}
          className="hidden group-hover:flex items-center gap-1 px-2.5 py-1 bg-blue-600 text-white text-[10px] font-semibold rounded-lg whitespace-nowrap shrink-0 mt-0.5"
        >
          Tandai dibaca
        </button>
      )}
    </div>
  );
}

// ── Page ──────────────────────────────────────────────────────
export default function NotificationsPage() {
  const { notifications, unreadCount, markAsRead, markAllAsRead } = useNotifications();
  const router = useRouter();

  const handleClick = (notif: Notification) => {
    if (!notif.read) markAsRead(notif.id);
    if (notif.href) router.push(notif.href);
  };

  const readList   = notifications.filter((n) => n.read);
  const unreadList = notifications.filter((n) => !n.read);

  return (
    <div className="flex min-h-screen bg-[#dde8f0] font-['Inter']">
      <Sidebar />

      {/* flex-1 w-full min-w-0 — mengisi sisa lebar setelah sidebar */}
      <div className="flex-1 flex flex-col min-w-0 w-full">
        <Topbar />

        <main className="flex-1 p-6 md:p-8 overflow-auto">
          {/* Header */}
          <div className="flex items-center justify-between mb-6 flex-wrap gap-3">
            <div className="flex items-center gap-3">
              <h1 className="text-2xl font-bold text-gray-900">Notifikasi</h1>
              {unreadCount > 0 && (
                <span className="inline-flex items-center justify-center w-6 h-6 bg-blue-600 text-white text-xs font-bold rounded-full">
                  {unreadCount > 9 ? "9+" : unreadCount}
                </span>
              )}
            </div>
            {unreadCount > 0 && (
              <button
                onClick={markAllAsRead}
                className="flex items-center gap-2 px-4 py-2 bg-white border border-gray-200 text-sm font-medium text-gray-600 rounded-xl hover:bg-gray-50 transition-colors"
              >
                <CheckCheck className="w-4 h-4" />
                Tandai Semua Dibaca
              </button>
            )}
          </div>

          {/* ── Konten: w-full, max-w-7xl — tidak ada pembatas yang mengunci di 672px ── */}
          <div className="w-full max-w-7xl flex flex-col gap-6">

            {/* Unread section */}
            {unreadList.length > 0 && (
              <section>
                <h2 className="text-xs font-bold text-gray-400 uppercase tracking-wider mb-3">
                  Belum Dibaca · {unreadList.length}
                </h2>
                <div className="flex flex-col gap-2">
                  {unreadList.map((n) => (
                    <NotifRow key={n.id} notif={n} onRead={markAsRead} onClick={handleClick} />
                  ))}
                </div>
              </section>
            )}

            {/* Read section */}
            {readList.length > 0 && (
              <section>
                <h2 className="text-xs font-bold text-gray-400 uppercase tracking-wider mb-3">
                  Sudah Dibaca · {readList.length}
                </h2>
                <div className="flex flex-col gap-2">
                  {readList.map((n) => (
                    <NotifRow key={n.id} notif={n} onRead={markAsRead} onClick={handleClick} />
                  ))}
                </div>
              </section>
            )}

            {/* Empty state */}
            {notifications.length === 0 && (
              <div className="flex flex-col items-center justify-center py-24 gap-4 bg-white rounded-3xl border border-gray-100">
                <Bell className="w-12 h-12 text-gray-300" />
                <p className="text-gray-400 text-sm">Tidak ada notifikasi</p>
              </div>
            )}
          </div>
        </main>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/app/page.tsx
````typescript
// FILE: src/app/page.tsx
import { redirect } from "next/navigation";

export default function Home() {
  redirect("/dashboard");
}
````

## File: capstone_frontend/src/app/payment/detail/[id]/page.tsx
````typescript
"use client";
import { useParams, useRouter } from "next/navigation";
import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import StatusBadge from "@/components/payment/StatusBadge";
import InvoiceSummary from "@/components/payment/InvoiceSummary";
import { InvoiceDetailSkeleton } from "@/components/payment/LoadingSkeleton";
import ErrorState from "@/components/payment/ErrorState";
import { useInvoice } from "@/hooks/useInvoice";
import { ArrowLeft } from "lucide-react";

function formatRupiah(n: number): string {
  return `Rp ${n.toLocaleString("id-ID")}`;
}

export default function PaymentDetailPage() {
  const { id } = useParams<{ id: string }>();
  const router = useRouter();
  const { data: invoice, loading, error, refetch } = useInvoice(id);

  return (
    <div className="flex min-h-screen bg-[#dde8f0] font-['Inter']">
      <Sidebar />
      <div className="flex-1 flex flex-col min-w-0">
        <Topbar />
        <main className="flex-1 p-6 md:p-8 overflow-auto">
          {/* Header */}
          <div className="flex items-center gap-3 mb-6">
            <button
              onClick={() => router.back()}
              className="p-1.5 hover:bg-gray-200 rounded-lg transition-colors"
            >
              <ArrowLeft className="w-5 h-5 text-gray-700" />
            </button>
            <h1 className="text-2xl font-bold text-gray-900">Rincian Pembayaran</h1>
          </div>

          {loading ? (
            <InvoiceDetailSkeleton />
          ) : error ? (
            <ErrorState message={error} onRetry={refetch} />
          ) : invoice ? (
            <div className="max-w-2xl mx-auto space-y-4">
              {/* Influencer Hero */}
              <div className="bg-blue-600 rounded-2xl p-8">
                <div className="flex flex-col items-center gap-2 mb-6">
                  <img
                    src={invoice.influencerAvatar}
                    alt={invoice.influencerName}
                    className="w-16 h-16 rounded-full object-cover border-2 border-white"
                  />
                  <h2 className="text-white text-xl font-bold">{invoice.influencerName}</h2>
                  <p className="text-white/70 text-sm">{invoice.influencerHandle}</p>
                </div>

                <div className="grid grid-cols-2 sm:grid-cols-3 gap-4 text-white">
                  <div>
                    <p className="text-white/70 text-xs mb-1">Metode Pembayaran</p>
                    <p className="text-sm font-semibold">{invoice.paymentMethod}</p>
                  </div>
                  <div>
                    <p className="text-white/70 text-xs mb-1">Total yang harus dibayar</p>
                    <p className="text-sm font-semibold">{formatRupiah(invoice.totalAmount)}</p>
                  </div>
                  <div>
                    <p className="text-white/70 text-xs mb-1">Jumlah yang sudah dibayar</p>
                    <p className="text-sm font-semibold">{formatRupiah(invoice.paidAmount)}</p>
                  </div>
                  <div>
                    <p className="text-white/70 text-xs mb-1">Status Pembayaran</p>
                    <StatusBadge status={invoice.status} />
                  </div>
                  <div>
                    <p className="text-white/70 text-xs mb-1">Jumlah yang harus dibayar</p>
                    <p className="text-sm font-semibold">{formatRupiah(invoice.nextDueAmount)}</p>
                  </div>
                  <div>
                    <p className="text-white/70 text-xs mb-1">Sisa yang harus dibayar</p>
                    <p className="text-sm font-semibold">{formatRupiah(invoice.remainingAmount)}</p>
                  </div>
                </div>
              </div>

              {/* Invoice Breakdown */}
              <InvoiceSummary
                breakdown={invoice.breakdown}
                adminFee={invoice.adminFee}
              />

              {/* CTA */}
              <div className="flex justify-center pb-4">
                <button
                  onClick={() => router.push(`/payment/process/${invoice.id}`)}
                  className="px-10 py-3 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700 transition-colors"
                >
                  Bayar Sekarang
                </button>
              </div>
            </div>
          ) : null}
        </main>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/app/payment/invoice/[campaignId]/page.tsx
````typescript
"use client";
import { useParams, useRouter } from "next/navigation";
import { ArrowLeft } from "lucide-react";
import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import PaymentRow from "@/components/payment/PaymentRow";
import CampaignTabs from "@/components/payment/CampaignTabs";
import { CampaignCardSkeleton } from "@/components/payment/LoadingSkeleton";
import ErrorState from "@/components/payment/ErrorState";
import EmptyState from "@/components/payment/EmptyState";
import { usePayments } from "@/hooks/usePayments";
import { useState, useMemo } from "react";
import type { PaymentInfluencer } from "@/types";

export default function CampaignInvoicePage() {
  const { campaignId } = useParams<{ campaignId: string }>();
  const router = useRouter();
  const { data: campaigns, loading, error, refetch } = usePayments();
  const [activeTab, setActiveTab] = useState<string>("all");

  const campaign = useMemo(
    () => campaigns.find((c) => String(c.id) === campaignId),
    [campaigns, campaignId]
  );

  const filtered = useMemo<PaymentInfluencer[]>(() => {
    if (!campaign) return [];
    if (activeTab === "paid")   return campaign.influencers.filter((i) => i.status === "paid");
    if (activeTab === "unpaid") return campaign.influencers.filter((i) => i.status !== "paid");
    return campaign.influencers;
  }, [campaign, activeTab]);

  const unpaidCount = campaign?.influencers.filter((i) => i.status !== "paid").length ?? 0;
  const paidCount   = campaign?.influencers.filter((i) => i.status === "paid").length ?? 0;

  return (
    <div className="flex min-h-screen bg-[#dde8f0] font-['Inter']">
      <Sidebar />
      <div className="flex-1 flex flex-col min-w-0">
        <Topbar />
        <main className="flex-1 p-6 md:p-8 overflow-auto">
          <div className="flex items-center gap-3 mb-6">
            <button
              onClick={() => router.back()}
              className="p-1.5 hover:bg-gray-200 rounded-lg transition-colors"
            >
              <ArrowLeft className="w-5 h-5 text-gray-700" />
            </button>
            <h1 className="text-2xl font-bold text-gray-900">
              {campaign?.title ?? "Invoice Campaign"}
            </h1>
          </div>

          {loading ? (
            <CampaignCardSkeleton />
          ) : error ? (
            <ErrorState message={error} onRetry={refetch} />
          ) : !campaign ? (
            <EmptyState title="Campaign tidak ditemukan" description="Data campaign tidak tersedia." />
          ) : (
            <div className="bg-white rounded-2xl shadow-sm overflow-hidden">
              <div className="px-5 pt-4">
                <CampaignTabs
                  active={activeTab}
                  counts={{ all: campaign.influencers.length, unpaid: unpaidCount, paid: paidCount }}
                  onChange={setActiveTab}
                />
              </div>
              <div className="px-5 pb-4">
                {filtered.length === 0 ? (
                  <EmptyState title="Tidak ada data" description="Tidak ada influencer di tab ini." />
                ) : (
                  filtered.map((inf) => (
                    <PaymentRow
                      key={inf.id}
                      influencer={inf}
                      invoiceId="Yoga2026-WindahBasudara-4c14-b6bc"
                    />
                  ))
                )}
              </div>
            </div>
          )}
        </main>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/app/payment/page.tsx
````typescript
"use client";
import { useState, useMemo } from "react";
import { Download } from "lucide-react";
import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import PaymentCard from "@/components/payment/PaymentCard";
import SearchBar from "@/components/payment/SearchBar";
import LoadingSkeleton from "@/components/payment/LoadingSkeleton";
import ErrorState from "@/components/payment/ErrorState";
import EmptyState from "@/components/payment/EmptyState";
import { usePayments } from "@/hooks/usePayments";
import type { Campaign } from "@/types";

export default function PaymentPage() {
  const { data: campaigns, loading, error, refetch } = usePayments();
  const [search, setSearch] = useState<string>("");

  const filtered = useMemo<Campaign[]>(() => {
    if (!search.trim()) return campaigns;
    return campaigns.filter((c) =>
      c.title.toLowerCase().includes(search.toLowerCase())
    );
  }, [campaigns, search]);

  return (
    <div className="flex min-h-screen bg-[#dde8f0] font-['Inter']">
      <Sidebar />
      <div className="flex-1 flex flex-col min-w-0">
        <Topbar />
        <main className="flex-1 p-6 md:p-8 space-y-6 overflow-auto">
          {/* Title */}
          <h1 className="text-2xl font-bold text-gray-900">Payment Tracking</h1>

          {/* Search + Export */}
          <div className="flex flex-wrap items-center gap-3">
            <SearchBar
              value={search}
              onChange={setSearch}
              placeholder="Search campaign by title"
            />
            <button className="flex items-center gap-2 px-5 py-2 bg-blue-600 text-white text-sm font-medium rounded-lg hover:bg-blue-700 transition-colors whitespace-nowrap">
              Export Report
              <Download className="w-4 h-4" />
            </button>
          </div>

          {/* Content */}
          {loading ? (
            <LoadingSkeleton rows={2} />
          ) : error ? (
            <ErrorState message={error} onRetry={refetch} />
          ) : filtered.length === 0 ? (
            <EmptyState
              title="Tidak ada campaign ditemukan"
              description={search ? `Tidak ada hasil untuk "${search}"` : "Belum ada data pembayaran."}
            />
          ) : (
            <div className="space-y-5">
              {filtered.map((campaign, idx) => (
                <PaymentCard
                  key={campaign.id}
                  campaign={campaign}
                  defaultOpen={idx === 0}
                />
              ))}
            </div>
          )}
        </main>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/app/payment/process/[id]/page.tsx
````typescript
"use client";
import { useState, useEffect } from "react";
import { useParams, useRouter } from "next/navigation";
import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import PaymentMethodAccordion from "@/components/payment/PaymentMethodAccordion";
import ErrorState from "@/components/payment/ErrorState";
import { useInvoice } from "@/hooks/useInvoice";
import { usePaymentMethods } from "@/hooks/usePaymentMethods";
import { ArrowLeft } from "lucide-react";

function formatRupiah(n: number): string {
  return `Rp ${n.toLocaleString("id-ID")}`;
}

function formatCountdown(seconds: number): string {
  const h = Math.floor(seconds / 3600);
  const m = Math.floor((seconds % 3600) / 60);
  const s = seconds % 60;
  if (h > 0) return `${h}:${String(m).padStart(2, "0")}:${String(s).padStart(2, "0")}`;
  return `${String(m).padStart(2, "0")}:${String(s).padStart(2, "0")}`;
}

export default function PaymentProcessPage() {
  const { id } = useParams<{ id: string }>();
  const router = useRouter();
  const { data: invoice, loading: invoiceLoading, error: invoiceError, refetch } = useInvoice(id);
  const { data: methods, loading: methodsLoading } = usePaymentMethods();

  const [selectedMethod, setSelectedMethod] = useState<string | null>("qris");
  const [countdown, setCountdown] = useState<number>(24 * 3600); // 24 hours mock

  useEffect(() => {
    const timer = setInterval(() => {
      setCountdown((prev) => Math.max(0, prev - 1));
    }, 1000);
    return () => clearInterval(timer);
  }, []);

  if (invoiceLoading || methodsLoading) {
    return (
      <div className="flex min-h-screen bg-[#dde8f0] font-['Inter']">
        <Sidebar />
        <div className="flex-1 flex flex-col min-w-0">
          <Topbar />
          <main className="flex-1 p-8">
            <div className="max-w-4xl mx-auto grid grid-cols-1 lg:grid-cols-3 gap-6 animate-pulse">
              <div className="lg:col-span-2 bg-white rounded-2xl h-[500px]" />
              <div className="bg-white rounded-2xl h-64" />
            </div>
          </main>
        </div>
      </div>
    );
  }

  if (invoiceError) {
    return (
      <div className="flex min-h-screen bg-[#dde8f0] font-['Inter']">
        <Sidebar />
        <div className="flex-1 flex flex-col">
          <Topbar />
          <main className="flex-1 p-8">
            <ErrorState message={invoiceError} onRetry={refetch} />
          </main>
        </div>
      </div>
    );
  }

  const amount = invoice?.nextDueAmount ?? 0;
  const dueLabel = invoice
    ? new Date(invoice.dueDate).toLocaleDateString("id-ID", {
        day: "numeric",
        month: "long",
        year: "numeric",
      })
    : "";

  return (
    <div className="flex min-h-screen bg-[#dde8f0] font-['Inter']">
      <Sidebar />
      <div className="flex-1 flex flex-col min-w-0">
        <Topbar />
        <main className="flex-1 p-6 md:p-8 overflow-auto">
          {/* Header */}
          <div className="flex items-center gap-3 mb-6">
            <button
              onClick={() => router.back()}
              className="p-1.5 hover:bg-gray-200 rounded-lg transition-colors"
            >
              <ArrowLeft className="w-5 h-5 text-gray-700" />
            </button>
            <h1 className="text-2xl font-bold text-gray-900">Proses Pembayaran</h1>
          </div>

          <div className="max-w-4xl mx-auto grid grid-cols-1 lg:grid-cols-3 gap-6">
            {/* Left: Payment Methods */}
            <div className="lg:col-span-2 bg-white rounded-2xl p-6 shadow-sm">
              {/* Countdown + Amount */}
              <div className="text-center mb-6">
                <p className="text-sm font-semibold text-gray-700 mb-1">
                  BAYAR SEBELUM{" "}
                  {invoice
                    ? new Date(invoice.dueDate).toLocaleDateString("id-ID", {
                        day: "numeric",
                        month: "long",
                        year: "numeric",
                      }).toUpperCase()
                    : ""}{" "}
                  PUKUL 23.59 PM
                </p>
                <p className="text-4xl font-bold text-blue-600 mb-1">
                  {formatRupiah(amount)}
                </p>
                <p className="text-xs text-gray-400">
                  Sisa waktu: {formatCountdown(countdown)}
                </p>
              </div>

              <h2 className="text-sm font-semibold text-gray-700 mb-3">Metode Pembayaran</h2>
              <PaymentMethodAccordion
                methods={methods}
                selected={selectedMethod}
                onSelect={setSelectedMethod}
              />
            </div>

            {/* Right: Order Summary */}
            <div className="bg-white rounded-2xl p-6 shadow-sm h-fit sticky top-24">
              <h2 className="text-base font-bold text-gray-900 mb-4">Ringkasan Pesanan</h2>

              {invoice && (
                <>
                  <p className="text-xs text-gray-500 mb-1">Transaksi #</p>
                  <p className="text-xs font-mono text-gray-700 mb-4 break-all">{invoice.id}</p>

                  <div className="flex items-start gap-2 mb-3">
                    <span className="text-gray-500 text-sm mt-0.5">📋</span>
                    <div>
                      <p className="text-xs text-gray-500">Deskripsi</p>
                      <p className="text-sm font-medium text-gray-800">
                        Down Payment {invoice.campaignTitle} {invoice.influencerName}
                      </p>
                    </div>
                  </div>

                  <div className="flex items-start gap-2 mb-6">
                    <span className="text-gray-500 text-sm mt-0.5">🕐</span>
                    <div>
                      <p className="text-xs text-gray-500">Bayar sebelum</p>
                      <p className="text-sm font-medium text-gray-800">
                        {dueLabel} pukul 23.59
                      </p>
                    </div>
                  </div>

                  <div className="flex items-center justify-between pt-4 border-t border-gray-100 mb-6">
                    <span className="text-sm font-semibold text-gray-900">Jumlah Total</span>
                    <span className="text-sm font-bold text-gray-900">
                      {formatRupiah(amount)}
                    </span>
                  </div>
                </>
              )}

              <button
                onClick={() => alert("Pembayaran berhasil diproses!")}
                className="w-full py-3 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700 transition-colors text-sm"
              >
                Bayar Sekarang
              </button>
            </div>
          </div>
        </main>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/app/profile/page.tsx
````typescript
"use client";
// ============================================================
// FILE: src/app/profile/page.tsx
// PERUBAHAN:
//   1. Layout full-width — tidak ada max-w-2xl yang mengunci lebar
//   2. Grid 2 kolom di desktop, 1 kolom di mobile
//   3. Tombol "Edit Profil" membuka EditProfileModal
//   4. Data user dari useCurrentUser (reactive singleton)
// ============================================================

import { useState } from "react";
import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import { useCurrentUser } from "@/hooks/useCurrentUser";
import EditProfileModal from "@/components/EditProfileModal";
import {
  User,
  Mail,
  Building2,
  Shield,
  Calendar,
  Pencil,
} from "lucide-react";

// ── Info Row ─────────────────────────────────────────────────
function InfoRow({
  icon: Icon,
  label,
  value,
}: {
  icon: React.ElementType;
  label: string;
  value: string;
}) {
  return (
    <div className="flex items-center gap-4 px-5 py-4 bg-white rounded-2xl border border-gray-100 shadow-sm">
      <div className="w-10 h-10 rounded-xl bg-blue-50 flex items-center justify-center shrink-0">
        <Icon className="w-5 h-5 text-blue-600" />
      </div>
      <div className="flex-1 min-w-0">
        <p className="text-xs text-gray-400 font-medium">{label}</p>
        <p className="text-sm font-semibold text-gray-800 break-all">{value}</p>
      </div>
    </div>
  );
}

// ── Page ─────────────────────────────────────────────────────
export default function ProfilePage() {
  const user = useCurrentUser();
  const [editOpen, setEditOpen] = useState(false);

  const initials = user.name
    .split(" ")
    .slice(0, 2)
    .map((w) => w[0])
    .join("")
    .toUpperCase();

  const joinedFormatted = new Date(user.joinedAt).toLocaleDateString("id-ID", {
    day: "numeric",
    month: "long",
    year: "numeric",
  });

  return (
    <div className="flex min-h-screen bg-[#dde8f0] font-['Inter']">
      <Sidebar />

      {/* Main area: flex-1 w-full min-w-0 — mengisi sisa lebar setelah sidebar */}
      <div className="flex-1 flex flex-col min-w-0 w-full">
        <Topbar />

        <main className="flex-1 p-6 md:p-8 overflow-auto">
          {/* Header */}
          <div className="flex items-center justify-between mb-8 flex-wrap gap-4">
            <div>
              <h1 className="text-2xl font-bold text-gray-900">Profil Saya</h1>
              <p className="text-sm text-gray-500 mt-1">
                Kelola informasi akun dan preferensi Anda
              </p>
            </div>
            <button
              onClick={() => setEditOpen(true)}
              className="flex items-center gap-2 px-5 py-2.5 bg-blue-600 text-white font-semibold text-sm rounded-xl hover:bg-blue-700 transition-colors"
            >
              <Pencil className="w-4 h-4" />
              Edit Profil
            </button>
          </div>

          {/* ── Konten: full width, max-w-7xl agar tidak terlalu lebar di ultrawide */}
          <div className="w-full max-w-7xl">

            {/* Avatar Hero Card — full width */}
            <div className="bg-white rounded-3xl border border-gray-100 shadow-sm p-8 mb-6 flex flex-col sm:flex-row items-center sm:items-start gap-6">
              {/* Avatar */}
              <div className="shrink-0">
                {user.avatar ? (
                  <img
                    src={user.avatar}
                    alt={user.name}
                    className="w-24 h-24 rounded-full object-cover border-4 border-blue-100"
                  />
                ) : (
                  <div className="w-24 h-24 rounded-full bg-blue-600 flex items-center justify-center border-4 border-blue-100">
                    <span className="text-white text-3xl font-bold">{initials}</span>
                  </div>
                )}
              </div>

              {/* Info singkat */}
              <div className="flex-1 text-center sm:text-left">
                <h2 className="text-2xl font-bold text-gray-900">{user.name}</h2>
                <p className="text-gray-500 mt-1">{user.role}</p>
                <p className="text-sm text-gray-400 mt-0.5">{user.company}</p>
                <div className="flex flex-wrap justify-center sm:justify-start gap-3 mt-4">
                  <span className="inline-flex items-center gap-1.5 px-3 py-1 bg-blue-50 rounded-full text-xs font-semibold text-blue-700">
                    💰 {user.coins.toLocaleString("id-ID")} Coins
                  </span>
                  <span className="inline-flex items-center gap-1.5 px-3 py-1 bg-green-50 rounded-full text-xs font-semibold text-green-700">
                    ✓ Akun Aktif
                  </span>
                </div>
              </div>

              {/* Edit shortcut di kanan */}
              <button
                onClick={() => setEditOpen(true)}
                className="hidden md:flex items-center gap-2 px-4 py-2 border border-gray-200 text-sm font-medium text-gray-600 rounded-xl hover:bg-gray-50 transition-colors shrink-0"
              >
                <Pencil className="w-4 h-4" />
                Edit
              </button>
            </div>

            {/* ── Info Grid: 2 kolom desktop, 1 kolom mobile ── */}
            <div>
              <h3 className="text-base font-bold text-gray-700 mb-4">
                Informasi Akun
              </h3>
              <div className="grid grid-cols-1 md:grid-cols-2 gap-3">
                <InfoRow icon={User}      label="Nama Lengkap" value={user.name} />
                <InfoRow icon={Mail}      label="Email"        value={user.email} />
                <InfoRow icon={Building2} label="Perusahaan"   value={user.company} />
                <InfoRow icon={Shield}    label="Role / Jabatan" value={user.role} />
                <InfoRow icon={Calendar}  label="Bergabung"    value={joinedFormatted} />
              </div>
            </div>
          </div>
        </main>
      </div>

      {/* Edit Modal */}
      {editOpen && <EditProfileModal onClose={() => setEditOpen(false)} />}
    </div>
  );
}
````

## File: capstone_frontend/src/app/saved-creators/page.tsx
````typescript
"use client";
// ============================================================
// FILE: src/app/saved-creators/page.tsx
// Halaman "Kreator yang Disimpan" — pixel-perfect sesuai Figma
// Axios + try/catch + loading skeleton + error UI
// ============================================================

import { useState, useEffect } from "react";
import { ArrowLeft } from "lucide-react";
import { useRouter } from "next/navigation";
import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import CreatorCard from "@/components/CreatorCard";
import { fetchSavedCreators } from "@/services/dashboardService";
import type { Creator } from "@/types";

// Skeleton for one creator card
function CreatorCardSkeleton() {
    return (
        <div className="bg-white rounded-2xl border border-gray-200 overflow-hidden animate-pulse">
            {/* Header */}
            <div className="flex items-center gap-4 px-5 py-4">
                <div className="w-16 h-16 rounded-full bg-gray-200 shrink-0" />
                <div className="flex flex-col gap-2 flex-1">
                    <div className="h-4 bg-gray-200 rounded-full w-32" />
                    <div className="h-3 bg-gray-200 rounded-full w-24" />
                    <div className="h-3 bg-gray-200 rounded-full w-40" />
                </div>
                <div className="flex gap-6 ml-4">
                    {[1, 2, 3].map((i) => (
                        <div key={i} className="flex flex-col items-center gap-1">
                            <div className="h-3 bg-gray-200 rounded-full w-14" />
                            <div className="h-5 bg-gray-200 rounded-full w-12" />
                        </div>
                    ))}
                </div>
                <div className="flex gap-2 ml-auto">
                    <div className="h-9 bg-gray-200 rounded-full w-32" />
                    <div className="h-9 bg-gray-200 rounded-full w-20" />
                </div>
            </div>
            {/* Image grid */}
            <div className="grid grid-cols-4 gap-1 px-1 pb-1">
                {[1, 2, 3, 4].map((i) => (
                    <div key={i} className="aspect-video bg-gray-200 rounded-xl" />
                ))}
            </div>
        </div>
    );
}

export default function SavedCreatorsPage() {
    const router = useRouter();

    // ── State ──────────────────────────────────────────────
    const [creators, setCreators] = useState<Creator[]>([]);
    const [loading, setLoading] = useState<boolean>(true);
    const [error, setError] = useState<string | null>(null);

    // ── Fetch dengan try/catch ──────────────────────────────
    const loadCreators = async (): Promise<void> => {
        setLoading(true);
        setError(null);
        try {
            const data = await fetchSavedCreators();
            setCreators(data);
        } catch (err: unknown) {
            const message = err instanceof Error ? err.message : "Gagal memuat kreator";
            setError(message);
        } finally {
            setLoading(false);
        }
    };

    useEffect(() => {
        loadCreators();
    }, []);

    // ── Toggle save state ────────────────────────────────────
    const handleToggleSave = (id: number): void => {
        setCreators((prev) =>
            prev.map((c) => (c.id === id ? { ...c, saved: !c.saved } : c))
        );
    };

    // ── Error full-screen ────────────────────────────────────
    const renderError = () => (
        <div className="flex flex-col items-center justify-center py-24 gap-4">
            <div className="text-5xl">📡</div>
            <h2 className="text-xl font-bold text-gray-800">Koneksi Gagal</h2>
            <p className="text-gray-500 text-sm">{error}</p>
            <button
                onClick={loadCreators}
                className="px-6 py-2.5 bg-blue-600 text-white rounded-xl text-sm font-medium hover:bg-blue-700 transition-colors"
            >
                Coba Lagi
            </button>
        </div>
    );

    return (
        <div className="flex min-h-screen bg-gray-50 font-['Inter']">
            {/* Sidebar */}
            <Sidebar />

            {/* Main */}
            <div className="flex-1 flex flex-col min-w-0">
                <Topbar />

                <main className="flex-1 p-6 md:p-8 overflow-auto">
                    {/* Page Header */}
                    <div className="flex items-center gap-3 mb-6">
                        <button
                            onClick={() => router.back()}
                            className="p-1.5 hover:bg-gray-100 rounded-lg transition-colors"
                            aria-label="Kembali"
                        >
                            <ArrowLeft className="w-5 h-5 text-gray-700" />
                        </button>
                        <h1 className="text-2xl font-bold text-gray-900">Kreator yang Disimpan</h1>
                    </div>

                    {/* Content */}
                    {error ? (
                        renderError()
                    ) : (
                        <div className="flex flex-col gap-4">
                            {loading ? (
                                // Skeleton
                                [1, 2, 3].map((i) => <CreatorCardSkeleton key={i} />)
                            ) : creators.length === 0 ? (
                                // Empty state
                                <div className="text-center py-24">
                                    <div className="text-5xl mb-4">🔖</div>
                                    <h2 className="text-xl font-bold text-gray-800 mb-2">
                                        Belum ada kreator tersimpan
                                    </h2>
                                    <p className="text-gray-500 text-sm">
                                        Temukan kreator dan klik tombol Simpan untuk menyimpannya di sini.
                                    </p>
                                </div>
                            ) : (
                                // Creator cards
                                creators.map((creator) => (
                                    <CreatorCard
                                        key={creator.id}
                                        creator={creator}
                                        onToggleSave={handleToggleSave}
                                    />
                                ))
                            )}
                        </div>
                    )}
                </main>
            </div>
        </div>
    );
}
````

## File: capstone_frontend/src/app/search/page.tsx
````typescript
"use client";
// ============================================================
// FILE: src/app/search/page.tsx
// FIX AUDIT CHANGES:
//   1. SaveDropdown: ganti overflow-hidden → overflow-visible pada panel dropdown
//      (z-50 sudah benar, overflow-hidden memotong shadow & konten)
//   2. CreatorCardList wrapper: hapus overflow-hidden dari card root
//   3. CreatorCardGrid wrapper: hapus overflow-hidden dari card root
//   4. Skeleton cards: overflow-hidden pada skeleton aman (tidak ada dropdown child)
// ============================================================

import { useState, useEffect, useRef, useCallback } from "react";
import {
  Search,
  ChevronDown,
  List,
  LayoutGrid,
  X,
  Play,
  Bookmark,
  Sparkles,
  AlertCircle,
  RefreshCw,
  Loader2,
} from "lucide-react";
import Sidebar from "@/components/Sidebar";
import Topbar from "@/components/Topbar";
import { fetchCreators } from "@/services/searchService";
import type { Creator } from "@/types";
import RateCardModal from "@/components/RateCardModal";
import ChatModal from "@/components/ChatModal";



// ─────────────────────────────────────────────────────────────
// Sub-components
// ─────────────────────────────────────────────────────────────

function PlatformBadge({ platform }: { platform: string }) {
  const map: Record<string, { bg: string; label: string }> = {
    yt: { bg: "bg-red-500", label: "YT" },
    ig: { bg: "bg-pink-500", label: "IG" },
    tt: { bg: "bg-gray-900", label: "TT" },
  };
  const item = map[platform] ?? { bg: "bg-gray-400", label: platform.toUpperCase() };
  return (
    <span className={`${item.bg} text-white text-[8px] font-bold px-1.5 py-0.5 rounded-full`}>
      {item.label}
    </span>
  );
}

function VerifiedBadge() {
  return (
    <div className="w-4 h-4 rounded-full bg-blue-500 flex items-center justify-center shrink-0">
      <svg className="w-2.5 h-2.5 text-white" fill="currentColor" viewBox="0 0 20 20">
        <path fillRule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clipRule="evenodd" />
      </svg>
    </div>
  );
}

// Skeleton untuk list view — overflow-hidden aman: tidak ada dropdown child
function CreatorCardSkeleton() {
  return (
    <div className="bg-white rounded-2xl border border-gray-200 overflow-hidden animate-pulse">
      <div className="flex flex-wrap items-center gap-4 px-5 py-4">
        <div className="w-16 h-16 rounded-full bg-gray-200 shrink-0" />
        <div className="flex flex-col gap-2 flex-1 min-w-0">
          <div className="h-4 bg-gray-200 rounded-full w-36" />
          <div className="h-3 bg-gray-200 rounded-full w-24" />
          <div className="h-3 bg-gray-200 rounded-full w-44" />
        </div>
        <div className="flex gap-8 ml-4">
          {[1, 2, 3].map((i) => (
            <div key={i} className="flex flex-col items-center gap-1">
              <div className="h-3 bg-gray-200 rounded-full w-16" />
              <div className="h-5 bg-gray-200 rounded-full w-12" />
            </div>
          ))}
        </div>
        <div className="flex gap-2 ml-auto">
          <div className="h-9 bg-gray-200 rounded-full w-32" />
          <div className="h-9 bg-gray-200 rounded-full w-20" />
        </div>
      </div>
      <div className="grid grid-cols-4 gap-1 px-1 pb-1">
        {[1, 2, 3, 4].map((i) => (
          <div key={i} className="aspect-video bg-gray-200 rounded-xl" />
        ))}
      </div>
    </div>
  );
}

// Skeleton grid view — overflow-hidden aman: tidak ada dropdown child
function GridCardSkeleton() {
  return (
    <div className="bg-white rounded-2xl border border-gray-200 overflow-hidden animate-pulse p-4 flex flex-col gap-3">
      <div className="w-16 h-16 rounded-full bg-gray-200 mx-auto" />
      <div className="flex flex-col items-center gap-2">
        <div className="h-4 bg-gray-200 rounded-full w-28" />
        <div className="h-3 bg-gray-200 rounded-full w-20" />
      </div>
      <div className="flex justify-between mt-2">
        {[1, 2, 3].map((i) => (
          <div key={i} className="flex flex-col items-center gap-1">
            <div className="h-3 bg-gray-200 rounded-full w-14" />
            <div className="h-5 bg-gray-200 rounded-full w-10" />
          </div>
        ))}
      </div>
      <div className="grid grid-cols-4 gap-1 mt-1">
        {[1, 2, 3, 4].map((i) => (
          <div key={i} className="aspect-square bg-gray-200 rounded-lg" />
        ))}
      </div>
    </div>
  );
}

// Dropdown Filter generic
function FilterDropdown({
  label,
  options,
  value,
  onChange,
}: {
  label: string;
  options: { label: string; value: string }[];
  value: string;
  onChange: (v: string) => void;
}) {
  const [open, setOpen] = useState(false);
  const ref = useRef<HTMLDivElement>(null);
  const selected = options.find((o) => o.value === value);

  useEffect(() => {
    function handleClick(e: MouseEvent) {
      if (ref.current && !ref.current.contains(e.target as Node)) setOpen(false);
    }
    document.addEventListener("mousedown", handleClick);
    return () => document.removeEventListener("mousedown", handleClick);
  }, []);

  return (
    <div ref={ref} className="relative">
      <button
        onClick={() => setOpen(!open)}
        className={`flex items-center gap-1.5 px-3.5 py-2 rounded-full border text-sm font-medium transition-colors ${value
          ? "border-blue-600 text-blue-600 bg-blue-50"
          : "border-gray-300 text-gray-600 bg-white hover:border-gray-400"
          }`}
      >
        {selected?.label ?? label}
        <ChevronDown className="w-3.5 h-3.5" />
      </button>
      {open && (
        /*
          FIX: overflow-visible sudah benar di sini (sudah ada dari sebelumnya).
          Pastikan z-index = z-50 untuk konsistensi.
          Sebelumnya: z-20  → Sesudah: z-50
        */
        <div className="absolute top-full left-0 mt-1 w-44 bg-white border border-gray-200 rounded-xl shadow-lg z-50">
          <div
            className="px-4 py-2.5 text-sm text-gray-400 hover:bg-gray-50 cursor-pointer"
            onClick={() => { onChange(""); setOpen(false); }}
          >
            Semua
          </div>
          {options.map((o) => (
            <div
              key={o.value}
              onClick={() => { onChange(o.value); setOpen(false); }}
              className={`px-4 py-2.5 text-sm cursor-pointer hover:bg-blue-50 transition-colors ${value === o.value ? "text-blue-600 font-semibold bg-blue-50" : "text-gray-700"
                }`}
            >
              {o.label}
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

// ─────────────────────────────────────────────────────────────
// Simpan Dropdown (popup campaign list)
// ─────────────────────────────────────────────────────────────
const CAMPAIGN_LISTS = [
  "Yoga 2026", "Yoga Campaign", "Test Upload",
  "Estheticians", "Toy Influencers", "Mom Influencers",
];

function SaveDropdown({
  creatorId,
  savedIds,
  onSave,
}: {
  creatorId: number;
  savedIds: Set<number>;
  onSave: (id: number, campaign: string) => void;
}) {
  const [open, setOpen] = useState(false);
  const [query, setQuery] = useState("");
  const ref = useRef<HTMLDivElement>(null);
  const isSaved = savedIds.has(creatorId);

  useEffect(() => {
    function handleClick(e: MouseEvent) {
      if (ref.current && !ref.current.contains(e.target as Node)) setOpen(false);
    }
    document.addEventListener("mousedown", handleClick);
    return () => document.removeEventListener("mousedown", handleClick);
  }, []);

  const filtered = CAMPAIGN_LISTS.filter((c) =>
    c.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <div ref={ref} className="relative">
      <button
        onClick={() => setOpen(!open)}
        className={`flex items-center gap-1.5 px-4 py-2 text-sm font-medium rounded-full border transition-all whitespace-nowrap ${isSaved
          ? "bg-blue-50 border-blue-600 text-blue-600"
          : "bg-white border-gray-300 text-gray-600 hover:border-blue-400"
          }`}
      >
        {isSaved ? "Tersimpan" : "Simpan"}
      </button>

      {open && (
        /*
          FIX: Hapus `overflow-hidden` dari panel dropdown ini.
          Sebelumnya: className="absolute top-full right-0 mt-2 w-64 bg-white border
                        border-gray-200 rounded-2xl shadow-xl z-30 overflow-hidden"
          Sesudah   : overflow-hidden dihapus, z-index naik dari z-30 → z-50.
          Alasan    :
            - overflow-hidden memotong shadow dan bisa memotong konten bila
              ada sub-item yang melebihi container.
            - rounded-2xl tetap berfungsi tanpa overflow-hidden.
            - z-30 terlalu rendah; standarkan ke z-50 agar tidak tertutup
              oleh elemen lain (card, header sticky, dll).
          Scrollable inner list tetap menggunakan overflow-y-auto (aman).
        */
        <div className="absolute top-full right-0 mt-2 w-64 bg-white border border-gray-200 rounded-2xl shadow-xl z-50">
          {/* Search */}
          <div className="p-2 border-b border-gray-100">
            <div className="flex items-center gap-2 px-2 py-1.5 bg-gray-50 rounded-lg">
              <Search className="w-3.5 h-3.5 text-gray-400 shrink-0" />
              <input
                value={query}
                onChange={(e) => setQuery(e.target.value)}
                placeholder="Temukan daftar kampanye"
                className="text-xs flex-1 bg-transparent outline-none text-gray-700 placeholder-gray-400"
              />
              <button onClick={() => setOpen(false)}>
                <X className="w-3.5 h-3.5 text-gray-400 hover:text-gray-600" />
              </button>
            </div>
          </div>
          {/* Actions */}
          <div className="py-1">
            <button className="flex items-center gap-2 w-full px-4 py-2.5 text-sm text-blue-600 font-medium hover:bg-blue-50 transition-colors">
              <span className="text-base leading-none">+</span> Add to creators list
            </button>
            <button className="flex items-center gap-2 w-full px-4 py-2.5 text-sm text-blue-600 font-medium hover:bg-blue-50 transition-colors">
              <span className="text-base leading-none">+</span> New Campaign List
            </button>
          </div>
          {/* Campaign list — overflow-y-auto di sini aman (bukan wrapper dropdown) */}
          <div className="border-t border-gray-100 max-h-48 overflow-y-auto rounded-b-2xl">
            {filtered.map((c) => (
              <button
                key={c}
                onClick={() => { onSave(creatorId, c); setOpen(false); }}
                className="w-full text-left px-4 py-2.5 text-sm text-gray-700 hover:bg-gray-50 transition-colors"
              >
                {c}
              </button>
            ))}
          </div>
        </div>
      )}
    </div>
  );
}

// ─────────────────────────────────────────────────────────────
// Compare Modal
// ─────────────────────────────────────────────────────────────
const COMPARE_DATA = [
  {
    followers: "150K", engagement: "4.8%", avgViews: "32K",
    niche: "Food", audienceGender: "70% Female",
    location: "Jakarta", authenticity: "92%",
    estPrice: "Rp 2.5jt", roiScore: "8.7/10",
  },
  {
    followers: "210K", engagement: "3.2%", avgViews: "55K",
    niche: "Lifestyle", audienceGender: "55% Female",
    location: "Bandung", authenticity: "76%",
    estPrice: "Rp 4jt", roiScore: "6.5/10",
  },
];

function CompareModal({ onClose }: { onClose: () => void }) {
  const labels: Array<keyof typeof COMPARE_DATA[0]> = [
    "followers", "engagement", "avgViews", "niche",
    "audienceGender", "location", "authenticity", "estPrice", "roiScore",
  ];
  const labelMap: Record<string, string> = {
    followers: "Followers", engagement: "Engagement", avgViews: "Avg. Views",
    niche: "Niche", audienceGender: "Audience Gender", location: "Location",
    authenticity: "Authenticity", estPrice: "Est. Price", roiScore: "ROI Score",
  };

  return (
    // z-[100] untuk modal agar selalu di atas semua overlay lain
    <div className="fixed inset-0 bg-black/40 z-[100] flex items-center justify-center p-4">
      <div className="bg-white rounded-3xl shadow-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto">
        {/* Header */}
        <div className="flex items-center justify-between px-8 py-5 border-b border-gray-100">
          <h2 className="text-lg font-bold text-gray-900">Compare 2 Influencers</h2>
          <button onClick={onClose} className="w-7 h-7 rounded-full bg-gray-100 flex items-center justify-center hover:bg-gray-200">
            <X className="w-4 h-4 text-gray-600" />
          </button>
        </div>

        {/* Comparison grid */}
        <div className="grid grid-cols-2 gap-4 p-8">
          {COMPARE_DATA.map((d, i) => (
            <div key={i} className="border border-gray-200 rounded-2xl p-5 flex flex-col gap-3">
              <h3 className="text-base font-bold text-gray-800 text-center mb-2">
                Influencers {i === 0 ? "A" : "B"}
              </h3>
              {labels.map((key) => (
                <div key={key} className="flex flex-col gap-0.5">
                  <span className="text-xs text-gray-400">{labelMap[key]}</span>
                  <span className="text-sm font-semibold text-gray-800">{d[key]}</span>
                </div>
              ))}
              <div className="flex gap-2 mt-3">
                <button className="flex-1 py-2 bg-blue-600 text-white text-xs font-medium rounded-full hover:bg-blue-700">
                  Simpan
                </button>
                <button className="flex-1 py-2 border border-gray-200 text-gray-600 text-xs font-medium rounded-full hover:bg-gray-50">
                  Lihat Profil
                </button>
              </div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

// ─────────────────────────────────────────────────────────────
// Creator Card — List View
// ─────────────────────────────────────────────────────────────
function CreatorCardList({
  creator,
  savedIds,
  checkedIds,
  onSave,
  onCheck,
}: {
  creator: Creator;
  savedIds: Set<number>;
  checkedIds: Set<number>;
  onSave: (id: number, campaign: string) => void;
  onCheck: (id: number) => void;
}) {
  const isChecked = checkedIds.has(creator.id);
  const [rateCardOpen, setRateCardOpen] = useState(false);
  const [chatOpen, setChatOpen] = useState(false);

  const handleContactCreator = () => {
    setRateCardOpen(false);
    setChatOpen(true);
  };

  return (
    <>
      {/*
        FIX: Hapus `overflow-hidden` dari wrapper card.
        Sebelumnya: className={`bg-white rounded-2xl border overflow-hidden transition-colors ...`}
        Sesudah   : className={`bg-white rounded-2xl border transition-colors ...`}
        Alasan    : overflow-hidden menyebabkan SaveDropdown (absolute positioned child)
                    terpotong di tepi bawah card. Rounded corner tetap berfungsi tanpa overflow-hidden.
      */}
      <div className={`bg-white rounded-2xl border transition-colors ${isChecked ? "border-blue-400 bg-blue-50/30" : "border-gray-200"}`}>
        {/* Top row */}
        <div className="flex flex-wrap items-center gap-4 px-5 py-4">
          {/* Avatar + Info */}
          <div className="flex items-center gap-3 min-w-0">
            <img src={creator.avatar} alt={creator.name} className="w-16 h-16 rounded-full object-cover shrink-0" />
            <div className="flex flex-col gap-1 min-w-0">
              <div className="flex items-center gap-1.5">
                <span className="text-base font-bold text-gray-900 whitespace-nowrap">{creator.name}</span>
                <VerifiedBadge />
              </div>
              <span className="text-xs text-gray-500">{creator.handle}</span>
              <div className="flex items-center gap-1">
                <span className="text-xs text-gray-500">{creator.location}</span>
                <span className="w-1 h-1 bg-gray-400 rounded-full inline-block" />
                <span className="text-xs text-gray-500">{creator.category}</span>
              </div>
              <div className="flex items-center gap-1 mt-0.5">
                {creator.platformIcons.map((p) => <PlatformBadge key={p} platform={p} />)}
              </div>
            </div>
          </div>

          {/* Stats */}
          <div className="flex items-center gap-8 ml-4">
            {[
              { label: "Followers", val: creator.followers },
              { label: "Engagement", val: creator.engagement },
              { label: "Avg Views", val: creator.avgViews },
            ].map(({ label, val }) => (
              <div key={label} className="flex flex-col items-center gap-0.5">
                <span className="text-xs text-gray-500 font-medium">{label}</span>
                <span className="text-lg font-bold text-sky-950">{val}</span>
              </div>
            ))}
          </div>

          {/* Actions */}
          <div className="flex items-center gap-2 ml-auto">
            <button
              onClick={() => setRateCardOpen(true)}
              className="px-5 py-2 bg-blue-600 text-white text-sm font-semibold rounded-full hover:bg-blue-700 transition-colors whitespace-nowrap"
            >
              Lihat Rate Card
            </button>
            <SaveDropdown creatorId={creator.id} savedIds={savedIds} onSave={onSave} />
            <input
              type="checkbox"
              checked={isChecked}
              onChange={() => onCheck(creator.id)}
              className="w-4 h-4 rounded border-gray-300 accent-blue-600 cursor-pointer"
            />
          </div>
        </div>

        {/* Content grid */}
        <div className="grid grid-cols-4 gap-1 px-1 pb-1">
          {creator.recentContent.map((post) => (
            <div key={post.id} className="relative aspect-video bg-gray-100 rounded-xl overflow-hidden group">
              <img src={post.imageUrl} alt="konten" className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
              {post.type === "video" && (
                <div className="absolute top-2 right-2 w-6 h-6 bg-white/80 rounded-md flex items-center justify-center">
                  <Play className="w-3 h-3 text-gray-700 fill-gray-700" />
                </div>
              )}
            </div>
          ))}
        </div>
      </div>

      {/* Rate Card Modal — di luar card, tidak ada clipping */}
      {rateCardOpen && (
        <RateCardModal
          creator={creator}
          onClose={() => setRateCardOpen(false)}
          onContactCreator={handleContactCreator}
        />
      )}

      {/* Chat Modal */}
      {chatOpen && (
        <ChatModal
          creatorId={creator.id}
          creatorName={creator.name}
          creatorAvatar={creator.avatar}
          creatorSub={creator.category}
          onClose={() => setChatOpen(false)}
        />
      )}
    </>
  );
}

// ─────────────────────────────────────────────────────────────
// Creator Card — Grid View
// ─────────────────────────────────────────────────────────────
function CreatorCardGrid({
  creator,
  savedIds,
  checkedIds,
  onSave,
  onCheck,
}: {
  creator: Creator;
  savedIds: Set<number>;
  checkedIds: Set<number>;
  onSave: (id: number, campaign: string) => void;
  onCheck: (id: number) => void;
}) {
  const isChecked = checkedIds.has(creator.id);
  const [rateCardOpen, setRateCardOpen] = useState(false);
  const [chatOpen, setChatOpen] = useState(false);

  const handleContactCreator = () => {
    setRateCardOpen(false);
    setChatOpen(true);
  };

  return (
    <>
      {/*
        FIX: Hapus `overflow-hidden` dari wrapper card (sama seperti CreatorCardList).
        Sebelumnya: className={`bg-white rounded-2xl border overflow-hidden transition-colors ...`}
        Sesudah   : className={`bg-white rounded-2xl border transition-colors ...`}
      */}
      <div className={`bg-white rounded-2xl border transition-colors ${isChecked ? "border-blue-400 bg-blue-50/30" : "border-gray-200"}`}>
        {/* Top row */}
        <div className="flex flex-wrap items-center gap-4 px-5 py-4">
          {/* Avatar + Info */}
          <div className="flex items-center gap-3 min-w-0">
            <img src={creator.avatar} alt={creator.name} className="w-16 h-16 rounded-full object-cover shrink-0" />
            <div className="flex flex-col gap-1 min-w-0">
              <div className="flex items-center gap-1.5">
                <span className="text-base font-bold text-gray-900 whitespace-nowrap">{creator.name}</span>
                <VerifiedBadge />
              </div>
              <span className="text-xs text-gray-500">{creator.handle}</span>
              <div className="flex items-center gap-1">
                <span className="text-xs text-gray-500">{creator.location}</span>
                <span className="w-1 h-1 bg-gray-400 rounded-full inline-block" />
                <span className="text-xs text-gray-500">{creator.category}</span>
              </div>
              <div className="flex items-center gap-1 mt-0.5">
                {creator.platformIcons.map((p) => <PlatformBadge key={p} platform={p} />)}
              </div>
            </div>
          </div>

          {/* Stats */}
          <div className="flex items-center gap-8 ml-4">
            {[
              { label: "Followers", val: creator.followers },
              { label: "Engagement", val: creator.engagement },
              { label: "Avg Views", val: creator.avgViews },
            ].map(({ label, val }) => (
              <div key={label} className="flex flex-col items-center gap-0.5">
                <span className="text-xs text-gray-500 font-medium">{label}</span>
                <span className="text-lg font-bold text-sky-950">{val}</span>
              </div>
            ))}
          </div>

          {/* Actions */}
          <div className="flex items-center gap-2 ml-auto">
            <button
              onClick={() => setRateCardOpen(true)}
              className="px-5 py-2 bg-blue-600 text-white text-sm font-semibold rounded-full hover:bg-blue-700 transition-colors whitespace-nowrap"
            >
              Lihat Rate Card
            </button>
            <SaveDropdown creatorId={creator.id} savedIds={savedIds} onSave={onSave} />
            <input
              type="checkbox"
              checked={isChecked}
              onChange={() => onCheck(creator.id)}
              className="w-4 h-4 rounded border-gray-300 accent-blue-600 cursor-pointer"
            />
          </div>
        </div>

        {/* Content grid */}
        <div className="grid grid-cols-4 gap-1 px-1 pb-1">
          {creator.recentContent.map((post) => (
            <div key={post.id} className="relative aspect-video bg-gray-100 rounded-xl overflow-hidden group">
              <img src={post.imageUrl} alt="konten" className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
              {post.type === "video" && (
                <div className="absolute top-2 right-2 w-6 h-6 bg-white/80 rounded-md flex items-center justify-center">
                  <Play className="w-3 h-3 text-gray-700 fill-gray-700" />
                </div>
              )}
            </div>
          ))}
        </div>
      </div>

      {/* Rate Card Modal */}
      {rateCardOpen && (
        <RateCardModal
          creator={creator}
          onClose={() => setRateCardOpen(false)}
          onContactCreator={handleContactCreator}
        />
      )}

      {/* Chat Modal */}
      {chatOpen && (
        <ChatModal
          creatorId={creator.id}
          creatorName={creator.name}
          creatorAvatar={creator.avatar}
          creatorSub={creator.category}
          onClose={() => setChatOpen(false)}
        />
      )}
    </>
  );
}



// ─────────────────────────────────────────────
// Smart Matching Tab
// ─────────────────────────────────────────────
function SmartMatchingTab() {
  const [form, setForm] = useState({
    campaignName: "",
    industry: "",
    criteria: "",
    ageFrom: "",
    ageTo: "",
    location: "",
    gender: "",
    instagram: false,
    tiktok: false,
  });
  const [loading, setLoading] = useState(false);
  const [results, setResults] = useState<Creator[]>([]);
  const [error, setError] = useState<string | null>(null);
  const [submitted, setSubmitted] = useState(false);

  const handleMatch = async () => {
    setLoading(true);
    setError(null);
    setSubmitted(false);
    try {
      // Simulasi Smart Matching: fetch creators biasa sebagai "hasil AI"
      const { fetchCreators } = await import("@/services/searchService");
      const res = await fetchCreators({ limit: 6 });
      setResults(res.data);
      setSubmitted(true);
    } catch (err: unknown) {
      setError(err instanceof Error ? err.message : "Gagal melakukan matching");
    } finally {
      setLoading(false);
    }
  };

  const NICHE_OPTIONS = ["Fashion", "Food & Beverage", "Gaming", "Beauty", "Lifestyle", "Tech", "Finance", "Travel", "Sports", "Education"];
  const LOCATION_OPTIONS = ["Jakarta", "Bandung", "Surabaya", "Yogyakarta", "Bali", "Medan", "Makassar"];
  const GENDER_OPTIONS = ["Male", "Female", "All"];

  return (
    <div className="space-y-6">
      {/* Form */}
      <div className="bg-white rounded-2xl border border-gray-200 p-6">
        <h2 className="text-base font-bold text-gray-900 mb-5">
          Informasi Bisnis <span className="text-lg">🎯</span>
        </h2>

        <div className="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          {/* Campaign Name */}
          <div>
            <label className="block text-xs font-medium text-gray-700 mb-1.5">Nama Kampanye</label>
            <input
              value={form.campaignName}
              onChange={(e) => setForm({ ...form, campaignName: e.target.value })}
              placeholder="Masukkan nama kampanye"
              className="w-full px-3.5 py-2.5 border border-gray-200 rounded-xl text-sm text-gray-700 placeholder-gray-400 focus:outline-none focus:border-blue-400"
            />
          </div>
          {/* Industry */}
          <div>
            <label className="block text-xs font-medium text-gray-700 mb-1.5">Industry/Niche</label>
            <select
              value={form.industry}
              onChange={(e) => setForm({ ...form, industry: e.target.value })}
              className="w-full px-3.5 py-2.5 border border-gray-200 rounded-xl text-sm text-gray-700 focus:outline-none focus:border-blue-400 bg-white"
            >
              <option value="">Masukkan Industry/niche</option>
              {NICHE_OPTIONS.map((n) => <option key={n} value={n}>{n}</option>)}
            </select>
          </div>
        </div>

        {/* Criteria */}
        <div className="mb-5">
          <label className="block text-xs font-medium text-gray-700 mb-1.5">Kriteria Influencer</label>
          <textarea
            value={form.criteria}
            onChange={(e) => setForm({ ...form, criteria: e.target.value })}
            placeholder="Jelaskan produk Anda secara detail, bahan utama, atau siapa yang paling cocok menggunakannya"
            rows={3}
            className="w-full px-3.5 py-2.5 border border-gray-200 rounded-xl text-sm text-gray-700 placeholder-gray-400 focus:outline-none focus:border-blue-400 resize-none"
          />
        </div>

        {/* Sasaran Pasar */}
        <h3 className="text-sm font-semibold text-gray-800 mb-3">Sasaran Pasar</h3>
        <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          {/* Age */}
          <div>
            <label className="block text-xs font-medium text-gray-700 mb-1.5">Usia Pelanggan</label>
            <div className="flex gap-2 items-center">
              <input
                type="number" min={13} max={65}
                value={form.ageFrom}
                onChange={(e) => setForm({ ...form, ageFrom: e.target.value })}
                placeholder="Dari usia"
                className="flex-1 px-3 py-2.5 border border-gray-200 rounded-xl text-sm text-gray-700 focus:outline-none focus:border-blue-400"
              />
              <span className="text-gray-400 text-xs">–</span>
              <input
                type="number" min={13} max={65}
                value={form.ageTo}
                onChange={(e) => setForm({ ...form, ageTo: e.target.value })}
                placeholder="Hingga usia"
                className="flex-1 px-3 py-2.5 border border-gray-200 rounded-xl text-sm text-gray-700 focus:outline-none focus:border-blue-400"
              />
            </div>
          </div>
          {/* Location */}
          <div>
            <label className="block text-xs font-medium text-gray-700 mb-1.5">Lokasi Target</label>
            <select
              value={form.location}
              onChange={(e) => setForm({ ...form, location: e.target.value })}
              className="w-full px-3.5 py-2.5 border border-gray-200 rounded-xl text-sm text-gray-700 focus:outline-none focus:border-blue-400 bg-white"
            >
              <option value="">Pilih lokasi target</option>
              {LOCATION_OPTIONS.map((l) => <option key={l} value={l}>{l}</option>)}
            </select>
          </div>
          {/* Gender */}
          <div>
            <label className="block text-xs font-medium text-gray-700 mb-1.5">Jenis Kelamin Pelanggan</label>
            <select
              value={form.gender}
              onChange={(e) => setForm({ ...form, gender: e.target.value })}
              className="w-full px-3.5 py-2.5 border border-gray-200 rounded-xl text-sm text-gray-700 focus:outline-none focus:border-blue-400 bg-white"
            >
              <option value="">Pilih jenis kelamin pelanggan</option>
              {GENDER_OPTIONS.map((g) => <option key={g} value={g}>{g}</option>)}
            </select>
          </div>
        </div>

        {/* Platform */}
        <div className="mb-5">
          <label className="block text-xs font-medium text-gray-700 mb-2">Platform</label>
          <div className="flex gap-4">
            {(["Instagram", "TikTok"] as const).map((p) => {
              const key = p.toLowerCase() as "instagram" | "tiktok";
              return (
                <label key={p} className="flex items-center gap-2 cursor-pointer">
                  <input
                    type="checkbox"
                    checked={form[key]}
                    onChange={(e) => setForm({ ...form, [key]: e.target.checked })}
                    className="w-4 h-4 accent-blue-600"
                  />
                  <span className="text-sm text-gray-700">{p}</span>
                </label>
              );
            })}
          </div>
        </div>

        {/* Submit */}
        <div className="flex justify-center">
          <button
            onClick={handleMatch}
            disabled={loading}
            className="flex items-center gap-2 px-6 py-2.5 bg-blue-600 text-white text-sm font-semibold rounded-full hover:bg-blue-700 transition-colors disabled:opacity-60"
          >
            {loading ? (
              <Loader2 className="w-4 h-4 animate-spin" />
            ) : (
              <Sparkles className="w-4 h-4" />
            )}
            Matching with AI
            <span className="flex items-center gap-1 bg-blue-500 rounded-full px-2 py-0.5 text-xs">
              <span>⚡</span> 10
            </span>
          </button>
        </div>
      </div>

      {/* Error */}
      {error && (
        <div className="flex items-center gap-3 p-4 bg-red-50 border border-red-200 rounded-2xl text-red-600 text-sm">
          <AlertCircle className="w-4 h-4 shrink-0" />
          {error}
        </div>
      )}

      {/* Results */}
      {loading && (
        <div className="space-y-4">
          {[1, 2, 3].map((i) => <CreatorCardSkeleton key={i} />)}
        </div>
      )}

      {submitted && !loading && results.length > 0 && (
        <div className="space-y-4">
          <p className="text-sm text-gray-500 font-medium">
            {results.length} kreator cocok ditemukan AI
          </p>
          {results.map((c) => (
            <CreatorCardList
              key={c.id}
              creator={c}
              savedIds={new Set()}
              checkedIds={new Set()}
              onSave={() => { }}
              onCheck={() => { }}
            />
          ))}
        </div>
      )}
    </div>
  );
}

// ─────────────────────────────────────────────
// MAIN PAGE
// ─────────────────────────────────────────────

const FOLLOWER_OPTIONS = [
  { label: "Nano (< 10K)", value: "nano" },
  { label: "Micro (10K–100K)", value: "micro" },
  { label: "Macro (100K–1M)", value: "macro" },
  { label: "Mega (> 1M)", value: "mega" },
];

const ENGAGEMENT_OPTIONS = [
  { label: "Rendah (< 1%)", value: "low" },
  { label: "Sedang (1–3%)", value: "medium" },
  { label: "Tinggi (> 3%)", value: "high" },
];

const NICHE_OPTIONS = [
  { label: "Gaming", value: "gamer" },
  { label: "Lifestyle", value: "lifestyle" },
  { label: "Beauty", value: "beauty" },
  { label: "Edukasi", value: "edukasi" },
  { label: "Entertainer", value: "entertainer" },
];

const GENDER_OPTIONS = [
  { label: "Pria", value: "male" },
  { label: "Wanita", value: "female" },
];

export default function SearchPage() {
  const [activeTab, setActiveTab] = useState<"search" | "smart">("search");
  const [platform, setPlatform] = useState<"instagram" | "tiktok">("instagram");
  const [query, setQuery] = useState("");
  const [inputValue, setInputValue] = useState("");
  const [viewMode, setViewMode] = useState<"list" | "grid">("list");

  // Filters
  const [followers, setFollowers] = useState("");
  const [engagement, setEngagement] = useState("");
  const [niche, setNiche] = useState("");

  // Data state
  const [creators, setCreators] = useState<Creator[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [total, setTotal] = useState(0);
  const [page, setPage] = useState(1);
  const [totalPages, setTotalPages] = useState(1);
  const LIMIT = 6;

  // UI state
  const [savedIds, setSavedIds] = useState<Set<number>>(new Set());
  const [checkedIds, setCheckedIds] = useState<Set<number>>(new Set());
  const [showCompare, setShowCompare] = useState(false);

  // ── Fetch ──────────────────────────────────
  const loadCreators = useCallback(async (p: number = 1) => {
    setLoading(true);
    setError(null);
    try {
      const res = await fetchCreators({
        q: query,
        platform,
        followers: followers as "nano" | "micro" | "macro" | "mega" | "",
        engagement: engagement as "low" | "medium" | "high" | "",
        niche,
        page: p,
        limit: LIMIT,
      });
      setCreators(res.data);
      setTotal(res.meta.total);
      setPage(res.meta.page);
      setTotalPages(res.meta.totalPages);
    } catch (err: unknown) {
      setError(err instanceof Error ? err.message : "Gagal memuat data kreator");
    } finally {
      setLoading(false);
    }
  }, [query, platform, followers, engagement, niche]);

  useEffect(() => {
    if (activeTab === "search") {
      loadCreators(1);
    }
  }, [loadCreators, activeTab]);

  // ── Handlers ───────────────────────────────
  const handleSearch = () => {
    setQuery(inputValue);
  };

  const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
    if (e.key === "Enter") handleSearch();
  };

  const handleSave = (id: number, _campaign: string) => {
    setSavedIds((prev) => {
      const next = new Set(prev);
      if (next.has(id)) next.delete(id); else next.add(id);
      return next;
    });
  };

  const handleCheck = (id: number) => {
    setCheckedIds((prev) => {
      const next = new Set(prev);
      if (next.has(id)) {
        next.delete(id);
      } else if (next.size < 2) {
        next.add(id);
      }
      return next;
    });
  };

  const handlePlatform = (p: "instagram" | "tiktok") => {
    setPlatform(p);
    setPage(1);
  };

  // ── Render ─────────────────────────────────
  return (
    <div className="flex min-h-screen bg-[#EBF3FB]">
      <Sidebar />

      <div className="flex-1 flex flex-col min-w-0">
        <Topbar />

        <main className="flex-1 overflow-auto">
          {/* Tab header */}
          <div className="bg-white border-b border-gray-200 px-6 md:px-8">
            <div className="flex items-center gap-6">
              {(["search", "smart"] as const).map((tab) => (
                <button
                  key={tab}
                  onClick={() => setActiveTab(tab)}
                  className={`py-4 text-sm font-semibold border-b-2 transition-colors ${activeTab === tab
                    ? "border-blue-600 text-blue-600"
                    : "border-transparent text-gray-500 hover:text-gray-700"
                    }`}
                >
                  {tab === "search" ? "Search" : "Smart Matching"}
                </button>
              ))}
            </div>
          </div>

          <div className="px-6 md:px-8 py-6 space-y-5 max-w-screen-xl mx-auto w-full">

            {/* ── Smart Matching Tab ── */}
            {activeTab === "smart" && <SmartMatchingTab />}

            {/* ── Search Tab ── */}
            {activeTab === "search" && (
              <>
                <h1 className="text-2xl font-bold text-gray-900">Temukan Influencer</h1>

                {/* Platform toggle */}
                <div className="flex justify-center">
                  <div className="flex bg-gray-100 rounded-full p-1 gap-1">
                    {(["instagram", "tiktok"] as const).map((p) => (
                      <button
                        key={p}
                        onClick={() => handlePlatform(p)}
                        className={`px-5 py-1.5 rounded-full text-sm font-semibold capitalize transition-colors ${platform === p
                          ? "bg-sky-950 text-white shadow-sm"
                          : "text-gray-500 hover:text-gray-700"
                          }`}
                      >
                        {p === "instagram" ? "Instagram" : "TikTok"}
                      </button>
                    ))}
                  </div>
                </div>

                {/* Search bar */}
                <div className="bg-white rounded-2xl border border-gray-200 px-4 py-3 flex items-center gap-3">
                  <Search className="w-5 h-5 text-gray-400 shrink-0" />
                  <input
                    type="text"
                    value={inputValue}
                    onChange={(e) => setInputValue(e.target.value)}
                    onKeyDown={handleKeyDown}
                    placeholder="Cari berdasarkan nama, nama pengguna, atau kata kunci"
                    className="flex-1 text-sm text-gray-700 placeholder-gray-400 bg-transparent outline-none"
                  />
                  <button
                    onClick={handleSearch}
                    className="px-5 py-2 bg-blue-600 text-white text-sm font-semibold rounded-xl hover:bg-blue-700 transition-colors shrink-0"
                  >
                    Search
                  </button>
                </div>

                {/* Filters */}
                <div className="flex flex-wrap gap-2">
                  <FilterDropdown label="Followers" options={FOLLOWER_OPTIONS} value={followers} onChange={setFollowers} />
                  <FilterDropdown label="Engagement" options={ENGAGEMENT_OPTIONS} value={engagement} onChange={setEngagement} />
                  <FilterDropdown label="Gender" options={GENDER_OPTIONS} value="" onChange={() => { }} />
                  <FilterDropdown label="Niche" options={NICHE_OPTIONS} value={niche} onChange={setNiche} />
                </div>

                {/* Sort + View toggle + Compare */}
                <div className="flex items-center justify-between">
                  <div className="flex items-center gap-3">
                    {!loading && !error && (
                      <span className="text-sm text-gray-500">
                        <span className="font-semibold text-gray-800">{total}</span> creators found
                      </span>
                    )}
                    <button className="flex items-center gap-1 text-sm text-gray-600 font-medium hover:text-gray-800">
                      Sort by <ChevronDown className="w-4 h-4" />
                    </button>
                  </div>
                  <div className="flex items-center gap-2">
                    {/* View toggle */}
                    <button
                      onClick={() => setViewMode("list")}
                      className={`p-2 rounded-lg transition-colors ${viewMode === "list" ? "bg-blue-100 text-blue-600" : "text-gray-400 hover:text-gray-600"}`}
                    >
                      <List className="w-4 h-4" />
                    </button>
                    <button
                      onClick={() => setViewMode("grid")}
                      className={`p-2 rounded-lg transition-colors ${viewMode === "grid" ? "bg-blue-100 text-blue-600" : "text-gray-400 hover:text-gray-600"}`}
                    >
                      <LayoutGrid className="w-4 h-4" />
                    </button>
                    {/* Compare button */}
                    <button
                      onClick={() => checkedIds.size === 2 && setShowCompare(true)}
                      className={`px-4 py-2 rounded-xl text-sm font-semibold transition-colors ${checkedIds.size === 2
                        ? "bg-blue-600 text-white hover:bg-blue-700"
                        : "bg-gray-100 text-gray-400 cursor-not-allowed"
                        }`}
                    >
                      Compare ({checkedIds.size})
                    </button>
                  </div>
                </div>

                {/* ── Loading ── */}
                {loading && (
                  <div className={viewMode === "grid" ? "grid grid-cols-1 sm:grid-cols-2 gap-4" : "space-y-4"}>
                    {Array.from({ length: LIMIT }).map((_, i) =>
                      viewMode === "grid" ? <GridCardSkeleton key={i} /> : <CreatorCardSkeleton key={i} />
                    )}
                  </div>
                )}

                {/* ── Error ── */}
                {!loading && error && (
                  <div className="flex flex-col items-center gap-4 py-16">
                    <div className="w-16 h-16 rounded-full bg-red-100 flex items-center justify-center">
                      <AlertCircle className="w-8 h-8 text-red-500" />
                    </div>
                    <div className="text-center">
                      <h3 className="text-base font-semibold text-gray-800 mb-1">Gagal Memuat Data</h3>
                      <p className="text-sm text-gray-500 mb-4">{error}</p>
                      <button
                        onClick={() => loadCreators(1)}
                        className="flex items-center gap-2 mx-auto px-5 py-2.5 bg-blue-600 text-white text-sm font-semibold rounded-full hover:bg-blue-700 transition-colors"
                      >
                        <RefreshCw className="w-4 h-4" /> Coba Lagi
                      </button>
                    </div>
                  </div>
                )}

                {/* ── Empty ── */}
                {!loading && !error && creators.length === 0 && (
                  <div className="flex flex-col items-center gap-3 py-16 text-center">
                    <div className="w-16 h-16 rounded-full bg-gray-100 flex items-center justify-center text-3xl">🔍</div>
                    <h3 className="text-base font-semibold text-gray-800">Tidak Ada Hasil</h3>
                    <p className="text-sm text-gray-500">Coba ubah kata kunci atau filter pencarian</p>
                  </div>
                )}

                {/* ── Results ── */}
                {!loading && !error && creators.length > 0 && (
                  <>
                    {viewMode === "list" ? (
                      <div className="space-y-4">
                        {creators.map((c) => (
                          <CreatorCardList
                            key={c.id}
                            creator={c}
                            savedIds={savedIds}
                            checkedIds={checkedIds}
                            onSave={handleSave}
                            onCheck={handleCheck}
                          />
                        ))}
                      </div>
                    ) : (
                      <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        {creators.map((c) => (
                          <CreatorCardGrid
                            key={c.id}
                            creator={c}
                            savedIds={savedIds}
                            checkedIds={checkedIds}
                            onSave={handleSave}
                            onCheck={handleCheck}
                          />
                        ))}
                      </div>
                    )}

                    {/* Pagination */}
                    {totalPages > 1 && (
                      <div className="flex items-center justify-center gap-2 pt-4">
                        <button
                          onClick={() => loadCreators(page - 1)}
                          disabled={page <= 1}
                          className="px-4 py-2 text-sm font-medium rounded-xl border border-gray-200 text-gray-600 hover:bg-gray-50 disabled:opacity-40 disabled:cursor-not-allowed"
                        >
                          ← Sebelumnya
                        </button>
                        {Array.from({ length: totalPages }, (_, i) => i + 1).map((p) => (
                          <button
                            key={p}
                            onClick={() => loadCreators(p)}
                            className={`w-9 h-9 rounded-xl text-sm font-semibold transition-colors ${p === page
                              ? "bg-blue-600 text-white"
                              : "border border-gray-200 text-gray-600 hover:bg-gray-50"
                              }`}
                          >
                            {p}
                          </button>
                        ))}
                        <button
                          onClick={() => loadCreators(page + 1)}
                          disabled={page >= totalPages}
                          className="px-4 py-2 text-sm font-medium rounded-xl border border-gray-200 text-gray-600 hover:bg-gray-50 disabled:opacity-40 disabled:cursor-not-allowed"
                        >
                          Berikutnya →
                        </button>
                      </div>
                    )}
                  </>
                )}
              </>
            )}
          </div>
        </main>
      </div>

      {/* Compare Modal */}
      {showCompare && <CompareModal onClose={() => setShowCompare(false)} />}
    </div>
  );
}
````

## File: capstone_frontend/src/components/budget/Step1InputData.tsx
````typescript
"use client";
// FILE: src/components/budget/Step1InputData.tsx

import type { CampaignFormData, CampaignFormErrors } from "@/types";
import { Coins } from "lucide-react";

const INDUSTRY_OPTIONS = [
  "Beauty & Skincare", "Fashion & Apparel", "Food & Beverage",
  "Technology", "Health & Wellness", "Gaming", "Travel",
  "Finance", "Education", "Lifestyle",
];

const LOKASI_OPTIONS = [
  "Seluruh Indonesia", "Jakarta", "Bandung", "Surabaya",
  "Medan", "Makassar", "Yogyakarta", "Bali",
];

const JENIS_KELAMIN_OPTIONS = [
  { value: "semua", label: "Semua" },
  { value: "pria", label: "Pria" },
  { value: "wanita", label: "Wanita" },
];

const TUJUAN_OPTIONS = [
  "Brand Awareness", "Meningkatkan Penjualan", "Engagement",
  "Product Launch", "Follower Growth",
];

interface Step1Props {
  form: CampaignFormData;
  errors: CampaignFormErrors;
  onChange: (updated: Partial<CampaignFormData>) => void;
  onNext: () => void;
  loading?: boolean;
}

/** Helper: class untuk input yang error */
function inputCls(hasError: boolean) {
  return `w-full px-3.5 py-2.5 border rounded-lg text-sm placeholder-gray-400 focus:outline-none focus:ring-2 transition-colors ${
    hasError
      ? "border-red-400 focus:ring-red-400 bg-red-50"
      : "border-gray-200 focus:ring-blue-500 focus:border-transparent"
  }`;
}

/** Helper: pesan error */
function ErrorMsg({ msg }: { msg?: string }) {
  if (!msg) return null;
  return <p className="mt-1 text-xs text-red-500 font-medium">{msg}</p>;
}

export default function Step1InputData({ form, errors, onChange, onNext, loading }: Step1Props) {
  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    onNext();
  };

  return (
    <form onSubmit={handleSubmit} noValidate className="space-y-6">
      {/* Informasi Bisnis */}
      <div className="bg-white rounded-2xl border border-gray-100 p-6 shadow-sm">
        <h2 className="text-base font-bold text-gray-800 mb-5">Informasi Bisnis</h2>
        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label className="block text-sm font-medium text-gray-700 mb-1.5">
              Nama Kampanye <span className="text-red-500">*</span>
            </label>
            <input
              id="field-namaCampaign"
              type="text"
              placeholder="Masukkan nama kampanye"
              value={form.namaCampaign}
              onChange={(e) => onChange({ namaCampaign: e.target.value })}
              className={inputCls(!!errors.namaCampaign)}
            />
            <ErrorMsg msg={errors.namaCampaign} />
          </div>
          <div>
            <label className="block text-sm font-medium text-gray-700 mb-1.5">
              Industry/Niche <span className="text-red-500">*</span>
            </label>
            <select
              id="field-industryNiche"
              value={form.industryNiche}
              onChange={(e) => onChange({ industryNiche: e.target.value })}
              className={inputCls(!!errors.industryNiche)}
            >
              <option value="">Masukkan industry/niche</option>
              {INDUSTRY_OPTIONS.map((o) => <option key={o} value={o}>{o}</option>)}
            </select>
            <ErrorMsg msg={errors.industryNiche} />
          </div>
        </div>
        <div className="mt-4">
          <label className="block text-sm font-medium text-gray-700 mb-1.5">
            Deskripsi Produk <span className="text-red-500">*</span>
          </label>
          <textarea
            id="field-deskripsiProduk"
            placeholder="Jelaskan produk Anda secara detail, bahan utama, atau siapa yang paling cocok menggunakannya (minimal 20 karakter)"
            value={form.deskripsiProduk}
            onChange={(e) => onChange({ deskripsiProduk: e.target.value })}
            rows={4}
            className={`${inputCls(!!errors.deskripsiProduk)} resize-none`}
          />
          <div className="flex items-center justify-between mt-1">
            <ErrorMsg msg={errors.deskripsiProduk} />
            <span className={`text-xs ml-auto ${form.deskripsiProduk.length < 20 ? "text-gray-400" : "text-green-500"}`}>
              {form.deskripsiProduk.length}/20 min
            </span>
          </div>
        </div>
      </div>

      {/* Sasaran Pasar */}
      <div className="bg-white rounded-2xl border border-gray-100 p-6 shadow-sm">
        <h2 className="text-base font-bold text-gray-800 mb-5">Sasaran Pasar</h2>
        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label className="block text-sm font-medium text-gray-700 mb-1.5">
              Usia Pelanggan <span className="text-red-500">*</span>
            </label>
            <div className="flex items-center gap-2">
              <div className="flex-1">
                <input
                  id="field-usiaDari"
                  type="number"
                  placeholder="Dari usia"
                  value={form.usiaDari}
                  onChange={(e) => onChange({ usiaDari: e.target.value ? Number(e.target.value) : "" })}
                  min={13}
                  max={80}
                  className={inputCls(!!errors.usiaDari || !!errors.usiaRange)}
                />
              </div>
              <span className="text-gray-400 shrink-0">–</span>
              <div className="flex-1">
                <input
                  id="field-usiaHingga"
                  type="number"
                  placeholder="Hingga usia"
                  value={form.usiaHingga}
                  onChange={(e) => onChange({ usiaHingga: e.target.value ? Number(e.target.value) : "" })}
                  min={13}
                  max={80}
                  className={inputCls(!!errors.usiaHingga || !!errors.usiaRange)}
                />
              </div>
            </div>
            <ErrorMsg msg={errors.usiaDari || errors.usiaHingga || errors.usiaRange} />
          </div>
          <div>
            <label className="block text-sm font-medium text-gray-700 mb-1.5">
              Lokasi Target <span className="text-red-500">*</span>
            </label>
            <select
              id="field-lokasiTarget"
              value={form.lokasiTarget}
              onChange={(e) => onChange({ lokasiTarget: e.target.value })}
              className={inputCls(!!errors.lokasiTarget)}
            >
              <option value="">Pilih lokasi target</option>
              {LOKASI_OPTIONS.map((o) => <option key={o} value={o}>{o}</option>)}
            </select>
            <ErrorMsg msg={errors.lokasiTarget} />
          </div>
          <div>
            <label className="block text-sm font-medium text-gray-700 mb-1.5">
              Jenis Kelamin Pelanggan <span className="text-red-500">*</span>
            </label>
            <select
              id="field-jenisKelamin"
              value={form.jenisKelamin}
              onChange={(e) => onChange({ jenisKelamin: e.target.value })}
              className={inputCls(!!errors.jenisKelamin)}
            >
              <option value="">Pilih jenis kelamin pelanggan</option>
              {JENIS_KELAMIN_OPTIONS.map((o) => (
                <option key={o.value} value={o.value}>{o.label}</option>
              ))}
            </select>
            <ErrorMsg msg={errors.jenisKelamin} />
          </div>
          <div>
            <label className="block text-sm font-medium text-gray-700 mb-1.5">
              Tujuan Kampanye <span className="text-red-500">*</span>
            </label>
            <select
              id="field-tujuanCampaign"
              value={form.tujuanCampaign}
              onChange={(e) => onChange({ tujuanCampaign: e.target.value })}
              className={inputCls(!!errors.tujuanCampaign)}
            >
              <option value="">Pilih tujuan kampanye</option>
              {TUJUAN_OPTIONS.map((o) => <option key={o} value={o}>{o}</option>)}
            </select>
            <ErrorMsg msg={errors.tujuanCampaign} />
          </div>
        </div>
      </div>

      {/* Anggaran & Platform */}
      <div className="bg-white rounded-2xl border border-gray-100 p-6 shadow-sm">
        <h2 className="text-base font-bold text-gray-800 mb-5">Anggaran &amp; Platform</h2>
        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label className="block text-sm font-medium text-gray-700 mb-1.5">
              Total Anggaran (Rp) <span className="text-red-500">*</span>
            </label>
            <input
              id="field-totalAnggaran"
              type="text"
              placeholder="Masukkan total anggaran"
              value={form.totalAnggaran}
              onChange={(e) => onChange({ totalAnggaran: e.target.value })}
              className={inputCls(!!errors.totalAnggaran)}
            />
            <ErrorMsg msg={errors.totalAnggaran} />
          </div>
          <div>
            <label className="block text-sm font-medium text-gray-700 mb-1.5">
              Durasi Kampanye <span className="text-red-500">*</span>
            </label>
            <div className="flex items-center gap-2">
              <div className="flex-1">
                <input
                  id="field-tanggalMulai"
                  type="date"
                  value={form.tanggalMulai}
                  onChange={(e) => onChange({ tanggalMulai: e.target.value })}
                  className={inputCls(!!errors.tanggalMulai || !!errors.tanggalRange)}
                />
              </div>
              <span className="text-gray-400 shrink-0 text-sm">to</span>
              <div className="flex-1">
                <input
                  id="field-tanggalSelesai"
                  type="date"
                  value={form.tanggalSelesai}
                  onChange={(e) => onChange({ tanggalSelesai: e.target.value })}
                  className={inputCls(!!errors.tanggalSelesai || !!errors.tanggalRange)}
                />
              </div>
            </div>
            <ErrorMsg msg={errors.tanggalMulai || errors.tanggalSelesai || errors.tanggalRange} />
          </div>
        </div>

        <div className="mt-4">
          <label className="block text-sm font-medium text-gray-700 mb-2">
            Platform <span className="text-red-500">*</span>
          </label>
          <div className="flex gap-6">
            {(["instagram", "tiktok"] as const).map((p) => (
              <label key={p} className="flex items-center gap-2 cursor-pointer">
                <input
                  id={p === "instagram" ? "field-platform" : undefined}
                  type="checkbox"
                  checked={form.platform[p]}
                  onChange={(e) =>
                    onChange({ platform: { ...form.platform, [p]: e.target.checked } })
                  }
                  className="w-4 h-4 rounded border-gray-300 accent-blue-600"
                />
                <span className="text-sm text-gray-700">
                  {p === "instagram" ? "Instagram" : "TikTok"}
                </span>
              </label>
            ))}
          </div>
          <ErrorMsg msg={errors.platform} />
        </div>
      </div>

      {/* Submit */}
      <div className="flex justify-center">
        <button
          type="submit"
          disabled={loading}
          className="flex items-center gap-2 px-8 py-3 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700 transition-colors disabled:opacity-60 disabled:cursor-not-allowed"
        >
          {loading ? (
            <span className="w-4 h-4 border-2 border-white border-t-transparent rounded-full animate-spin" />
          ) : (
            <Coins className="w-4 h-4" />
          )}
          Generate Strategy
          <span className="flex items-center gap-1 bg-blue-500 px-2 py-0.5 rounded-full text-xs">
            <span>✦</span> 40
          </span>
        </button>
      </div>
    </form>
  );
}
````

## File: capstone_frontend/src/components/budget/Step2Strategy.tsx
````typescript
"use client";
// FILE: src/components/budget/Step2Strategy.tsx

import type { Strategy, CampaignFormData } from "@/types";

interface StrategyCardProps {
  strategy: Strategy;
  onPilih: () => void;
  localContent: { ig: { video: number; story: number }; tt: { video: number; story: number } };
  onContentChange: (
    platform: "ig" | "tt",
    field: "video" | "story",
    value: number
  ) => void;
  checkedItems: { boost: boolean; owning: boolean; yellowCart: boolean };
  onCheckChange: (field: "boost" | "owning" | "yellowCart") => void;
}

function StrategyCard({
  strategy,
  onPilih,
  localContent,
  onContentChange,
  checkedItems,
  onCheckChange,
}: StrategyCardProps) {
  const formatRp = (n: number) =>
    new Intl.NumberFormat("id-ID", { style: "decimal" }).format(n);

  return (
    <div className="bg-white border border-gray-200 rounded-2xl p-6 flex flex-col gap-5 shadow-sm hover:shadow-md transition-shadow">
      <div className="text-center">
        <h3 className="text-lg font-bold text-gray-900">{strategy.name}</h3>
        <p className="text-sm text-gray-500">{strategy.tagline}</p>
      </div>

      {/* Daftar Belanja */}
      <div>
        <h4 className="text-sm font-bold text-gray-800 mb-3">Daftar Belanja</h4>
        <div className="space-y-3">
          <div>
            <p className="text-xs text-gray-500 mb-1.5">Jumlah Konten Instagram</p>
            <div className="flex gap-2">
              {(["video", "story"] as const).map((f) => (
                <input
                  key={f}
                  type="number"
                  min={0}
                  value={localContent.ig[f]}
                  onChange={(e) => onContentChange("ig", f, Number(e.target.value))}
                  placeholder={`Jumlah ${f}`}
                  className="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
                />
              ))}
            </div>
          </div>
          <div>
            <p className="text-xs text-gray-500 mb-1.5">Jumlah Konten TikTok</p>
            <div className="flex gap-2">
              {(["video", "story"] as const).map((f) => (
                <input
                  key={f}
                  type="number"
                  min={0}
                  value={localContent.tt[f]}
                  onChange={(e) => onContentChange("tt", f, Number(e.target.value))}
                  placeholder={`Jumlah ${f}`}
                  className="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
                />
              ))}
            </div>
          </div>
        </div>

        {/* Checkbox items */}
        <div className="mt-3 space-y-1.5">
          <label className="flex items-center gap-2 cursor-pointer">
            <input
              type="checkbox"
              checked={checkedItems.boost}
              onChange={() => onCheckChange("boost")}
              className="w-4 h-4 rounded accent-blue-600"
            />
            <span className="text-sm text-gray-700">
              Boost Code Ads: {formatRp(strategy.daftarBelanja.boostCodeAds)}
            </span>
          </label>
          {strategy.daftarBelanja.owningContent !== null && (
            <label className="flex items-center gap-2 cursor-pointer">
              <input
                type="checkbox"
                checked={checkedItems.owning}
                onChange={() => onCheckChange("owning")}
                className="w-4 h-4 rounded accent-blue-600"
              />
              <span className="text-sm text-gray-700">
                Owning Content: Rp {formatRp(strategy.daftarBelanja.owningContent!)}
              </span>
            </label>
          )}
          {strategy.daftarBelanja.yellowCart && (
            <label className="flex items-center gap-2 cursor-pointer">
              <input
                type="checkbox"
                checked={checkedItems.yellowCart}
                onChange={() => onCheckChange("yellowCart")}
                className="w-4 h-4 rounded accent-blue-600"
              />
              <span className="text-sm text-gray-700">Yellow Cart</span>
            </label>
          )}
        </div>
      </div>

      {/* Yang di Dapat */}
      <div>
        <h4 className="text-sm font-bold text-gray-800 mb-2">Yang di Dapat</h4>
        <ul className="space-y-1">
          <li className="text-sm text-gray-700">• Alokasi: {strategy.yangDiDapat.alokasi}</li>
          <li className="text-sm text-gray-700">• Fee Influencer: Rp {formatRp(strategy.yangDiDapat.feeInfluencer)}</li>
          <li className="text-sm text-gray-700">• Bost Code: Ads: {formatRp(strategy.yangDiDapat.boostCode)}</li>
          {strategy.yangDiDapat.owningContent && (
            <li className="text-sm text-gray-700">• Owning Content:</li>
          )}
          {strategy.yangDiDapat.yellowCart && (
            <li className="text-sm text-gray-700">• Yellow Cart: {formatRp(strategy.yangDiDapat.yellowCart!)}</li>
          )}
        </ul>
      </div>

      {/* Prediksi Hasil */}
      <div>
        <h4 className="text-sm font-bold text-gray-800 mb-2">Prediksi Hasil</h4>
        <ul className="space-y-1">
          <li className="text-sm text-gray-700">• Reach: {strategy.prediksiHasil.reach}</li>
          <li className="text-sm text-gray-700">• Est. Sales: {strategy.prediksiHasil.estSales}</li>
          <li className="text-sm text-gray-700">• ROI Proyeksi: {strategy.prediksiHasil.roiProyeksi}</li>
        </ul>
      </div>

      <button
        onClick={onPilih}
        className="w-full py-2.5 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700 transition-colors mt-auto"
      >
        Pilih
      </button>
    </div>
  );
}

interface Step2Props {
  strategies: Strategy[];
  loading: boolean;
  error: string | null;
  form: CampaignFormData;
  onPilih: (strategyId: string) => void;
}

interface ContentState {
  ig: { video: number; story: number };
  tt: { video: number; story: number };
}

interface CheckState {
  boost: boolean;
  owning: boolean;
  yellowCart: boolean;
}

import { useState } from "react";

export default function Step2Strategy({ strategies, loading, error, form, onPilih }: Step2Props) {
  const [contentStates, setContentStates] = useState<Record<string, ContentState>>({});
  const [checkStates, setCheckStates] = useState<Record<string, CheckState>>({});

  const getContent = (id: string): ContentState =>
    contentStates[id] ?? { ig: { video: 1, story: 1 }, tt: { video: 1, story: 0 } };

  const getChecks = (id: string, s: Strategy): CheckState =>
    checkStates[id] ?? {
      boost: true,
      owning: s.daftarBelanja.owningContent !== null,
      yellowCart: s.daftarBelanja.yellowCart,
    };

  const handleContentChange = (
    id: string,
    platform: "ig" | "tt",
    field: "video" | "story",
    value: number
  ) => {
    setContentStates((prev) => ({
      ...prev,
      [id]: {
        ...getContent(id),
        [platform]: { ...getContent(id)[platform], [field]: value },
      },
    }));
  };

  const handleCheckChange = (id: string, s: Strategy, field: "boost" | "owning" | "yellowCart") => {
    const prev = getChecks(id, s);
    setCheckStates((cs) => ({ ...cs, [id]: { ...prev, [field]: !prev[field] } }));
  };

  if (loading) {
    return (
      <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
        {[1, 2].map((i) => (
          <div key={i} className="bg-white border border-gray-200 rounded-2xl p-6 animate-pulse h-96" />
        ))}
      </div>
    );
  }

  if (error) {
    return (
      <div className="bg-red-50 border border-red-200 rounded-2xl p-8 text-center">
        <p className="text-red-600 font-medium">{error}</p>
        <p className="text-sm text-red-400 mt-1">Coba refresh halaman</p>
      </div>
    );
  }

  return (
    <div className="space-y-4">
      <div className="text-center">
        <h2 className="text-xl font-bold text-gray-900">Rekomendasi Strategi Kampanye</h2>
        <p className="text-sm text-gray-500 mt-1">
          Berdasarkan budget Rp {form.totalAnggaran} dan target audiens.
          <br />Kamu akan dapat:
        </p>
      </div>
      <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
        {strategies.map((s) => (
          <StrategyCard
            key={s.id}
            strategy={s}
            onPilih={() => onPilih(s.id)}
            localContent={getContent(s.id)}
            onContentChange={(p, f, v) => handleContentChange(s.id, p, f, v)}
            checkedItems={getChecks(s.id, s)}
            onCheckChange={(f) => handleCheckChange(s.id, s, f)}
          />
        ))}
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/components/budget/Step3SmartMatching.tsx
````typescript
"use client";
// FILE: src/components/budget/Step3SmartMatching.tsx

import { useState } from "react";
import type { Influencer, InfluencerTier, Strategy } from "@/types";
import { CheckCircle } from "lucide-react";

interface InfluencerCardProps {
  inf: Influencer;
}

function InfluencerCard({ inf }: InfluencerCardProps) {
  return (
    <div className="flex items-center justify-between px-4 py-3 bg-white border border-gray-200 rounded-xl hover:border-blue-300 transition-colors">
      <div className="flex items-center gap-3">
        <img
          src={inf.avatar}
          alt={inf.name}
          className="w-12 h-12 rounded-full object-cover shrink-0"
        />
        <div>
          <div className="flex items-center gap-1.5">
            <span className="text-sm font-semibold text-gray-900">{inf.name}</span>
            {inf.verified && (
              <CheckCircle className="w-4 h-4 text-blue-500 fill-blue-500" />
            )}
          </div>
          <p className="text-xs text-gray-500">{inf.handle}</p>
          <p className="text-xs text-gray-400">{inf.location} · {inf.category}</p>
          <span className="inline-block mt-1 px-2 py-0.5 bg-blue-50 text-blue-700 text-[10px] font-semibold rounded-full">
            Akurasi {inf.akurasi}%
          </span>
        </div>
      </div>
      <div className="flex items-center gap-4 md:gap-6">
        <div className="hidden sm:flex flex-col items-center">
          <span className="text-[10px] text-gray-400">Followers</span>
          <span className="text-sm font-bold text-gray-900">{inf.followers}</span>
        </div>
        <div className="hidden sm:flex flex-col items-center">
          <span className="text-[10px] text-gray-400">Engagement</span>
          <span className="text-sm font-bold text-gray-900">{inf.engagement}</span>
        </div>
        <div className="hidden sm:flex flex-col items-center">
          <span className="text-[10px] text-gray-400">Avg Views</span>
          <span className="text-sm font-bold text-gray-900">{inf.avgViews}</span>
        </div>
        <div className="flex flex-col gap-1.5 shrink-0">
          <button className="px-4 py-1.5 bg-blue-600 text-white text-xs font-semibold rounded-full hover:bg-blue-700 transition-colors whitespace-nowrap">
            Lihat Rate Card
          </button>
          <button className="px-4 py-1.5 border border-gray-300 text-gray-600 text-xs font-medium rounded-full hover:border-blue-400 transition-colors">
            Ubah
          </button>
        </div>
      </div>
    </div>
  );
}

const TABS: InfluencerTier[] = ["Mega", "Mikro", "Nano"];

interface Step3Props {
  strategy: Strategy;
  influencers: Influencer[];
  loading: boolean;
  error: string | null;
  onBack: () => void;
  onNext: () => void;
}

export default function Step3SmartMatching({
  strategy,
  influencers,
  loading,
  error,
  onBack,
  onNext,
}: Step3Props) {
  const [activeTab, setActiveTab] = useState<InfluencerTier>("Mikro");

  const filtered = influencers.filter((i) => i.tier === activeTab);
  const countByTier = (tier: InfluencerTier) => influencers.filter((i) => i.tier === tier).length;

  return (
    <div className="flex flex-col lg:flex-row gap-6">
      {/* Left: Strategy Summary */}
      <div className="lg:w-80 xl:w-96 shrink-0">
        <div className="bg-white border border-gray-200 rounded-2xl p-6 shadow-sm sticky top-24">
          <h3 className="text-base font-bold text-gray-900">{strategy.name}</h3>
          <p className="text-sm text-gray-500 mb-4">{strategy.tagline}</p>

          <h4 className="text-sm font-bold text-gray-800 mb-3">Daftar Belanja</h4>
          <div className="space-y-2.5">
            <div>
              <p className="text-xs text-gray-500 mb-1">Jumlah Konten Instagram</p>
              <div className="flex gap-2">
                <input type="number" defaultValue={strategy.daftarBelanja.instagram.video}
                  className="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="Jumlah video" />
                <input type="number" defaultValue={strategy.daftarBelanja.instagram.story}
                  className="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="Jumlah story" />
              </div>
            </div>
            <div>
              <p className="text-xs text-gray-500 mb-1">Jumlah Konten TikTok</p>
              <div className="flex gap-2">
                <input type="number" defaultValue={strategy.daftarBelanja.tiktok.video}
                  className="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="Jumlah video" />
                <input type="number" defaultValue={strategy.daftarBelanja.tiktok.story}
                  className="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="Jumlah story" />
              </div>
            </div>
          </div>

          {/* Checklist */}
          <div className="mt-3 space-y-1.5">
            <label className="flex items-center gap-2">
              <input type="checkbox" defaultChecked className="accent-blue-600" />
              <span className="text-sm text-gray-700">Boost Code Ads: 5.000.000</span>
            </label>
            {strategy.daftarBelanja.owningContent && (
              <label className="flex items-center gap-2">
                <input type="checkbox" className="accent-blue-600" />
                <span className="text-sm text-gray-700">Owning Content: Rp {new Intl.NumberFormat("id-ID").format(strategy.daftarBelanja.owningContent)}</span>
              </label>
            )}
            {strategy.daftarBelanja.yellowCart && (
              <label className="flex items-center gap-2">
                <input type="checkbox" className="accent-blue-600" />
                <span className="text-sm text-gray-700">Yellow Cart</span>
              </label>
            )}
          </div>

          {/* Yang di Dapat */}
          <div className="mt-4">
            <h4 className="text-sm font-bold text-gray-800 mb-2">Yang di Dapat</h4>
            <ul className="space-y-1 text-sm text-gray-700">
              <li>• Alokasi: {strategy.yangDiDapat.alokasi}</li>
              <li>• Fee Influencer: Rp {new Intl.NumberFormat("id-ID").format(strategy.yangDiDapat.feeInfluencer)}</li>
              <li>• Bost Code: Ads: {new Intl.NumberFormat("id-ID").format(strategy.yangDiDapat.boostCode)}</li>
            </ul>
          </div>

          {/* Prediksi */}
          <div className="mt-4">
            <h4 className="text-sm font-bold text-gray-800 mb-2">Prediksi Hasil</h4>
            <ul className="space-y-1 text-sm text-gray-700">
              <li>• Reach: {strategy.prediksiHasil.reach}</li>
              <li>• Est. Sales: {strategy.prediksiHasil.estSales}</li>
              <li>• ROI Proyeksi: {strategy.prediksiHasil.roiProyeksi}</li>
            </ul>
          </div>
        </div>
      </div>

      {/* Right: Influencer List */}
      <div className="flex-1 min-w-0">
        {/* Tabs */}
        <div className="flex gap-1 border-b border-gray-200 mb-4">
          {TABS.map((tab) => (
            <button
              key={tab}
              onClick={() => setActiveTab(tab)}
              className={`px-4 py-2 text-sm font-medium transition-colors border-b-2 -mb-px ${
                activeTab === tab
                  ? "border-blue-600 text-blue-600"
                  : "border-transparent text-gray-500 hover:text-gray-700"
              }`}
            >
              {tab} ({countByTier(tab)})
            </button>
          ))}
        </div>

        {/* Influencer Cards */}
        {loading && (
          <div className="space-y-3">
            {[1, 2, 3, 4, 5].map((i) => (
              <div key={i} className="h-20 bg-gray-100 rounded-xl animate-pulse" />
            ))}
          </div>
        )}

        {error && (
          <div className="bg-red-50 border border-red-200 rounded-xl p-6 text-center">
            <p className="text-red-600 text-sm">{error}</p>
          </div>
        )}

        {!loading && !error && filtered.length === 0 && (
          <div className="bg-gray-50 border border-gray-200 rounded-xl p-8 text-center">
            <p className="text-gray-500 text-sm">Tidak ada influencer {activeTab} yang tersedia</p>
          </div>
        )}

        {!loading && !error && (
          <div className="space-y-3">
            {filtered.map((inf) => (
              <InfluencerCard key={inf.id} inf={inf} />
            ))}
          </div>
        )}

        {/* Navigation Buttons */}
        <div className="flex gap-3 mt-6">
          <button
            onClick={onBack}
            className="flex items-center gap-2 px-6 py-2.5 border border-gray-300 text-gray-700 font-semibold rounded-xl hover:bg-gray-50 transition-colors"
          >
            « Kembali
          </button>
          <button
            onClick={onNext}
            className="flex items-center gap-2 px-6 py-2.5 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700 transition-colors"
          >
            Lanjutkan »
          </button>
        </div>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/components/budget/Step4Briefing.tsx
````typescript
"use client";
// FILE: src/components/budget/Step4Briefing.tsx

import { useState } from "react";
import type { BriefingTemplate } from "@/types";
import { Plus, Search, Camera, Music2, Eye } from "lucide-react";

// ── Modal Buat Template ──────────────────────────────────────
interface BriefingModalProps {
  onClose: () => void;
  onSave: (data: Omit<BriefingTemplate, "id">) => void;
  saving: boolean;
}

type ModalStep = 1 | 2;

function BriefingModal({ onClose, onSave, saving }: BriefingModalProps) {
  const [modalStep, setModalStep] = useState<ModalStep>(1);
  const [form, setForm] = useState({
    namaBrand: "",
    namaTemplate: "",
    hashtags: "",
    tagAccount: "",
    linkYellowCart: "",
    draftSubmission: "",
    draftPost: "",
    dos: "",
    donts: "",
  });

  const handleSave = () => {
    onSave({
      ...form,
      platform: {
        instagram: { video: 1, story: 1 },
        tiktok: { video: 1, story: 1 },
      },
    });
  };

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/40 backdrop-blur-sm">
      <div className="bg-white rounded-2xl shadow-2xl w-full max-w-2xl">
        <div className="flex items-center justify-between px-6 pt-6 pb-4">
          <h3 className="text-lg font-bold text-gray-900">Briefing Kampanye</h3>
          <button
            onClick={onClose}
            className="w-8 h-8 rounded-full bg-gray-100 flex items-center justify-center hover:bg-gray-200 text-gray-500 text-lg font-bold"
          >
            ×
          </button>
        </div>

        <div className="px-6 pb-2">
          {modalStep === 1 ? (
            <div className="bg-white rounded-xl border border-gray-100 p-5 space-y-4">
              <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1.5">Nama Brand</label>
                  <input
                    placeholder="Enter your brand name"
                    value={form.namaBrand}
                    onChange={(e) => setForm((f) => ({ ...f, namaBrand: e.target.value }))}
                    className="w-full px-3.5 py-2.5 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
                  />
                </div>
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1.5">Nama Template Brief</label>
                  <input
                    placeholder="Enter your campaign name"
                    value={form.namaTemplate}
                    onChange={(e) => setForm((f) => ({ ...f, namaTemplate: e.target.value }))}
                    className="w-full px-3.5 py-2.5 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
                  />
                </div>
              </div>

              <div>
                <h4 className="text-sm font-bold text-gray-800 mb-3">Technical Mandatory</h4>
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label className="block text-sm font-medium text-gray-700 mb-1.5">Hashtags</label>
                    <input
                      placeholder="Enter your campaign name"
                      value={form.hashtags}
                      onChange={(e) => setForm((f) => ({ ...f, hashtags: e.target.value }))}
                      className="w-full px-3.5 py-2.5 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
                    />
                  </div>
                  <div>
                    <label className="block text-sm font-medium text-gray-700 mb-1.5">Tag Account</label>
                    <input
                      placeholder="Enter tag account"
                      value={form.tagAccount}
                      onChange={(e) => setForm((f) => ({ ...f, tagAccount: e.target.value }))}
                      className="w-full px-3.5 py-2.5 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
                    />
                  </div>
                </div>
                <div className="mt-3">
                  <label className="block text-sm font-medium text-gray-700 mb-1.5">Link/Yellow Cart</label>
                  <input
                    placeholder="Enter your industry/niche"
                    value={form.linkYellowCart}
                    onChange={(e) => setForm((f) => ({ ...f, linkYellowCart: e.target.value }))}
                    className="w-full px-3.5 py-2.5 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
                  />
                </div>
              </div>
            </div>
          ) : (
            <div className="bg-white rounded-xl border border-gray-100 p-5 space-y-4">
              <div>
                <h4 className="text-sm font-bold text-gray-800 mb-3">Timeline</h4>
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label className="block text-sm font-medium text-gray-700 mb-1.5">Draft Submission</label>
                    <input
                      type="date"
                      value={form.draftSubmission}
                      onChange={(e) => setForm((f) => ({ ...f, draftSubmission: e.target.value }))}
                      className="w-full px-3.5 py-2.5 border border-gray-200 rounded-lg text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-blue-500"
                    />
                  </div>
                  <div>
                    <label className="block text-sm font-medium text-gray-700 mb-1.5">Draft Post</label>
                    <input
                      type="date"
                      value={form.draftPost}
                      onChange={(e) => setForm((f) => ({ ...f, draftPost: e.target.value }))}
                      className="w-full px-3.5 py-2.5 border border-gray-200 rounded-lg text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-blue-500"
                    />
                  </div>
                </div>
              </div>
              <div>
                <h4 className="text-sm font-bold text-gray-800 mb-3">{"Do's & Don'ts"}</h4>
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label className="block text-sm font-medium text-gray-700 mb-1.5">{"Do's"}</label>
                    <textarea
                      placeholder="Enter your product description here"
                      value={form.dos}
                      onChange={(e) => setForm((f) => ({ ...f, dos: e.target.value }))}
                      rows={4}
                      className="w-full px-3.5 py-2.5 border border-gray-200 rounded-lg text-sm placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-blue-500 resize-none"
                    />
                  </div>
                  <div>
                    <label className="block text-sm font-medium text-gray-700 mb-1.5">{"Don'ts"}</label>
                    <textarea
                      placeholder="Enter your product description here"
                      value={form.donts}
                      onChange={(e) => setForm((f) => ({ ...f, donts: e.target.value }))}
                      rows={4}
                      className="w-full px-3.5 py-2.5 border border-gray-200 rounded-lg text-sm placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-blue-500 resize-none"
                    />
                  </div>
                </div>
              </div>
            </div>
          )}
        </div>

        <div className="flex gap-3 px-6 py-4">
          <button
            onClick={modalStep === 1 ? onClose : () => setModalStep(1)}
            className="flex items-center gap-1.5 px-6 py-2.5 bg-blue-600 text-white font-semibold rounded-full hover:bg-blue-700 transition-colors"
          >
            « Kembali
          </button>
          {modalStep === 1 ? (
            <button
              onClick={() => setModalStep(2)}
              className="flex items-center gap-1.5 px-6 py-2.5 bg-blue-600 text-white font-semibold rounded-full hover:bg-blue-700 transition-colors"
            >
              Lanjutkan »
            </button>
          ) : (
            <button
              onClick={handleSave}
              disabled={saving}
              className="flex items-center gap-1.5 px-6 py-2.5 bg-blue-600 text-white font-semibold rounded-full hover:bg-blue-700 transition-colors disabled:opacity-60"
            >
              {saving ? (
                <span className="w-4 h-4 border-2 border-white border-t-transparent rounded-full animate-spin" />
              ) : null}
              Simpan Template
            </button>
          )}
        </div>
      </div>
    </div>
  );
}

// ── Template Row ──────────────────────────────────────────────
function TemplateRow({
  template,
  onGunakan,
}: {
  template: BriefingTemplate;
  onGunakan: () => void;
}) {
  const igPlatform = template.platform.instagram;
  const ttPlatform = template.platform.tiktok;

  return (
    <div className="flex items-center justify-between px-5 py-4 bg-white border border-gray-200 rounded-xl hover:border-blue-200 transition-colors">
      <span className="text-sm font-semibold text-gray-900 min-w-[140px]">
        {template.namaTemplate}
      </span>
      <div className="flex items-center gap-4 text-xs text-gray-500 flex-1 justify-center flex-wrap gap-y-1">
        {igPlatform && (
          <span className="flex items-center gap-1">
            <Camera className="w-3.5 h-3.5" />
            {igPlatform.video} video {igPlatform.story} story
          </span>
        )}
        {ttPlatform && (
          <span className="flex items-center gap-1">
            <Music2 className="w-3.5 h-3.5" />
            {ttPlatform.video} video {ttPlatform.story} story
          </span>
        )}
      </div>
      <div className="flex gap-2 shrink-0">
        <button className="flex items-center gap-1 px-4 py-1.5 bg-amber-400 text-white text-xs font-semibold rounded-full hover:bg-amber-500 transition-colors">
          <Eye className="w-3.5 h-3.5" />
          Lihat
        </button>
        <button
          onClick={onGunakan}
          className="flex items-center gap-1 px-4 py-1.5 bg-blue-600 text-white text-xs font-semibold rounded-full hover:bg-blue-700 transition-colors"
        >
          Gunakan →
        </button>
      </div>
    </div>
  );
}

// ── Main Step4 ────────────────────────────────────────────────
interface Step4Props {
  templates: BriefingTemplate[];
  loading: boolean;
  error: string | null;
  onBack: () => void;
  onFinish: () => void;
  onSaveTemplate: (data: Omit<BriefingTemplate, "id">) => Promise<void>;
}

export default function Step4Briefing({
  templates,
  loading,
  error,
  onBack,
  onFinish,
  onSaveTemplate,
}: Step4Props) {
  const [showModal, setShowModal] = useState(false);
  const [saving, setSaving] = useState(false);
  const [search, setSearch] = useState("");

  const filtered = templates.filter((t) =>
    t.namaTemplate.toLowerCase().includes(search.toLowerCase())
  );

  const handleSave = async (data: Omit<BriefingTemplate, "id">) => {
    setSaving(true);
    try {
      await onSaveTemplate(data);
      setShowModal(false);
    } finally {
      setSaving(false);
    }
  };

  return (
    <>
      {showModal && (
        <BriefingModal
          onClose={() => setShowModal(false)}
          onSave={handleSave}
          saving={saving}
        />
      )}

      <div className="space-y-5">
        {/* Header */}
        <div className="flex items-center justify-between">
          <h2 className="text-xl font-bold text-gray-900">Briefing Kampanye</h2>
          <button
            onClick={() => setShowModal(true)}
            className="flex items-center gap-1.5 text-sm font-semibold text-gray-700 hover:text-blue-600 transition-colors"
          >
            Buat Template <Plus className="w-4 h-4" />
          </button>
        </div>

        {/* Search */}
        <div className="flex gap-2">
          <div className="relative flex-1">
            <Search className="absolute left-3.5 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400" />
            <input
              type="text"
              placeholder="Cari template yang sudah ada"
              value={search}
              onChange={(e) => setSearch(e.target.value)}
              className="w-full pl-10 pr-4 py-2.5 border border-gray-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>
          <button className="px-5 py-2.5 bg-blue-600 text-white text-sm font-semibold rounded-xl hover:bg-blue-700 transition-colors">
            Cari
          </button>
        </div>

        {/* Loading */}
        {loading && (
          <div className="space-y-3">
            {[1, 2, 3].map((i) => (
              <div key={i} className="h-16 bg-gray-100 rounded-xl animate-pulse" />
            ))}
          </div>
        )}

        {/* Error */}
        {error && (
          <div className="bg-red-50 border border-red-200 rounded-xl p-6 text-center">
            <p className="text-red-600 text-sm">{error}</p>
          </div>
        )}

        {/* Empty state */}
        {!loading && !error && filtered.length === 0 && (
          <div className="flex flex-col items-center justify-center py-20 gap-4">
            <div className="w-16 h-16 text-blue-500">
              <svg viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                <rect x="8" y="12" width="40" height="40" rx="4" stroke="currentColor" strokeWidth="2.5" fill="none"/>
                <path d="M18 24h24M18 32h16" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round"/>
                <circle cx="46" cy="46" r="12" fill="white" stroke="currentColor" strokeWidth="2.5"/>
                <path d="M46 41v10M41 46h10" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round"/>
              </svg>
            </div>
            <div className="text-center">
              <p className="text-blue-600 font-semibold">Template kamu masih kosong!</p>
              <p className="text-sm text-gray-500 mt-1">
                Yuk buat template brief mu sekarang, agar lebih cepat dan mudah mmelakukan kampanye
              </p>
            </div>
          </div>
        )}

        {/* Template list */}
        {!loading && !error && filtered.length > 0 && (
          <div className="space-y-3">
            {filtered.map((t) => (
              <TemplateRow key={t.id} template={t} onGunakan={onFinish} />
            ))}
          </div>
        )}

        {/* Navigation */}
        <div className="flex gap-3 pt-2">
          <button
            onClick={onBack}
            className="flex items-center gap-1.5 px-6 py-2.5 bg-blue-600 text-white font-semibold rounded-full hover:bg-blue-700 transition-colors"
          >
            « Kembali
          </button>
          <button
            onClick={onFinish}
            className="flex items-center gap-1.5 px-6 py-2.5 bg-blue-600 text-white font-semibold rounded-full hover:bg-blue-700 transition-colors"
          >
            Lanjutkan »
          </button>
        </div>
      </div>
    </>
  );
}
````

## File: capstone_frontend/src/components/budget/StepIndicator.tsx
````typescript
"use client";
// FILE: src/components/budget/StepIndicator.tsx

import { Rocket, CheckCircle, Zap, FileText } from "lucide-react";

interface Step {
  label: string;
  sub: string;
  icon: React.ReactNode;
}

const STEPS: Step[] = [
  { label: "Input Data", sub: "Persiapan", icon: <Rocket className="w-4 h-4" /> },
  { label: "Memulai Optimasi", sub: "Memilih Strategi Kampanye", icon: <CheckCircle className="w-4 h-4" /> },
  { label: "Smart Matching", sub: "List influencer yang sesuai strategi", icon: <Zap className="w-4 h-4" /> },
  { label: "Briefing Kampanye", sub: "Kasih tau apa yang harus di lakukan influencer", icon: <FileText className="w-4 h-4" /> },
];

interface StepIndicatorProps {
  currentStep: number; // 0-based
}

export default function StepIndicator({ currentStep }: StepIndicatorProps) {
  return (
    <div className="flex items-start justify-center gap-0">
      {STEPS.map((step, i) => {
        const done = i < currentStep;
        const active = i === currentStep;
        return (
          <div key={i} className="flex items-start">
            {/* Step node */}
            <div className="flex flex-col items-center gap-1.5">
              <div
                className={`w-9 h-9 rounded-full flex items-center justify-center border-2 transition-all z-10 ${
                  done || active
                    ? "bg-blue-600 border-blue-600 text-white"
                    : "bg-white border-gray-300 text-gray-400"
                }`}
              >
                {done ? <CheckCircle className="w-4 h-4" /> : step.icon}
              </div>
              <div className="text-center max-w-[100px]">
                <p className={`text-xs font-semibold leading-tight ${active || done ? "text-gray-800" : "text-gray-400"}`}>
                  {step.label}
                </p>
                <p className="text-[10px] text-gray-400 leading-tight mt-0.5">{step.sub}</p>
              </div>
            </div>
            {/* Connector line */}
            {i < STEPS.length - 1 && (
              <div className={`h-0.5 w-16 md:w-24 mt-4 mx-1 flex-shrink-0 ${i < currentStep ? "bg-blue-600" : "bg-gray-200"}`} />
            )}
          </div>
        );
      })}
    </div>
  );
}
````

## File: capstone_frontend/src/components/ChatModal.tsx
````typescript
// ============================================================
// FILE: src/components/ChatModal.tsx
// Shared modal chat yang digunakan oleh:
//   - src/components/MessagesSection.tsx (Dashboard)
//   - src/app/campaigns/[id]/page.tsx (Manage Campaign)
// ============================================================

"use client";

import { useState, useEffect, useRef } from "react";
import { X, Send, Paperclip } from "lucide-react";
import {
  fetchCampaignMessages,
  sendCampaignMessage,
} from "@/services/campaignService";
import type { ChatMessage } from "@/types/campaign";

// ── Props ────────────────────────────────────────────────────
export interface ChatModalProps {
  creatorId: number;
  creatorName: string;
  creatorAvatar: string;
  creatorSub?: string; // subtitle opsional, e.g. "Kreator | Gaming"
  onClose: () => void;
}

// ── Skeleton helper ──────────────────────────────────────────
function Skeleton({ className }: { className?: string }) {
  return (
    <div className={`bg-gray-200 rounded-xl animate-pulse ${className ?? ""}`} />
  );
}

// ── ChatModal ────────────────────────────────────────────────
export default function ChatModal({
  creatorId,
  creatorName,
  creatorAvatar,
  creatorSub = "Kreator",
  onClose,
}: ChatModalProps) {
  const [messages, setMessages] = useState<ChatMessage[]>([]);
  const [loading, setLoading] = useState<boolean>(true);
  const [error, setError] = useState<string | null>(null);
  const [input, setInput] = useState<string>("");
  const [sending, setSending] = useState<boolean>(false);
  const bottomRef = useRef<HTMLDivElement>(null);

  // ── Load messages ──────────────────────────────────────────
  useEffect(() => {
    let cancelled = false;
    (async () => {
      setLoading(true);
      setError(null);
      try {
        const data = await fetchCampaignMessages(creatorId);
        if (!cancelled) setMessages(data);
      } catch {
        if (!cancelled) setError("Gagal memuat pesan. Coba lagi.");
      } finally {
        if (!cancelled) setLoading(false);
      }
    })();
    return () => {
      cancelled = true;
    };
  }, [creatorId]);

  // ── Auto-scroll ke pesan terbaru ───────────────────────────
  useEffect(() => {
    bottomRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages]);

  // ── Kirim pesan ────────────────────────────────────────────
  const handleSend = async () => {
    const text = input.trim();
    if (!text || sending) return;
    setSending(true);
    setInput("");
    try {
      const sent = await sendCampaignMessage(creatorId, text);
      setMessages((prev) => [...prev, sent]);
    } catch {
      // Optimistic fallback jika API gagal
      const now = new Date();
      setMessages((prev) => [
        ...prev,
        {
          id: Date.now(),
          role: "brand",
          text,
          time: now.toLocaleTimeString("id-ID", {
            hour: "2-digit",
            minute: "2-digit",
          }),
          date: now.toLocaleDateString("id-ID", {
            month: "long",
            day: "numeric",
          }),
        },
      ]);
    } finally {
      setSending(false);
    }
  };

  // ── Group messages by date ─────────────────────────────────
  const grouped = messages.reduce<Record<string, ChatMessage[]>>((acc, m) => {
    (acc[m.date] ??= []).push(m);
    return acc;
  }, {});

  // ── Tutup modal saat klik backdrop ────────────────────────
  const handleBackdropClick = (e: React.MouseEvent<HTMLDivElement>) => {
    if (e.target === e.currentTarget) onClose();
  };

  return (
    <div
      className="fixed inset-0 z-50 bg-black/40 flex items-center justify-center p-4"
      onClick={handleBackdropClick}
    >
      <div
        className="bg-white rounded-2xl shadow-2xl w-full max-w-2xl flex flex-col overflow-hidden"
        style={{ maxHeight: "85vh" }}
      >
        {/* ── Header ──────────────────────────────────────── */}
        <div className="flex items-center gap-3 px-5 py-4 border-b border-gray-100">
          <img
            src={creatorAvatar}
            alt={creatorName}
            className="w-10 h-10 rounded-full object-cover"
          />
          <div className="flex-1">
            <p className="font-semibold text-gray-900 text-sm">{creatorName}</p>
            <p className="text-xs text-gray-400">{creatorSub}</p>
          </div>
          <button
            onClick={onClose}
            className="p-1.5 hover:bg-gray-100 rounded-lg transition-colors"
            aria-label="Tutup chat"
          >
            <X className="w-5 h-5 text-gray-500" />
          </button>
        </div>

        {/* ── Messages area ───────────────────────────────── */}
        <div className="flex-1 overflow-y-auto px-5 py-4 space-y-4 bg-gray-50">
          {loading ? (
            <div className="flex flex-col gap-3">
              {[1, 2, 3].map((i) => (
                <Skeleton
                  key={i}
                  className={`h-12 w-2/3 ${i % 2 === 0 ? "ml-auto" : ""}`}
                />
              ))}
            </div>
          ) : error ? (
            <div className="flex flex-col items-center justify-center gap-3 py-8">
              <p className="text-sm text-red-500">{error}</p>
              <button
                onClick={() => {
                  setError(null);
                  setLoading(true);
                  fetchCampaignMessages(creatorId)
                    .then(setMessages)
                    .catch(() => setError("Gagal memuat pesan. Coba lagi."))
                    .finally(() => setLoading(false));
                }}
                className="px-4 py-1.5 bg-blue-600 text-white text-xs font-semibold rounded-lg hover:bg-blue-700 transition-colors"
              >
                Coba Lagi
              </button>
            </div>
          ) : messages.length === 0 ? (
            <div className="flex items-center justify-center py-8">
              <p className="text-sm text-gray-400">Belum ada pesan.</p>
            </div>
          ) : (
            Object.entries(grouped).map(([date, msgs]) => (
              <div key={date}>
                <div className="text-center text-xs text-gray-400 my-3">
                  {date}
                </div>
                {msgs.map((m) => (
                  <div
                    key={m.id}
                    className={`flex mb-3 ${
                      m.role === "brand" ? "justify-end" : "justify-start"
                    }`}
                  >
                    {m.role === "creator" && (
                      <img
                        src={creatorAvatar}
                        alt=""
                        className="w-8 h-8 rounded-full object-cover mr-2 mt-1 shrink-0"
                      />
                    )}
                    <div
                      className={`max-w-[70%] px-4 py-2.5 rounded-2xl text-sm leading-relaxed ${
                        m.role === "brand"
                          ? "bg-gray-100 text-gray-800 rounded-br-sm"
                          : "bg-white text-gray-800 border border-gray-200 rounded-bl-sm shadow-sm"
                      }`}
                    >
                      {m.text}
                      <p className="text-[10px] text-gray-400 mt-1 text-right">
                        {m.time}
                      </p>
                    </div>
                  </div>
                ))}
              </div>
            ))
          )}
          <div ref={bottomRef} />
        </div>

        {/* ── Input area ──────────────────────────────────── */}
        <div className="px-5 py-4 border-t border-gray-100 flex items-center gap-3">
          <button
            className="p-2 text-gray-400 hover:text-gray-600 transition-colors"
            aria-label="Lampirkan file"
          >
            <Paperclip className="w-5 h-5" />
          </button>
          <input
            type="text"
            placeholder="Write a message..."
            value={input}
            onChange={(e) => setInput(e.target.value)}
            onKeyDown={(e) => {
              if (e.key === "Enter" && !e.shiftKey) {
                e.preventDefault();
                handleSend();
              }
            }}
            className="flex-1 text-sm outline-none placeholder:text-gray-400"
            disabled={sending}
          />
          <button
            onClick={handleSend}
            disabled={!input.trim() || sending}
            className="p-2 bg-blue-600 rounded-lg text-white hover:bg-blue-700 disabled:opacity-50 transition-colors"
            aria-label="Kirim pesan"
          >
            <Send className="w-4 h-4" />
          </button>
        </div>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/components/CreatorCard.tsx
````typescript
"use client";
// ============================================================
// FILE: src/components/CreatorCard.tsx
// Card kreator lengkap: avatar, stats, konten grid, tombol aksi
// ============================================================

import { useState } from "react";
import { Play } from "lucide-react";
import type { Creator } from "@/types";
import RateCardModal from "@/components/RateCardModal";
import ChatModal from "@/components/ChatModal";

interface CreatorCardProps {
  creator: Creator;
  onToggleSave: (id: number) => void;
  onViewRateCard?: () => void;
}

function PlatformBadge({ platform }: { platform: string }) {
  const map: Record<string, { bg: string; label: string }> = {
    yt: { bg: "bg-red-500",    label: "YT" },
    ig: { bg: "bg-pink-500",   label: "IG" },
    tt: { bg: "bg-gray-900",   label: "TT" },
  };
  const item = map[platform] ?? { bg: "bg-gray-400", label: platform.toUpperCase() };
  return (
    <span className={`${item.bg} text-white text-[8px] font-bold px-1.5 py-0.5 rounded-full`}>
      {item.label}
    </span>
  );
}

function Verified() {
  return (
    <div className="w-4 h-4 rounded-full bg-blue-500 flex items-center justify-center shrink-0">
      <svg className="w-2.5 h-2.5 text-white" fill="currentColor" viewBox="0 0 20 20">
        <path fillRule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clipRule="evenodd" />
      </svg>
    </div>
  );
}

export default function CreatorCard({ creator, onToggleSave, onViewRateCard }: CreatorCardProps) {
  const [saved, setSaved] = useState<boolean>(creator.saved ?? false);
  const [rateCardOpen, setRateCardOpen] = useState(false);
  const [chatOpen, setChatOpen] = useState(false);

  const handleSave = () => {
    setSaved(!saved);
    onToggleSave(creator.id);
  };

  const handleViewRateCard = () => {
    if (onViewRateCard) {
      onViewRateCard();
    } else {
      setRateCardOpen(true);
    }
  };

  // Tutup Rate Card lalu buka Chat — tidak ada modal bertumpuk
  const handleContactCreator = () => {
    setRateCardOpen(false);
    setChatOpen(true);
  };

  return (
    <>
      <div className="bg-white rounded-2xl border border-gray-200 overflow-hidden">
        {/* ── Top: Creator Info + Stats + Actions ── */}
        <div className="flex flex-wrap items-center gap-4 px-5 py-4">
          {/* Avatar + Info */}
          <div className="flex items-center gap-3 min-w-0">
            <img
              src={creator.avatar}
              alt={creator.name}
              className="w-16 h-16 rounded-full object-cover shrink-0"
            />
            <div className="flex flex-col gap-1 min-w-0">
              <div className="flex items-center gap-1.5">
                <span className="text-base font-bold text-gray-900 whitespace-nowrap">
                  {creator.name}
                </span>
                <Verified />
              </div>
              <span className="text-xs text-gray-500">{creator.handle}</span>
              <div className="flex items-center gap-1">
                <span className="text-xs text-gray-500">{creator.location}</span>
                <span className="w-1 h-1 bg-gray-400 rounded-full inline-block" />
                <span className="text-xs text-gray-500">{creator.category}</span>
              </div>
              <div className="flex items-center gap-1 mt-0.5">
                {creator.platformIcons.map((p) => (
                  <PlatformBadge key={p} platform={p} />
                ))}
              </div>
            </div>
          </div>

          {/* Stats */}
          <div className="flex items-center gap-8 ml-4">
            <div className="flex flex-col items-center gap-0.5">
              <span className="text-xs text-gray-500 font-medium">Followers</span>
              <span className="text-lg font-bold text-sky-950">{creator.followers}</span>
            </div>
            <div className="flex flex-col items-center gap-0.5">
              <span className="text-xs text-gray-500 font-medium">Engagement</span>
              <span className="text-lg font-bold text-sky-950">{creator.engagement}</span>
            </div>
            <div className="flex flex-col items-center gap-0.5">
              <span className="text-xs text-gray-500 font-medium">Avg Views</span>
              <span className="text-lg font-bold text-sky-950">{creator.avgViews}</span>
            </div>
          </div>

          {/* Action Buttons */}
          <div className="flex items-center gap-2 ml-auto">
            <button
              onClick={handleViewRateCard}
              className="px-5 py-2 bg-blue-600 text-white text-sm font-semibold rounded-full hover:bg-blue-700 transition-colors whitespace-nowrap"
            >
              Lihat Rate Card
            </button>
            <button
              onClick={handleSave}
              className={`flex items-center gap-1.5 px-4 py-2 text-sm font-medium rounded-full border transition-all whitespace-nowrap ${
                saved
                  ? "bg-blue-50 border-blue-600 text-blue-600"
                  : "bg-white border-gray-300 text-gray-600 hover:border-blue-400"
              }`}
            >
              {saved ? "Tersimpan" : "Simpan"}
            </button>
            <input
              type="checkbox"
              checked={saved}
              onChange={handleSave}
              className="w-4 h-4 rounded border-gray-300 accent-blue-600 cursor-pointer"
            />
          </div>
        </div>

        {/* ── Bottom: Content Grid ── */}
        <div className="grid grid-cols-4 gap-1 px-1 pb-1">
          {creator.recentContent.map((post) => (
            <div key={post.id} className="relative aspect-video bg-gray-100 rounded-xl overflow-hidden group">
              <img
                src={post.imageUrl}
                alt="konten kreator"
                className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
              />
              {post.type === "video" && (
                <div className="absolute top-2 right-2 w-6 h-6 bg-white/80 rounded-md flex items-center justify-center">
                  <Play className="w-3 h-3 text-gray-700 fill-gray-700" />
                </div>
              )}
            </div>
          ))}
        </div>
      </div>

      {/* Rate Card Modal */}
      {rateCardOpen && (
        <RateCardModal
          creator={creator}
          onClose={() => setRateCardOpen(false)}
          onContactCreator={handleContactCreator}
        />
      )}

      {/* Chat Modal — reuse persis seperti MessagesSection & campaigns/[id] */}
      {chatOpen && (
        <ChatModal
          creatorId={creator.id}
          creatorName={creator.name}
          creatorAvatar={creator.avatar}
          creatorSub={creator.category}
          onClose={() => setChatOpen(false)}
        />
      )}
    </>
  );
}
````

## File: capstone_frontend/src/components/EditProfileModal.tsx
````typescript
"use client";
// ============================================================
// FILE: src/components/EditProfileModal.tsx
// Modal edit profil — validasi, loading, toast, update realtime.
// Menggunakan updateUser() dari useCurrentUser agar perubahan
// langsung muncul di Topbar, Profile, dan semua komponen lain.
// ============================================================

import { useState, useEffect, useRef } from "react";
import { X, Check, AlertCircle, User, Mail, Building2, Shield, Camera } from "lucide-react";
import { useCurrentUser, updateUser } from "@/hooks/useCurrentUser";

// ── Validasi ─────────────────────────────────────────────────
interface FormErrors {
  name?: string;
  email?: string;
  company?: string;
  role?: string;
}

function validate(data: {
  name: string;
  email: string;
  company: string;
  role: string;
}): FormErrors {
  const errors: FormErrors = {};
  if (data.name.trim().length < 3)
    errors.name = "Nama minimal 3 karakter.";
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(data.email.trim()))
    errors.email = "Format email tidak valid.";
  if (!data.company.trim())
    errors.company = "Nama perusahaan tidak boleh kosong.";
  if (!data.role.trim())
    errors.role = "Role / jabatan tidak boleh kosong.";
  return errors;
}

// ── Field component ───────────────────────────────────────────
function Field({
  icon: Icon,
  label,
  value,
  onChange,
  error,
  type = "text",
  placeholder,
}: {
  icon: React.ElementType;
  label: string;
  value: string;
  onChange: (v: string) => void;
  error?: string;
  type?: string;
  placeholder?: string;
}) {
  return (
    <div className="flex flex-col gap-1.5">
      <label className="text-sm font-semibold text-gray-700">{label}</label>
      <div className="relative">
        <Icon className="absolute left-3.5 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400" />
        <input
          type={type}
          value={value}
          onChange={(e) => onChange(e.target.value)}
          placeholder={placeholder}
          className={`w-full pl-10 pr-4 py-3 border rounded-xl text-sm outline-none transition-all ${
            error
              ? "border-red-400 focus:border-red-500 focus:ring-2 focus:ring-red-100"
              : "border-gray-200 focus:border-blue-500 focus:ring-2 focus:ring-blue-100"
          }`}
        />
      </div>
      {error && (
        <p className="text-xs text-red-500 flex items-center gap-1">
          <AlertCircle className="w-3 h-3" /> {error}
        </p>
      )}
    </div>
  );
}

// ── Toast ─────────────────────────────────────────────────────
function Toast({
  type,
  message,
}: {
  type: "success" | "error";
  message: string;
}) {
  return (
    <div
      className={`fixed bottom-6 right-6 z-[200] flex items-center gap-3 px-5 py-3.5 rounded-2xl shadow-xl text-sm font-medium animate-in slide-in-from-bottom-4 duration-300 ${
        type === "success"
          ? "bg-green-600 text-white"
          : "bg-red-600 text-white"
      }`}
    >
      {type === "success" ? (
        <Check className="w-4 h-4" />
      ) : (
        <AlertCircle className="w-4 h-4" />
      )}
      {message}
    </div>
  );
}

// ── Modal ─────────────────────────────────────────────────────
interface EditProfileModalProps {
  onClose: () => void;
}

export default function EditProfileModal({ onClose }: EditProfileModalProps) {
  const user = useCurrentUser();

  // Form state — inisialisasi dari data user saat ini
  const [name, setName]       = useState(user.name);
  const [email, setEmail]     = useState(user.email);
  const [company, setCompany] = useState(user.company);
  const [role, setRole]       = useState(user.role);
  const [avatar, setAvatar]   = useState(user.avatar ?? "");

  const [errors, setErrors]   = useState<FormErrors>({});
  const [loading, setLoading] = useState(false);
  const [toast, setToast]     = useState<{ type: "success" | "error"; message: string } | null>(null);

  const fileInputRef = useRef<HTMLInputElement>(null);

  // Tutup toast otomatis setelah 3 detik
  useEffect(() => {
    if (!toast) return;
    const t = setTimeout(() => setToast(null), 3000);
    return () => clearTimeout(t);
  }, [toast]);

  // Tutup modal dengan ESC
  useEffect(() => {
    const onKey = (e: KeyboardEvent) => { if (e.key === "Escape") onClose(); };
    window.addEventListener("keydown", onKey);
    return () => window.removeEventListener("keydown", onKey);
  }, [onClose]);

  // Avatar upload (client-side preview saja)
  const handleAvatarChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = (ev) => setAvatar(ev.target?.result as string);
    reader.readAsDataURL(file);
  };

  const handleSubmit = async () => {
    const formData = { name, email, company, role };
    const errs = validate(formData);
    setErrors(errs);
    if (Object.keys(errs).length > 0) return;

    setLoading(true);
    try {
      // Simulasi API call — ganti dengan axiosInstance.put("/api/profile", ...) saat integrasi
      await new Promise((r) => setTimeout(r, 700));

      // Update singleton state → semua komponen (Topbar, Profile) re-render
      updateUser({
        name: name.trim(),
        email: email.trim(),
        company: company.trim(),
        role: role.trim(),
        avatar: avatar || undefined,
      });

      setToast({ type: "success", message: "Profil berhasil diperbarui!" });
      setTimeout(() => onClose(), 1200);
    } catch {
      setToast({ type: "error", message: "Gagal menyimpan. Coba lagi." });
    } finally {
      setLoading(false);
    }
  };

  // Inisial dari nama yang sedang diketik (live preview)
  const previewInitials = name
    .split(" ")
    .slice(0, 2)
    .map((w) => w[0] ?? "")
    .join("")
    .toUpperCase();

  return (
    <>
      {/* Backdrop */}
      <div
        className="fixed inset-0 z-[100] bg-black/40 flex items-center justify-center p-4"
        onClick={(e) => { if (e.target === e.currentTarget) onClose(); }}
      >
        <div className="bg-white rounded-3xl shadow-2xl w-full max-w-2xl max-h-[90vh] flex flex-col overflow-hidden">
          {/* Header */}
          <div className="flex items-center justify-between px-6 py-5 border-b border-gray-100 shrink-0">
            <div>
              <h2 className="text-lg font-bold text-gray-900">Edit Profil</h2>
              <p className="text-xs text-gray-400 mt-0.5">Perubahan langsung tersimpan</p>
            </div>
            <button
              onClick={onClose}
              className="w-8 h-8 rounded-full bg-gray-100 flex items-center justify-center hover:bg-gray-200 transition-colors"
            >
              <X className="w-4 h-4 text-gray-600" />
            </button>
          </div>

          {/* Scrollable body */}
          <div className="flex-1 overflow-y-auto px-6 py-6">

            {/* Avatar preview + upload */}
            <div className="flex flex-col items-center gap-3 mb-6">
              <div className="relative">
                {avatar ? (
                  <img
                    src={avatar}
                    alt="Preview"
                    className="w-20 h-20 rounded-full object-cover border-4 border-blue-100"
                  />
                ) : (
                  <div className="w-20 h-20 rounded-full bg-blue-600 flex items-center justify-center border-4 border-blue-100">
                    <span className="text-white text-2xl font-bold">
                      {previewInitials || "?"}
                    </span>
                  </div>
                )}
                <button
                  onClick={() => fileInputRef.current?.click()}
                  className="absolute -bottom-1 -right-1 w-7 h-7 bg-blue-600 rounded-full flex items-center justify-center border-2 border-white hover:bg-blue-700 transition-colors"
                >
                  <Camera className="w-3.5 h-3.5 text-white" />
                </button>
              </div>
              <p className="text-xs text-gray-400">Klik ikon kamera untuk ganti foto</p>
              <input
                ref={fileInputRef}
                type="file"
                accept="image/*"
                className="hidden"
                onChange={handleAvatarChange}
              />
              {avatar && (
                <button
                  onClick={() => setAvatar("")}
                  className="text-xs text-red-500 hover:text-red-600 underline"
                >
                  Hapus foto
                </button>
              )}
            </div>

            {/* Form grid: 2 kolom desktop, 1 kolom mobile */}
            <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <Field
                icon={User}
                label="Nama Lengkap"
                value={name}
                onChange={setName}
                error={errors.name}
                placeholder="Nama lengkap Anda"
              />
              <Field
                icon={Mail}
                label="Email"
                value={email}
                onChange={setEmail}
                error={errors.email}
                type="email"
                placeholder="email@perusahaan.com"
              />
              <Field
                icon={Building2}
                label="Nama Perusahaan"
                value={company}
                onChange={setCompany}
                error={errors.company}
                placeholder="Nama perusahaan Anda"
              />
              <Field
                icon={Shield}
                label="Role / Jabatan"
                value={role}
                onChange={setRole}
                error={errors.role}
                placeholder="Contoh: Brand Manager"
              />
            </div>

            {/* Read-only info */}
            <div className="mt-5 p-4 bg-gray-50 rounded-xl border border-gray-100">
              <p className="text-xs text-gray-400 font-medium mb-2">Tidak dapat diubah</p>
              <div className="grid grid-cols-1 sm:grid-cols-3 gap-2 text-xs text-gray-500">
                <span>ID: <strong className="text-gray-700">{user.id}</strong></span>
                <span>Coins: <strong className="text-gray-700">{user.coins.toLocaleString("id-ID")}</strong></span>
                <span>Bergabung: <strong className="text-gray-700">{new Date(user.joinedAt).toLocaleDateString("id-ID", { day: "numeric", month: "short", year: "numeric" })}</strong></span>
              </div>
            </div>
          </div>

          {/* Footer */}
          <div className="flex gap-3 px-6 py-5 border-t border-gray-100 shrink-0">
            <button
              onClick={onClose}
              className="flex-1 py-3 border border-gray-200 text-gray-600 text-sm font-semibold rounded-xl hover:bg-gray-50 transition-colors"
            >
              Batal
            </button>
            <button
              onClick={handleSubmit}
              disabled={loading}
              className="flex-1 py-3 bg-blue-600 text-white text-sm font-semibold rounded-xl hover:bg-blue-700 disabled:opacity-60 transition-colors flex items-center justify-center gap-2"
            >
              {loading ? (
                <>
                  <span className="w-4 h-4 border-2 border-white/40 border-t-white rounded-full animate-spin" />
                  Menyimpan...
                </>
              ) : (
                <>
                  <Check className="w-4 h-4" />
                  Simpan Perubahan
                </>
              )}
            </button>
          </div>
        </div>
      </div>

      {/* Toast notification */}
      {toast && <Toast type={toast.type} message={toast.message} />}
    </>
  );
}
````

## File: capstone_frontend/src/components/fake-followers/AnalysisResultCard.tsx
````typescript
// "use client";
// import Image from "next/image";
// import type { FakeFollowersResult } from "@/types";
// import AuthenticityScoreRing from "./AuthenticityScoreRing";
// import RiskBadge from "./RiskBadge";
// import FollowerBreakdownBar from "./FollowerBreakdownBar";

// const PLATFORM_BADGE: Record<string, { bg: string; label: string }> = {
//   instagram: { bg: "bg-gradient-to-br from-pink-500 via-red-500 to-yellow-400", label: "IG" },
//   tiktok:    { bg: "bg-gray-900", label: "TT" },
//   youtube:   { bg: "bg-red-600",  label: "YT" },
// };

// export default function AnalysisResultCard({ data }: { data: FakeFollowersResult }) {
//   const badge = PLATFORM_BADGE[data.platform] ?? { bg: "bg-gray-400", label: "?" };

//   return (
//     <div className="w-full bg-white rounded-2xl border border-gray-200 shadow-sm overflow-hidden">
//       {/* Profile */}
//       <div className="flex flex-col md:flex-row gap-6 p-6 pb-5 border-b border-gray-100">
//         <div className="flex items-center gap-4 flex-1 min-w-0">
//           <div className="relative shrink-0">
//             <Image src={data.avatar} alt={data.name} width={72} height={72}
//               className="w-18 h-18 rounded-full object-cover border-2 border-white shadow" />
//             <span className={`absolute -bottom-1 -right-1 text-white text-[9px] font-bold w-5 h-5 rounded-full flex items-center justify-center ${badge.bg}`}>
//               {badge.label}
//             </span>
//           </div>
//           <div className="min-w-0">
//             <div className="flex items-center gap-1.5 flex-wrap">
//               <h2 className="text-lg font-bold text-gray-900 truncate">{data.name}</h2>
//               {data.verified && (
//                 <span className="w-5 h-5 rounded-full bg-blue-500 flex items-center justify-center shrink-0">
//                   <svg className="w-3 h-3 text-white" fill="currentColor" viewBox="0 0 20 20">
//                     <path fillRule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clipRule="evenodd" />
//                   </svg>
//                 </span>
//               )}
//             </div>
//             <p className="text-sm text-blue-600 font-medium">{data.handle}</p>
//             <p className="text-xs text-gray-500 mt-0.5">{data.location} · {data.category}</p>
//           </div>
//         </div>
//         <div className="flex items-center gap-6 md:gap-8 flex-wrap">
//           {[
//             { label: "Followers", value: data.followers },
//             { label: "Following", value: data.following },
//             { label: "Posts",     value: data.posts },
//           ].map((s) => (
//             <div key={s.label} className="flex flex-col items-center">
//               <span className="text-lg font-bold text-gray-900">{s.value}</span>
//               <span className="text-xs text-gray-500">{s.label}</span>
//             </div>
//           ))}
//         </div>
//       </div>

//       {/* Score + Risk + Breakdown */}
//       <div className="flex flex-col md:flex-row gap-6 p-6 border-b border-gray-100">
//         <div className="flex flex-col items-center justify-center md:w-44 shrink-0">
//           <AuthenticityScoreRing score={data.authenticityScore} />
//         </div>
//         <div className="flex-1 flex flex-col gap-4 justify-center">
//           <div className="flex items-center gap-3 flex-wrap">
//             <span className="text-sm font-semibold text-gray-700">Risk Collaboration:</span>
//             <RiskBadge level={data.riskLevel} />
//           </div>
//           <div>
//             <p className="text-xs font-semibold text-gray-500 uppercase tracking-wide mb-2">
//               Audience Breakdown
//             </p>
//             <FollowerBreakdownBar
//               real={data.realFollowersPct}
//               suspicious={data.suspiciousFollowersPct}
//               fake={data.fakeFollowersPct}
//             />
//           </div>
//         </div>
//       </div>

//       {/* Engagement stats */}
//       <div className="grid grid-cols-3 divide-x divide-gray-100">
//         {[
//           { label: "Engagement Rate", value: data.engagementRate },
//           { label: "Avg Likes",       value: data.avgLikes },
//           { label: "Avg Comments",    value: data.avgComments },
//         ].map((s) => (
//           <div key={s.label} className="flex flex-col items-center py-4 px-3 gap-0.5">
//             <span className="text-base font-bold text-gray-900">{s.value}</span>
//             <span className="text-xs text-gray-500">{s.label}</span>
//           </div>
//         ))}
//       </div>
//     </div>
//   );
// }


"use client";
// Hapus import Image dari "next/image" jika tidak digunakan di tempat lain

import type { FakeFollowersResult } from "@/types";
import AuthenticityScoreRing from "./AuthenticityScoreRing";
import RiskBadge from "./RiskBadge";
import FollowerBreakdownBar from "./FollowerBreakdownBar";

const PLATFORM_BADGE: Record<string, { bg: string; label: string }> = {
  instagram: { bg: "bg-gradient-to-br from-pink-500 via-red-500 to-yellow-400", label: "IG" },
  tiktok:    { bg: "bg-gray-900", label: "TT" },
  youtube:   { bg: "bg-red-600",  label: "YT" },
};

export default function AnalysisResultCard({ data }: { data: FakeFollowersResult }) {
  const badge = PLATFORM_BADGE[data.platform] ?? { bg: "bg-gray-400", label: "?" };

  return (
    <div className="w-full bg-white rounded-2xl border border-gray-200 shadow-sm overflow-hidden">
      {/* Profile */}
      <div className="flex flex-col md:flex-row gap-6 p-6 pb-5 border-b border-gray-100">
        <div className="flex items-center gap-4 flex-1 min-w-0">
          <div className="relative shrink-0">
            {/* ✅ DIUBAH: Menggunakan tag <img> standar untuk menghindari error domain Next.js */}
            <img 
              src={data.avatar} 
              alt={data.name} 
              className="w-18 h-18 rounded-full object-cover border-2 border-white shadow" 
            />
            <span className={`absolute -bottom-1 -right-1 text-white text-[9px] font-bold w-5 h-5 rounded-full flex items-center justify-center ${badge.bg}`}>
              {badge.label}
            </span>
          </div>
          <div className="min-w-0">
            <div className="flex items-center gap-1.5 flex-wrap">
              <h2 className="text-lg font-bold text-gray-900 truncate">{data.name}</h2>
              {data.verified && (
                <span className="w-5 h-5 rounded-full bg-blue-500 flex items-center justify-center shrink-0">
                  <svg className="w-3 h-3 text-white" fill="currentColor" viewBox="0 0 20 20">
                    <path fillRule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clipRule="evenodd" />
                  </svg>
                </span>
              )}
            </div>
            <p className="text-sm text-blue-600 font-medium">{data.handle}</p>
            <p className="text-xs text-gray-500 mt-0.5">{data.location} · {data.category}</p>
          </div>
        </div>
        <div className="flex items-center gap-6 md:gap-8 flex-wrap">
          {[
            { label: "Followers", value: data.followers },
            { label: "Following", value: data.following },
            { label: "Posts",     value: data.posts },
          ].map((s) => (
            <div key={s.label} className="flex flex-col items-center">
              <span className="text-lg font-bold text-gray-900">{s.value}</span>
              <span className="text-xs text-gray-500">{s.label}</span>
            </div>
          ))}
        </div>
      </div>

      {/* Score + Risk + Breakdown */}
      <div className="flex flex-col md:flex-row gap-6 p-6 border-b border-gray-100">
        <div className="flex flex-col items-center justify-center md:w-44 shrink-0">
          <AuthenticityScoreRing score={data.authenticityScore} />
        </div>
        <div className="flex-1 flex flex-col gap-4 justify-center">
          <div className="flex items-center gap-3 flex-wrap">
            <span className="text-sm font-semibold text-gray-700">Risk Collaboration:</span>
            <RiskBadge level={data.riskLevel} />
          </div>
          <div>
            <p className="text-xs font-semibold text-gray-500 uppercase tracking-wide mb-2">
              Audience Breakdown
            </p>
            <FollowerBreakdownBar
              real={data.realFollowersPct}
              suspicious={data.suspiciousFollowersPct}
              fake={data.fakeFollowersPct}
            />
          </div>
        </div>
      </div>

      {/* Engagement stats */}
      <div className="grid grid-cols-3 divide-x divide-gray-100">
        {[
          { label: "Engagement Rate", value: data.engagementRate },
          { label: "Avg Likes",       value: data.avgLikes },
          { label: "Avg Comments",    value: data.avgComments },
        ].map((s) => (
          <div key={s.label} className="flex flex-col items-center py-4 px-3 gap-0.5">
            <span className="text-base font-bold text-gray-900">{s.value}</span>
            <span className="text-xs text-gray-500">{s.label}</span>
          </div>
        ))}
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/components/fake-followers/AuthenticityScoreRing.tsx
````typescript
"use client";

interface Props { score: number }

export default function AuthenticityScoreRing({ score }: Props) {
  const radius = 54;
  const circumference = 2 * Math.PI * radius;
  const offset = circumference - (score / 100) * circumference;
  const color = score >= 70 ? "#22c55e" : score >= 40 ? "#f59e0b" : "#ef4444";

  return (
    <div className="relative w-36 h-36">
      <svg className="w-full h-full -rotate-90" viewBox="0 0 128 128" fill="none">
        <circle cx="64" cy="64" r={radius} stroke="#e5e7eb" strokeWidth="12" />
        <circle cx="64" cy="64" r={radius} stroke={color} strokeWidth="12"
          strokeLinecap="round"
          strokeDasharray={circumference}
          strokeDashoffset={offset}
          style={{ transition: "stroke-dashoffset 1s ease" }}
        />
      </svg>
      <div className="absolute inset-0 flex flex-col items-center justify-center">
        <span className="text-3xl font-bold text-gray-900">{score}%</span>
        <span className="text-xs text-gray-500 font-medium">Authenticity</span>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/components/fake-followers/FollowerBreakdownBar.tsx
````typescript
interface Props { real: number; suspicious: number; fake: number }

export default function FollowerBreakdownBar({ real, suspicious, fake }: Props) {
  return (
    <div className="w-full flex flex-col gap-3">
      <div className="flex h-4 w-full rounded-full overflow-hidden gap-0.5">
        <div className="bg-green-500 transition-all duration-700" style={{ width: `${real}%` }} />
        <div className="bg-amber-400 transition-all duration-700" style={{ width: `${suspicious}%` }} />
        <div className="bg-red-500 transition-all duration-700" style={{ width: `${fake}%` }} />
      </div>
      <div className="flex items-center justify-between text-xs text-gray-600">
        <div className="flex items-center gap-1.5">
          <span className="w-2.5 h-2.5 rounded-sm bg-green-500 inline-block" />
          <span>Real <strong className="text-gray-900">{real}%</strong></span>
        </div>
        <div className="flex items-center gap-1.5">
          <span className="w-2.5 h-2.5 rounded-sm bg-amber-400 inline-block" />
          <span>Suspicious <strong className="text-gray-900">{suspicious}%</strong></span>
        </div>
        <div className="flex items-center gap-1.5">
          <span className="w-2.5 h-2.5 rounded-sm bg-red-500 inline-block" />
          <span>Fake <strong className="text-gray-900">{fake}%</strong></span>
        </div>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/components/fake-followers/RiskBadge.tsx
````typescript
import type { RiskLevel } from "@/types";

const CONFIG: Record<RiskLevel, { bg: string; text: string; dot: string; label: string }> = {
  Low:    { bg: "bg-green-100", text: "text-green-700", dot: "bg-green-500", label: "Low Risk" },
  Medium: { bg: "bg-amber-100", text: "text-amber-700", dot: "bg-amber-500", label: "Medium Risk" },
  High:   { bg: "bg-red-100",   text: "text-red-700",   dot: "bg-red-500",   label: "High Risk" },
};

export default function RiskBadge({ level }: { level: RiskLevel }) {
  const c = CONFIG[level];
  return (
    <span className={`inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-sm font-semibold ${c.bg} ${c.text}`}>
      <span className={`w-2 h-2 rounded-full ${c.dot}`} />
      {c.label}
    </span>
  );
}
````

## File: capstone_frontend/src/components/MessagesSection.tsx
````typescript
// ============================================================
// FILE: src/components/MessagesSection.tsx
// ============================================================

"use client";

import { useState } from "react";
import type { Message } from "@/types";
import ChatModal from "@/components/ChatModal";

interface MessagesSectionProps {
  messages: Message[];
  loading: boolean;
  error: string | null;
}

export default function MessagesSection({
  messages,
  loading,
  error,
}: MessagesSectionProps) {
  const [chatTarget, setChatTarget] = useState<Message | null>(null);

  return (
    <>
      <div className="w-full p-7 bg-blue-600 rounded-2xl shadow-[0px_10px_40px_0px_rgba(0,0,0,0.25)] flex flex-col gap-2.5">
        <div className="px-2.5 py-2">
          <h3 className="text-white text-lg font-semibold">
            You have {messages.length} new messages
          </h3>
        </div>

        {loading && (
          <div className="bg-white rounded-2xl p-4 animate-pulse h-24" />
        )}

        {error && (
          <div className="bg-white rounded-2xl p-4 text-red-500 text-sm text-center">
            {error}
          </div>
        )}

        {!loading &&
          !error &&
          messages.map((msg) => (
            <div key={msg.id} className="px-1.5 py-3.5 bg-white rounded-2xl">
              <div className="flex items-center justify-between px-4 py-2.5 rounded-xl border border-gray-200">
                <div className="flex items-center gap-2.5 flex-1 min-w-0">
                  <img
                    src={msg.avatar}
                    alt={msg.name}
                    className="w-14 h-14 rounded-full object-cover shrink-0"
                  />
                  <div className="flex flex-col gap-1 min-w-0">
                    <span className="text-sm font-bold text-black">
                      {msg.name}
                    </span>
                    <p className="text-xs text-zinc-600 leading-4 line-clamp-2">
                      {msg.preview}
                    </p>
                  </div>
                </div>
                <button
                  onClick={() => setChatTarget(msg)}
                  className="shrink-0 flex items-center gap-2 px-5 py-2.5 bg-blue-600 rounded-xl text-white text-xs font-semibold hover:bg-blue-700 transition-colors ml-4"
                >
                  Open Chat
                  <svg
                    className="w-3.5 h-3"
                    fill="none"
                    stroke="currentColor"
                    viewBox="0 0 24 24"
                  >
                    <path
                      strokeLinecap="round"
                      strokeLinejoin="round"
                      strokeWidth={2.5}
                      d="M9 5l7 7-7 7"
                    />
                  </svg>
                </button>
              </div>
            </div>
          ))}
      </div>

      {/* Chat Modal — muncul saat tombol Open Chat ditekan */}
      {chatTarget && (
        <ChatModal
          creatorId={chatTarget.creatorId}
          creatorName={chatTarget.name}
          creatorAvatar={chatTarget.avatar}
          creatorSub="Kreator"
          onClose={() => setChatTarget(null)}
        />
      )}
    </>
  );
}
````

## File: capstone_frontend/src/components/payment/CampaignTabs.tsx
````typescript
interface CampaignTabsProps {
  active: string;
  counts: { all: number; unpaid: number; paid: number };
  onChange: (tab: string) => void;
}

const TABS = [
  { key: "all",    label: "Semua" },
  { key: "unpaid", label: "Belum dibayar" },
  { key: "paid",   label: "Sudah dibayar" },
];

export default function CampaignTabs({ active, counts, onChange }: CampaignTabsProps) {
  const countMap: Record<string, number> = {
    all: counts.all,
    unpaid: counts.unpaid,
    paid: counts.paid,
  };

  return (
    <div className="flex gap-1 border-b border-gray-200">
      {TABS.map((tab) => (
        <button
          key={tab.key}
          onClick={() => onChange(tab.key)}
          className={`px-4 py-2.5 text-sm font-medium transition-colors relative whitespace-nowrap ${
            active === tab.key
              ? "text-gray-900 after:absolute after:bottom-0 after:left-0 after:right-0 after:h-0.5 after:bg-gray-900"
              : "text-gray-500 hover:text-gray-700"
          }`}
        >
          {tab.label}
          {countMap[tab.key] > 0 && tab.key !== "all" && (
            <span className="ml-1.5 text-xs text-gray-400">({countMap[tab.key]})</span>
          )}
        </button>
      ))}
    </div>
  );
}
````

## File: capstone_frontend/src/components/payment/EmptyState.tsx
````typescript
interface EmptyStateProps {
  title?: string;
  description?: string;
}

export default function EmptyState({
  title = "Tidak ada data",
  description = "Belum ada item yang tersedia saat ini.",
}: EmptyStateProps) {
  return (
    <div className="flex flex-col items-center justify-center py-20 gap-3">
      <div className="text-5xl">📭</div>
      <h2 className="text-xl font-bold text-gray-800">{title}</h2>
      <p className="text-gray-500 text-sm text-center max-w-xs">{description}</p>
    </div>
  );
}
````

## File: capstone_frontend/src/components/payment/ErrorState.tsx
````typescript
interface ErrorStateProps {
  message: string;
  onRetry?: () => void;
}

export default function ErrorState({ message, onRetry }: ErrorStateProps) {
  return (
    <div className="flex flex-col items-center justify-center py-20 gap-4">
      <div className="text-5xl">⚠️</div>
      <h2 className="text-xl font-bold text-gray-800">Gagal Memuat Data</h2>
      <p className="text-gray-500 text-sm text-center max-w-xs">{message}</p>
      {onRetry && (
        <button
          onClick={onRetry}
          className="px-6 py-2.5 bg-blue-600 text-white rounded-xl text-sm font-medium hover:bg-blue-700 transition-colors"
        >
          Coba Lagi
        </button>
      )}
    </div>
  );
}
````

## File: capstone_frontend/src/components/payment/InvoiceSummary.tsx
````typescript
"use client";
import { useState } from "react";
import type { InvoiceBreakdownItem } from "@/types";

interface InvoiceSummaryProps {
  breakdown: InvoiceBreakdownItem[];
  adminFee: number;
}

function formatRupiah(n: number): string {
  return `Rp ${n.toLocaleString("id-ID")}`;
}

function CollapsibleRow({ item }: { item: InvoiceBreakdownItem }) {
  const [open, setOpen] = useState<boolean>(true);
  const hasChildren = item.children && item.children.length > 0;

  return (
    <div className="border-b border-gray-100 last:border-0">
      <button
        onClick={() => setOpen(!open)}
        className="w-full flex items-center justify-between py-3 text-left hover:bg-gray-50 transition-colors px-1 rounded"
      >
        <span className="text-sm font-semibold text-gray-900">{item.label}</span>
        <div className="flex items-center gap-2">
          <span className="text-sm font-bold text-gray-900">
            Total : {formatRupiah(item.amount)}
          </span>
          {hasChildren && (
            <span className="text-gray-400 text-xs">{open ? "∧" : "∨"}</span>
          )}
        </div>
      </button>
      {open && hasChildren && (
        <div className="pb-2 pl-2 space-y-1.5">
          {item.children!.map((child, idx) => (
            <div key={idx} className="flex items-center justify-between py-1">
              <span className="text-sm text-gray-600">{child.label}</span>
              <span className="text-sm text-gray-800">{formatRupiah(child.amount)}</span>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

function FlatRow({ item }: { item: InvoiceBreakdownItem }) {
  return (
    <div className="border-b border-gray-100 last:border-0">
      <div className="flex flex-col gap-1 py-3">
        <div className="flex items-center justify-between">
          <span className="text-sm font-semibold text-gray-900">{item.label}</span>
        </div>
        {item.children?.map((child, idx) => (
          <div key={idx} className="flex items-center justify-between pl-1">
            <span className="text-sm text-gray-600">{child.label}</span>
            <span className="text-sm text-gray-800">{formatRupiah(child.amount)}</span>
          </div>
        ))}
      </div>
    </div>
  );
}

export default function InvoiceSummary({ breakdown, adminFee }: InvoiceSummaryProps) {
  const subtotal = breakdown.reduce((sum, b) => sum + b.amount, 0);
  const total = subtotal + adminFee;

  return (
    <div className="bg-white rounded-2xl shadow-sm border border-gray-100 overflow-hidden">
      <div className="p-6">
        <h2 className="text-lg font-bold text-gray-900 text-center mb-4">Rincian Pembayaran</h2>
        <div className="divide-y divide-gray-100">
          {breakdown.map((item, idx) =>
            item.children && item.children.length > 0 ? (
              <CollapsibleRow key={idx} item={item} />
            ) : (
              <FlatRow key={idx} item={item} />
            )
          )}
        </div>

        {/* Add Ons flat display if not in breakdown */}
        <div className="mt-2 pt-4 border-t border-gray-200">
          <div className="flex items-center justify-between mb-3">
            <span className="text-sm font-semibold text-gray-900">Subtotal</span>
            <span className="text-sm font-bold text-gray-900">{formatRupiah(subtotal)}</span>
          </div>
          <div className="flex items-center justify-between mb-4">
            <span className="text-sm text-gray-600">Biaya Admin</span>
            <span className="text-sm text-gray-800">{formatRupiah(adminFee)}</span>
          </div>
          <div className="flex items-center justify-between pt-3 border-t border-gray-200">
            <span className="text-base font-bold text-gray-900">Total</span>
            <span className="text-base font-bold text-gray-900">{formatRupiah(total)}</span>
          </div>
        </div>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/components/payment/LoadingSkeleton.tsx
````typescript
interface LoadingSkeletonProps {
  rows?: number;
}

export function CampaignCardSkeleton() {
  return (
    <div className="bg-blue-500/60 rounded-2xl p-6 animate-pulse">
      <div className="h-6 bg-white/30 rounded w-48 mb-4" />
      <div className="flex gap-8 mb-4">
        <div className="h-4 bg-white/30 rounded w-32" />
        <div className="h-4 bg-white/30 rounded w-32" />
        <div className="h-4 bg-white/30 rounded w-32" />
      </div>
      <div className="h-2 bg-white/30 rounded-full mb-6" />
      <div className="bg-white rounded-2xl p-4">
        {[1, 2].map((i) => (
          <div key={i} className="flex items-center gap-4 py-3 border-b border-gray-100 last:border-0">
            <div className="w-10 h-10 bg-gray-200 rounded-full" />
            <div className="flex-1 h-4 bg-gray-200 rounded" />
            <div className="w-24 h-8 bg-gray-200 rounded-lg" />
            <div className="w-24 h-8 bg-gray-200 rounded-lg" />
          </div>
        ))}
      </div>
    </div>
  );
}

export function InvoiceDetailSkeleton() {
  return (
    <div className="animate-pulse space-y-4">
      <div className="bg-blue-500/60 rounded-2xl p-8">
        <div className="flex flex-col items-center gap-3">
          <div className="w-16 h-16 bg-white/30 rounded-full" />
          <div className="h-5 bg-white/30 rounded w-40" />
          <div className="h-4 bg-white/30 rounded w-28" />
        </div>
      </div>
      <div className="bg-white rounded-2xl p-6 space-y-4">
        {[1, 2, 3, 4, 5].map((i) => (
          <div key={i} className="flex justify-between">
            <div className="h-4 bg-gray-200 rounded w-32" />
            <div className="h-4 bg-gray-200 rounded w-24" />
          </div>
        ))}
      </div>
    </div>
  );
}

export default function LoadingSkeleton({ rows = 3 }: LoadingSkeletonProps) {
  return (
    <div className="space-y-4">
      {Array.from({ length: rows }).map((_, i) => (
        <CampaignCardSkeleton key={i} />
      ))}
    </div>
  );
}
````

## File: capstone_frontend/src/components/payment/PaymentCard.tsx
````typescript
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import ProgressBar from "./ProgressBar";
import PaymentRow from "./PaymentRow";
import CampaignTabs from "./CampaignTabs";
import type { Campaign, PaymentInfluencer } from "@/types";

interface PaymentCardProps {
  campaign: Campaign;
  defaultOpen?: boolean;
}

function formatRupiah(amount: number): string {
  return `Rp ${amount.toLocaleString("id-ID")}`;
}

export default function PaymentCard({
  campaign,
  defaultOpen = false,
}: PaymentCardProps) {
  const router = useRouter();

  const [open, setOpen] = useState<boolean>(defaultOpen);
  const [activeTab, setActiveTab] = useState<string>("all");

  const percent =
    campaign.totalAmount > 0
      ? Math.round((campaign.paidAmount / campaign.totalAmount) * 100)
      : 0;

  const filtered = campaign.influencers.filter(
    (inf: PaymentInfluencer) => {
      if (activeTab === "paid") {
        return inf.status === "paid";
      }

      if (activeTab === "unpaid") {
        return (
          inf.status === "pending" ||
          inf.status === "overdue"
        );
      }

      return true;
    }
  );

  const unpaidCount = campaign.influencers.filter(
    (i) =>
      i.status === "pending" ||
      i.status === "overdue"
  ).length;

  const paidCount = campaign.influencers.filter(
    (i) => i.status === "paid"
  ).length;

  return (
    <div className="bg-blue-600 rounded-2xl overflow-hidden shadow-md">
      {/* Header */}
      <div className="p-6">
        <div className="flex items-start justify-between mb-4">
          <h2 className="text-white text-xl font-bold">
            {campaign.title}
          </h2>

          <div className="flex -space-x-2">
            {campaign.influencers
              .slice(0, 3)
              .map((inf) => (
                <img
                  key={inf.id}
                  src={inf.avatar}
                  alt={inf.name}
                  className="w-8 h-8 rounded-full border-2 border-blue-600 object-cover"
                />
              ))}

            {campaign.influencers.length > 3 && (
              <div className="w-8 h-8 rounded-full border-2 border-blue-600 bg-blue-800 flex items-center justify-center">
                <span className="text-white text-[9px] font-bold">
                  +{campaign.influencers.length - 3}
                </span>
              </div>
            )}
          </div>
        </div>

        <div className="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-4 text-white/90 text-sm">
          <div>
            <p className="text-white/70 text-xs">
              Total seluruh tagihan
            </p>
            <p className="font-semibold">
              {formatRupiah(campaign.totalAmount)}
            </p>
          </div>

          <div>
            <p className="text-white/70 text-xs">
              Tagihan yang sudah dibayar
            </p>
            <p className="font-semibold">
              {campaign.paidInfluencers} dari{" "}
              {campaign.totalInfluencers} tagihan
            </p>
          </div>

          <div>
            <p className="text-white/70 text-xs">
              Sisa tagihan yang belum dibayar
            </p>
            <p className="font-semibold">
              {formatRupiah(campaign.remainingAmount)}
            </p>
          </div>
        </div>

        <ProgressBar
          percent={percent}
          label={`${percent}% Pembayaran selesai`}
        />

        {/* BUTTONS */}
        <div className="flex justify-end gap-2 mt-4">
          <button
            onClick={() => setOpen(!open)}
            className="px-4 py-2 bg-white text-blue-600 text-sm font-medium rounded-full hover:bg-blue-50 transition-colors"
          >
            {open ? "Sembunyikan ∨" : "Lihat Detail ›"}
          </button>

          <button
            onClick={() =>
              router.push(
                `/payment/invoice/${campaign.id}`
              )
            }
            className="px-4 py-2 bg-blue-800 text-white text-sm font-medium rounded-full hover:bg-blue-900 transition-colors"
          >
            Invoice »
          </button>
        </div>
      </div>

      {/* Expanded Content */}
      {open && (
        <div className="bg-white mx-3 mb-3 rounded-2xl overflow-hidden">
          <div className="px-4 pt-4">
            <CampaignTabs
              active={activeTab}
              counts={{
                all: campaign.influencers.length,
                unpaid: unpaidCount,
                paid: paidCount,
              }}
              onChange={setActiveTab}
            />
          </div>

          <div className="px-4 pb-2">
            {filtered.length === 0 ? (
              <p className="text-center py-6 text-gray-400 text-sm">
                Tidak ada data
              </p>
            ) : (
              filtered.map((inf) => (
                <PaymentRow
                  key={inf.id}
                  influencer={inf}
                  invoiceId={`INV-${campaign.id}-${inf.id}`}
                />
              ))
            )}
          </div>
        </div>
      )}
    </div>
  );
}
````

## File: capstone_frontend/src/components/payment/PaymentMethodAccordion.tsx
````typescript
"use client";
import { useState } from "react";
import { ChevronDown } from "lucide-react";
import type { PaymentMethodOption } from "@/types";

interface PaymentMethodAccordionProps {
  methods: PaymentMethodOption[];
  selected: string | null;
  onSelect: (id: string) => void;
}

const BRAND_COLORS: Record<string, string> = {
  BNI: "bg-orange-500",
  BCA: "bg-blue-600",
  BSI: "bg-green-600",
  VISA: "bg-blue-700",
  Mastercard: "bg-red-600",
  JCO: "bg-orange-600",
  Dana: "bg-blue-500",
  GoPay: "bg-green-500",
  OVO: "bg-purple-600",
  ShopeePay: "bg-orange-500",
  Indomaret: "bg-red-500",
  Alfamart: "bg-red-600",
};

const METHOD_ICONS: Record<string, React.ReactNode> = {
  bank:   <span className="text-gray-600">🏦</span>,
  card:   <span className="text-gray-600">💳</span>,
  retail: <span className="text-gray-600">🏪</span>,
  wallet: <span className="text-gray-600">👝</span>,
  qr:     <span className="text-gray-600">⊞</span>,
};

function BrandChip({ label }: { label: string }) {
  const bg = BRAND_COLORS[label] ?? "bg-gray-400";
  return (
    <span className={`${bg} text-white text-[9px] font-bold px-2 py-0.5 rounded`}>
      {label}
    </span>
  );
}

export default function PaymentMethodAccordion({
  methods,
  selected,
  onSelect,
}: PaymentMethodAccordionProps) {
  const [openId, setOpenId] = useState<string | null>("qris");

  const toggle = (id: string) => {
    setOpenId((prev) => (prev === id ? null : id));
    onSelect(id);
  };

  return (
    <div className="space-y-0 border border-gray-200 rounded-xl overflow-hidden divide-y divide-gray-200">
      {methods.map((method) => {
        const isOpen = openId === method.id;
        const isSelected = selected === method.id;

        return (
          <div key={method.id} className={`${isSelected ? "bg-blue-50" : "bg-white"}`}>
            <button
              onClick={() => toggle(method.id)}
              className="w-full flex items-center justify-between px-4 py-3.5 text-left hover:bg-gray-50 transition-colors"
            >
              <div className="flex items-center gap-3">
                <span className="text-lg">{METHOD_ICONS[method.icon] ?? "💰"}</span>
                <span className="text-sm font-medium text-gray-800">{method.label}</span>
              </div>
              <div className="flex items-center gap-2">
                {method.brands.slice(0, 4).map((brand) => (
                  <BrandChip key={brand} label={brand} />
                ))}
                <ChevronDown
                  className={`w-4 h-4 text-gray-400 transition-transform ${isOpen ? "rotate-180" : ""}`}
                />
              </div>
            </button>

            {isOpen && method.id === "qris" && (
              <div className="px-4 pb-5">
                {/* Fraud warning */}
                <div className="bg-blue-50 border border-blue-200 rounded-xl p-3 mb-3">
                  <p className="text-sm font-semibold text-gray-800 mb-1">
                    Lindungi Diri Anda dari Penipuan
                  </p>
                  <p className="text-xs text-gray-600">
                    Pastikan nama merchant, jumlah pembayaran, dan detail lainnya sudah benar.
                    Selalu periksa sebelum melanjutkan pembayaran.
                  </p>
                </div>
                {/* QR Limit notice */}
                <div className="bg-red-50 border border-red-200 rounded-xl p-2.5 mb-4 flex items-center gap-2">
                  <span className="text-red-500 text-sm">⚠</span>
                  <p className="text-xs text-red-600">
                    Limit Transaksi Pembayaran menggunakan QR Per Transaksi Rp. 10.000.000
                  </p>
                </div>
                <p className="text-xs text-gray-500 text-center mb-3">
                  Kami menerima pembayaran QR via semua bank dan e-wallet ternama
                </p>
                {/* Mock QR */}
                <div className="flex justify-center">
                  <div className="w-48 h-48 bg-blue-600 rounded-xl flex items-center justify-center">
                    <div className="w-40 h-40 bg-white rounded-lg p-2">
                      <div className="w-full h-full bg-gray-900 rounded grid grid-cols-5 gap-0.5 p-1.5">
                        {Array.from({ length: 25 }).map((_, i) => (
                          <div
                            key={i}
                            className={`rounded-sm ${
                              [0, 1, 2, 3, 4, 5, 9, 10, 14, 15, 19, 20, 21, 22, 23, 24, 6, 12, 18].includes(i)
                                ? "bg-gray-900"
                                : "bg-white"
                            }`}
                          />
                        ))}
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            )}

            {isOpen && method.id === "bank_transfer" && (
              <div className="px-4 pb-4 space-y-2">
                {["BNI", "BCA", "BSI", "Mandiri", "BRI", "CIMB", "BTN", "Permata"].map((bank) => (
                  <div key={bank} className="flex items-center gap-3 p-3 border border-gray-100 rounded-lg hover:bg-gray-50 cursor-pointer">
                    <BrandChip label={bank} />
                    <span className="text-sm text-gray-700">{bank}</span>
                  </div>
                ))}
              </div>
            )}

            {isOpen && method.id === "e_wallet" && (
              <div className="px-4 pb-4 grid grid-cols-2 gap-2">
                {["Dana", "GoPay", "OVO", "ShopeePay", "LinkAja"].map((wallet) => (
                  <div key={wallet} className="flex items-center gap-2 p-3 border border-gray-100 rounded-lg hover:bg-gray-50 cursor-pointer">
                    <BrandChip label={wallet} />
                    <span className="text-sm text-gray-700">{wallet}</span>
                  </div>
                ))}
              </div>
            )}

            {isOpen && !["qris", "bank_transfer", "e_wallet"].includes(method.id) && (
              <div className="px-4 pb-4">
                <p className="text-sm text-gray-500">Pilih metode {method.label} untuk melanjutkan.</p>
              </div>
            )}
          </div>
        );
      })}
    </div>
  );
}
````

## File: capstone_frontend/src/components/payment/PaymentRow.tsx
````typescript
import { useRouter } from "next/navigation";
import StatusBadge from "./StatusBadge";
import type { PaymentInfluencer } from "@/types";

interface PaymentRowProps {
  influencer: PaymentInfluencer;
  invoiceId?: string;
}

function formatRupiah(amount: number): string {
  return `Rp ${amount.toLocaleString("id-ID")}`;
}

export default function PaymentRow({ influencer, invoiceId }: PaymentRowProps) {
  const router = useRouter();

  const handlePay = () => {
    const id = invoiceId ?? `invoice-${influencer.id}`;
    router.push(`/payment/detail/${id}`);
  };

  return (
    <div className="flex flex-wrap items-center gap-3 py-3 border-b border-gray-100 last:border-0">
      {/* Avatar + Name */}
      <div className="flex items-center gap-3 flex-1 min-w-[160px]">
        <img
          src={influencer.avatar}
          alt={influencer.name}
          className="w-10 h-10 rounded-full object-cover shrink-0"
        />
        <div>
          <p className="text-sm font-semibold text-gray-900">{influencer.name}</p>
          <p className="text-xs text-gray-500">{influencer.handle}</p>
        </div>
      </div>

      {/* Method */}
      <div className="flex flex-col min-w-[80px]">
        <span className="text-[10px] text-gray-500 font-medium">Metode</span>
        <span className="text-sm text-gray-800">{influencer.method}</span>
      </div>

      {/* Amount */}
      <div className="flex flex-col min-w-[100px]">
        <span className="text-[10px] text-gray-500 font-medium">Tagihan</span>
        <span className="text-sm font-semibold text-gray-900">{formatRupiah(influencer.amount)}</span>
      </div>

      {/* Status */}
      <div className="flex flex-col min-w-[80px]">
        <span className="text-[10px] text-gray-500 font-medium">Status</span>
        <StatusBadge status={influencer.status} />
      </div>

      {/* Actions */}
      <div className="flex items-center gap-2 ml-auto">
        <button className="px-3 py-1.5 bg-blue-600 text-white text-xs font-medium rounded-lg hover:bg-blue-700 transition-colors">
          bukti
        </button>
        <button
          onClick={handlePay}
          className="flex items-center gap-1.5 px-3 py-1.5 bg-blue-600 text-white text-xs font-medium rounded-lg hover:bg-blue-700 transition-colors"
        >
          Bayar →
        </button>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/components/payment/ProgressBar.tsx
````typescript
interface ProgressBarProps {
  percent: number;
  label?: string;
  className?: string;
}

export default function ProgressBar({ percent, label, className = "" }: ProgressBarProps) {
  const clamped = Math.min(100, Math.max(0, percent));
  return (
    <div className={`w-full ${className}`}>
      {label && (
        <div className="flex justify-end mb-1">
          <span className="text-white/90 text-xs">{label}</span>
        </div>
      )}
      <div className="w-full h-2 bg-white/30 rounded-full overflow-hidden">
        <div
          className="h-full bg-yellow-400 rounded-full transition-all duration-500"
          style={{ width: `${clamped}%` }}
        />
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/components/payment/SearchBar.tsx
````typescript
import { Search } from "lucide-react";

interface SearchBarProps {
  value: string;
  onChange: (v: string) => void;
  placeholder?: string;
}

export default function SearchBar({ value, onChange, placeholder = "Search..." }: SearchBarProps) {
  return (
    <div className="relative flex-1">
      <Search className="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400 pointer-events-none" />
      <input
        type="text"
        value={value}
        onChange={(e) => onChange(e.target.value)}
        placeholder={placeholder}
        className="w-full pl-9 pr-4 py-2 border border-black-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500/40 focus:border-blue-500 transition-all"
      />
    </div>
  );
}
````

## File: capstone_frontend/src/components/payment/StatusBadge.tsx
````typescript
import type { PaymentStatus } from "@/types";

interface StatusBadgeProps {
  status: PaymentStatus;
}

const CONFIG: Record<PaymentStatus, { label: string; dot: string; text: string; bg: string }> = {
  pending:   { label: "Pending",   dot: "bg-orange-400", text: "text-orange-600", bg: "bg-orange-50" },
  paid:      { label: "Paid",      dot: "bg-blue-500",   text: "text-blue-600",   bg: "bg-blue-50"   },
  overdue:   { label: "Overdue",   dot: "bg-red-500",    text: "text-red-600",    bg: "bg-red-50"    },
  cancelled: { label: "Cancelled", dot: "bg-gray-400",   text: "text-gray-600",   bg: "bg-gray-100"  },
};

export default function StatusBadge({ status }: StatusBadgeProps) {
  const c = CONFIG[status] ?? CONFIG.pending;
  return (
    <span className={`inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-medium ${c.bg} ${c.text}`}>
      <span className={`w-1.5 h-1.5 rounded-full ${c.dot}`} />
      {c.label}
    </span>
  );
}
````

## File: capstone_frontend/src/components/PerformanceChart.tsx
````typescript
"use client";
// ============================================================
// FILE: src/components/PerformanceChart.tsx
// ============================================================

import { useState, useEffect, useRef } from "react";
import {
  AreaChart, Area, XAxis, YAxis,
  CartesianGrid, Tooltip, ResponsiveContainer,
} from "recharts";

// ── Types ─────────────────────────────────────────────────────

export type Period     = "7 Days" | "30 Days" | "3 Months";
export type MetricType = "campaigns" | "reach" | "audience" | "engagement" | "budget";

interface DataPoint {
  day: string;
  value: number;
}

interface MetricOption {
  value: MetricType;
  label: string;
  /** Satuan yang ditampilkan di tooltip & YAxis */
  unit: string;
}

// ── Konfigurasi Metric ─────────────────────────────────────────

const metricOptions: MetricOption[] = [
  { value: "campaigns",  label: "Total Campaigns", unit: ""  },
  { value: "reach",      label: "Total Reach",     unit: "M" },
  { value: "audience",   label: "Audience",        unit: "M" },
  { value: "engagement", label: "Engagement Rate", unit: "%" },
  { value: "budget",     label: "Budget Used",     unit: "K" },
];

const PERIODS: Period[] = ["7 Days", "30 Days", "3 Months"];

// ── Mock Data: Record<MetricType, Record<Period, DataPoint[]>> ─
// Setiap metric punya 3 dataset berbeda — satu per periode.
// Label sumbu-X sengaja berbeda: harian / mingguan / bulanan
// agar perubahan grafik terlihat jelas oleh user.
//
// Migrasi ke backend: ganti isi `getAnalyticsData()` di bawah
// dengan fetch ke:
//   GET /api/dashboard/analytics?metric=<MetricType>&period=<Period>

const chartDataMap: Record<MetricType, Record<Period, DataPoint[]>> = {
  // ── campaigns ──────────────────────────────────────────────
  campaigns: {
    "7 Days": [
      { day: "Mon", value: 8  }, { day: "Tue", value: 10 },
      { day: "Wed", value: 12 }, { day: "Thu", value: 11 },
      { day: "Fri", value: 14 }, { day: "Sat", value: 13 },
      { day: "Sun", value: 9  },
    ],
    "30 Days": [
      { day: "W1", value: 32 }, { day: "W2", value: 41 },
      { day: "W3", value: 38 }, { day: "W4", value: 47 },
    ],
    "3 Months": [
      { day: "Jan", value: 110 }, { day: "Feb", value: 145 },
      { day: "Mar", value: 162 },
    ],
  },

  // ── reach ──────────────────────────────────────────────────
  reach: {
    "7 Days": [
      { day: "Mon", value: 2.1 }, { day: "Tue", value: 2.8 },
      { day: "Wed", value: 4.0 }, { day: "Thu", value: 4.5 },
      { day: "Fri", value: 5.2 }, { day: "Sat", value: 4.8 },
      { day: "Sun", value: 3.9 },
    ],
    "30 Days": [
      { day: "W1", value: 12.4 }, { day: "W2", value: 16.8 },
      { day: "W3", value: 21.3 }, { day: "W4", value: 19.0 },
    ],
    "3 Months": [
      { day: "Jan", value: 58.2 }, { day: "Feb", value: 74.5 },
      { day: "Mar", value: 91.0 },
    ],
  },

  // ── audience ───────────────────────────────────────────────
  audience: {
    "7 Days": [
      { day: "Mon", value: 5.5 }, { day: "Tue", value: 6.1 },
      { day: "Wed", value: 6.8 }, { day: "Thu", value: 7.2 },
      { day: "Fri", value: 7.0 }, { day: "Sat", value: 6.4 },
      { day: "Sun", value: 5.8 },
    ],
    "30 Days": [
      { day: "W1", value: 24.2 }, { day: "W2", value: 27.8 },
      { day: "W3", value: 30.1 }, { day: "W4", value: 33.5 },
    ],
    "3 Months": [
      { day: "Jan", value: 95.0 }, { day: "Feb", value: 118.3 },
      { day: "Mar", value: 140.7 },
    ],
  },

  // ── engagement ─────────────────────────────────────────────
  engagement: {
    "7 Days": [
      { day: "Mon", value: 6.2 }, { day: "Tue", value: 7.1 },
      { day: "Wed", value: 8.4 }, { day: "Thu", value: 9.0 },
      { day: "Fri", value: 8.7 }, { day: "Sat", value: 7.8 },
      { day: "Sun", value: 4.0 },
    ],
    "30 Days": [
      { day: "W1", value: 5.8 }, { day: "W2", value: 7.3 },
      { day: "W3", value: 8.9 }, { day: "W4", value: 6.4 },
    ],
    "3 Months": [
      { day: "Jan", value: 5.1 }, { day: "Feb", value: 7.6 },
      { day: "Mar", value: 8.2 },
    ],
  },

  // ── budget ─────────────────────────────────────────────────
  budget: {
    "7 Days": [
      { day: "Mon", value: 10 }, { day: "Tue", value: 15 },
      { day: "Wed", value: 20 }, { day: "Thu", value: 25 },
      { day: "Fri", value: 30 }, { day: "Sat", value: 28 },
      { day: "Sun", value: 18 },
    ],
    "30 Days": [
      { day: "W1", value: 62 }, { day: "W2", value: 85 },
      { day: "W3", value: 110 }, { day: "W4", value: 97 },
    ],
    "3 Months": [
      { day: "Jan", value: 280 }, { day: "Feb", value: 340 },
      { day: "Mar", value: 415 },
    ],
  },
};

// ── Abstraction Layer ──────────────────────────────────────────
// Semua akses data melalui fungsi ini.
// Untuk migrasi backend, HANYA fungsi ini yang perlu diubah:
//
//   async function getAnalyticsData(metric, period) {
//     const res = await fetch(
//       `/api/dashboard/analytics?metric=${metric}&period=${encodeURIComponent(period)}`
//     );
//     return res.json() as Promise<DataPoint[]>;
//   }

async function getAnalyticsData(
  metric: MetricType,
  period: Period,
): Promise<DataPoint[]> {
  // Simulasi async agar arsitektur identik dengan versi API nyata
  return Promise.resolve(chartDataMap[metric][period]);
}

// ── Komponen Utama ─────────────────────────────────────────────

export default function PerformanceChart() {
  const [activePeriod,    setActivePeriod]    = useState<Period>("7 Days");
  const [selectedMetric,  setSelectedMetric]  = useState<MetricType>("engagement");
  const [isDropdownOpen,  setIsDropdownOpen]  = useState(false);
  const [chartData,       setChartData]       = useState<DataPoint[]>(
    chartDataMap["engagement"]["7 Days"],   // initial data — tidak kosong saat render pertama
  );

  const dropdownRef = useRef<HTMLDivElement>(null);

  // ── Load data setiap kali metric atau periode berubah ──────
  useEffect(() => {
    let cancelled = false;

    async function loadData() {
      const data = await getAnalyticsData(selectedMetric, activePeriod);
      if (!cancelled) setChartData(data);
    }

    loadData();

    // Cleanup: abaikan response jika komponen sudah unmount
    // atau effect dijalankan ulang sebelum response tiba
    return () => { cancelled = true; };
  }, [selectedMetric, activePeriod]);

  // ── Tutup dropdown saat klik di luar ──────────────────────
  useEffect(() => {
    function handleClickOutside(e: MouseEvent) {
      if (dropdownRef.current && !dropdownRef.current.contains(e.target as Node)) {
        setIsDropdownOpen(false);
      }
    }
    document.addEventListener("mousedown", handleClickOutside);
    return () => document.removeEventListener("mousedown", handleClickOutside);
  }, []);

  const activeMetric = metricOptions.find((m) => m.value === selectedMetric)!;

  return (
    <div className="flex-1 bg-white rounded-3xl p-5 shadow-sm border border-gray-100">

      {/* ── Header ────────────────────────────────────────── */}
      <div className="flex items-start justify-between mb-4">
        <div>
          <h3 className="text-sm font-bold text-gray-800">Performance Analytics</h3>
          <div className="mt-1 flex items-center">
            <div className="w-7 h-0.5 bg-cyan-400" />
            <div className="flex-1 h-px bg-gray-200" />
          </div>
        </div>

        {/* ── Metric Dropdown ───────────────────────────── */}
        <div ref={dropdownRef} className="relative">
          <button
            onClick={() => setIsDropdownOpen((prev) => !prev)}
            className="flex items-center gap-1 text-gray-500 text-xs hover:text-gray-700 transition-colors"
            aria-haspopup="listbox"
            aria-expanded={isDropdownOpen}
          >
            <span>{activeMetric.label}</span>
            <svg
              className={`w-3 h-3 transition-transform duration-200 ${isDropdownOpen ? "rotate-180" : ""}`}
              fill="currentColor"
              viewBox="0 0 20 20"
            >
              <path
                fillRule="evenodd"
                d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z"
                clipRule="evenodd"
              />
            </svg>
          </button>

          {isDropdownOpen && (
            <ul
              role="listbox"
              className="absolute right-0 mt-1 w-44 bg-white border border-gray-200 rounded-xl shadow-lg z-10
                         animate-[fadeIn_0.15s_ease-out]"
            >
              {metricOptions.map((option) => (
                <li
                  key={option.value}
                  role="option"
                  aria-selected={option.value === selectedMetric}
                  onClick={() => {
                    setSelectedMetric(option.value);
                    setIsDropdownOpen(false);
                  }}
                  className={`px-3 py-2 text-xs cursor-pointer transition-colors
                    ${option.value === selectedMetric
                      ? "bg-blue-50 text-blue-600 font-medium"
                      : "text-gray-600 hover:bg-gray-50"
                    }
                    first:rounded-t-xl last:rounded-b-xl`}
                >
                  {option.label}
                </li>
              ))}
            </ul>
          )}
        </div>
      </div>

      {/* ── Period Tabs ───────────────────────────────────── */}
      <div className="flex gap-1.5 mb-4">
        {PERIODS.map((p) => (
          <button
            key={p}
            onClick={() => setActivePeriod(p)}
            className={`px-2 py-[3px] rounded text-[10px] transition-colors ${
              activePeriod === p
                ? "bg-blue-600 text-white"
                : "bg-white border border-blue-600 text-blue-600"
            }`}
          >
            {p}
          </button>
        ))}
      </div>

      {/* ── Area Chart ────────────────────────────────────── */}
      <ResponsiveContainer width="100%" height={220}>
        <AreaChart
          data={chartData}
          margin={{ top: 8, right: 8, left: -20, bottom: 0 }}
        >
          <defs>
            <linearGradient id="metricGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="5%"  stopColor="#2563EB" stopOpacity={0.3} />
              <stop offset="95%" stopColor="#2563EB" stopOpacity={0.03} />
            </linearGradient>
          </defs>
          <CartesianGrid strokeDasharray="3 3" stroke="#E5E7EB" />
          <XAxis
            dataKey="day"
            tick={{ fontSize: 11, fill: "#6B7280" }}
            axisLine={false}
            tickLine={false}
          />
          <YAxis
            tickFormatter={(v: number) => `${v}${activeMetric.unit}`}
            tick={{ fontSize: 11, fill: "#6B7280" }}
            axisLine={false}
            tickLine={false}
          />
          <Tooltip
            formatter={(v: number) => [`${v}${activeMetric.unit}`, activeMetric.label]}
            contentStyle={{ fontSize: 12, borderRadius: 8 }}
          />
          <Area
            type="monotone"
            dataKey="value"
            stroke="#2563EB"
            strokeWidth={2}
            fill="url(#metricGrad)"
            dot={{ r: 4, fill: "#2563EB", stroke: "#fff", strokeWidth: 2 }}
            activeDot={{ r: 6, fill: "#2563EB", stroke: "#fff", strokeWidth: 2 }}
            animationDuration={500}
            animationBegin={0}
          />
        </AreaChart>
      </ResponsiveContainer>

    </div>
  );
}
````

## File: capstone_frontend/src/components/RateCardModal.tsx
````typescript
// ============================================================
// FILE: src/components/RateCardModal.tsx
// Modal Rate Card kreator — mengikuti pola ChatModal.tsx
// Digunakan oleh: CreatorCard, CreatorCardList (search page)
// ============================================================

"use client";

import { X, TrendingUp, Eye, Users } from "lucide-react";
import { getRateCardByFollowers } from "@/lib/rateCardHelper";
import type { Creator } from "@/types";

export interface RateCardModalProps {
  creator: Creator;
  onClose: () => void;
  onContactCreator: () => void;
}

// Verified badge — identik dengan CreatorCard.tsx
function Verified() {
  return (
    <div className="w-4 h-4 rounded-full bg-blue-500 flex items-center justify-center shrink-0">
      <svg className="w-2.5 h-2.5 text-white" fill="currentColor" viewBox="0 0 20 20">
        <path
          fillRule="evenodd"
          d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
          clipRule="evenodd"
        />
      </svg>
    </div>
  );
}

export default function RateCardModal({ creator, onClose, onContactCreator }: RateCardModalProps) {
  const rateCard = getRateCardByFollowers(creator.followers);

  // Tutup saat klik backdrop — pola dari ChatModal.tsx
  const handleBackdropClick = (e: React.MouseEvent<HTMLDivElement>) => {
    if (e.target === e.currentTarget) onClose();
  };

  return (
    <div
      className="fixed inset-0 z-50 bg-black/40 flex items-center justify-center p-4"
      onClick={handleBackdropClick}
    >
      <div
        className="bg-white rounded-2xl shadow-2xl w-full max-w-lg flex flex-col overflow-hidden"
        style={{ maxHeight: "90vh" }}
      >
        {/* ── Header ── */}
        <div className="flex items-center gap-3 px-5 py-4 border-b border-gray-100">
          <img
            src={creator.avatar}
            alt={creator.name}
            className="w-11 h-11 rounded-full object-cover shrink-0"
          />
          <div className="flex-1 min-w-0">
            <div className="flex items-center gap-1.5">
              <p className="font-semibold text-gray-900 text-sm truncate">{creator.name}</p>
              <Verified />
            </div>
            <p className="text-xs text-gray-400 truncate">{creator.handle}</p>
          </div>
          {/* Tier badge */}
          <span className={`text-xs font-semibold px-2.5 py-1 rounded-full ${rateCard.tierColor}`}>
            {rateCard.tier}
          </span>
          <button
            onClick={onClose}
            className="p-1.5 hover:bg-gray-100 rounded-lg transition-colors ml-1"
            aria-label="Tutup Rate Card"
          >
            <X className="w-5 h-5 text-gray-500" />
          </button>
        </div>

        {/* ── Scrollable body ── */}
        <div className="overflow-y-auto flex-1">
          {/* Stats row */}
          <div className="flex items-center justify-around px-5 py-4 border-b border-gray-100 bg-gray-50">
            <div className="flex flex-col items-center gap-0.5">
              <div className="flex items-center gap-1 text-gray-400">
                <Users className="w-3.5 h-3.5" />
                <span className="text-xs font-medium">Followers</span>
              </div>
              <span className="text-base font-bold text-sky-950">{creator.followers}</span>
            </div>
            <div className="w-px h-8 bg-gray-200" />
            <div className="flex flex-col items-center gap-0.5">
              <div className="flex items-center gap-1 text-gray-400">
                <TrendingUp className="w-3.5 h-3.5" />
                <span className="text-xs font-medium">Engagement</span>
              </div>
              <span className="text-base font-bold text-sky-950">{creator.engagement}</span>
            </div>
            <div className="w-px h-8 bg-gray-200" />
            <div className="flex flex-col items-center gap-0.5">
              <div className="flex items-center gap-1 text-gray-400">
                <Eye className="w-3.5 h-3.5" />
                <span className="text-xs font-medium">Avg Views</span>
              </div>
              <span className="text-base font-bold text-sky-950">{creator.avgViews}</span>
            </div>
          </div>

          {/* Pricing table */}
          <div className="px-5 py-4">
            <h3 className="text-sm font-bold text-gray-800 mb-3">Estimasi Harga Konten</h3>
            <div className="flex flex-col gap-2">
              {rateCard.items.map((item, idx) => (
                <div
                  key={idx}
                  className="flex items-center justify-between px-4 py-3 rounded-xl border border-gray-100 hover:border-gray-200 hover:bg-gray-50 transition-colors"
                >
                  <div className="flex flex-col gap-0.5">
                    <span className="text-xs font-semibold text-gray-700">{item.contentType}</span>
                    <span className="text-xs text-gray-400">{item.platform}</span>
                  </div>
                  <span className="text-sm font-bold text-blue-600">{item.price}</span>
                </div>
              ))}
            </div>
            <p className="text-[11px] text-gray-400 mt-3 leading-relaxed">{rateCard.note}</p>
          </div>

          {/* Category info */}
          <div className="px-5 pb-4">
            <div className="flex items-center gap-2 px-4 py-3 bg-blue-50 rounded-xl">
              <span className="text-xs text-blue-700">
                <strong>Niche:</strong> {creator.category} · <strong>Lokasi:</strong> {creator.location}
              </span>
            </div>
          </div>
        </div>

        {/* ── Footer CTA ── */}
        <div className="px-5 py-4 border-t border-gray-100 flex gap-2">
          <button
            onClick={onClose}
            className="flex-1 py-2.5 border border-gray-200 text-gray-600 text-sm font-medium rounded-full hover:bg-gray-50 transition-colors"
          >
            Tutup
          </button>
          <button
            onClick={onContactCreator}
            className="flex-1 py-2.5 bg-blue-600 text-white text-sm font-semibold rounded-full hover:bg-blue-700 transition-colors"
          >
            Hubungi Kreator
          </button>
        </div>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/components/SavedCreators.tsx
````typescript
// ============================================================
// FILE: src/components/SavedCreators.tsx
// Dashboard widget — mini list. Klik "Lihat Semua" → /saved-creators
// ============================================================

import Link from "next/link";
import type { Creator } from "@/types";

interface SavedCreatorsProps {
  creators: Creator[];
  loading: boolean;
  error: string | null;
}

export default function SavedCreators({ creators, loading, error }: SavedCreatorsProps) {
  return (
    <div className="w-full lg:w-80 xl:w-96 bg-white rounded-3xl p-5 shadow-sm border border-gray-100 flex flex-col gap-3">
      <h3 className="text-lg font-bold text-black px-1">Kreator yang di Simpan</h3>

      <div className="flex flex-col gap-2.5 bg-white rounded-2xl p-3">
        {loading && [1, 2, 3].map((i) => (
          <div key={i} className="h-16 bg-gray-100 rounded-xl animate-pulse" />
        ))}

        {error && (
          <p className="text-center py-4 text-red-500 text-sm">{error}</p>
        )}

        {!loading && !error && creators.slice(0, 3).map((c) => (
          <div key={c.id} className="flex items-center justify-between px-4 py-2.5 rounded-xl border border-gray-200">
            <div className="flex items-center gap-2.5">
              <img src={c.avatar} alt={c.name} className="w-12 h-12 rounded-full object-cover" />
              <div className="flex flex-col gap-[3px]">
                <div className="flex items-center gap-1.5">
                  <span className="text-sm font-semibold text-black">{c.name}</span>
                  <div className="w-4 h-4 rounded-full bg-blue-500 flex items-center justify-center">
                    <svg className="w-2.5 h-2.5 text-white" fill="currentColor" viewBox="0 0 20 20">
                      <path fillRule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clipRule="evenodd" />
                    </svg>
                  </div>
                </div>
                <span className="text-xs text-gray-500">{c.handle}</span>
                <div className="flex items-center gap-1">
                  <span className="text-xs text-gray-500">{c.location}</span>
                  <span className="w-1 h-1 bg-gray-400 rounded-full inline-block" />
                  <span className="text-xs text-gray-500">{c.category}</span>
                </div>
              </div>
            </div>
            <div className="flex flex-col items-center gap-0.5 w-20">
              <span className="text-xs font-medium text-slate-500">Followers</span>
              <span className="text-lg font-semibold text-sky-950">{c.followers}</span>
            </div>
          </div>
        ))}

        {!loading && !error && (
          <div className="flex justify-center mt-1">
            <Link
              href="/saved-creators"
              className="px-5 py-1.5 bg-blue-600 text-white text-xs font-medium rounded-lg hover:bg-blue-700 transition-colors"
            >
              Lihat Semua
            </Link>
          </div>
        )}
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/components/Sidebar.tsx
````typescript
"use client";
// ============================================================
// FILE: src/components/Sidebar.tsx
// PERUBAHAN: Tambah menu Logout di paling bawah sidebar
// ============================================================

import { useState } from "react";
import Link from "next/link";
import { usePathname, useRouter } from "next/navigation";
import {
  LayoutDashboard,
  Search,
  TrendingUp,
  Users,
  Megaphone,
  DollarSign,
  ChevronLeft,
  ChevronRight,
  LogOut,
  User,
  LucideIcon,
} from "lucide-react";

interface NavItem {
  icon: LucideIcon;
  label: string;
  href: string;
}

const NAV_ITEMS: NavItem[] = [
  { icon: LayoutDashboard, label: "Dashboard", href: "/dashboard" },
  { icon: Search, label: "Search", href: "/search" },
  { icon: Megaphone, label: "Manage Campaign", href: "/campaigns" },
  { icon: DollarSign, label: "Payment", href: "/payment" },
];

export default function Sidebar() {
  const [collapsed, setCollapsed] = useState<boolean>(false);
  const pathname = usePathname();
  const router = useRouter();

  const handleLogout = () => {
    // 1. Hapus localStorage yang berhubungan dengan auth/user
    const authKeys = ["token", "user", "auth", "session", "fluensy_user", "fluensy_token"];
    authKeys.forEach((key) => {
      try { localStorage.removeItem(key); } catch { /* ignore */ }
    });

    // 2. Hapus seluruh localStorage jika diperlukan (opsional – uncomment untuk clear all)
    // try { localStorage.clear(); } catch { /* ignore */ }

    // 3. Hapus sessionStorage yang berhubungan dengan auth/user
    try { sessionStorage.clear(); } catch { /* ignore */ }

    // 4. Hapus cookies session jika ada (cookie-based auth)
    document.cookie.split(";").forEach((c) => {
      const key = c.trim().split("=")[0];
      if (key) {
        document.cookie = `${key}=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;`;
      }
    });

    // 5. Redirect ke halaman login
    router.push("/login");
  };

  return (
    <aside
      className={`relative flex flex-col bg-sky-950 transition-all duration-300 ease-in-out shrink-0 sticky top-0 h-screen ${collapsed ? "w-20" : "w-64"
        }`}
    >
      {/* Logo */}
      <div className="flex items-center gap-3 px-4 py-6">
        <div className="w-10 h-10 shrink-0 flex items-center justify-center">
          <img
            src="/logo.svg"
            alt="Fluensy Icon"
            className="w-full h-full object-contain"
          />
        </div>

        {!collapsed && (
          <div className="h-6 shrink-0 flex items-center">
            <img
              src="/text-logo.svg"
              alt="Fluensy Text"
              className="h-full w-auto object-contain"
            />
          </div>
        )}
      </div>

      {/* Collapse Toggle */}
      <button
        onClick={() => setCollapsed(!collapsed)}
        className="absolute -right-4 top-7 z-10 w-8 h-8 bg-white border border-sky-950 rounded-md shadow-md flex items-center justify-center hover:bg-gray-50 transition-colors"
        aria-label={collapsed ? "Expand sidebar" : "Collapse sidebar"}
      >
        {collapsed ? (
          <ChevronRight className="w-4 h-4 text-sky-950" />
        ) : (
          <ChevronLeft className="w-4 h-4 text-sky-950" />
        )}
      </button>

      {/* Navigation — flex-1 agar mendorong logout ke bawah */}
      <nav className="flex flex-col gap-1 px-3 mt-2 flex-1 overflow-y-auto custom-scrollbar">
        {NAV_ITEMS.map(({ icon: Icon, label, href }) => {
          const isActive = pathname === href || pathname.startsWith(href + "/");
          return (
            <Link
              key={label}
              href={href}
              className={`flex items-center gap-3.5 px-3.5 py-2.5 rounded-2xl transition-all duration-200 ${isActive ? "bg-white/20" : "hover:bg-white/10"
                }`}
              title={collapsed ? label : undefined}
            >
              <Icon
                className="w-5 h-5 text-white shrink-0"
                strokeWidth={isActive ? 2.5 : 1.8}
              />
              {!collapsed && (
                <span
                  className={`text-white text-lg whitespace-nowrap ${isActive ? "font-semibold" : "font-normal"
                    }`}
                >
                  {label}
                </span>
              )}
            </Link>
          );
        })}
      </nav>

      {/* Divider */}
      <div className="mx-3 border-t border-white/20" />

      {/* Profile */}
      <div className="px-3 pt-4">
        <Link
          href="/profile"
          title={collapsed ? "Profile" : undefined}
          className={`flex items-center gap-3.5 px-3.5 py-2.5 rounded-2xl transition-all duration-200 ${pathname === "/profile"
            ? "bg-white/20"
            : "hover:bg-white/10"
            }`}
        >
          <User
            className="w-5 h-5 text-white shrink-0"
            strokeWidth={pathname === "/profile" ? 2.5 : 1.8}
          />

          {!collapsed && (
            <span
              className={`text-white text-lg whitespace-nowrap ${pathname === "/profile"
                ? "font-semibold"
                : "font-normal"
                }`}
            >
              Profile
            </span>
          )}
        </Link>
      </div>

      {/* Divider */}
      <div className="mx-3 border-t border-white/20" />

      {/* Logout — selalu di paling bawah */}
      <div className="px-3 py-4">
        <button
          onClick={handleLogout}
          title={collapsed ? "Logout" : undefined}
          className="flex items-center gap-3.5 px-3.5 py-2.5 rounded-2xl w-full text-left transition-all duration-200 hover:bg-red-500/20 group"
        >
          <LogOut
            className="w-5 h-5 text-red-300 group-hover:text-red-200 shrink-0"
            strokeWidth={1.8}
          />
          {!collapsed && (
            <span className="text-red-300 group-hover:text-red-200 text-lg whitespace-nowrap font-normal">
              Logout
            </span>
          )}
        </button>
      </div>
    </aside>
  );
}
````

## File: capstone_frontend/src/components/StatCard.tsx
````typescript
// ============================================================
// FILE: src/components/StatCard.tsx
// ============================================================

interface StatCardProps {
  icon: string;
  label: string;
  value: string;
}

export default function StatCard({ icon, label, value }: StatCardProps) {
  return (
    <div className="flex-1 min-w-[140px] p-5 bg-blue-600 rounded-2xl shadow-[0px_10px_40px_0px_rgba(0,0,0,0.08)] flex flex-col gap-2">
      <span className="text-white/80 text-xs font-semibold">{label}</span>
      <div className="flex items-center gap-3">
        <span className="text-2xl">{icon}</span>
        <span className="text-white text-lg font-semibold leading-tight">{value}</span>
      </div>
    </div>
  );
}
````

## File: capstone_frontend/src/components/Topbar.tsx
````typescript
"use client";
// ============================================================
// FILE: src/components/Topbar.tsx
// PERUBAHAN: useCurrentUser sekarang reactive — nama & inisial
// otomatis update saat profile diedit tanpa refresh.
// ============================================================

import { Bell } from "lucide-react";
import { useRouter } from "next/navigation";
import { useNotifications } from "@/hooks/useNotifications";
import { useCurrentUser } from "@/hooks/useCurrentUser";

export default function Topbar() {
  const router = useRouter();
  const { unreadCount } = useNotifications();
  const user = useCurrentUser();

  const initials = user.name
    .split(" ")
    .slice(0, 2)
    .map((w) => w[0])
    .join("")
    .toUpperCase();

  return (
    <header className="sticky top-0 z-30 h-16 px-6 bg-white flex items-center justify-end gap-3 border-b border-gray-100 shrink-0 w-full">
      {/* Coins */}
      <div className="flex items-center gap-2 px-3 py-1.5 bg-blue-50 rounded-full">
        <div className="w-4 h-4 rounded-full bg-sky-950 flex items-center justify-center">
          <span className="text-white text-[8px] font-bold">$</span>
        </div>
        <span className="text-sky-950 text-sm font-medium">
          {user.coins.toLocaleString("id-ID")} Coins
        </span>
      </div>

      {/* Bell */}
      <button
        onClick={() => router.push("/notifications")}
        aria-label="Lihat Notifikasi"
        className="relative w-10 h-10 bg-black/10 rounded-lg flex items-center justify-center cursor-pointer hover:bg-black/15 transition-colors"
      >
        <Bell className="w-5 h-5 text-sky-950" />
        {unreadCount > 0 && (
          <span className="absolute top-1.5 right-1.5 w-4 h-4 bg-red-500 rounded-full flex items-center justify-center">
            <span className="text-white text-[9px] font-bold leading-none">
              {unreadCount > 9 ? "9+" : unreadCount}
            </span>
          </span>
        )}
      </button>

      {/* User Avatar */}
      <button
        onClick={() => router.push("/profile")}
        aria-label="Lihat Profil"
        className="flex flex-col items-center cursor-pointer hover:opacity-80 transition-opacity"
      >
        {user.avatar ? (
          <img
            src={user.avatar}
            alt={user.name}
            className="w-8 h-8 rounded-full object-cover"
          />
        ) : (
          <div className="w-8 h-8 rounded-full bg-blue-600 flex items-center justify-center">
            <span className="text-white text-xs font-semibold">{initials}</span>
          </div>
        )}
        <span className="text-sky-950 text-xs truncate max-w-[80px]">
          {user.name.split(" ")[0]}
        </span>
      </button>
    </header>
  );
}
````

## File: capstone_frontend/src/config/api.ts
````typescript
// ============================================================
// FILE: src/config/api.ts
// ============================================================

interface ApiConfig {
  BASE_URL: string;
  ENDPOINTS: {
    // Dashboard
    DASHBOARD_STATS: string;
    SAVED_CREATORS: string;
    MESSAGES: string;
    
    // Campaign
    CAMPAIGNS: string;
    CAMPAIGN_DETAIL: (id: string) => string;
    CAMPAIGN_MESSAGES: (creatorId: number) => string;
    CAMPAIGN_SEND_MESSAGE: (creatorId: number) => string;
    
    // Search & Smart Matching
    SEARCH_CREATORS: string;
    
    // Budget Optimization
    STRATEGIES: string;
    INFLUENCERS: string;
    BRIEFING_TEMPLATES: string;
    
    // Payments & Invoices
    PAYMENTS: string;
    INVOICE: (id: string) => string;
    PAYMENT_METHODS: string;

    // Fake Followers Feature
    FAKE_FOLLOWERS: string; 
  };
  TIMEOUT: number;
}

const API_CONFIG: ApiConfig = {
  // Menggunakan env variable, fallback ke mock path jika kosong
  BASE_URL: process.env.NEXT_PUBLIC_API_BASE_URL ?? "",

  TIMEOUT: 10000, // 10 detik

  ENDPOINTS: {
    // Dashboard
    DASHBOARD_STATS:      "/api/mock/dashboard/stats",
    SAVED_CREATORS:       "/api/mock/creators/saved",
    MESSAGES:             "/api/mock/messages",

    // Campaign
    CAMPAIGNS:            "/api/mock/campaigns",
    CAMPAIGN_DETAIL:      (id) => `/api/mock/campaigns/${id}`,
    CAMPAIGN_MESSAGES:    (creatorId) => `/api/mock/campaigns/messages/${creatorId}`,
    CAMPAIGN_SEND_MESSAGE:(creatorId) => `/api/mock/campaigns/messages/${creatorId}`,
    
    // Search & Smart Matching
    SEARCH_CREATORS:      "/api/mock/creators",

    // Budget Optimization
    STRATEGIES:           "/api/mock/budget/strategies",
    INFLUENCERS:          "/api/mock/budget/influencers",
    BRIEFING_TEMPLATES:   "/api/mock/budget/templates",

    // Payments & Invoices
    PAYMENTS:             "/api/mock/payments",
    INVOICE:              (id) => `/api/mock/invoices/${id}`,
    PAYMENT_METHODS:      "/api/mock/payment-methods",

    // Fake Followers Feature
    FAKE_FOLLOWERS:       "/api/mock/fake-followers",
  },
};

export default API_CONFIG;
````

## File: capstone_frontend/src/data/campaigns.json
````json
{
  "campaigns": [
    { "id": "camp-001", "title": "Black Friday", "status": "Pending", "startDate": "2025-06-12", "creators": [{"id":1,"avatar":"https://i.pravatar.cc/40?img=11"},{"id":2,"avatar":"https://i.pravatar.cc/40?img=14"},{"id":3,"avatar":"https://i.pravatar.cc/40?img=16"}], "views": 199, "likes": 199, "shares": 199 },
    { "id": "camp-002", "title": "Cyber Monday", "status": "Pending", "startDate": "2025-06-12", "creators": [{"id":4,"avatar":"https://i.pravatar.cc/40?img=21"},{"id":5,"avatar":"https://i.pravatar.cc/40?img=22"},{"id":6,"avatar":"https://i.pravatar.cc/40?img=23"}], "views": 210, "likes": 180, "shares": 120 },
    { "id": "camp-003", "title": "Ramadan Promo", "status": "Berjalan", "startDate": "2025-06-12", "creators": [{"id":7,"avatar":"https://i.pravatar.cc/40?img=31"},{"id":8,"avatar":"https://i.pravatar.cc/40?img=32"},{"id":9,"avatar":"https://i.pravatar.cc/40?img=33"}], "views": 320, "likes": 290, "shares": 150 },
    { "id": "camp-004", "title": "Summer Sale", "status": "Berjalan", "startDate": "2025-06-12", "creators": [{"id":10,"avatar":"https://i.pravatar.cc/40?img=34"},{"id":11,"avatar":"https://i.pravatar.cc/40?img=35"},{"id":12,"avatar":"https://i.pravatar.cc/40?img=36"}], "views": 410, "likes": 390, "shares": 210 },
    { "id": "camp-005", "title": "New Year Blast", "status": "Berjalan", "startDate": "2025-06-12", "creators": [{"id":13,"avatar":"https://i.pravatar.cc/40?img=37"},{"id":14,"avatar":"https://i.pravatar.cc/40?img=38"},{"id":15,"avatar":"https://i.pravatar.cc/40?img=39"}], "views": 500, "likes": 470, "shares": 300 },
    { "id": "camp-006", "title": "Tech Launch", "status": "Berjalan", "startDate": "2025-06-12", "creators": [{"id":16,"avatar":"https://i.pravatar.cc/40?img=40"},{"id":17,"avatar":"https://i.pravatar.cc/40?img=41"},{"id":18,"avatar":"https://i.pravatar.cc/40?img=42"}], "views": 600, "likes": 550, "shares": 400 },
    { "id": "camp-007", "title": "Gaming Fest", "status": "Berjalan", "startDate": "2025-06-12", "creators": [{"id":19,"avatar":"https://i.pravatar.cc/40?img=43"},{"id":20,"avatar":"https://i.pravatar.cc/40?img=44"},{"id":21,"avatar":"https://i.pravatar.cc/40?img=45"}], "views": 700, "likes": 650, "shares": 500 },
    { "id": "camp-008", "title": "End Year Sale", "status": "Selesai", "startDate": "2025-06-12", "creators": [{"id":22,"avatar":"https://i.pravatar.cc/40?img=46"},{"id":23,"avatar":"https://i.pravatar.cc/40?img=47"},{"id":24,"avatar":"https://i.pravatar.cc/40?img=48"}], "views": 800, "likes": 700, "shares": 600 }
  ],

  "campaignDetails": {
    "camp-001": {
      "id": "camp-001",
      "title": "Back Friday Campaign",
      "startDate": "2025-06-12",
      "endDate": "2026-06-12",
      "creators": [
        { "id": 1, "name": "Jess No Limit", "handle": "@jessnolimit", "platform": "ig", "location": "Jakarta", "followers": "5JT", "status": "Negosiasi", "hasUnread": true, "avatar": "https://i.pravatar.cc/60?img=21" },
        { "id": 2, "name": "MiawAug", "handle": "@miawaug", "platform": "yt", "location": "Bandung", "followers": "3JT", "status": "Butuh direview", "hasUnread": false, "avatar": "https://i.pravatar.cc/60?img=22" },
        { "id": 3, "name": "Windah Basudara", "handle": "@windahbasudara", "platform": "yt", "location": "Jakarta", "followers": "4JT", "status": "Posting", "hasUnread": false, "avatar": "https://i.pravatar.cc/60?img=23" },
        { "id": 4, "name": "Ria Ricis", "handle": "@riaricis", "platform": "ig", "location": "Jakarta", "followers": "30JT", "status": "Negosiasi", "hasUnread": true, "avatar": "https://i.pravatar.cc/60?img=24" },
        { "id": 5, "name": "Atta Halilintar", "handle": "@attahalilintar", "platform": "yt", "location": "Jakarta", "followers": "29JT", "status": "Negosiasi", "hasUnread": false, "avatar": "https://i.pravatar.cc/60?img=25" }
      ],

      "contentGroups": [
        {
          "creator": { "id": 1, "name": "Jess No Limit", "handle": "@jessnolimit", "location": "Jakarta", "category": "Gaming", "followers": "5JT", "engagement": "5.2%", "avgViews": "40K", "avatar": "https://i.pravatar.cc/60?img=21", "verified": true },
          "items": [
            { "id": 1, "creatorId": 1, "thumbnailUrl": "https://images.unsplash.com/photo-1542751371-adc38448a05e?w=400&q=80", "status": "Revisi", "date": "2025-12-16", "caption": "Gameplay MLBB terbaru, meta sekarang makin seru!" },
            { "id": 2, "creatorId": 1, "thumbnailUrl": "https://images.unsplash.com/photo-1511512578047-dfb367046420?w=400&q=80", "status": "Perlu direview", "date": "2025-12-16", "caption": "Rank push bareng viewers!" }
          ]
        }
      ],

      "tracking": {
        "stats": {
          "creatorsPosted": 4,
          "creatorsTotal": 10,
          "contentToday": 0,
          "totalContent": 10,
          "eventModeContent": "6.6k",
          "totalEngagement": "11.6M",
          "avgER": "0.88%",
          "estImpressions": "64.9M",
          "estReach": "43.2M",
          "totalLikes": "11.4M",
          "totalComments": "176k",
          "views": "1.5B"
        },
        "postedContent": [
          { "id": 1, "creatorName": "Jess No Limit", "creatorHandle": "@jessnolimit", "creatorAvatar": "https://i.pravatar.cc/60?img=21", "verified": true, "thumbnailUrl": "https://images.unsplash.com/photo-1542751371-adc38448a05e?w=400&q=80", "timeAgo": "2d", "views": "4.5M", "likes": "240K", "comments": "4,590" },
          { "id": 2, "creatorName": "MiawAug", "creatorHandle": "@miawaug", "creatorAvatar": "https://i.pravatar.cc/60?img=22", "verified": true, "thumbnailUrl": "https://images.unsplash.com/photo-1511512578047-dfb367046420?w=400&q=80", "timeAgo": "2d", "views": "3.2M", "likes": "180K", "comments": "2,100" },
          { "id": 3, "creatorName": "Windah Basudara", "creatorHandle": "@windahbasudara", "creatorAvatar": "https://i.pravatar.cc/60?img=23", "verified": true, "thumbnailUrl": "https://images.unsplash.com/photo-1550745165-9bc0b252726f?w=400&q=80", "timeAgo": "2d", "views": "5.1M", "likes": "300K", "comments": "6,200" }
        ]
      }
    }
  },

  "messages": {
    "creator-1": [
      { "id": 1, "role": "brand", "text": "Halo, kami tertarik kolaborasi dengan creator gaming.", "time": "12:15 pm", "date": "August 21" },
      { "id": 2, "role": "creator", "text": "Silakan jelaskan detail campaignnya.", "time": "10:15 pm", "date": "August 21" }
    ]
  }
}
````

## File: capstone_frontend/src/data/dashboard.json
````json
{
  "stats": {
    "totalCampaigns": "12 Active",
    "totalReach": "8.4M Audience",
    "engagementRate": "5.8%",
    "budgetUsed": "Rp 50.000.000",
    "roi": "3.2x Return"
  },
  "savedCreators": [
    {
      "id": 1,
      "name": "Raditya Dika",
      "handle": "@raditya_dika",
      "location": "Jakarta Selatan",
      "category": "Entertainer",
      "followers": "22.3JT",
      "engagement": "1.2%",
      "avgViews": "700K",
      "avatar": "https://i.pravatar.cc/80?img=11",
      "platformIcons": ["yt", "ig", "tt"],
      "saved": true,
      "recentContent": [
        { "id": 1, "imageUrl": "https://images.unsplash.com/photo-1590602847861-f357a9332bbc?w=300&q=70", "type": "video" },
        { "id": 2, "imageUrl": "https://images.unsplash.com/photo-1598488035139-bdbb2231ce04?w=300&q=70", "type": "video" },
        { "id": 3, "imageUrl": "https://images.unsplash.com/photo-1516280440614-37939bbacd81?w=300&q=70", "type": "video" },
        { "id": 4, "imageUrl": "https://images.unsplash.com/photo-1507676184212-d03ab07a01bf?w=300&q=70", "type": "video" }
      ]
    },
    {
      "id": 2,
      "name": "Windah Basudara",
      "handle": "@windahbasudara",
      "location": "Bandung",
      "category": "Gaming",
      "followers": "18.7JT",
      "engagement": "2.1%",
      "avgViews": "1.2M",
      "avatar": "https://i.pravatar.cc/80?img=14",
      "platformIcons": ["yt", "ig"],
      "saved": true,
      "recentContent": [
        { "id": 1, "imageUrl": "https://images.unsplash.com/photo-1493711662062-fa541adb3fc8?w=300&q=70", "type": "video" },
        { "id": 2, "imageUrl": "https://images.unsplash.com/photo-1542751371-adc38448a05e?w=300&q=70", "type": "video" },
        { "id": 3, "imageUrl": "https://images.unsplash.com/photo-1511512578047-dfb367046420?w=300&q=70", "type": "video" },
        { "id": 4, "imageUrl": "https://images.unsplash.com/photo-1550745165-9bc0b252726f?w=300&q=70", "type": "video" }
      ]
    },
    {
      "id": 3,
      "name": "Ria Ricis",
      "handle": "@riaricis",
      "location": "Jakarta",
      "category": "Lifestyle",
      "followers": "34.1JT",
      "engagement": "0.9%",
      "avgViews": "2.4M",
      "avatar": "https://i.pravatar.cc/80?img=16",
      "platformIcons": ["yt", "ig", "tt"],
      "saved": false,
      "recentContent": [
        { "id": 1, "imageUrl": "https://images.unsplash.com/photo-1487017159836-4e23ece2e4cf?w=300&q=70", "type": "video" },
        { "id": 2, "imageUrl": "https://images.unsplash.com/photo-1533227268428-f9ed0900fb3b?w=300&q=70", "type": "image" },
        { "id": 3, "imageUrl": "https://images.unsplash.com/photo-1512499617640-c74ae3a79d37?w=300&q=70", "type": "video" },
        { "id": 4, "imageUrl": "https://images.unsplash.com/photo-1522075469751-3a6694fb2f61?w=300&q=70", "type": "image" }
      ]
    }
  ],
  "messages": [
    {
      "id": 1,
      "name": "Raditya Dika",
      "avatar": "https://i.pravatar.cc/60?img=11",
      "preview": "Halo, terima kasih sudah menghubungi. Boleh tahu konsep campaign dan deliverables yang diinginkan?"
    },
    {
      "id": 2,
      "name": "Windah Basudara",
      "avatar": "https://i.pravatar.cc/60?img=14",
      "preview": "Halo, terima kasih sudah menghubungi. Boleh tahu konsep campaign dan deliverables yang diinginkan?"
    }
  ]
}
````

## File: capstone_frontend/src/data/invoices.json
````json
{
  "invoices": [
    {
      "id": "Yoga2026-WindahBasudara-4c14-b6bc",
      "campaignId": 1,
      "campaignTitle": "Yoga 2026",
      "influencerId": 1,
      "influencerName": "Windah Basudara",
      "influencerHandle": "Yoga 2026",
      "influencerAvatar": "https://i.pravatar.cc/80?img=14",
      "paymentMethod": "Hybrid",
      "totalAmount": 600000,
      "paidAmount": 0,
      "remainingAmount": 600000,
      "nextDueAmount": 300000,
      "status": "pending",
      "dueDate": "2026-02-15T23:59:00.000Z",
      "breakdown": [
        {
          "label": "Rate Video",
          "amount": 50000000,
          "children": [
            { "label": "1 Tiktok Video", "amount": 25000000 },
            { "label": "1 Instagram Video", "amount": 25000000 }
          ]
        },
        {
          "label": "Rate Story",
          "amount": 50000000,
          "children": [
            { "label": "1 Tiktok Video", "amount": 25000000 },
            { "label": "1 Instagram Video", "amount": 25000000 }
          ]
        },
        {
          "label": "Add Ons",
          "amount": 130000000,
          "children": [
            { "label": "Ads Boosting", "amount": 50000000 },
            { "label": "Production/ Shipping", "amount": 25000000 },
            { "label": "Boost Code Ads", "amount": 5000000 },
            { "label": "Owning Content", "amount": 50000000 }
          ]
        }
      ],
      "adminFee": 2500
    },
    {
      "id": "SkincareX-TasyaFarasya-5d67-e8ab",
      "campaignId": 2,
      "campaignTitle": "Skincare X - Glow Serum",
      "influencerId": 4,
      "influencerName": "Tasya Farasya",
      "influencerHandle": "@tasyafarasya",
      "influencerAvatar": "https://i.pravatar.cc/80?img=32",
      "paymentMethod": "Bank Transfer",
      "totalAmount": 22000000,
      "paidAmount": 22000000,
      "remainingAmount": 0,
      "nextDueAmount": 0,
      "status": "paid",
      "dueDate": "2025-12-01T23:59:00.000Z",
      "breakdown": [
        {
          "label": "Rate Video",
          "amount": 20000000,
          "children": [
            { "label": "1 Tiktok Video", "amount": 10000000 },
            { "label": "1 Instagram Video", "amount": 10000000 }
          ]
        },
        {
          "label": "Add Ons",
          "amount": 2000000,
          "children": [
            { "label": "Ads Boosting", "amount": 1000000 },
            { "label": "Production/ Shipping", "amount": 500000 },
            { "label": "Owning Content", "amount": 500000 }
          ]
        }
      ],
      "adminFee": 2500
    },
    {
      "id": "Yoga2026-WindahBasudara-4c14-b6bc",
      "campaignId": 1,
      "campaignTitle": "Yoga 2026",
      "influencerId": 1,
      "influencerName": "Windah Basudara",
      "influencerHandle": "Yoga 2026",
      "influencerAvatar": "https://i.pravatar.cc/80?img=14",
      "paymentMethod": "Hybrid",
      "totalAmount": 600000,
      "paidAmount": 0,
      "remainingAmount": 600000,
      "nextDueAmount": 300000,
      "status": "pending",
      "dueDate": "2026-02-15T23:59:00.000Z",
      "breakdown": [
        {
          "label": "Rate Video",
          "amount": 50000000,
          "children": [
            { "label": "1 Tiktok Video", "amount": 25000000 },
            { "label": "1 Instagram Video", "amount": 25000000 }
          ]
        },
        {
          "label": "Rate Story",
          "amount": 50000000,
          "children": [
            { "label": "1 Tiktok Video", "amount": 25000000 },
            { "label": "1 Instagram Video", "amount": 25000000 }
          ]
        },
        {
          "label": "Add Ons",
          "amount": 130000000,
          "children": [
            { "label": "Ads Boosting", "amount": 50000000 },
            { "label": "Production/ Shipping", "amount": 25000000 },
            { "label": "Boost Code Ads", "amount": 5000000 },
            { "label": "Owning Content", "amount": 50000000 }
          ]
        }
      ],
      "adminFee": 2500
    }
  ]
}
````

## File: capstone_frontend/src/data/notifications.ts
````typescript
// ============================================================
// FILE: src/data/notifications.ts
// Mock data notifikasi untuk Fluensy
// ============================================================

import type { Notification } from "@/types/notification";

export const MOCK_NOTIFICATIONS: Notification[] = [
  {
    id: "notif-1",
    type: "campaign_created",
    title: "Campaign Berhasil Dibuat",
    message: "Campaign \"Yoga 2026\" berhasil dibuat dan sedang menunggu persetujuan creator.",
    timestamp: new Date(Date.now() - 5 * 60 * 1000).toISOString(), // 5 menit lalu
    read: false,
    href: "/campaigns",
    avatarUrl: undefined,
  },
  {
    id: "notif-2",
    type: "creator_reply",
    title: "Creator Membalas Pesan",
    message: "Windah Basudara membalas pesanmu: \"Baik, saya tertarik untuk berkolaborasi. Bisa kita diskusikan lebih lanjut?\"",
    timestamp: new Date(Date.now() - 30 * 60 * 1000).toISOString(), // 30 menit lalu
    read: false,
    href: "/campaigns/1",
    avatarUrl: "https://i.pravatar.cc/60?img=14",
  },
  {
    id: "notif-3",
    type: "payment_success",
    title: "Pembayaran Berhasil",
    message: "Pembayaran sebesar Rp 300.000 untuk campaign \"Yoga 2026\" kepada Windah Basudara telah berhasil diproses.",
    timestamp: new Date(Date.now() - 2 * 60 * 60 * 1000).toISOString(), // 2 jam lalu
    read: false,
    href: "/payment",
    avatarUrl: undefined,
  },
  {
    id: "notif-4",
    type: "content_revision",
    title: "Creator Mengirim Revisi Konten",
    message: "Raditya Dika telah mengirim revisi konten untuk campaign \"Summer Vibes\". Silakan review dan berikan feedback.",
    timestamp: new Date(Date.now() - 5 * 60 * 60 * 1000).toISOString(), // 5 jam lalu
    read: true,
    href: "/campaigns/2",
    avatarUrl: "https://i.pravatar.cc/60?img=11",
  },
  {
    id: "notif-5",
    type: "campaign_completed",
    title: "Campaign Selesai",
    message: "Campaign \"Beauty Glow Q4\" telah selesai. Total reach: 8.4M audience, engagement rate: 5.8%.",
    timestamp: new Date(Date.now() - 24 * 60 * 60 * 1000).toISOString(), // 1 hari lalu
    read: true,
    href: "/campaigns",
    avatarUrl: undefined,
  },
  {
    id: "notif-6",
    type: "creator_negotiation",
    title: "Negosiasi Rate Card",
    message: "Ria Ricis mengajukan counter-offer untuk rate card: Rp 25.000.000 per Reel. Silakan tinjau penawaran ini.",
    timestamp: new Date(Date.now() - 2 * 24 * 60 * 60 * 1000).toISOString(), // 2 hari lalu
    read: true,
    href: "/campaigns/3",
    avatarUrl: "https://i.pravatar.cc/60?img=16",
  },
  {
    id: "notif-7",
    type: "campaign_started",
    title: "Campaign Mulai Berjalan",
    message: "Campaign \"TechFest 2026\" sudah mulai berjalan. 5 creator telah dikonfirmasi dan siap membuat konten.",
    timestamp: new Date(Date.now() - 3 * 24 * 60 * 60 * 1000).toISOString(), // 3 hari lalu
    read: true,
    href: "/campaigns",
    avatarUrl: undefined,
  },
];
````

## File: capstone_frontend/src/data/paymentMethods.json
````json
{
  "methods": [
    {
      "id": "bank_transfer",
      "label": "Transfer Bank",
      "icon": "bank",
      "brands": ["BNI", "BCA", "BSI", "+7"]
    },
    {
      "id": "credit_card",
      "label": "Kartu Kredit / Debit",
      "icon": "card",
      "brands": ["VISA", "Mastercard", "JCO"]
    },
    {
      "id": "retail",
      "label": "Outlet Ritel",
      "icon": "retail",
      "brands": ["Indomaret", "Alfamart"]
    },
    {
      "id": "e_wallet",
      "label": "E-Wallet",
      "icon": "wallet",
      "brands": ["Dana", "GoPay", "OVO", "ShopeePay"]
    },
    {
      "id": "qris",
      "label": "Pembayaran QR",
      "icon": "qr",
      "brands": []
    }
  ]
}
````

## File: capstone_frontend/src/data/payments.json
````json
{
  "campaigns": [
    {
      "id": 1,
      "title": "Black Friday",
      "totalAmount": 150000000,
      "paidAmount": 10000000,
      "remainingAmount": 100000000,
      "totalInfluencers": 8,
      "paidInfluencers": 1,
      "influencers": [
        {
          "id": 1,
          "name": "Windah Basudara",
          "handle": "@windahbasudara",
          "avatar": "https://i.pravatar.cc/80?img=14",
          "method": "Hybrid",
          "amount": 5000000,
          "status": "pending"
        },
        {
          "id": 2,
          "name": "Jess No Limit",
          "handle": "@jessnolimit",
          "avatar": "https://i.pravatar.cc/80?img=21",
          "method": "Bank Transfer",
          "amount": 2500000,
          "status": "pending"
        },
        {
          "id": 3,
          "name": "MiawAug",
          "handle": "@miawaug",
          "avatar": "https://i.pravatar.cc/80?img=22",
          "method": "Hybrid",
          "amount": 10000000,
          "status": "paid"
        }
      ]
    },
    {
      "id": 2,
      "title": "Skincare X - Glow Serum",
      "totalAmount": 150000000,
      "paidAmount": 138000000,
      "remainingAmount": 5000000,
      "totalInfluencers": 8,
      "paidInfluencers": 6,
      "influencers": [
        {
          "id": 4,
          "name": "Tasya Farasya",
          "handle": "@tasyafarasya",
          "avatar": "https://i.pravatar.cc/80?img=32",
          "method": "Bank Transfer",
          "amount": 22000000,
          "status": "paid"
        },
        {
          "id": 5,
          "name": "Ria Ricis",
          "handle": "@riaricis",
          "avatar": "https://i.pravatar.cc/80?img=16",
          "method": "Hybrid",
          "amount": 18000000,
          "status": "paid"
        },
        {
          "id": 6,
          "name": "Abel Cantika",
          "handle": "@abellyc",
          "avatar": "https://i.pravatar.cc/80?img=28",
          "method": "Bank Transfer",
          "amount": 15000000,
          "status": "pending"
        }
      ]
    }
  ]
}
````

## File: capstone_frontend/src/data/search.json
````json
{
  "creators": [
    {
      "id": 1,
      "name": "Windah Basudara",
      "handle": "@windahbasudara",
      "location": "Bekasi",
      "category": "Gamer",
      "followers": "4JT",
      "engagement": "5.1%",
      "avgViews": "2.5JT",
      "avatar": "https://i.pravatar.cc/80?img=12",
      "platformIcons": ["yt", "ig", "tt"],
      "saved": false,
      "recentContent": [
        { "id": 1, "imageUrl": "https://images.unsplash.com/photo-1542751371-adc38448a05e?w=400&q=70", "type": "video" },
        { "id": 2, "imageUrl": "https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=400&q=70", "type": "image" },
        { "id": 3, "imageUrl": "https://images.unsplash.com/photo-1511512578047-dfb367046420?w=400&q=70", "type": "video" },
        { "id": 4, "imageUrl": "https://images.unsplash.com/photo-1593085512500-5d55148d6f0d?w=400&q=70", "type": "image" }
      ]
    },
    {
      "id": 2,
      "name": "MiawAug",
      "handle": "@miawaug",
      "location": "Jakarta Barat",
      "category": "Gamer",
      "followers": "4.2JT",
      "engagement": "2.15%",
      "avgViews": "1.2JT",
      "avatar": "https://i.pravatar.cc/80?img=13",
      "platformIcons": ["yt", "ig", "tt"],
      "saved": false,
      "recentContent": [
        { "id": 1, "imageUrl": "https://images.unsplash.com/photo-1493711662062-fa541adb3fc8?w=400&q=70", "type": "video" },
        { "id": 2, "imageUrl": "https://images.unsplash.com/photo-1569003339405-ea396a5a8374?w=400&q=70", "type": "image" },
        { "id": 3, "imageUrl": "https://images.unsplash.com/photo-1518770660439-4636190af475?w=400&q=70", "type": "video" },
        { "id": 4, "imageUrl": "https://images.unsplash.com/photo-1600585154340-be6161a56a0c?w=400&q=70", "type": "image" }
      ]
    },
    {
      "id": 3,
      "name": "Raditya Dika",
      "handle": "@radityad",
      "location": "Jakarta Selatan",
      "category": "Entertainer",
      "followers": "22.3JT",
      "engagement": "1.2%",
      "avgViews": "700K",
      "avatar": "https://i.pravatar.cc/80?img=11",
      "platformIcons": ["yt", "ig"],
      "saved": false,
      "recentContent": [
        { "id": 1, "imageUrl": "https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?w=400&q=70", "type": "video" },
        { "id": 2, "imageUrl": "https://images.unsplash.com/photo-1530653048-ce3c57e52a96?w=400&q=70", "type": "image" },
        { "id": 3, "imageUrl": "https://images.unsplash.com/photo-1553484771-047a44eab759?w=400&q=70", "type": "video" },
        { "id": 4, "imageUrl": "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=400&q=70", "type": "image" }
      ]
    },
    {
      "id": 4,
      "name": "Arifah Machi",
      "handle": "@arifahmachi",
      "location": "Indonesia",
      "category": "Gaming",
      "followers": "150K",
      "engagement": "4.8%",
      "avgViews": "32K",
      "avatar": "https://i.pravatar.cc/80?img=44",
      "platformIcons": ["ig", "tt"],
      "saved": false,
      "recentContent": [
        { "id": 1, "imageUrl": "https://images.unsplash.com/photo-1574158622682-e40e69881006?w=400&q=70", "type": "image" },
        { "id": 2, "imageUrl": "https://images.unsplash.com/photo-1593305841991-05c297ba4575?w=400&q=70", "type": "video" },
        { "id": 3, "imageUrl": "https://images.unsplash.com/photo-1548247416-ec66f4900b2e?w=400&q=70", "type": "image" },
        { "id": 4, "imageUrl": "https://images.unsplash.com/photo-1518717758536-85ae29035b6d?w=400&q=70", "type": "image" }
      ]
    },
    {
      "id": 5,
      "name": "Ria Ricis",
      "handle": "@riaricis",
      "location": "Jakarta",
      "category": "Lifestyle",
      "followers": "34.1JT",
      "engagement": "0.9%",
      "avgViews": "2.4JT",
      "avatar": "https://i.pravatar.cc/80?img=16",
      "platformIcons": ["yt", "ig", "tt"],
      "saved": false,
      "recentContent": [
        { "id": 1, "imageUrl": "https://images.unsplash.com/photo-1529626455594-4ff0802cfb7e?w=400&q=70", "type": "video" },
        { "id": 2, "imageUrl": "https://images.unsplash.com/photo-1522075469751-3a6694fb2f61?w=400&q=70", "type": "image" },
        { "id": 3, "imageUrl": "https://images.unsplash.com/photo-1512499617640-c74ae3a79d37?w=400&q=70", "type": "video" },
        { "id": 4, "imageUrl": "https://images.unsplash.com/photo-1487017159836-4e23ece2e4cf?w=400&q=70", "type": "image" }
      ]
    },
    {
      "id": 6,
      "name": "Awkarin",
      "handle": "@awkarin",
      "location": "Jakarta",
      "category": "Lifestyle",
      "followers": "5.8JT",
      "engagement": "3.2%",
      "avgViews": "450K",
      "avatar": "https://i.pravatar.cc/80?img=23",
      "platformIcons": ["ig", "tt"],
      "saved": false,
      "recentContent": [
        { "id": 1, "imageUrl": "https://images.unsplash.com/photo-1524503033411-c9566986fc8f?w=400&q=70", "type": "image" },
        { "id": 2, "imageUrl": "https://images.unsplash.com/photo-1554151228-14d9def656e4?w=400&q=70", "type": "video" },
        { "id": 3, "imageUrl": "https://images.unsplash.com/photo-1532074205216-d0e1f4b87368?w=400&q=70", "type": "image" },
        { "id": 4, "imageUrl": "https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=400&q=70", "type": "image" }
      ]
    },
    {
      "id": 7,
      "name": "Jerome Polin",
      "handle": "@jeromepolin",
      "location": "Surabaya",
      "category": "Edukasi",
      "followers": "9.1JT",
      "engagement": "2.8%",
      "avgViews": "880K",
      "avatar": "https://i.pravatar.cc/80?img=15",
      "platformIcons": ["yt", "ig"],
      "saved": false,
      "recentContent": [
        { "id": 1, "imageUrl": "https://images.unsplash.com/photo-1434030216411-0b793f4b4173?w=400&q=70", "type": "video" },
        { "id": 2, "imageUrl": "https://images.unsplash.com/photo-1509062522246-3755977927d7?w=400&q=70", "type": "image" },
        { "id": 3, "imageUrl": "https://images.unsplash.com/photo-1513542789411-b6a5d4f31634?w=400&q=70", "type": "video" },
        { "id": 4, "imageUrl": "https://images.unsplash.com/photo-1503676260728-1c00da094a0b?w=400&q=70", "type": "image" }
      ]
    },
    {
      "id": 8,
      "name": "Rachel Vennya",
      "handle": "@rachelvennya",
      "location": "Tangerang",
      "category": "Beauty",
      "followers": "7.3JT",
      "engagement": "1.7%",
      "avgViews": "320K",
      "avatar": "https://i.pravatar.cc/80?img=47",
      "platformIcons": ["ig", "tt"],
      "saved": false,
      "recentContent": [
        { "id": 1, "imageUrl": "https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?w=400&q=70", "type": "image" },
        { "id": 2, "imageUrl": "https://images.unsplash.com/photo-1487412720507-e7ab37603c6f?w=400&q=70", "type": "video" },
        { "id": 3, "imageUrl": "https://images.unsplash.com/photo-1571781926291-c477ebfd024b?w=400&q=70", "type": "image" },
        { "id": 4, "imageUrl": "https://images.unsplash.com/photo-1519699047748-de8e457a634e?w=400&q=70", "type": "image" }
      ]
    }
  ]
}
````

## File: capstone_frontend/src/hooks/useBudgetForm.ts
````typescript
"use client";
// FILE: src/hooks/useBudgetForm.ts

import { useState, useEffect } from "react";
import type { CampaignFormData, CampaignFormErrors } from "@/types";

const STORAGE_KEY = "budget_form_v1";

const INITIAL_FORM: CampaignFormData = {
  namaCampaign: "",
  industryNiche: "",
  deskripsiProduk: "",
  usiaDari: "",
  usiaHingga: "",
  lokasiTarget: "",
  jenisKelamin: "",
  tujuanCampaign: "",
  totalAnggaran: "",
  tanggalMulai: "",
  tanggalSelesai: "",
  platform: { instagram: false, tiktok: false },
};

function loadFromStorage(): CampaignFormData {
  if (typeof window === "undefined") return INITIAL_FORM;
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return INITIAL_FORM;
    return { ...INITIAL_FORM, ...JSON.parse(raw) };
  } catch {
    return INITIAL_FORM;
  }
}

function saveToStorage(form: CampaignFormData): void {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(form));
  } catch {
    // storage mungkin penuh atau diblokir — abaikan saja
  }
}

export function clearBudgetStorage(): void {
  try {
    localStorage.removeItem(STORAGE_KEY);
  } catch {
    // abaikan
  }
}

/**
 * Validasi semua field Step 1.
 * Kembalikan objek errors (kosong = valid).
 */
export function validateStep1(form: CampaignFormData): CampaignFormErrors {
  const errors: CampaignFormErrors = {};

  // Nama Kampanye — wajib, minimal 3 karakter
  if (!form.namaCampaign.trim()) {
    errors.namaCampaign = "Nama kampanye wajib diisi";
  } else if (form.namaCampaign.trim().length < 3) {
    errors.namaCampaign = "Nama kampanye minimal 3 karakter";
  }

  // Industry/Niche — wajib dipilih
  if (!form.industryNiche) {
    errors.industryNiche = "Industry/Niche wajib dipilih";
  }

  // Deskripsi Produk — wajib, minimal 20 karakter
  if (!form.deskripsiProduk.trim()) {
    errors.deskripsiProduk = "Deskripsi produk wajib diisi";
  } else if (form.deskripsiProduk.trim().length < 20) {
    errors.deskripsiProduk = "Deskripsi produk minimal 20 karakter";
  }

  // Usia Dari — wajib
  if (form.usiaDari === "" || form.usiaDari === null || form.usiaDari === undefined) {
    errors.usiaDari = "Usia minimum wajib diisi";
  }

  // Usia Hingga — wajib
  if (form.usiaHingga === "" || form.usiaHingga === null || form.usiaHingga === undefined) {
    errors.usiaHingga = "Usia maksimum wajib diisi";
  }

  // Cross: usia min tidak boleh > maks
  if (
    form.usiaDari !== "" &&
    form.usiaHingga !== "" &&
    Number(form.usiaDari) > Number(form.usiaHingga)
  ) {
    errors.usiaRange = "Usia minimum tidak boleh lebih besar dari usia maksimum";
  }

  // Lokasi Target — wajib
  if (!form.lokasiTarget) {
    errors.lokasiTarget = "Lokasi target wajib dipilih";
  }

  // Jenis Kelamin — wajib
  if (!form.jenisKelamin) {
    errors.jenisKelamin = "Jenis kelamin wajib dipilih";
  }

  // Tujuan Campaign — wajib
  if (!form.tujuanCampaign) {
    errors.tujuanCampaign = "Tujuan kampanye wajib dipilih";
  }

  // Total Anggaran — wajib, harus angka, harus > 0
  if (!form.totalAnggaran.trim()) {
    errors.totalAnggaran = "Total anggaran wajib diisi";
  } else {
    const angka = Number(form.totalAnggaran.replace(/[^0-9]/g, ""));
    if (isNaN(angka) || angka <= 0) {
      errors.totalAnggaran = "Total anggaran harus berupa angka lebih dari 0";
    }
  }

  // Tanggal Mulai — wajib
  if (!form.tanggalMulai) {
    errors.tanggalMulai = "Tanggal mulai wajib diisi";
  }

  // Tanggal Selesai — wajib
  if (!form.tanggalSelesai) {
    errors.tanggalSelesai = "Tanggal selesai wajib diisi";
  }

  // Cross: tanggal selesai harus > mulai
  if (form.tanggalMulai && form.tanggalSelesai) {
    if (new Date(form.tanggalSelesai) <= new Date(form.tanggalMulai)) {
      errors.tanggalRange = "Tanggal selesai harus lebih besar dari tanggal mulai";
    }
  }

  // Platform — minimal 1 harus dipilih
  if (!form.platform.instagram && !form.platform.tiktok) {
    errors.platform = "Minimal satu platform harus dipilih";
  }

  return errors;
}

export function useBudgetForm() {
  const [form, setFormRaw] = useState<CampaignFormData>(INITIAL_FORM);
  const [hydrated, setHydrated] = useState(false);

  // Hydrate dari localStorage setelah mount (cegah hydration mismatch)
  useEffect(() => {
    setFormRaw(loadFromStorage());
    setHydrated(true);
  }, []);

  // Persist setiap kali form berubah (hanya setelah hydrated)
  useEffect(() => {
    if (hydrated) {
      saveToStorage(form);
    }
  }, [form, hydrated]);

  const setForm = (updated: Partial<CampaignFormData>) => {
    setFormRaw((prev) => ({ ...prev, ...updated }));
  };

  const resetForm = () => {
    setFormRaw(INITIAL_FORM);
    clearBudgetStorage();
  };

  return { form, setForm, resetForm, hydrated };
}
````

## File: capstone_frontend/src/hooks/useCurrentUser.ts
````typescript
"use client";
// ============================================================
// FILE: src/hooks/useCurrentUser.ts
// Single source of truth untuk data user — reactive singleton.
// Update via updateUser() → semua komponen (Topbar, Profile, dll)
// langsung re-render tanpa refresh halaman.
// ============================================================

import { useState, useEffect } from "react";

export interface CurrentUser {
  id: string;
  name: string;
  email: string;
  company: string;
  role: string;
  coins: number;
  joinedAt: string;
  avatar?: string;
}

// ── Singleton state ──────────────────────────────────────────
const STORAGE_KEY = "fluensy_user_profile";

const MOCK_DEFAULT: CurrentUser = {
  id: "user-001",
  name: "Budi Santoso",
  email: "budi.santoso@brandco.id",
  company: "BrandCo Indonesia",
  role: "Brand Manager",
  coins: 1250,
  joinedAt: "2025-01-15",
};

let _user: CurrentUser = { ...MOCK_DEFAULT };
let _hydrated = false;
const _listeners = new Set<() => void>();

function notifyAll() {
  _listeners.forEach((fn) => fn());
}

function loadFromStorage(): Partial<CurrentUser> {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    return raw ? JSON.parse(raw) : {};
  } catch {
    return {};
  }
}

/**
 * Update profile user. Perubahan langsung terasa di seluruh
 * aplikasi (Topbar, Profile page, dll) tanpa reload.
 * Field id, coins, joinedAt tidak bisa diubah via fungsi ini.
 */
export function updateUser(
  patch: Partial<Omit<CurrentUser, "id" | "coins" | "joinedAt">>
): void {
  _user = { ..._user, ...patch };
  // Persist hanya field yang bisa diubah
  try {
    const stored = loadFromStorage();
    localStorage.setItem(
      STORAGE_KEY,
      JSON.stringify({ ...stored, ...patch })
    );
  } catch { /* storage unavailable */ }
  notifyAll();
}

// ── Hook ─────────────────────────────────────────────────────
export function useCurrentUser(): CurrentUser {
  const [, rerender] = useState(0);

  useEffect(() => {
    // Hydrate sekali dari localStorage saat pertama mount
    if (!_hydrated) {
      _hydrated = true;
      const saved = loadFromStorage();
      if (Object.keys(saved).length > 0) {
        _user = { ...MOCK_DEFAULT, ...saved };
        notifyAll();
      }
    }

    const trigger = () => rerender((n) => n + 1);
    _listeners.add(trigger);
    return () => { _listeners.delete(trigger); };
  }, []);

  return _user;
}
````

## File: capstone_frontend/src/hooks/useInvoice.ts
````typescript
"use client";
import { useState, useEffect, useCallback } from "react";
import { fetchInvoice } from "@/services/invoiceService";
import type { Invoice } from "@/types";

export function useInvoice(id: string) {
  const [data, setData] = useState<Invoice | null>(null);
  const [loading, setLoading] = useState<boolean>(true);
  const [error, setError] = useState<string | null>(null);

  const load = useCallback(async (): Promise<void> => {
    if (!id) return;
    setLoading(true);
    setError(null);
    try {
      const result = await fetchInvoice(id);
      setData(result);
    } catch (err: unknown) {
      setError(err instanceof Error ? err.message : "Gagal memuat invoice");
    } finally {
      setLoading(false);
    }
  }, [id]);

  useEffect(() => {
    load();
  }, [load]);

  return { data, loading, error, refetch: load };
}
````

## File: capstone_frontend/src/hooks/useManagedCampaigns.ts
````typescript
// ============================================================
// FILE: src/hooks/useManagedCampaigns.ts
// Hook reaktif untuk managed campaigns dari localStorage.
//
// Usage:
//   const { campaigns, loading, reload } = useManagedCampaigns();
//
// Hook ini listen ke custom event "managed-campaigns-updated"
// sehingga semua komponen yang menggunakannya otomatis re-render
// ketika data berubah (misalnya setelah createCampaignFromBudgetForm).
// ============================================================

"use client";

import { useState, useEffect, useCallback } from "react";
import {
  getAllManagedCampaigns,
  deleteManagedCampaign,
  updateManagedCampaign,
} from "@/services/managedCampaignService";
import type { ManagedCampaign } from "@/types/managedCampaign";

/** Nama event yang di-dispatch setiap kali data berubah */
export const MANAGED_CAMPAIGNS_UPDATED = "managed-campaigns-updated";

/**
 * Trigger re-render di semua komponen yang memakai useManagedCampaigns.
 * Panggil ini setelah create / update / delete di luar hook.
 */
export function notifyManagedCampaignsUpdated() {
  if (typeof window !== "undefined") {
    window.dispatchEvent(new Event(MANAGED_CAMPAIGNS_UPDATED));
  }
}

export function useManagedCampaigns() {
  const [campaigns, setCampaigns] = useState<ManagedCampaign[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const reload = useCallback(async () => {
    setLoading(true);
    setError(null);
    try {
      const data = await getAllManagedCampaigns();
      setCampaigns(data);
    } catch (e) {
      setError(e instanceof Error ? e.message : "Gagal memuat campaign");
    } finally {
      setLoading(false);
    }
  }, []);

  // Initial load
  useEffect(() => {
    reload();
  }, [reload]);

  // Listen ke perubahan dari tab/komponen lain
  useEffect(() => {
    window.addEventListener(MANAGED_CAMPAIGNS_UPDATED, reload);
    return () => window.removeEventListener(MANAGED_CAMPAIGNS_UPDATED, reload);
  }, [reload]);

  const remove = useCallback(async (id: string) => {
    await deleteManagedCampaign(id);
    notifyManagedCampaignsUpdated();
  }, []);

  const update = useCallback(
    async (id: string, patch: Partial<ManagedCampaign>) => {
      const updated = await updateManagedCampaign(id, patch);
      notifyManagedCampaignsUpdated();
      return updated;
    },
    []
  );

  return { campaigns, loading, error, reload, remove, update };
}
````

## File: capstone_frontend/src/hooks/useNotifications.ts
````typescript
"use client";
// ============================================================
// FILE: src/hooks/useNotifications.ts
// Hook untuk manajemen state notifikasi (client-side)
// ============================================================

import { useState, useCallback } from "react";
import { MOCK_NOTIFICATIONS } from "@/data/notifications";
import type { Notification } from "@/types/notification";

// Singleton state agar notifikasi konsisten lintas komponen di satu sesi
let _notifications: Notification[] = [...MOCK_NOTIFICATIONS];
const _listeners: Set<() => void> = new Set();

function notify() {
  _listeners.forEach((fn) => fn());
}

export function useNotifications() {
  const [, rerender] = useState(0);

  const subscribe = useCallback(() => {
    const trigger = () => rerender((n) => n + 1);
    _listeners.add(trigger);
    return () => _listeners.delete(trigger);
  }, []);

  // Daftarkan subscriber sekali
  useState(() => {
    const unsub = subscribe();
    return unsub;
  });

  const notifications = _notifications;
  const unreadCount = notifications.filter((n) => !n.read).length;

  const markAsRead = useCallback((id: string) => {
    _notifications = _notifications.map((n) =>
      n.id === id ? { ...n, read: true } : n
    );
    notify();
  }, []);

  const markAllAsRead = useCallback(() => {
    _notifications = _notifications.map((n) => ({ ...n, read: true }));
    notify();
  }, []);

  return { notifications, unreadCount, markAsRead, markAllAsRead };
}
````

## File: capstone_frontend/src/hooks/usePaymentMethods.ts
````typescript
"use client";
import { useState, useEffect, useCallback } from "react";
import { fetchPaymentMethods } from "@/services/paymentMethodService";
import type { PaymentMethodOption } from "@/types";

export function usePaymentMethods() {
  const [data, setData] = useState<PaymentMethodOption[]>([]);
  const [loading, setLoading] = useState<boolean>(true);
  const [error, setError] = useState<string | null>(null);

  const load = useCallback(async (): Promise<void> => {
    setLoading(true);
    setError(null);
    try {
      const result = await fetchPaymentMethods();
      setData(result);
    } catch (err: unknown) {
      setError(err instanceof Error ? err.message : "Gagal memuat metode pembayaran");
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    load();
  }, [load]);

  return { data, loading, error, refetch: load };
}
````

## File: capstone_frontend/src/hooks/usePayments.ts
````typescript
"use client";
import { useState, useEffect, useCallback } from "react";
import { fetchPayments } from "@/services/paymentService";
import type { Campaign } from "@/types";

export function usePayments() {
  const [data, setData] = useState<Campaign[]>([]);
  const [loading, setLoading] = useState<boolean>(true);
  const [error, setError] = useState<string | null>(null);

  const load = useCallback(async (): Promise<void> => {
    setLoading(true);
    setError(null);
    try {
      const result = await fetchPayments();
      setData(result);
    } catch (err: unknown) {
      setError(err instanceof Error ? err.message : "Gagal memuat data pembayaran");
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    load();
  }, [load]);

  return { data, loading, error, refetch: load };
}
````

## File: capstone_frontend/src/lib/axios.ts
````typescript
// ============================================================
// FILE: src/lib/axios.ts
// ============================================================

import axios, { AxiosInstance, InternalAxiosRequestConfig, AxiosResponse, AxiosError } from "axios";
import API_CONFIG from "@/config/api";

const axiosInstance: AxiosInstance = axios.create({
  baseURL: API_CONFIG.BASE_URL,
  timeout: API_CONFIG.TIMEOUT,
  headers: { "Content-Type": "application/json" },
});

axiosInstance.interceptors.request.use(
  (config: InternalAxiosRequestConfig) => {
    // Tambahkan token: config.headers.Authorization = `Bearer ${token}`;
    console.log(`[API] ${config.method?.toUpperCase()} → ${config.url}`);
    return config;
  },
  (error: AxiosError) => Promise.reject(error)
);

axiosInstance.interceptors.response.use(
  (response: AxiosResponse) => response,
  (error: AxiosError<{ message: string }>) => {
    const message =
      error.response?.data?.message || error.message || "Jaringan bermasalah";
    console.error("[API Error]", message);
    return Promise.reject(new Error(message));
  }
);

export default axiosInstance;
````

## File: capstone_frontend/src/lib/rateCardHelper.ts
````typescript
// ============================================================
// FILE: src/lib/rateCardHelper.ts
// Helper untuk generate dummy Rate Card pricing berdasarkan followers
// ============================================================

export interface RateCardItem {
  platform: string;
  contentType: string;
  price: string;
  priceRaw: number;
}

export interface RateCardData {
  tier: string;
  tierColor: string;
  items: RateCardItem[];
  note: string;
}

/**
 * Menghasilkan data Rate Card berdasarkan jumlah followers.
 * Gunakan string followers dari Creator (misal "1.2M", "450K", "89K").
 * Harga adalah estimasi dummy — ganti dengan data API di masa mendatang.
 */
export function getRateCardByFollowers(followersStr: string): RateCardData {
  // Parse followers string ke angka
  const raw = followersStr.toUpperCase().trim();
  let followers = 0;
  if (raw.endsWith("M")) {
    followers = parseFloat(raw) * 1_000_000;
  } else if (raw.endsWith("K")) {
    followers = parseFloat(raw) * 1_000;
  } else {
    followers = parseInt(raw.replace(/\D/g, ""), 10) || 0;
  }

  // Mega: > 1M
  if (followers >= 1_000_000) {
    return {
      tier: "Mega",
      tierColor: "bg-purple-100 text-purple-700",
      items: [
        { platform: "Instagram", contentType: "Feed Post", price: "Rp 15jt–30jt", priceRaw: 15_000_000 },
        { platform: "Instagram", contentType: "Reels (60s)", price: "Rp 25jt–50jt", priceRaw: 25_000_000 },
        { platform: "Instagram", contentType: "Story (3 frame)", price: "Rp 8jt–15jt", priceRaw: 8_000_000 },
        { platform: "TikTok", contentType: "Video (60s)", price: "Rp 20jt–45jt", priceRaw: 20_000_000 },
        { platform: "YouTube", contentType: "Dedicated Video", price: "Rp 50jt–120jt", priceRaw: 50_000_000 },
      ],
      note: "* Harga estimasi. Negosiasi langsung dengan kreator untuk paket bundling.",
    };
  }

  // Makro: 100K–1M
  if (followers >= 100_000) {
    return {
      tier: "Makro",
      tierColor: "bg-blue-100 text-blue-700",
      items: [
        { platform: "Instagram", contentType: "Feed Post", price: "Rp 3jt–10jt", priceRaw: 3_000_000 },
        { platform: "Instagram", contentType: "Reels (60s)", price: "Rp 5jt–15jt", priceRaw: 5_000_000 },
        { platform: "Instagram", contentType: "Story (3 frame)", price: "Rp 1.5jt–4jt", priceRaw: 1_500_000 },
        { platform: "TikTok", contentType: "Video (60s)", price: "Rp 4jt–12jt", priceRaw: 4_000_000 },
        { platform: "YouTube", contentType: "Dedicated Video", price: "Rp 10jt–35jt", priceRaw: 10_000_000 },
      ],
      note: "* Harga estimasi. Negosiasi langsung dengan kreator untuk paket bundling.",
    };
  }

  // Mikro: 10K–100K
  if (followers >= 10_000) {
    return {
      tier: "Mikro",
      tierColor: "bg-green-100 text-green-700",
      items: [
        { platform: "Instagram", contentType: "Feed Post", price: "Rp 500rb–2jt", priceRaw: 500_000 },
        { platform: "Instagram", contentType: "Reels (60s)", price: "Rp 800rb–3jt", priceRaw: 800_000 },
        { platform: "Instagram", contentType: "Story (3 frame)", price: "Rp 300rb–800rb", priceRaw: 300_000 },
        { platform: "TikTok", contentType: "Video (60s)", price: "Rp 600rb–2.5jt", priceRaw: 600_000 },
        { platform: "YouTube", contentType: "Dedicated Video", price: "Rp 1.5jt–5jt", priceRaw: 1_500_000 },
      ],
      note: "* Harga estimasi. Negosiasi langsung dengan kreator untuk paket bundling.",
    };
  }

  // Nano: < 10K
  return {
    tier: "Nano",
    tierColor: "bg-yellow-100 text-yellow-700",
    items: [
      { platform: "Instagram", contentType: "Feed Post", price: "Rp 100rb–500rb", priceRaw: 100_000 },
      { platform: "Instagram", contentType: "Reels (60s)", price: "Rp 150rb–600rb", priceRaw: 150_000 },
      { platform: "Instagram", contentType: "Story (3 frame)", price: "Rp 75rb–200rb", priceRaw: 75_000 },
      { platform: "TikTok", contentType: "Video (60s)", price: "Rp 100rb–400rb", priceRaw: 100_000 },
    ],
    note: "* Harga estimasi. Negosiasi langsung dengan kreator untuk paket bundling.",
  };
}
````

## File: capstone_frontend/src/repositories/CampaignRepository.ts
````typescript
// ============================================================
// FILE: src/repositories/CampaignRepository.ts
// Interface (contract) repository — backend-ready.
// Untuk migrasi ke backend:
//   1. Buat ApiCampaignRepository implements ICampaignRepository
//   2. Ganti LocalCampaignRepository di managedCampaignService.ts
//   3. Tidak ada perubahan di page / component / hook
// ============================================================

import type {
  ManagedCampaign,
  CreateManagedCampaignPayload,
} from "@/types/managedCampaign";

export interface ICampaignRepository {
  /**
   * Ambil semua campaign.
   */
  getAll(): Promise<ManagedCampaign[]>;

  /**
   * Ambil satu campaign berdasarkan ID.
   * Return null jika tidak ditemukan.
   */
  getById(id: string): Promise<ManagedCampaign | null>;

  /**
   * Simpan campaign baru. ID dan createdAt digenerate di sini.
   */
  create(payload: CreateManagedCampaignPayload): Promise<ManagedCampaign>;

  /**
   * Update campaign yang sudah ada.
   * Return null jika ID tidak ditemukan.
   */
  update(
    id: string,
    patch: Partial<ManagedCampaign>
  ): Promise<ManagedCampaign | null>;

  /**
   * Hapus campaign.
   */
  delete(id: string): Promise<void>;
}
````

## File: capstone_frontend/src/repositories/LocalCampaignRepository.ts
````typescript
// ============================================================
// FILE: src/repositories/LocalCampaignRepository.ts
// Implementasi ICampaignRepository menggunakan localStorage.
//
// Untuk migrasi ke backend:
//   Buat ApiCampaignRepository implements ICampaignRepository
//   yang memanggil fetch/axios ke endpoint backend.
//   Lalu ganti baris berikut di managedCampaignService.ts:
//     const repo = new LocalCampaignRepository();
//   menjadi:
//     const repo = new ApiCampaignRepository();
// ============================================================

import type { ICampaignRepository } from "@/repositories/CampaignRepository";
import type {
  ManagedCampaign,
  CreateManagedCampaignPayload,
} from "@/types/managedCampaign";

const STORAGE_KEY = "fluensy_managed_campaigns_v1";

/**
 * Generate UUID-like ID yang cukup unik untuk client-side.
 */
function generateId(): string {
  return `campaign-${Date.now()}-${Math.random().toString(36).slice(2, 9)}`;
}

/**
 * Baca seluruh campaign dari localStorage.
 * Return array kosong jika belum ada data atau parse error.
 */
function readStorage(): ManagedCampaign[] {
  if (typeof window === "undefined") return [];
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return [];
    const parsed = JSON.parse(raw);
    return Array.isArray(parsed) ? parsed : [];
  } catch {
    return [];
  }
}

/**
 * Tulis seluruh campaign ke localStorage.
 */
function writeStorage(campaigns: ManagedCampaign[]): void {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(campaigns));
  } catch {
    // localStorage mungkin penuh atau diblokir — abaikan
  }
}

export class LocalCampaignRepository implements ICampaignRepository {
  async getAll(): Promise<ManagedCampaign[]> {
    return readStorage();
  }

  async getById(id: string): Promise<ManagedCampaign | null> {
    const all = readStorage();
    return all.find((c) => c.id === id) ?? null;
  }

  async create(payload: CreateManagedCampaignPayload): Promise<ManagedCampaign> {
    const all = readStorage();
    const newCampaign: ManagedCampaign = {
      ...payload,
      id: generateId(),
      createdAt: new Date().toISOString(),
    };
    writeStorage([newCampaign, ...all]); // prepend agar muncul paling atas
    return newCampaign;
  }

  async update(
    id: string,
    patch: Partial<ManagedCampaign>
  ): Promise<ManagedCampaign | null> {
    const all = readStorage();
    const idx = all.findIndex((c) => c.id === id);
    if (idx === -1) return null;
    const updated = { ...all[idx], ...patch };
    all[idx] = updated;
    writeStorage(all);
    return updated;
  }

  async delete(id: string): Promise<void> {
    const all = readStorage();
    writeStorage(all.filter((c) => c.id !== id));
  }
}
````

## File: capstone_frontend/src/services/budgetService.ts
````typescript
// ============================================================
// FILE: src/services/budgetService.ts
// ============================================================

import axiosInstance from "@/lib/axios";
import API_CONFIG from "@/config/api";
import type { Strategy, Influencer, BriefingTemplate } from "@/types";

export async function fetchStrategies(): Promise<Strategy[]> {
  const res = await axiosInstance.get<Strategy[]>(API_CONFIG.ENDPOINTS.STRATEGIES);
  return res.data;
}

export async function fetchInfluencers(): Promise<Influencer[]> {
  const res = await axiosInstance.get<Influencer[]>(API_CONFIG.ENDPOINTS.INFLUENCERS);
  return res.data;
}

export async function fetchBriefingTemplates(): Promise<BriefingTemplate[]> {
  const res = await axiosInstance.get<BriefingTemplate[]>(
    API_CONFIG.ENDPOINTS.BRIEFING_TEMPLATES
  );
  return res.data;
}

export async function createBriefingTemplate(
  data: Omit<BriefingTemplate, "id">
): Promise<BriefingTemplate> {
  const res = await axiosInstance.post<BriefingTemplate>(
    API_CONFIG.ENDPOINTS.BRIEFING_TEMPLATES,
    data
  );
  return res.data;
}
````

## File: capstone_frontend/src/services/campaignService.ts
````typescript
// ============================================================
// FILE: src/services/campaignService.ts
// Semua pemanggilan API terkait Campaign (Axios + try/catch di sisi page)
// ============================================================

import axiosInstance from "@/lib/axios";
import API_CONFIG from "@/config/api";
import type { Campaign, CampaignDetail, ChatMessage } from "@/types/campaign";

export async function fetchCampaigns(): Promise<Campaign[]> {
  const res = await axiosInstance.get<Campaign[]>(API_CONFIG.ENDPOINTS.CAMPAIGNS);
  return res.data;
}

export async function fetchCampaignDetail(id: string): Promise<CampaignDetail> {
  const res = await axiosInstance.get<CampaignDetail>(
    API_CONFIG.ENDPOINTS.CAMPAIGN_DETAIL(id)
  );
  return res.data;
}

export async function fetchCampaignMessages(creatorId: number): Promise<ChatMessage[]> {
  const res = await axiosInstance.get<ChatMessage[]>(
    API_CONFIG.ENDPOINTS.CAMPAIGN_MESSAGES(creatorId)
  );
  return res.data;
}

export async function sendCampaignMessage(
  creatorId: number,
  text: string
): Promise<ChatMessage> {
  const res = await axiosInstance.post<ChatMessage>(
    API_CONFIG.ENDPOINTS.CAMPAIGN_SEND_MESSAGE(creatorId),
    { text }
  );
  return res.data;
}
````

## File: capstone_frontend/src/services/dashboardService.ts
````typescript
// ============================================================
// FILE: src/services/dashboardService.ts
// ============================================================

import axiosInstance from "@/lib/axios";
import API_CONFIG from "@/config/api";
import type { DashboardStats, Creator, Message } from "@/types";

export async function fetchDashboardStats(): Promise<DashboardStats> {
  const res = await axiosInstance.get<DashboardStats>(
    API_CONFIG.ENDPOINTS.DASHBOARD_STATS
  );
  return res.data;
}

export async function fetchSavedCreators(): Promise<Creator[]> {
  const res = await axiosInstance.get<Creator[]>(
    API_CONFIG.ENDPOINTS.SAVED_CREATORS
  );
  return res.data;
}

export async function fetchMessages(): Promise<Message[]> {
  const res = await axiosInstance.get<Message[]>(
    API_CONFIG.ENDPOINTS.MESSAGES
  );
  return res.data;
}
````

## File: capstone_frontend/src/services/fakeFollowersService.ts
````typescript
import axiosInstance from "@/lib/axios";
import API_CONFIG from "@/config/api";
import type { FakeFollowersResult } from "@/types";

/**
 * Menganalisis akun influencer berdasarkan URL profil.
 * @param profileUrl - Link profil Instagram / TikTok / YouTube
 */
export async function analyzeAccount(
  profileUrl: string
): Promise<FakeFollowersResult> {
  const res = await axiosInstance.get<FakeFollowersResult>(
    API_CONFIG.ENDPOINTS.FAKE_FOLLOWERS,
    { params: { url: profileUrl } }
  );
  return res.data;
}
````

## File: capstone_frontend/src/services/invoiceService.ts
````typescript
import axiosInstance from "@/lib/axios";
import API_CONFIG from "@/config/api";
import type { Invoice } from "@/types";

export async function fetchInvoice(id: string): Promise<Invoice> {
  const res = await axiosInstance.get<Invoice>(API_CONFIG.ENDPOINTS.INVOICE(id));
  return res.data;
}
````

## File: capstone_frontend/src/services/managedCampaignService.ts
````typescript
// ============================================================
// FILE: src/services/managedCampaignService.ts
// Service layer untuk managed campaigns.
//
// PENTING: Hanya file ini yang boleh diimpor oleh page/component/hook.
// UI tidak perlu tahu apakah data berasal dari localStorage atau API.
//
// Untuk migrasi ke backend:
//   1. Buat ApiCampaignRepository di src/repositories/
//   2. Ganti "new LocalCampaignRepository()" di bawah
//   3. Tidak ada perubahan di luar file ini
// ============================================================

import { LocalCampaignRepository } from "@/repositories/LocalCampaignRepository";
import type {
  ManagedCampaign,
  CreateManagedCampaignPayload,
} from "@/types/managedCampaign";
import type { CampaignFormData, Strategy, Influencer } from "@/types";

// Singleton repository — ganti ke ApiCampaignRepository saat backend siap
const repo = new LocalCampaignRepository();

// ── Public API ──────────────────────────────────────────────

export async function getAllManagedCampaigns(): Promise<ManagedCampaign[]> {
  return repo.getAll();
}

export async function getManagedCampaignById(
  id: string
): Promise<ManagedCampaign | null> {
  return repo.getById(id);
}

export async function createManagedCampaign(
  payload: CreateManagedCampaignPayload
): Promise<ManagedCampaign> {
  return repo.create(payload);
}

export async function updateManagedCampaign(
  id: string,
  patch: Partial<ManagedCampaign>
): Promise<ManagedCampaign | null> {
  return repo.update(id, patch);
}

export async function deleteManagedCampaign(id: string): Promise<void> {
  return repo.delete(id);
}

// ── Builder: konversi Budget Optimization form → ManagedCampaign ──

/**
 * Generate dummy metrics untuk campaign baru.
 * Nanti bisa diganti dengan real analytics dari backend.
 */
function generateDummyMetrics() {
  const base = Math.floor(Math.random() * 300) + 100;
  return {
    views: base + Math.floor(Math.random() * 200),
    likes: base + Math.floor(Math.random() * 100),
    shares: base + Math.floor(Math.random() * 50),
  };
}

/**
 * Buat campaign baru dari data Budget Optimization.
 * Dipanggil dari budget/page.tsx saat user menekan "Finish" di Step 4.
 */
export async function createCampaignFromBudgetForm(params: {
  form: CampaignFormData;
  selectedStrategy: Strategy | null;
  selectedInfluencers: Influencer[];
  briefingText: string;
}): Promise<ManagedCampaign> {
  const { form, selectedStrategy, selectedInfluencers, briefingText } = params;

  const budget = Number(form.totalAnggaran.replace(/[^0-9]/g, "")) || 0;

  const payload: CreateManagedCampaignPayload = {
    campaignName: form.namaCampaign,
    campaignType: selectedStrategy?.name ?? "Standard",
    objective: form.tujuanCampaign,
    budget,
    targetAudience: `${form.lokasiTarget} | ${form.jenisKelamin} | ${form.usiaDari}–${form.usiaHingga} tahun`,
    influencerCategory: form.industryNiche,
    influencers: selectedInfluencers.map((inf) => ({
      id: inf.id,
      avatar: inf.avatar,
    })),
    briefing: briefingText,
    status: "Pending",
    startDate: form.tanggalMulai
      ? new Date(form.tanggalMulai).toISOString()
      : new Date().toISOString(),
    endDate: form.tanggalSelesai
      ? new Date(form.tanggalSelesai).toISOString()
      : new Date().toISOString(),
    platforms: {
      instagram: form.platform.instagram,
      tiktok: form.platform.tiktok,
    },
    ...generateDummyMetrics(),
  };

  return repo.create(payload);
}
````

## File: capstone_frontend/src/services/paymentMethodService.ts
````typescript
import axiosInstance from "@/lib/axios";
import API_CONFIG from "@/config/api";
import type { PaymentMethodOption } from "@/types";

export async function fetchPaymentMethods(): Promise<PaymentMethodOption[]> {
  const res = await axiosInstance.get<PaymentMethodOption[]>(
    API_CONFIG.ENDPOINTS.PAYMENT_METHODS
  );
  return res.data;
}
````

## File: capstone_frontend/src/services/paymentService.ts
````typescript
import axiosInstance from "@/lib/axios";
import API_CONFIG from "@/config/api";
import type { Campaign } from "@/types";

export async function fetchPayments(): Promise<Campaign[]> {
  const res = await axiosInstance.get<Campaign[]>(API_CONFIG.ENDPOINTS.PAYMENTS);
  return res.data;
}
````

## File: capstone_frontend/src/services/searchService.ts
````typescript
// ============================================================
// FILE: src/services/searchService.ts
// Service layer untuk halaman Search & Smart Matching.
// Semua panggilan Axios ke endpoint creators ada di sini.
// ============================================================

import axiosInstance from "@/lib/axios";
import API_CONFIG from "@/config/api";
import type { Creator } from "@/types";

export interface SearchParams {
  q?: string;
  platform?: "instagram" | "tiktok";
  followers?: "nano" | "micro" | "macro" | "mega" | "";
  engagement?: "low" | "medium" | "high" | "";
  niche?: string;
  page?: number;
  limit?: number;
}

export interface SearchResponse {
  data: Creator[];
  meta: {
    total: number;
    page: number;
    limit: number;
    totalPages: number;
  };
}

/**
 * Fetch creators dengan filter & pagination.
 * Semua params bersifat opsional; nilai default ditangani di mock API.
 */
export async function fetchCreators(
  params: SearchParams = {}
): Promise<SearchResponse> {
  const res = await axiosInstance.get<SearchResponse>(
    API_CONFIG.ENDPOINTS.SEARCH_CREATORS,
    { params }
  );
  return res.data;
}
````

## File: capstone_frontend/src/types/campaign.ts
````typescript
// ============================================================
// FILE: src/types/campaign.ts
// ============================================================

export type CampaignStatus = "Pending" | "Berjalan" | "Selesai";
export type CreatorStatus  = "Negosiasi" | "Butuh direview" | "Posting" | "Selesai";
export type ContentStatus  = "Revisi" | "Perlu direview" | "Disetujui";
export type Platform       = "ig" | "tt" | "yt";

// ── Campaign List ──────────────────────────────────────────
export interface CampaignCreatorSnippet {
  id: number;
  avatar: string;
}
export interface Campaign {
  id: string;
  title: string;
  status: CampaignStatus;
  startDate: string;
  creators: CampaignCreatorSnippet[];
  views: number;
  likes: number;
  shares: number;
}

// ── Campaign Detail – Creators tab ────────────────────────
export interface CampaignCreator {
  id: number;
  name: string;
  handle: string;
  platform: Platform;
  location: string;
  followers: string;
  status: CreatorStatus;
  hasUnread: boolean;
  avatar: string;
}

// ── Campaign Detail – Content Review tab ──────────────────
export interface ContentItem {
  id: number;
  creatorId: number;
  thumbnailUrl: string;
  status: ContentStatus;
  date: string;
  caption: string;
}
export interface ContentGroupCreator {
  id: number;
  name: string;
  handle: string;
  location: string;
  category: string;
  followers: string;
  engagement: string;
  avgViews: string;
  avatar: string;
  verified: boolean;
}
export interface ContentGroup {
  creator: ContentGroupCreator;
  items: ContentItem[];
}

// ── Campaign Detail – Tracking tab ────────────────────────
export interface TrackingStats {
  creatorsPosted: number;
  creatorsTotal: number;
  contentToday: number;
  totalContent: number;
  eventModeContent: string;
  totalEngagement: string;
  avgER: string;
  estImpressions: string;
  estReach: string;
  totalLikes: string;
  totalComments: string;
  views: string;
}
export interface PostedContent {
  id: number;
  creatorName: string;
  creatorHandle: string;
  creatorAvatar: string;
  verified: boolean;
  thumbnailUrl: string;
  timeAgo: string;
  views: string;
  likes: string;
  comments: string;
}
export interface CampaignTracking {
  stats: TrackingStats;
  postedContent: PostedContent[];
}

// ── Full Campaign Detail ───────────────────────────────────
export interface CampaignDetail {
  id: string;
  title: string;
  startDate: string;
  endDate: string;
  creators: CampaignCreator[];
  contentGroups: ContentGroup[];
  tracking: CampaignTracking;
}

// ── Chat Message ───────────────────────────────────────────
export interface ChatMessage {
  id: number;
  role: "brand" | "creator";
  text: string;
  time: string;
  date: string;
}
````

## File: capstone_frontend/src/types/index.ts
````typescript
// ============================================================
// FILE: src/types/index.ts
// ============================================================

export interface DashboardStats {
  totalCampaigns: string;
  totalReach: string;
  engagementRate: string;
  budgetUsed: string;
  roi: string;
}

export interface Creator {
  id: number;
  name: string;
  handle: string;
  location: string;
  category: string;
  followers: string;
  engagement: string;
  avgViews: string;
  avatar: string;
  platformIcons: string[];
  recentContent: ContentPost[];
  saved?: boolean;
}

export interface ContentPost {
  id: number;
  imageUrl: string;
  type: "video" | "image";
}

export interface Message {
  id: number;
  name: string;
  avatar: string;
  preview: string;
  creatorId: number; // ← DITAMBAHKAN: dibutuhkan untuk membuka ChatModal
}

export interface SavedCreatorsResponse {
  id: number;
  name: string;
  handle: string;
  location: string;
  category: string;
  followers: string;
  avatar: string;
}

export interface ApiError {
  message: string;
}

// ── Payment Types ────────────────────────────────────────────

export type PaymentStatus = "pending" | "paid" | "overdue" | "cancelled";
export type PaymentMethod =
  | "hybrid"
  | "bank_transfer"
  | "e-wallet"
  | "credit_card"
  | "qris";

export interface PaymentInfluencer {
  id: number;
  name: string;
  handle: string;
  avatar: string;
  method: string;
  amount: number;
  status: PaymentStatus;
}

export interface Campaign {
  id: number;
  title: string;
  totalAmount: number;
  paidAmount: number;
  remainingAmount: number;
  totalInfluencers: number;
  paidInfluencers: number;
  influencers: PaymentInfluencer[];
}

export interface InvoiceBreakdownItem {
  label: string;
  amount: number;
  children?: { label: string; amount: number }[];
}

export interface Invoice {
  id: string;
  campaignId: number;
  campaignTitle: string;
  influencerId: number;
  influencerName: string;
  influencerHandle: string;
  influencerAvatar: string;
  paymentMethod: string;
  totalAmount: number;
  paidAmount: number;
  remainingAmount: number;
  nextDueAmount: number;
  status: PaymentStatus;
  dueDate: string;
  breakdown: InvoiceBreakdownItem[];
  adminFee: number;
}

export interface PaymentMethodOption {
  id: string;
  label: string;
  icon: string;
  brands: string[];
  children?: PaymentMethodOption[];
}

// ── Budget Optimization Types ────────────────────────────────

export type InfluencerTier = "Mega" | "Mikro" | "Nano";

export interface CampaignFormData {
  namaCampaign: string;
  industryNiche: string;
  deskripsiProduk: string;
  usiaDari: number | "";
  usiaHingga: number | "";
  lokasiTarget: string;
  jenisKelamin: string;
  tujuanCampaign: string;
  totalAnggaran: string;
  tanggalMulai: string;
  tanggalSelesai: string;
  platform: {
    instagram: boolean;
    tiktok: boolean;
  };
}

export interface CampaignFormErrors {
  namaCampaign?: string;
  industryNiche?: string;
  deskripsiProduk?: string;
  usiaDari?: string;
  usiaHingga?: string;
  usiaRange?: string;
  lokasiTarget?: string;
  jenisKelamin?: string;
  tujuanCampaign?: string;
  totalAnggaran?: string;
  tanggalMulai?: string;
  tanggalSelesai?: string;
  tanggalRange?: string;
  platform?: string;
}

export interface ContentCount {
  video: number;
  story: number;
}

export interface Strategy {
  id: string;
  name: string;
  tagline: string;
  daftarBelanja: {
    instagram: ContentCount;
    tiktok: ContentCount;
    boostCodeAds: number;
    owningContent: number | null;
    yellowCart: boolean;
  };
  yangDiDapat: {
    alokasi: string;
    feeInfluencer: number;
    boostCode: number;
    owningContent: number | null;
    yellowCart: number | null;
  };
  prediksiHasil: {
    reach: string;
    estSales: string;
    roiProyeksi: string;
  };
}

export interface Influencer {
  id: number;
  name: string;
  handle: string;
  location: string;
  category: string;
  tier: InfluencerTier;
  followers: string;
  followersRaw: number;
  engagement: string;
  avgViews: string;
  avatar: string;
  akurasi: number;
  verified: boolean;
}

export interface BriefingTemplate {
  id: string;
  namaBrand: string;
  namaTemplate: string;
  hashtags: string;
  tagAccount: string;
  linkYellowCart: string;
  draftSubmission: string;
  draftPost: string;
  dos: string;
  donts: string;
  platform: {
    instagram?: { video: number; story: number };
    tiktok?: { video: number; story: number };
  };
}

// Search types
export interface SearchMeta {
  total: number;
  page: number;
  limit: number;
  totalPages: number;
}

export interface CompareInfluencer {
  followers: string;
  engagement: string;
  avgViews: string;
  niche: string;
  audienceGender: string;
  location: string;
  authenticity: string;
  estPrice: string;
  roiScore: string;
}

// ── Fake Followers Detection ─────────────────────────────────
export type RiskLevel = "Low" | "Medium" | "High";

export interface FakeFollowersResult {
  name: string;
  handle: string;
  location: string;
  category: string;
  avatar: string;
  verified: boolean;
  platform: "instagram" | "tiktok" | "youtube";
  followers: string;
  following: string;
  posts: string;
  authenticityScore: number; // 0–100
  riskLevel: RiskLevel;
  fakeFollowersPct: number;
  suspiciousFollowersPct: number;
  realFollowersPct: number;
  engagementRate: string;
  avgLikes: string;
  avgComments: string;
}
````

## File: capstone_frontend/src/types/managedCampaign.ts
````typescript
// ============================================================
// FILE: src/types/managedCampaign.ts
// Tipe data campaign yang dibuat melalui Budget Optimization
// dan disimpan di localStorage (sementara, sampai backend siap).
// ============================================================

import type { CampaignStatus } from "@/types/campaign";

export interface ManagedCampaignInfluencer {
  id: number;
  avatar: string;
}

/**
 * Data minimum yang wajib tersimpan untuk setiap campaign
 * yang dibuat melalui Budget Optimization.
 */
export interface ManagedCampaign {
  id: string;
  campaignName: string;
  campaignType: string;
  objective: string;
  budget: number;
  targetAudience: string;
  influencerCategory: string;
  influencers: ManagedCampaignInfluencer[];
  briefing: string;
  status: CampaignStatus;
  createdAt: string; // ISO string
  startDate: string; // ISO string — dipakai untuk tampil di list
  endDate: string;   // ISO string

  // Metrics dummy — digenerate otomatis saat campaign dibuat
  views: number;
  likes: number;
  shares: number;

  // Platform yang digunakan
  platforms: {
    instagram: boolean;
    tiktok: boolean;
  };
}

/**
 * Payload untuk membuat campaign baru.
 * id dan createdAt akan digenerate otomatis oleh repository.
 */
export type CreateManagedCampaignPayload = Omit<
  ManagedCampaign,
  "id" | "createdAt"
>;
````

## File: capstone_frontend/src/types/notification.ts
````typescript
// ============================================================
// FILE: src/types/notification.ts
// ============================================================

export type NotificationType =
  | "campaign_created"
  | "creator_reply"
  | "payment_success"
  | "content_revision"
  | "campaign_completed"
  | "campaign_started"
  | "creator_negotiation";

export interface Notification {
  id: string;
  type: NotificationType;
  title: string;
  message: string;
  timestamp: string; // ISO string
  read: boolean;
  href?: string; // optional link untuk navigasi
  avatarUrl?: string;
}
````

## File: capstone_frontend/tsconfig.json
````json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": [
      "dom",
      "dom.iterable",
      "esnext"
    ],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "react-jsx",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": [
        "./src/*"
      ]
    }
  },
  "include": [
    "next-env.d.ts",
    "**/*.ts",
    "**/*.tsx",
    ".next/types/**/*.ts",
    ".next/dev/types/**/*.ts"
  ],
  "exclude": [
    "node_modules"
  ]
}
````
