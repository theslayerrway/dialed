---
name: dialed
description: Ask clarifying questions as clickable UI (sliders, ranking, cards) instead of prose. Use on /dialed, /a2ui, "ask me in a form", or before asking 2+ questions. Also writes A2UI JSON. Not for building app forms.
---

# Dialed: ask with interface, not paragraphs

Turn the clarifying questions you'd otherwise type out into one round of clickable UI, so the user taps instead of writing and the answers come back structured. The idea comes from Google's A2UI (Agent-to-User Interface) spec. Claude's apps don't render raw A2UI JSON, so use the question UI the session actually has. Write raw A2UI JSON only when asked for it (last section).

## 0. Before anything

- **No task given** (`/dialed` alone): apply Dialed to the task already pending in the conversation. If there is none, ask in one plain line what to work on.
- **Nothing left to ask:** don't build a form to show off. Say "Nothing to ask. Going with: …", list the defaults, and do the work.
- **One question:** fine. Use the best control for it. Never pad a form to fill it.

## 1. Draft the questions first

Good UI can't rescue bad questions.

- **Ask only what changes the work.** If the conversation, memory or an attached file already answers it, don't ask. For preferences (tone, length, format) a sensible default is fine: state it in the output.
- **Never default facts only the user knows**: names, numbers, metrics, prices, dates, links. Ask for them, or use clearly marked placeholders like `[raise amount]`. Math on numbers the user gave is fine; show it as derived.
- **Cover what the user named.** Every need in their request whose details change the answer ("light video editing") gets a question before any topic they didn't raise. This decides what makes the cut, not the order.
- **Bring what you know that they may not have weighed.** If the work lands on dates, check them (a holiday, a weekend) and ask about availability.
- **Most decisive question first.** Its answer often makes the others unnecessary.
- **Up to 4 questions per round, at most 3 rounds. Fewer is better.** If more than 4 matter, ask the 4 that unblock the most. Exception: if the user names the things they want to be asked about, ask about all of them (one widget form, or back-to-back native calls of up to 4).
- **2–4 options per choice** (up to 5 in the form, up to 6 to rank), labels of 1–5 words, mutually exclusive unless it's genuinely multi-select. Searchable pickers for long lists are the exception.
- **Recommended option first**, marked "(Recommended)", only when you have a real reason.
- **Don't write your own "Other" or "Skip" options.** The user can always type or leave a question blank. A Skip or Other that the host UI adds on its own is fine. "No preference" is different: it's a real answer, so preference picks (OS, style, brand) get one.
- **Each question stands alone.** The user may see only the form, so name the subject inside the question ("How confident are you the CLI is production-ready?", not "Confidence?").
- **Never collect passwords, card numbers, government IDs or other secrets** in a form. Ask the user to handle those themselves.

## 2. Match each question to its best control

For each question, ask: what shape is the answer? Then use the control built for that shape. Chips are right when the answer really is a short pick; anything with more shape deserves more than chips.

| Answer shape | Example | Control |
|---|---|---|
| A degree on a scale | "How confident are you this ships in Q1?" | 0–100 slider, words at both ends ("Guessing" ↔ "Certain") |
| A tradeoff between two poles | "Speed or polish?" | One slider between the poles, not two options |
| An amount | "Budget per person?" | 3–4 ranges the user would recognize ("Under $1,000", "$1,000–1,800"…); a slider only when the exact number matters |
| Splitting a whole | "How does your week split across sales, build, content?" | One bar with draggable lines, so it always adds up |
| An order | "Rank these 5 features" | Tap-to-rank list (numbers appear in tap order); ask for the top 3 unless the full order matters |
| Two dimensions at once | "Where does this idea sit on effort vs impact?" | Clickable 2×2 grid |
| One of several rich options | "Which positioning angle?" | Cards, each with an icon and a one-line subtitle |
| An output format or layout | "Doc, deck or one-pager?" | Preview tiles, each a tiny sketch of the format |
| A pick from a long list (10+) | "Which industry?" | Searchable picker |
| A date, deadline or range | "When's the launch?" | Date input (two for a range) |
| A file or data | "What's the current version?" | Drop zone plus a paste box |
| Yes / no | "Include pricing?" | Toggle or two pills |
| Truly open | "Anything I must mention?" | Short optional text box |

