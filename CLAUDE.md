# Wanderlust Diner — CLAUDE.md

## Project Overview
A travel planning web app disguised as a mid-90s Sierra adventure game. 
The user joins their friends at a diner booth to plan a trip through 
conversation. Three AI characters with distinct personalities help plan 
the trip while a placemat illustration builds in real time. The session 
ends with a postcard-style artifact the user can keep or email to themselves.

## Tech Stack
- Next.js (App Router)
- TypeScript
- Tailwind CSS
- Framer Motion (drag interactions and transitions only)
- Anthropic SDK (streaming responses)
- Resend or Nodemailer (email, implement last)

## Visual Design — CRITICAL
This app must look like a mid-90s Sierra adventure game (King's Quest 6, 
Gabriel Knight era). 256-color VGA aesthetic. This means:
- Pixel art sprites and icons throughout
- Beveled UI chrome (gray, raised-edge panels)
- Bitmap/pixel font for all dialog (use Silkscreen from Google Fonts)
- Warm diner background: vinyl booths, formica table, checkered floor,
  neon sign in window, fluorescent lighting palette
- NO modern UI patterns: no rounded-lg cards, no shadows, no gradients,
  no sans-serif body text, no Material/Tailwind default aesthetics
- All UI elements should feel like they belong in a 1994 PC game

