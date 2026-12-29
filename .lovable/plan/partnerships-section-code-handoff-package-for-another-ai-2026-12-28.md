# Partnerships Section: Code Handoff Package for Another AI

## What you will get
A single download (ZIP) in your Files containing:
1. **The full code** of the Partnerships section, copied exactly as it runs today.
2. **A guide written for another AI** (Windsurf or similar) explaining what each screen does, how the pieces connect, what data it saves, and what to build so it works the same way.

## What the Partnerships section contains (as it exists today)
Merchant Dashboard > Partnerships, with 6 tabs:
- **Discover** - browse other artist portals (followers, growth, audience, location, values), view a detail page, and send a partnership offer.
- **Pending** - incoming offers with a compatibility score; accept, decline, or ask for more info.
- **Affiliates** - list of affiliates with click and content stats; open one to see analytics, manage their content, and turn them on/off; add a new affiliate; connect an outside portal.
- **Brand Partnerships** - brand cards (logo, description, website, status).
- **Ethos Requests** - requests from other artists stating their values and deal-breakers; accept or reject.
- **Artist Partners** - create artist-to-artist partnerships and change their status.

## Honest notes the guide will include
- **Discover** and **Pending** run on sample data built into the screens; sending an offer shows a success message but is not saved yet.
- Affiliates, Brand Partnerships, Ethos Requests and Artist Partners read and save real data.
- "Connect Portal" uses a server function that links another portal and copies over its members, posts and affiliate content.

## Package contents
```text
partnerships-handoff/
  README-FOR-AI.md        guide: purpose, screens, flows, data tables, build steps
  src/components/merchant/Partnerships.tsx (+ partnerships/ folder,
      AffiliateDetail, AddAffiliateForm, EthosRequestDialog,
      ConnectPortalDialog, BrandPartnershipCard)
  supabase/functions/connect-portal/index.ts
  database/partnerships-tables.sql   table definitions taken from the project's migrations
```

## Technical details
- Files copied verbatim; no app code is changed.
- Guide documents: component tree and props, every table query (artist_partnerships, affiliates, affiliate_content, brand_partnerships, ethos_requests, user_profiles, portal_connections), the connect-portal request/response, shared UI dependencies (shadcn/ui, lucide-react, sonner, react-hook-form + zod), theme tokens (Onyx and Gold), and a step-by-step rebuild order including wiring the offer submit to a real table.
- SQL extracted from the matching CREATE TABLE / policy statements in the migrations folder.
- ZIP built in /tmp, entries listed and checked, then copied to Files.
