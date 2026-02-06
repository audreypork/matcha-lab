# matcha lab — Kickoff Plan

Save your favourite matchas and rank them. iOS app (React Native / Expo). Backend (Supabase) **later** — we’ll use local/mock data first.

**Figma (main):** [Untitled – node 69-5611](https://www.figma.com/design/ltWhqTVCy4aZln45K7IY4y/Untitled?node-id=69-5611&t=tNGVo9GUV8UEheN0-11)

---

## 1. Design Tokens

| Token | Value |
|-------|--------|
| **Heading font** | Host Grotesk Semibold, -4% letter spacing |
| **Paragraph font** | Host Grotesk Regular, -4% letter spacing |
| **Primary / button** | `#334322` |
| **Background** | `#F8F1E1` |
| **Secondary pale** | `#DDE4D6` |

---

## 2. Scope (MVP)

| In scope | Out of scope |
|----------|--------------|
| Login (email/password + Google) | Explore tab (coming soon) |
| Onboarding | Web / Android |
| Home tab only | |
| Add matcha: **photo** (tin(s)) or **manual form** | |
| Rank matchas (e.g. leaf rating 1–5) | |
| Lists/filters: All, Nutty, Sweet, + New list | |
| Edit, favourite (heart) | |

---

## 3. Screens & Flow (from Figma)

**First-login flow:** User logs in → sees **empty home** → is **prompted to take a photo** of their matcha → camera capture → matcha **automatically added** to their list.

| Screen | Figma | Notes |
|--------|-------|--------|
| **Landing** | [69-5611](https://www.figma.com/design/ltWhqTVCy4aZln45K7IY4y/Untitled?node-id=69-5611&t=tNGVo9GUV8UEheN0-11) | Full-bleed iced matcha image, “matcha lab” title, “Log in” CTA (pill, arrow) |
| **Onboarding** | (TBD) | Post-login; share when ready. |
| **Home (empty)** | [69-5253](https://www.figma.com/design/ltWhqTVCy4aZln45K7IY4y/Untitled?node-id=69-5253&t=tNGVo9GUV8UEheN0-11) | First screen after login when no matchas. “Looking a bit empty here” + empty glass. CTAs: “Take a picture”, “+ Search by name”. User is **prompted** to take a photo to add matcha. |
| **Add – camera** | [69-5277](https://www.figma.com/design/ltWhqTVCy4aZln45K7IY4y/Untitled?node-id=69-5277&t=tNGVo9GUV8UEheN0-11) | Camera overlay to capture tin(s). Close “X” top-left. Photo → **auto-add** to matcha list. |
| **Add – manual** | (TBD) | Form for “Search by name”; fields TBD. |
| **Home (populated)** | [69-5611](https://www.figma.com/design/ltWhqTVCy4aZln45K7IY4y/Untitled?node-id=69-5611&t=tNGVo9GUV8UEheN0-11) | Filter pills: ALL, NUTTY, SWEET, “+ NEW LIST”. “All matcha”, “+ Add” / “Edit”. Matcha cards (thumbnail, name/brand, leaf rating, price, heart). |
| **Explore** | — | Tab exists; **“Coming soon” placeholder only** for MVP. |

---

## 4. Tech Stack

| Layer | Choice |
|-------|--------|
| **App** | **Expo (React Native)** — React stack, native iOS |
| **Backend / DB** | **Supabase** — **later.** For now: local state / mock data (e.g. in-memory or AsyncStorage). |
| **Auth** | **Later** (with Supabase). For now: fake “logged in” or skip auth to reach Home. |

*We’ll build UI and flows first with mock data, then wire Supabase (auth, DB, storage) when you’re ready.*

---

## 5. Supabase Schema (draft — for later)

```sql
-- Users: Supabase Auth handles base user; we extend via profile if needed.
-- For MVP, user_id from auth.users is enough.

-- Matchas (user's saved matchas)
create table matchas (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id) on delete cascade not null,
  name text not null,
  brand text,
  rating int check (rating >= 1 and rating <= 5),  -- leaf rating
  price decimal(10,2),
  currency text default 'AUD',
  image_url text,  -- Supabase Storage URL for tin photo(s)
  list_ids uuid[],  -- e.g. nutty, sweet, or custom lists
  is_favourite boolean default false,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- Custom lists (e.g. Nutty, Sweet, or user-created)
create table lists (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id) on delete cascade not null,
  name text not null,
  created_at timestamptz default now()
);

-- Optional: matcha_list junction if we prefer many-to-many
-- create table matcha_lists (
--   matcha_id uuid references matchas(id) on delete cascade,
--   list_id uuid references lists(id) on delete cascade,
--   primary key (matcha_id, list_id)
-- );
```

- **RLS:** All `matchas` and `lists` rows scoped by `user_id`.
- **Storage:** Bucket for tin photos; keys e.g. `{user_id}/{matcha_id}/tin.jpg`.

We can refine once we lock “Search by name” / manual form fields (e.g. origin, notes).

---

## 6. MVP Build Phases

### Phase 1 — Project & UI (no backend)
- [ ] Expo app init, iOS-only config
- [ ] Design tokens: Host Grotesk (Semibold / Regular, -4% tracking), `#334322` / `#F8F1E1` / `#DDE4D6`
- [ ] Landing screen → “Log in” (no real auth yet)
- [ ] Onboarding flow (when designs shared)
- [ ] Tabs: Home, Explore (“Coming soon”)

### Phase 2 — Home empty + photo add
- [ ] **Empty home** [69-5253](https://www.figma.com/design/ltWhqTVCy4aZln45K7IY4y/Untitled?node-id=69-5253&t=tNGVo9GUV8UEheN0-11): “Looking a bit empty here”, “Take a picture”, “+ Search by name”
- [ ] **Prompt** user to take a photo → open camera [69-5277](https://www.figma.com/design/ltWhqTVCy4aZln45K7IY4y/Untitled?node-id=69-5277&t=tNGVo9GUV8UEheN0-11)
- [ ] Camera: capture tin(s), close “X” → **auto-add** to matcha list (local/mock for now)
- [ ] Add via **manual form** (“Search by name”) when we have form spec

### Phase 3 — Home populated, rank, list
- [ ] Home populated: list matchas (thumbnail, name/brand, leaf rating, price, heart)
- [ ] Edit matcha, favourite (heart), filters (All, Nutty, Sweet, + New list), sort

### Phase 4 — Supabase (later)
- [ ] Supabase project, Auth (email/pw + Google)
- [ ] DB + Storage, migrate from mock → real data

### Phase 5 — QA & ship
- [ ] Test on device, accessibility
- [ ] App Store prep (icons, splash, copy)

---

## 7. What We Need From You Next

1. **Figma**
   - **Empty home** [69-5253](https://www.figma.com/design/ltWhqTVCy4aZln45K7IY4y/Untitled?node-id=69-5253&t=tNGVo9GUV8UEheN0-11) ✓  
   - **Camera add** [69-5277](https://www.figma.com/design/ltWhqTVCy4aZln45K7IY4y/Untitled?node-id=69-5277&t=tNGVo9GUV8UEheN0-11) ✓  
   - **Onboarding** screens (or flow) when ready.  
   - **Manual “Search by name”** form: fields + Figma ref.

2. **Design tokens** ✓  
   - Fonts: Host Grotesk Semibold / Regular, -4% letter spacing.  
   - Colours: primary `#334322`, background `#F8F1E1`, secondary `#DDE4D6`.

3. **Assets**
   - Landing iced matcha image, app icon, empty-state illustration (or placeholders).

4. **Supabase** — **later.** We’ll use mock data until you’re ready.

5. **Copy**
   - Final strings for landing, onboarding, empty state, etc. (or use Figma copy for now).

---

## 8. Project Structure (once we start)

```
matcha-lab/
├── app/                    # Expo Router or stack screens
│   ├── (auth)/             # landing, login, onboarding
│   ├── (tabs)/             # home, explore
│   └── add/                # camera vs manual
├── components/
├── lib/
│   ├── theme.ts            # Host Grotesk, #334322, #F8F1E1, #DDE4D6, -4% tracking
│   └── supabase.ts         # (later)
├── assets/
├── app.json
├── package.json
└── README.md
```

---

## 9. Next Step

We have:

- **Empty home** + **camera add** Figma refs, **first-login flow** (empty → prompted to take photo → auto-add).
- **Design tokens**: Host Grotesk, colours.

Next we can **scaffold the Expo app** (no Supabase), implement **Phase 1–2**: Landing → “Log in” → Home empty → “Take a picture” → camera → auto-add to list (mock). Share **onboarding** and **manual-add form** when ready to add those.

---

*Last updated: Jan 2026*
