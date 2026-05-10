That is a brilliant move. When you are deep in a "heart transplant" for an application, documenting the **"Why"** is just as important as the **"How."** Future-you will be incredibly grateful when you need to debug a permission issue six months from now.

Since we are moving from a version-based project (v4) to a whole new architecture (v5), here is a structured **Technical Decision Log** you can save in your project (perhaps as `DOCS_ARCHITECTURE.md`).

---

## 🛠 Project Evolution Log: v4.0 to v5.1

### 1. The Core Pivot: RBAC → PBAC

* **What we did:** Swapped **Role-Based Access Control** (where we checked `user.role === 'admin'`) for **Policy-Based Access Control**.
* **The Choice:** We chose to move logic out of the application code and into the **Database Layer (Supabase RLS)**.
* **Why:**
* **Scalability:** Instead of writing complex `if/else` checks in every React component, the database now automatically hides data the user isn't allowed to see.
* **Security:** Even if someone bypasses the frontend, the database itself will reject unauthorized queries.



### 2. Authentication Engine Swap

* **Old Tech:** NextAuth.js.
* **New Tech:** Supabase Auth.
* **Reasoning:** Since we moved to PBAC/RLS, using Supabase’s native Auth allows for a "seamless handshake" between the logged-in user and the database policies without needing an intermediary API layer.

### 3. Architecture & Performance

* **Loading Patterns:** We implemented `loading.tsx` across all major routes (Admin, Teacher, Courses).
* *Benefit:* Provides a smoother "App-like" feel using React Suspense instead of jarring white screens during data fetches.


* **Database Management:** We added `Prisma` + `Supabase Trigger` logic.
* *Choice:* We kept Prisma for its excellent developer experience (DX) in the backend but added raw SQL triggers (`supabase_trigger.sql`) to sync Auth users with our internal `Profile` tables.



### 4. New Capabilities Added in v5

| Feature | Implementation | Purpose |
| --- | --- | --- |
| **I18n** | `I18nContext.tsx` | Support for multiple languages. |
| **Currency** | `CurrencyContext.tsx` | Dynamic pricing based on user region. |
| **Gamification** | `gamification.ts` | Logic for tracking progress and rewards. |
| **Command Palette** | `CommandPalette.tsx` | A "Spotlight-style" search for faster navigation. |

---

## 📂 Version Control Strategy

We established a clear "History Preservation" protocol:

* **v4.0 (The Legacy):** Preserved in a dedicated repository (`...-v4.0`). This serves as the final stable version of the **RBAC** architecture.
* **v5.0 (The Engine Swap):** The initial merge of the Supabase/PBAC logic.
* **v5.1 (The Current Stable):** The refined, pushed version of the new architecture.

---

### 💡 Recommendation for your "AI Memory"

Since your project now includes `scripts/snapshot_ai_memory.mjs`, you should run that script now. It will capture this new architecture so that any AI tool you use in the future understands that **RBAC is dead and PBAC is the new standard.**

**Would you like me to help you draft a specific README for the v4.0 repository so anyone who visits it knows it is a legacy reference?**