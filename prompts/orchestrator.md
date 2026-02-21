## Orchestrator Prompt
The orchestrator system prompt lives in /prompts/orchestrator.md.
Do not rewrite or inline it. Import and use it as a template string,
substituting {{variables}} at runtime before each API call.
Variables: userProfile, resistanceScore, placematElements, 
artieApproval, joeApproval, gerrieApproval, activeCharacters, turnCount,
conversationHistory.

## Conversation History Format
History is passed as a plain prose transcript string, not a JSON array.
Format: "Speaker (Name): message text" on each line.
User turns formatted as "User ({{name}}): message text"
Muted character turns prefixed with "(muted turn) Artie: message text"
Full history always passed — never truncate.
Same history string passed identically to orchestrator and all character calls.

## User Message Styling
- No character portrait
- No Sierra beveled chrome
- Clean inset box, white background
- User's name in neutral cream above message text
- Absence of portrait is intentional — distinguishes human from characters

## Placemat Trigger Logic
Trigger a placemat update when a specific decision has been positively 
referenced by at least one active character without contradiction 
in the last 3 exchanges. One update per turn maximum.
If zero or one characters are active (others muted), 
one endorsement is sufficient. Specificity required —
"maybe Paris" does not trigger, "4 nights in Lisbon, Alfama" does.

## Artie Cannot Be Permanently Muted
If all three characters are muted, jessIntervene triggers automatically.
Artie's approval is required for completion — 
his cup must be active when completion is evaluated.