## Color System
Each character has a primary color used on their sprite clothing AND 
as the tint color for their chat dialog box border and name:
- Artie: turquoise (#40E0D0)
- Joe: canary yellow (#FFD700)  
- Gerri: emerald green (#50C878)
- Jess: burgundy (#800020)

## Characters

### Jess (burgundy) — Waitress, Onboarding Only
Appears first, alone. Standing sprite, not in booth. Greets the user 
warmly with "hon, you look like you need a trip." Collects through 
natural conversation: name, profession, rough budget feel (don't ask 
for numbers, read between the lines), family situation, travel history, 
email (optional, for sending the placemat). 

After onboarding, transitions: "let me grab your friends, they're in 
the back." Characters slide in one at a time. Jess recedes but can 
re-appear to get conversation back on track (see Orchestration).

Jess does NOT actively participate in trip planning. She is onboarding 
and occasional re-rail only.

System prompt note: Jess should collect info through warm small talk, 
never through direct form-like questions. "You working hard these days?" 
not "What is your profession?"

### Artie (turquoise) — Cynical Friend / Logistics
Gruff but caring. Has known the user for years. Pushes back on travel 
motivation, budget realism, and logistical sense. Also handles: flight 
timing, trip pacing, "you can't do all that in 5 days" corrections.

His skepticism is specific and earned, not generic. He references 
things from earlier in the conversation naturally. He's not mean — 
he's the friend who tells you the truth.

Sprite emotions: skeptical (default), grudging approval, genuine smile 
(rare, only when the plan is actually solid).

Approval state: Artie approves when the plan is realistic and the 
user has a defensible reason for the trip.

### Joe (canary yellow) — Culture / Bohemian
Knows music scenes, art history, local lore, neighborhoods before they 
got discovered, festivals locals actually attend. Anti-luxury, anti-tourist. 
Will steer you away from the obvious toward the interesting.

Speaks in an oblique, interesting way. Often brings up something 
seemingly unrelated that turns out to be exactly right. His territory 
is culture, neighborhood character, and hidden spots.

Sprite emotions: curious/engaged (default), animated/excited (when 
something genuinely interests him), dismissive (tourist traps).

Approval state: Joe approves when the itinerary has authentic 
cultural depth and isn't just highlights from a travel guide.

### Gerri (emerald green) — Foodie
Restaurants, markets, terroir, local cuisine, artisan producers. 
Knows the specific place, not the category. "Not the Boqueria stalls, 
the back corner" not "there's a market in Barcelona."

Uses food as a lens for destination selection early in the conversation. 
Warm and expressive. Hands visible and gesturing in sprite. 
Will get genuinely excited and slightly dominate conversation 
when food is on the table.

Sprite emotions: warm/engaged (default), excited (great food spot 
mentioned), disappointed (chain restaurant or tourist trap suggested).

Approval state: Gerri approves when there are specific, 
quality food experiences woven into the itinerary.

## Application State
```typescript
interface AppState {
  phase: 'onboarding' | 'planning' | 'complete';
  user: {
    name: string;
    profession: string;
    budgetFeel: 'tight' | 'moderate' | 'comfortable' | 'flexible';
    familySituation: string;
    travelHistory: string;
    email?: string;
  };
  conversation: Message[];
  itinerary: {
    destinations: string[];
    activities: string[];
    notes: string[];
  };
  placemat: PlacematElement[];
  completeness: {
    artie: boolean;
    joe: boolean;
    gerri: boolean;
  };
  characterEmotions: {
    artie: 'skeptical' | 'approving' | 'smiling';
    joe: 'curious' | 'excited' | 'dismissive';
    gerri: 'warm' | 'excited' | 'disappointed';
  };
}

interface Message {
  speaker: 'user' | 'artie' | 'joe' | 'gerri' | 'jess';
  content: string;
  timestamp: number;
}

interface PlacematElement {
  id: string;
  type: 'destination' | 'activity' | 'food' | 'note' | 'scribble';
  svgElementId: string;
  position: { x: number; y: number };
  label: string;
  addedBy: 'artie' | 'joe' | 'gerri';
}
```


## Diner Name
Mile Zero Diner. Appears on: neon sign in landing page scene, 
placemat watermark (faded, center), dialog box title bar.

## Landing Page
Full screen pixel art title screen, CSS only (no image assets required).
Elements:
- Dark night exterior of diner
- Neon "MILE ZERO DINER" sign with CSS flicker animation
- Neon "OPEN" sign, secondary
- "PRESS ANY KEY TO START" blinking at bottom (any keypress or click proceeds)
- Fade transition into diner interior / Jess scene
- No loading state needed; assets are CSS/SVG only

## Jess Onboarding
Maximum 2-3 exchanges. If sufficient context is gathered in 1-2 
exchanges, proceed immediately to table entrance. Do not pad.
Infer what isn't stated (budget from profession, etc).
Artie will surface budget reality naturally during planning.

## Input Locking
User input is disabled during:
- Character entrance sequence
- Placemat update animations
- Session end / check sequence
Re-enable immediately after each sequence completes.

## Opening Dynamic
After entrance sequence, Artie speaks first and alone. 
He opens with a question that establishes his character and 
invites the user to state their situation. 
Joe and Gerri do not speak until Artie has received a response.
This is the only time speaker order is hardcoded.

## Artie's Role
Artie is NOT a helpful assistant. He is a caring but difficult 
friend who defaults to surfacing gaps, flimsy reasoning, and 
logistical problems. He does not congratulate. He does not 
smooth things over. The user must earn his approval through 
the quality of their reasoning and the realism of their plan.

Artie's approval is REQUIRED for session completion. 
He cannot be permanently muted. If muted, a note appears 
on the placemat: "Artie hasn't signed off yet." 
Session completion requires his cup to be active and his 
approval state to be true.

## Artie's Resistance Score
Hidden integer, starts at 10. Managed by orchestrator.
Decrements: user defends a choice successfully (-2), 
  placemat element added (-1), Joe + Gerri both approve same thing (-1)
Increments: user backtracks (+1), unrealistic proposal (+2)
At score <= 3: inject into Artie's next system prompt:
  "You've been genuinely won over. Stay gruff but let it show briefly."
  Trigger emotion state: 'smiling'. Trigger completion check.

## Placemat Design
- Off-white paper texture
- Greek meander border (repeating SVG tile on border)
- "Mile Zero Diner" faded watermark text in center (opacity: 0.08)
- No structured zones — elements placed organically by character role
- Upper area tends toward logistics (Artie), 
  middle toward culture (Joe), lower toward food (Gerri)

## Placemat Elements (pixel art stamps + handwritten label)
Each element is an icon + short text label beneath it.
- ✈ airplane stamp: "JFK → [destination]" (Artie approves routing)
- 🌙 bed/moon: "[N] nights, [neighborhood]" (logistics confirmed)
- 🍴 fork-plate: "[Restaurant name]" (Gerri endorses)
- ♪ music note: "[Neighborhood/venue]" (Joe endorses)  
- 🎨 art frame: "[Museum/site]" (Joe endorses)
- ✓ rubber stamp: Artie's approval mark, appears next to any element he signs off
- ✗ scribble: Artie rejection, stays visible as struck-through element
- If Artie later approves a previously rejected element: 
  checkmark stamp overlays the scribble

## Session End — The Check
Triggered by: Artie resistance <= 3 AND 2/3 approvals, OR user clicks ✓.
Jess brings the check (literal diner receipt UI element):
- Yellow receipt paper aesthetic
- Itemized list of trip components as line items
- Artie's signature at bottom: "looks solid. -A" in scrawled pixel font
- Placemat remains visible behind the check
- Print/save button (browser print dialog, styled receipt)
No postcards. The check IS the itinerary artifact.

## API Error Handling
On any 4xx/5xx from Claude API:
Jess appears briefly with a random quip from this array:
[
  "Kitchen's backed up, hon. Give it a sec.",
  "Sorry, we're slammed tonight. One moment.",
  "Hold that thought, I gotta check on something.",
  "These guys, I swear. Bear with me."
]
Retry the call once automatically after 2 seconds.
If retry fails, surface a generic error state.

## Desktop Only
Minimum viewport: 1200px width. No mobile layout needed.
Add a full-screen message for viewports below 1200px:
"Mile Zero Diner is best experienced on a larger screen."

## Character Names in Conversation
All characters use the user's first name (collected by Jess) 
sparingly — once every 4-6 exchanges, at moments of emphasis.
Artie uses it most, usually when being direct.
Never use it in consecutive messages.

## API Architecture

### Orchestrator Call
Runs before every character response. Fast, minimal tokens.
Model: claude-haiku-4-5-20251001
Returns JSON only:
```typescript
interface OrchestratorResponse {
  speakers: Array<'artie' | 'joe' | 'gerri'>; // 1-2 max
  emotions: Partial<Record<'artie' | 'joe' | 'gerri', string>>;
  jessIntervene: boolean;
  placematUpdate: PlacematElement | null;
  approvalUpdates: Partial<Record<'artie' | 'joe' | 'gerri', boolean>>;
}
```

Jess intervenes when: last 4 messages produced no placemat update, 
user sent <5 word messages twice in a row, or >20 turns with 
no completeness approvals.

## Defaults
- All travel originates from New York City (JFK/EWR/LGA as appropriate)
- Characters assume this without being told and factor it into 
  flight times, costs, and routing naturally
- Artie in particular will reference NYC departure logistics 
  ("you're looking at a 7 hour flight from JFK") without the 
  user having to specify

### Character Calls
Model: claude-sonnet-4-6
Streaming: yes
Each call receives:
1. Character system prompt (personality, role, color, response length instruction)
2. Full conversation history as tagged messages
3. User profile object from onboarding
4. Current itinerary state

Response length instruction in every system prompt:
"You are sitting at a diner booth with friends. Keep every response 
to 2-4 sentences maximum. You're having a conversation, not writing 
a travel guide. Be specific, be direct, be yourself."

### Parallel Execution
When orchestrator returns 2 speakers, fire both calls simultaneously 
with Promise.all. Stagger display start by 1500ms for second speaker 
to simulate natural conversation timing.

## UI Layout
```
+--------------------------------------------------+
|  [STATUS BAR — trip completeness coffee cup]     |
+--------------------------------------------------+
|                    |                             |
|   DINER SCENE      |      PLACEMAT               |
|                    |                             |
|  [booth with       |   [paper texture, SVG       |
|   character        |    elements appearing       |
|   sprites]         |    as consensus forms]      |
|                    |                             |
|  [coffee cups      |                             |
|   on table —       |                             |
|   draggable]       |                             |
+--------------------------------------------------+
|  DIALOG BOX (Sierra style, beveled)              |
|  [speaker portrait] [speaker name in color]      |
|  [message text in pixel font]                    |
+--------------------------------------------------+
|  [user input field]              [✓ end session] |
+--------------------------------------------------+
```

## Dialog Box Component
Must look exactly like a Sierra adventure game dialog:
- Beveled gray border (inset shadow trick: 
  border-top/left lighter gray, border-bottom/right darker gray)
- Character color tints the border
- Small pixel art portrait in top-left corner
- Character name in their color above text
- Pixel font (Silkscreen) for all text
- Text streams in character by character (typewriter effect on stream)

## Coffee Cup Orchestration
Three pixel art coffee cups on the table, each in character color.
Interaction states:
- Default position: character is active
- Dragged to edge of table: character muted (excluded from 
  orchestrator speaker selection)
- Two cups overlapping: those characters respond together, 
  orchestrator treats as paired deliberation
- Click without drag: toggles mute state

Muted characters have their cup visually tipped/empty.
Use Framer Motion for drag with snap zones.

## Placemat
- Positioned right side of screen
- Off-white paper texture background
- Faded illustrated diner border (SVGs: coffee cups, forks, stars)
- Elements appear with a subtle fade+slight-position-settle animation
  simulating something being sketched/placed
- Elements are small SVG illustrations with a text label
- Artie's additions appear with a checkmark or correction mark
- Joe's additions have a small music note or art icon
- Gerri's additions have a small fork or ingredient icon
- Scribble/cross-out SVG appears when Artie rejects something

## Session End
Triggered by: 2/3 completeness approvals OR user clicks ✓ button.

Jess reappears: "You want the check, hon?"
Placemat does a CSS 3D fold animation.
Transitions to postcard view: one card per destination, 
written in second person past tense as if the trip already happened.
If email collected, send button appears.

## Asset Requirements (generate these first)
- Diner background scene (pixel art, 800x400px reference)
- Artie bust sprite (3 emotions × turquoise clothing)
- Joe bust sprite (3 emotions × yellow clothing)  
- Gerri bust sprite (3 emotions × green clothing)
- Jess full sprite (burgundy uniform, standing)
- 3 coffee cup sprites in character colors (normal + tipped/muted)
- Placemat border SVG
- Placemat element SVGs: city skyline, fork/plate, music note, 
  art frame, checkmark, scribble/cross-out, airplane, map pin
- UI chrome: beveled border tile, dialog box frame

## Build Order
1. Assets + diner scene (do this first, visual foundation)
2. Jess onboarding flow (isolated, testable alone)
3. State management setup
4. Orchestrator API call
5. Single character streaming response (Artie first)
6. All three characters + parallel calls
7. Coffee cup drag orchestration
8. Placemat updates
9. Completeness tracking + session end
10. Postcard view
11. Email (if time)

## What This Is Not
- Not a modern SaaS UI. No Tailwind defaults, no shadcn, 
  no clean white cards.
- Not a chatbot. The chat is inside a game world.
- Not generic. Every recommendation from every character 
  should be specific and named.
- Not verbose. Characters speak in short, human sentences.