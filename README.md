# The Designers Retreat: student hub

Student hub for The Designers Retreat (HDG × i2i Foundation × UD IMPACT India): pre-programme checklist, course player with lecture decks that unlock after each session, My journey, How it works, and People & tools.

## Files

- `index.html`: the whole site
- `img/`: UD IMPACT logos (teal and white)
- `firestore.rules`: database rules for saved progress

## Settings

Everything you need to edit is in the `CONFIG` block near the top of the script in `index.html`:

- `links`: consent form, pre-survey, video upload folder, Slack, Design Twister, warm-up board, AI Journal template. Empty links show "Link coming soon".
- `unlockAll`: set to `true` to open every lecture deck at once (team preview).
- `firebase` / `collection`: Google sign-in and progress sync.

- `files`, `lectures`, `brief`, `a1Template`, `selfIntro`: the shared participant Drive folder (The Designers Retreat - Participant Files). The folder must be set to "Anyone with the link · Viewer" or students can't open these.

Lecture decks: upload each lecture as a PDF to the Lectures folder, then put its Drive file id in that session's `id` in the `sessions` list. Sessions without an id link to the Lectures folder.

Due now: the `dueNow` list near the top of the script shows current assignments on the start page, with their links. Each item hides itself after its deadline, so add the next assignment there when it's set.

Faculty and team photos: add an image URL to `photo` for each person in the `people` list.

## Google sign-in and saved progress

The hub uses the Firebase project `udlms-d1426` (the one from the underdogs LMS). Students can use the hub without signing in; ticks then stay in that browser. When they sign in with Google, their checklist and completed sessions are saved to Firestore in `designers_retreat/{uid}` and follow them to any device. Anything they ticked before signing in is merged into their account.

Each student document holds: name, email, photo, the ticked steps, completed sessions, `checklistDone`, `sessionsDone`, `progressPercent` and `lastActive`. The team can view these in the Firebase console under Firestore → `designers_retreat`.

One-time setup in the Firebase console (project `udlms-d1426`):

1. **Authentication → Sign-in method:** make sure Google is enabled.
2. **Authentication → Settings → Authorized domains:** add `cellgroup2-maker.github.io` (and any custom domain or Vercel domain you use).
3. **Firestore → Rules:** add the `designers_retreat` block from `firestore.rules` next to your existing rules, then Publish.

## Login and admin

- Visitors who are not signed in see the login page first. "Just looking? Browse without signing in" lets someone look around without saving.
- Signed-in users get an account menu (top right) with their name, email, role, My journey and Sign out.
- **Admins** (the emails in `CONFIG.admins` in `index.html`) also get an **Admin** tab: every student who has signed in, their required steps, checklist, sessions done and last active, with search, filters and a CSV download. Admin accounts are left out of the student list.
- To add or remove an admin, change the email list in **both** `CONFIG.admins` (index.html) and `firestore.rules`, then publish the rules in Firebase.

## Publishing on GitHub Pages

Settings → Pages → Deploy from a branch → `main` / root. The site will be at `https://cellgroup2-maker.github.io/DesignersRetreat/`.

## Post-test and "mark as done"

- The post-test link is `CONFIG.links.postTest`. It shows on Start here and at the end of Week 3 in My journey until the student marks it done. To tick it from the form instead, export the responses as CSV, keep the word "Post" in the file name, and use Admin > Import records.
- Marking a session done asks for one line in the student's own words (saved as `learn` in their progress document). Sessions ticked as live by the team skip this. Admin shows the lines per student, has a filter for ticks without a line, and adds them to the CSV.
- Ticking an assignment as submitted does not tick the session.