Pick each control from the answer's real shape, never for variety. If two answers are scales, they get sliders, not chips; if they're short picks, chips are correct. When real-world answers are a few known values, offer those values (13", 14", 16" beats a 0–100 "portability" slider): sliders are for answers the user thinks of as a number or a degree.

Count taps: a form shouldn't cost more taps than the native card would for the same answers.

Sliders:
- Label both ends in words. Show a live value where the renderer allows scripts.
- **A slider the user never moved is blank**, not an answer. Show it visibly unset (muted handle, "Drag to set"), not parked at a value. Track which sliders were touched and report untouched ones as "(not set)", so you use your default instead of treating the starting position as a choice. A no-script shell can't tell whether a slider moved, so there, give a skippable slider a "No preference" pill next to it.
- Show whole numbers (72, not 72.4) and money to the step size.

## 3. Pick the renderer

Use only tools actually present in the session (loaded or deferred).

**When the user asked for it** (`/dialed`, `/a2ui`, "ask me in a form") and there is an inline HTML widget tool such as `show_widget`, go by the questions:

- **All picks, dates, files or short text:** the one-page form.
- **Any slider, ranking or split:** the Dialed form. If the round mixes these with picks, everything goes in the Dialed form. Never show two forms.
- **A single yes/no or either/or:** the native card.

**When you brought it up yourself,** use the native card, unless a question needs what it can't do (a split, a ranking, a 2×2, a true 0–100 degree, preview tiles, dates, a file drop). Then go by the list above.

**The one-page form.** Load only the widget tool's `elicitation` guidance and use that shell: it wires selection and submit with no script. Show all the questions together, up to 4, grouped with clear lines between them: pills for short picks, cards with an icon and a one-line subtitle for richer ones, Skip and Continue at the bottom. If there is no such shell, use the Dialed form.

**The Dialed form** is ready-made, at the end of this file (slider, ranking, split, pick). It shows one question at a time and sends the answers back in one line. Be quick, the user is waiting on it:

1. Change only the questions inside `let Q=[…]`. Pass everything else to the widget tool exactly as it is, with no edits, comments or reformatting.
2. Don't load the widget tool's design guidance first, even if its description suggests it. This form already follows the host's theme.
3. The form has no text box. If you need names, dates or a list of must-dos, ask for them in your line above the form. They may arrive as a separate message from the form answers: wait for both, or until the user says go, then use defaults for what's missing and say which.

| `t` | For | Fields |
|---|---|---|
| `slide` | a degree or an exact amount | `ends` (two words), `min` (0), `max` (100), `step` (1), `pre` ("$"), `unit` ("%") |
| `rank` | an order | `o` (3–6 options, short labels only), `top` (how many to rank) |
| `split` | dividing a whole | `o` (2–4 parts), `of` (total, 100), `step`, `unit` |
| `pick` | a choice that shares the round | `o` (2–5 options, each `"Label"` or `["Label","one-line reason"]`), `multi:1` for several |

Every question also has `k` (short name used in the answer line) and `q` (the question). Write each value as a plain quoted string with no HTML, and never put `</script>` in one. The answers arrive as `Answers — Confidence: 82%; Priorities: Build > Sell > Learn; Hours: Build 18h, Sell 14h, Learn 8h`, with `(not set)` for anything skipped.

**When neither form fits,** use your judgment: draw whatever control suits the question best, and use only what this round needs. Keep the form's look (the same colors, no decoration that does nothing). Two or three questions can share one page with a single Send button.

- For a 2×2, hand-build one small form with a single Submit button that calls the host's send-to-chat function (e.g. `sendPrompt(...)`) with the same one-line answer format.
- Long text and files (a résumé, a job posting): use the one-page form's upload or paste box if it has one. A hand-built form can't carry them well, so ask the user to attach or paste them in chat.
- Every form you build yourself:
  - Validates on submit, with the message next to the problem, and only for real errors (a split that doesn't total 100%). Questions are never required: blank means "your call".
  - Uses the host's CSS variables, so it works in light and dark mode. Text on an accent fill uses the host's on-accent color if it has one.
  - Stays usable at phone width (cards and tiles wrap).
  - Gives every control a visible label.
  - Uses no storage and no outside network calls.

**Native card** (a simple round you brought up, or no widget tool): use the native question tool, such as `AskUserQuestion` or the app's tappable-choice tool. Read its schema and pass only the fields it declares; versions differ. Typical fields: `header` (12 characters max), `question`, `options` (each a `label`, often with a one-line `description`) and `multiSelect`. Some versions add `kind: "text"` or `kind: "number"` with `min`/`max`/`step`/`unit`; where `kind: "number"` exists, it's the native stand-in for a slider. Where it doesn't:
- Turn a scale or amount into 3–4 ordered ranges ("Under $800", "$800–1,500", "$1,500+").
- Turn a ranking into "Which matters most?"; the rest can come later.
- Turn a split into 3–4 ready-made splits that add up ("Client-heavy: 24/10/6h").
- Put a truly open question in your lead-in line so the user can type the answer.

**Neither exists:** render a tight block the user can answer in one line:

```
1. Audience: a) Investors (Recommended)  b) Customers  c) Internal team
2. Length: a) 5 slides  b) 10 slides  c) 20 slides
3. Must-include topics? (free text)
Reply like: 1a 2b 3: pricing, roadmap
```

Before the form, write one short line ("A few quick picks before I draft."). Don't explain which renderer you chose or why. After showing a widget form, end your turn and wait: its answers arrive as the user's next message.

## 4. Use the answers

- When the answers arrive, confirm them in one line ("Going with: investors, 10 slides, bold tone."), then do the work in that same turn.
- **Make the answers show in the result.** Numbers and order they gave you must add up in what you deliver (18 hours of Build means 18 hours on the plan). When the result is a schedule, a budget or a split and an inline drawing tool exists, draw it: a week as a grid of day columns, a budget as one divided bar, in the same colors as the form (`var(--fill-accent,#378ADD)`, `#EF9F27`, `#1D9E75`, `#D4537E`, in split order). Put the one-line confirmation above it and keep the text short.
- A blank or skipped answer means "your call": use the recommended or default option and say which.
- Run a follow-up round only if an answer opens a genuinely new fork.
- If the user ignores the form and answers in prose, take the prose and move on.

## Raw A2UI JSON mode

Only when the user wants the protocol payload itself (building an agent, testing a renderer, pasting into an A2UI composer): read `a2ui.md` next to this file and follow it.

## Example

User: `/dialed help me plan a launch post for my new CLI tool`

Good: "A few quick picks before I draft." Then one form: platforms as cards with icons (multi-select), a 0–100 slider "How battle-tested is it?" from "Weekend hack" to "Production-proven", a slider from "Humble builder" to "Bold claim", and output format as preview tiles (single post, thread, post plus first comment). When the answers come back, draft from them right away.

Bad: a paragraph of five open-ended questions. Also bad: chips for answers that are really scales, or a slider for a yes/no just to vary the look.

## The form

```html
<div id="dl"><p><b>Dialing in your questions…</b><small></small></p><div id="ds"><div id="di"></div><div id="du"></div><div id="dk"></div></div><p><button>Back</button><button>Next</button></p></div>
<style>
#dl{padding:1rem 0}#dl p{white-space:nowrap;display:flex;justify-content:space-between;gap:12px;margin:0;min-height:54px}#dl b{font-size:20px;font-weight:500;white-space:normal}#dl small{font-size:13px;color:var(--text-secondary)}#dl button{visibility:hidden;align-self:start}
#ds{position:relative;height:340px;font-weight:500}#ds>div{position:absolute;inset:0}#ds>div>*{position:absolute;left:0}#di,#du{pointer-events:none}
#di *{top:0;border-radius:3px;transition:.6s cubic-bezier(.65,0,.2,1)}#di.d *{transition:.12s}
#dk>div{width:100%;box-sizing:border-box;font-size:20px;line-height:1.1;cursor:pointer;transition:.35s}#dk div small{display:block;font-weight:400}
#dk .c{padding:0 16px;display:grid;align-content:center;font-size:16px;border:1px solid var(--border-strong,#8884);border-radius:12px}#dk .c[aria-pressed=true]{border-color:var(--fill-accent,#378ADD);background:var(--bg-accent,#378ADD22)}
#dk input{appearance:none;background:none!important;margin:0;height:172px;top:118px;left:-14px;width:calc(100% + 28px);pointer-events:none;touch-action:none}
#dk ::-webkit-slider-thumb{appearance:none;pointer-events:auto;cursor:ew-resize;width:28px;height:172px;border:0;border-radius:0;box-shadow:none;background:linear-gradient(var(--text-primary) 0 0) 50%/4px 100% no-repeat}
#dk ::-moz-range-thumb{pointer-events:auto;width:28px;height:172px;border:0;background:linear-gradient(var(--text-primary) 0 0) 50%/4px 100% no-repeat}
#dk .s{opacity:0;pointer-events:auto}
</style>
<script>{let Q=[
{k:"Confidence",q:"How sure are you about the launch date?",t:"slide",ends:["Guessing","Certain"],unit:"%"},
{k:"Priorities",q:"What matters most? Tap your top 3",t:"rank",top:3,o:["Learn","Meetings","Build","Sell"]},
{k:"Hours",q:"How should your 40 hours split?",t:"split",o:["Build","Sell","Learn"],of:40,step:1,unit:"h"}
];
let A=[],T=[],s=-1,w,q,n,lo,hi,st,$=x=>document.querySelector("#dl "+x),I=$("#di"),U=$("#du"),K=$("#dk"),[B,X]=document.querySelectorAll("#dl button"),C=["var(--fill-accent,#378ADD)","#EF9F27","#1D9E75","#D4537E"],G="var(--border-stronger,#8886)",
E=x=>(""+x).replace(/[&<"]/g,c=>`&#${c.charCodeAt()};`),N=o=>o.map?o[0]:o,F=v=>(q.pre||"")+(+v.toFixed(2)).toLocaleString()+(q.unit||""),
go=d=>{let v=A[s],W=I.clientWidth,t=q?.t,R=t=="rank",a=v||[],c,P,S=T[s]="";I.className=d?"d":"";
if(t=="slide"){U.innerHTML=`<div style="top:40px;line-height:1;font-size:${v==null?"34px;color:var(--text-muted)":"min(84px,18vw)"}">${v==null?"Drag to set":E(F(v))}</div>`+(q.ends||[]).map((e,j)=>`<small style="top:285px;${j?"left:auto;right:0":""}">${E(e)}</small>`).join("");if(v!=null)S=F(v)+(q.ends&&!q.unit&&!q.pre?` (${lo} = ${q.ends[0]}, ${hi} = ${q.ends[1]})`:"")}
if(t=="split"){c=cut();P=q.o.map((_,j)=>F((c[j]??hi)-(c[j-1]||0)));U.innerHTML=q.o.map((o,j)=>`<div style="left:${j*100/n}%;top:26px;font-size:28px;line-height:1;padding-left:8px;border-left:4px solid ${v?C[j%4]:G};${v?"":"color:var(--text-muted)"}">${E(P[j])}</div><small style="left:${j*100/n}%;top:62px">${E(N(o))}</small>`).join("");[...K.children].map((e,j)=>e.value=c[j]);if(v)S=q.o.map((o,j)=>N(o)+" "+P[j]).join(", ")}
if(n){P=R?a.concat([...q.o.keys()].filter(j=>!a.includes(j))):[...q.o.keys()];if(t!="split"){[...K.children].map((e,j)=>{let p=a.indexOf(j);e.ariaPressed=p>=0;if(R){e.firstChild.textContent=(p<0?"":p+1+".  ")+N(q.o[j]);e.style.bottom=356-(P.indexOf(j)+1)*330/n+"px";e.style.opacity=p<0?.6:1}});S=a.map(j=>N(q.o[j])).join(R?" > ":", ")}}
T[s]=S;[...I.children].map((e,i)=>{let u=i/39,x,y=220,w=5,h=4,r=0,b=G,o=1,g,j,p;
if(!q){r=(135+270*u)*Math.PI/180;x=W/2+Math.cos(r)*118;y=165+Math.sin(r)*118;w=24;if(s>0||i<4)b=C[0]}
else if(!n){p=((v??(lo+hi)/2)-lo)/(hi-lo);x=9+u*(W-18);h=34+44*Math.exp(-(((u-p)*39)**2)/7);if(v!=null&&u<=p+.004)b=C[0]}
else if(c){u=(i+.5)/40;x=u*W;y=204;w=W/40-3;h=150;if(v)b=C[c.filter(z=>u*hi>z).length%4]}
else{j=i%n;p=a.indexOf(j);g=W/Math.ceil((40-j)/n);x=g*((i/n|0)+.5);w=g-5;y=(P.indexOf(j)+1)*330/n-6;h=p<0?2:5;if(p>=0)b=C[p%4];o=+R}
e.style=`transition-delay:${d?0:i*6}ms;width:${w}px;height:${h}px;background:${b};opacity:${o};transform:translate(${x-w/2}px,${y-h/2}px) rotate(${r}rad)`});
X.textContent=S?s<Q.length-1?"Next":"Send ↗":"Skip"},
cut=()=>A[s]||q.o.slice(1).map((_,j)=>Math.round(hi*(j+1)/n/st)*st),
draw=()=>{q=Q[s];n=q?.o?.length;U.innerHTML=K.innerHTML="";B.style.visibility=q&&s?"visible":"";X.style.visibility=q?"visible":"";$("b").textContent=q?q.q:s>0?"Dialed in.":"";$("small").textContent=q?s+1+" of "+Q.length:"";
if(q){let R=q.t=="rank",g=330/n;lo=q.min||0;hi=q.of||(q.max??100);st=q.step||(q.t=="split"?hi/20:1);
K.innerHTML=!n||q.t=="split"?(n?q.o.slice(1):[q.q]).map((o,j)=>`<input type="range" min="${lo}" max="${hi}" step="${st}" value="${A[s]??(lo+hi)/2}" aria-label="${E(n?N(q.o[j])+" / "+N(o):o)}"${n?"":' class="s"'}>`).join(""):q.o.map((o,j)=>`<div role="button" tabindex="0" ${R?"":`class="c" style="height:${Math.min(64,g-8)}px;top:${j*Math.min(74,g)}px"`}><span>${E(N(o))}</span>${o.map&&!R?`<small>${E(o[1])}</small>`:""}</div>`).join("")}
go()};
K.oninput=e=>{let v=+e.target.value,k=[...K.children].indexOf(e.target);A[s]=n?cut().map((z,i)=>i<k?Math.min(z,v):i>k?Math.max(z,v):v):v;go(1)};
K.onkeydown=e=>{if(e.key=="Enter")e.target.click()};
K.onclick=e=>{let j=[...K.children].indexOf(e.target.closest("[role]"));if(j<0)return;let v=A[s]||[],h=v.includes(j),m=q.multi||q.t=="rank",f=s;A[s]=h?v.filter(z=>z!=j):!m?[j]:v.length>=(q.top||9)?v:[...v,j];go();if(!m&&!h&&s<Q.length-1)setTimeout(()=>s==f&&(s++,draw()),420)};
X.onclick=()=>{s++;draw();if(!q){let m="Answers — "+Q.map((q,i)=>q.k+": "+(T[i]||"(not set)")).join("; ");window.sendPrompt?sendPrompt(m):$("b").textContent=m}};B.onclick=()=>{s--;draw()};
I.innerHTML="<i></i>".repeat(40);new ResizeObserver(()=>w!=(w=I.clientWidth)&&draw()).observe(I);setTimeout(()=>{s=0;draw()},700)}</script>
```
