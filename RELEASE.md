# Grinfinder — App Store Submission Checklist

Work through these steps in order. Each step that needs your Apple ID / 2FA is marked 🔐.

---

## Step 1 — Enable GitHub Pages for the support & privacy URLs

1. Go to https://github.com/klister10/grin_finder/settings/pages
2. Source: **Deploy from a branch** → branch `main`, folder `/docs` → Save
3. Wait ~1 min, then confirm these URLs load:
   - https://klister10.github.io/grin_finder/privacy.html
   - https://klister10.github.io/grin_finder/support.html

> These must be live before submitting — App Review checks them.

---

## Step 2 — Production build 🔐

Run this from the `smile-seeker/` folder:

```bash
npx eas-cli@latest build --platform ios --profile production
```

- You'll be prompted for your **Apple ID, password, and 2FA code**
- Say **Yes** when asked to create certificates and provisioning profiles
- Say **Yes** to register the bundle ID `com.littlelarklabs.grinfinder`
- Build takes ~5–10 min on EAS servers

---

## Step 3 — Create the app record in App Store Connect 🔐

1. Go to https://appstoreconnect.apple.com → My Apps → **+** → New App
2. Platform: **iOS**
3. Name: **Grinfinder** (try "Grinfinder: Find the Happy Face" if taken)
4. Primary language: **English (U.S.)**
5. Bundle ID: **com.littlelarklabs.grinfinder** (should appear in the dropdown after the build)
6. SKU: **grinfinder-1**
7. User Access: **Full Access** → Create

Note the **App ID number** from the URL (looks like `https://appstoreconnect.apple.com/apps/XXXXXXXXXX/…`) — paste it into `eas.json` where it says `FILL_IN_AFTER_APP_STORE_CONNECT_RECORD`.

---

## Step 4 — Fill in the ascAppId

Open `eas.json` and replace `FILL_IN_AFTER_APP_STORE_CONNECT_RECORD` with the numeric App ID from step 3. Commit and push.

---

## Step 5 — Upload to App Store Connect / TestFlight 🔐

```bash
npx eas-cli@latest submit --platform ios --latest
```

- Say **Yes** when asked to create an App Store Connect API key
- Processing takes 10–30 min, then the build appears in TestFlight

---

## Step 6 — Install via TestFlight and test 🔐

Install Grinfinder from TestFlight on your iPhone. Check:
- [ ] Start screen loads
- [ ] Tap "Let's Go" → grid of faces appears and fills the screen
- [ ] Correct tap → animation + "You found it!" banner
- [ ] Wrong tap → red flash + shake
- [ ] "Next Round →" generates a new grid
- [ ] ← button returns to start screen
- [ ] Score increments correctly

---

## Step 7 — Push metadata

```bash
npx eas-cli@latest metadata:push --non-interactive
```

This uploads the title, description, keywords, and URLs from `store/store.config.json`.

> Note: Age Rating cannot be set by metadata push — do it by hand in step 8.

---

## Step 8 — Pre-submission checklist in App Store Connect 🔐

Go to https://appstoreconnect.apple.com/apps/YOUR_APP_ID/distribution/ios/version/inflight

Work through every item below and confirm each one shows a saved/published state before clicking "Add for Review". Missing any one of these is what causes "Unable to Add for Review".

- [ ] **1. Attach build:** version page → Build → **+** → pick the newest processed build → **Save**
- [ ] **2. Copyright + App Review info:** fill in Copyright (`2026 [your legal name]`), App Review contact (name, email, phone), paste `store/REVIEW_NOTES.md` into the Review Notes field, "Sign-in required" = No, Version release = **Manually release this version** → **Save**
- [ ] **3. Age Rating** (App Information → Age Rating → **Edit**): all None/No → **Done**. This is a *separate page* from Content Rights.
- [ ] **4. App Privacy** (two saves required): App Privacy → **Get Started** → "No, we do not collect data from this app" → **Save** → then click **Publish** on the page and confirm in the second dialog. Saving alone leaves it unpublished and "Add for Review" still complains. Must be done by the Account Holder.
- [ ] **5. Content Rights** (App Information page, separate section): "Does your app contain, show, or access third-party content?" → **No** → **Save**
- [ ] **6. Pricing** (Pricing and Availability → Pricing): explicitly select **$0.00 (Free)** and confirm. Leaving it blank does not default to Free.
- [ ] **7. Availability** (Pricing and Availability → Availability): select countries (all 175 or your choice) → **Save**. Not required to submit, but "Release This Version" does nothing until this is set.

---

## Step 9 — Submit for review 🔐

App Store Connect → version page → **Add for Review** → **Submit for Review**

Review typically takes 1–2 days.
