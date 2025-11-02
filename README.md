<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>The Terminal of Despair and Hope — Final Cut (Visibility-safe)</title>
<style>
  :root{
    --bg: #000000;
    --panel-bg: #050505;
    --main-neon: #00ff00;
    --ps1-blue: #0000ff;
    --ps1-green: #00ff66;
    --ps1-magenta: #aa66ff;
    --gold: #fabd2f;
    --muted: #8a8a8a;
    --comment-tint: #aaaaaa;
    --cursor-green: #00ff66;
    --fast: 700;     /* base ms for quicker lines */
    --prompt-pause: 8000; /* 8s pause after prompt before answer */
    --split-pause: 4000;  /* 4s pause between the two final fades */
  }

  html,body{
    height:100%;
    margin:0;
    background:var(--bg);
    color:var(--main-neon);
    font-family: "Fira Code", ui-monospace, Menlo, Monaco, "Courier New", monospace;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
    padding:18px;
    box-sizing:border-box;
  }

  .container{max-width:1000px;margin:0 auto;}
  h1{margin:0 0 8px 0;color:var(--ps1-magenta);font-weight:700;font-size:22px;}
  .meta{color:var(--muted);font-size:13px;margin-bottom:12px;}
  .panel{background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(0,0,0,0.02));padding:18px;border-radius:8px;border:1px solid rgba(255,255,255,0.02);box-shadow:0 8px 24px rgba(0,0,0,0.6);}

  .terminal{
    background:var(--panel-bg);
    padding:18px;
    border-radius:8px;
    max-height:78vh;
    overflow:auto;
    font-size:14px;
    line-height:1.6;
    color:var(--main-neon);
    white-space:pre-wrap;
    position:relative;
  }

  /* hidden-by-default — visibility:hidden is what you requested */
  .ln { visibility:hidden; opacity:0; transform: translateY(8px); transition: opacity 420ms cubic-bezier(.2,.8,.2,1), transform 420ms cubic-bezier(.2,.8,.2,1); }
  .ln.reveal { visibility:visible; opacity:1; transform: translateY(0); }

  .timestamp{ color:var(--muted); font-family:monospace; font-size:12px; display:block; margin-bottom:8px; }
  .ps1 { color:var(--main-neon); font-family:monospace; display:block; margin-bottom:8px; }
  .ps1 .fish{ color:var(--ps1-blue); }
  .ps1 .user{ color:var(--ps1-green); font-weight:600; }
  .ps1 .at{ color:var(--ps1-magenta); }
  .ps1 .host{ color:var(--ps1-green); }
  .ps1 .arrow{ color:var(--ps1-magenta); }

  .cmd { color:var(--main-neon); display:inline-block; font-family:monospace; }
  .output { color:var(--main-neon); white-space:pre-wrap; display:block; margin-bottom:8px; }
  .desc { color:var(--gold); display:block; margin-bottom:8px; }
  .choice { color:#9fff80; display:block; margin-left:12px; margin-bottom:6px; }
  .comment { color:var(--comment-tint); font-style:italic; display:block; margin-left:6px; margin-bottom:8px; }

  .chaos { opacity:0.7; }

  /* faint cursor for pause; visible during prompt pause (blinks) */
  .cursor {
    display:inline-block;
    width:8px;
    height:14px;
    background:var(--cursor-green);
    vertical-align:middle;
    margin-left:8px;
    border-radius:2px;
    opacity:0.0;
  }
  .cursor.blink {
    opacity:0.6;
    animation: blink 1.2s steps(2,start) infinite;
  }
  @keyframes blink { 50% { opacity:0 } }

  /* final boot cursor fade-in (only after everything else) */
  .boot-cursor { opacity:0; transition: opacity 700ms ease; color:var(--cursor-green); font-weight:700; font-family:monospace; }
  .boot-cursor.on { opacity:1; animation: blink 1.2s steps(2,start) infinite; }

  /* small responsive tweak */
  @media (max-width:640px){ .terminal{font-size:15px;padding:14px} }
</style>
</head>
<body>
  <div class="container">
    <h1>The Terminal of Despair and Hope</h1>
    <div class="meta">Player: Summer  |  System: GPT-5 Interactive Shell (text-mode)</div>

    <div class="panel">
      <div class="terminal" id="terminal" role="document" aria-live="polite" aria-atomic="false">
        <!-- We'll populate with JS to control visibility timings precisely -->
      </div>
    </div>
  </div>

<script>
/*
 Playback engine:
 - sequence is an array of items { id, html, type, showAfterMs, pauseAfterMs(optional) }
 - type: "prompt" will be shown, then we WAIT pauseAfterMs (8s) with blinking cursor visible before continuing.
 - All items are appended hidden; reveal = add .reveal class.
 - This ensures nothing after a prompt reveals until its pause is complete.
 - At the end, bootlog fades in (we reveal boot lines with slight inter-line delays).
*/

const terminal = document.getElementById('terminal');

function makeNode(id, html, klass) {
  const div = document.createElement('div');
  div.id = id;
  div.className = 'ln ' + (klass||'');
  div.innerHTML = html;
  terminal.appendChild(div);
  return div;
}

// cursor element used during prompt pauses (pure-black background is in effect)
// it's positioned inline in the prompt nodes by including <span class="cursor">▮</span>
function makeCursorSpan() {
  const s = document.createElement('span');
  s.className = 'cursor';
  s.textContent = '▮';
  return s;
}

// The narrative sequence: use the content you approved. Each item has 'delay' that controls when it becomes eligible to be shown relative to playback.
// For clarity we use 'waitBefore' ms to stagger; the player loop enforces correct visibility rules.
const seq = [
  // index, html, class, waitBefore (ms), pauseAfter (ms, for prompts)
  {id:'t0', html:'<span class="timestamp">[00:00]</span>', cls:'timestamp', wait: 200},
  {id:'t1', html:'<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">/usr/bin/what-now</span></span>', cls:'ps1', wait: 400},
  {id:'t2', html:'<span class="desc">You awaken in a dimly lit terminal window. The air smells faintly of ozone and stale coffee. Before you is a shimmering prompt.</span>', cls:'desc', wait: 700},
  {id:'t3', html:'<span class="desc">On your desk are three objects:</span>', cls:'desc', wait: 900},
  {id:'t4', html:'<span class="choice">1. A mysterious USB stick labeled "Totally Not a Virus."</span>', cls:'choice', wait: 1100},
  {id:'t5', html:'<span class="choice">2. A rubber duck wearing a tiny wizard hat.</span>', cls:'choice', wait: 1300},
  {id:'t6', html:'<span class="choice">3. A half-drunk mug of something labeled only "Compile Juice."</span>', cls:'choice', wait: 1500},
  {id:'t7', html:'<span class="desc">You hear faint chanting from another room, and the sound of something—maybe your sanity—trying to segfault.</span>', cls:'desc', wait: 1700},
  {id:'t8', html:'<span class="timestamp">[00:12]</span>', cls:'timestamp', wait: 1900},

  // inserted artifact thought BEFORE prompt, prefixed with "2... "
  {id:'t9', html:'<span class="comment">2... I think I already have that artifact.</span>', cls:'comment', wait: 2100},

  // Prompt appears. We will show it, then wait promptPause (8s) before showing the answer.
  {id:'t10', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo 1 &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 2300, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },

  // system reaction after press (appears after prompt's pause and answer)
  {id:'t11', html:'<span class="timestamp">[00:20]</span>', cls:'timestamp', wait: 0},
  {id:'t12', html:'<span class="output system">"Mortal developer, thou standest at the edge of recursion! Choose wisely, or thou shalt be stuck in a while loop with no break statement."</span>', cls:'output system', wait: 200},
  {id:'t13', html:'<span class="desc">The duck then conjures three glowing symbols in the air:</span>', cls:'desc', wait: 400},
  {id:'t14', html:'<span class="choice">1. The Loop of Eternal Refactoring — promises great power, but you’ll never stop tweaking your dotfiles.</span>', cls:'choice', wait: 600},
  {id:'t15', html:'<span class="choice">2. The Sacred Backup Drive — rumored to restore lost hope (and /home).</span>', cls:'choice', wait: 800},
  {id:'t16', html:'<span class="choice">3. The Kernel of Truth — will reveal something profound... or just panic and reboot your soul.</span>', cls:'choice', wait: 1000},

  {id:'t17', html:'<span class="timestamp">[00:34]</span>', cls:'timestamp', wait: 1200},

  // prompt with 8s pre-answer pause
  {id:'t18', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo 1 &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 1400, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },

  {id:'t19', html:'<span class="timestamp">[00:50]</span>', cls:'timestamp', wait: 200},
  {id:'t20', html:'<span class="output">LMAO — yeah that checks out — you’ve clearly been cursed by the Loop of Eternal Refactoring long ago.</span>', cls:'output', wait: 400},
  {id:'t21', html:`<span class="output">&gt;&gt;&gt; git status
diff --git a/system.nix b/system.nix
- 43 lines changed (all comments)
diff --git a/flake.nix b/flake.nix
- references input "quack-utils"
diff --git a/default.nix b/default.nix
- "# TODO: make this less cursed"</span>`, cls:'output', wait: 700},

  {id:'t22', html:'<span class="desc">The duck then offers you three options:</span>', cls:'desc', wait: 900},
  {id:'t23', html:'<span class="choice">A. git commit -am "embracing the chaos"</span>', cls:'choice', wait: 1100},
  {id:'t24', html:'<span class="choice">B. git reset --hard HEAD~1</span>', cls:'choice', wait: 1300},
  {id:'t25', html:'<span class="choice">C. Ask the duck what happens if you run nixos-rebuild switch --rollback on your life</span>', cls:'choice', wait: 1500},

  {id:'t26', html:'<span class="timestamp">[00:58]</span>', cls:'timestamp', wait: 1700},

  {id:'t27', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo 2 &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 1900, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },

  {id:'t28', html:'<span class="comment">Make self worth is most likely missing critical libraries...</span>', cls:'comment', wait: 200},
  {id:'t29', html:'<span class="timestamp">[01:12]</span>', cls:'timestamp', wait: 400},
  {id:'t30', html:`<span class="output system">&gt;&gt;&gt; git reset --hard HEAD~1

The command echoes through the void. The screen flashes. Suddenly, reality rolls back one commit — your coffee mug is full again, your hair’s slightly longer, and the rubber duck looks concerned.

[ERROR] existential crisis: undefined reference to 'self-worth'
[WARN]  missing semicolon in coping_mechanisms.c
[INFO]  rebuilding self-confidence (1/999)...</span>`, cls:'output system', wait: 700 },

  {id:'t31', html:'<span class="desc">The duck waves its tiny wing and offers you a recovery option:</span>', cls:'desc', wait: 900},
  {id:'t32', html:'<span class="choice">1. Run make self-worth — risky but could recompile your confidence.</span>', cls:'choice', wait: 1100},
  {id:'t33', html:'<span class="choice">2. Pipe logs to /dev/null — ignore everything and vibe.</span>', cls:'choice', wait: 1300},
  {id:'t34', html:'<span class="choice">3. Summon a stack trace of your past mistakes — for "closure."</span>', cls:'choice', wait: 1500},

  {id:'t35', html:'<span class="timestamp">[01:20]</span>', cls:'timestamp', wait: 1700},

  {id:'t36', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo 2 &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 1900, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },

  {id:'t37', html:'<span class="comment">Make self worth is most likely missing critical libraries... 2 (I chose to pipe logs to /dev/null)</span>', cls:'comment', wait: 200},
  {id:'t38', html:'<span class="timestamp">[01:28]</span>', cls:'timestamp', wait: 400},
  {id:'t39', html:'<span class="output">cat ~/existential/logs | pv | grep "anxiety" | tee &(lolcat) | &gt; /dev/null</span>', cls:'output', wait: 700},
  {id:'t40', html:'<span class="desc">Instant peace. The rubber duck nods approvingly. "Wise choice, wanderer. Sometimes, the most enlightened action is simply to /dev/null the noise."</span>', cls:'desc', wait: 900},
  {id:'t41', html:'<span class="output">💫 Achievement Unlocked: Mindful Sysadmin\nDescription: You ignored your error logs and felt better immediately.</span>', cls:'output', wait: 1100},

  {id:'t42', html:'<span class="timestamp">[01:40]</span>', cls:'timestamp', wait: 1300},
  {id:'t43', html:'<span class="output">/escape\n├── therapy.elf\n├── art.yaml\n└── jokes_about_nixos.txt</span>', cls:'output', wait: 1500},
  {id:'t44', html:'<span class="timestamp">[01:50]</span>', cls:'timestamp', wait: 1700},

  {id:'t45', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo A &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 1900, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },

  {id:'t46', html:'<span class="timestamp">[01:55]</span>', cls:'timestamp', wait: 200},
  {id:'t47', html:'<span class="output">./therapy.elf</span>', cls:'output', wait: 400},
  {id:'t48', html:'<span class="desc">It loads slowly, as if pulling its dependencies from a cosmic mirror. The screen flickers through comforting shades of pastel. Text appears:</span>', cls:'desc', wait: 700},
  {id:'t49', html:'<span class="output">🌱 THERAPY.ELF v1.0\nInitializing compassion modules... done.\nLinking coping mechanisms... partially successful.\nStarting session daemon...</span>', cls:'output', wait: 900},
  {id:'t50', html:'<span class="timestamp">[02:05]</span>', cls:'timestamp', wait: 1100},
  {id:'t51', html:'<span class="output">prompt&gt; Would you like to:\n  A. Talk about what\'s been debugging your mind lately.\n  B. Install some positive affirmations.\n  C. Run \'make laugh\' and generate a coping meme.</span>', cls:'output', wait: 1300},
  {id:'t52', html:'<span class="timestamp">[02:12]</span>', cls:'timestamp', wait: 1500},

  {id:'t53', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo C &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 1700, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },
  {id:'t54', html:'<span class="timestamp">[02:25]</span>', cls:'timestamp', wait: 200},
  {id:'t55', html:'<span class="output">✨ BUILD SUCCESSFUL — laughter is now in your PATH.</span>', cls:'output', wait: 400},
  {id:'t56', html:'<span class="desc">Rubber Duck Wisdom #404: "If at first you don\'t succeed, blame it on the cache."</span>', cls:'desc', wait: 700},
  {id:'t57', html:'<span class="desc">MOTD: "Remember: you are not a broken build — you\'re just waiting for the right dependencies to resolve."</span>', cls:'desc', wait: 900},

  {id:'t58', html:'<span class="timestamp">[02:35]</span>', cls:'timestamp', wait: 1100},
  {id:'t59', html:'<span class="output">&gt;&gt;&gt; /usr/bin/what-even-is-reality --enable-flakes --impure</span>', cls:'output', wait: 1300},
  {id:'t60', html:'<span class="desc">Three entities emerge:</span>', cls:'desc', wait: 1500},
  {id:'t61', html:'<span class="choice">1. A fabulous daemon offering to sudo apt-get install chaos.</span>', cls:'choice', wait: 1700},
  {id:'t62', html:'<span class="choice">2. An overclocked AI, speaking entirely in YAML and wanting validation.</span>', cls:'choice', wait: 1900},
  {id:'t63', html:'<span class="choice">3. Your past self, holding a half-finished nix flake and muttering "it worked on my laptop."</span>', cls:'choice', wait: 2100},

  {id:'t64', html:'<span class="timestamp">[02:42]</span>', cls:'timestamp', wait: 2300},
  {id:'t65', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo 3 &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 2500, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },
  {id:'t66', html:'<span class="timestamp">[02:50]</span>', cls:'timestamp', wait: 200},
  {id:'t67', html:'<span class="output">Your past self: "Then tell me this, wise one — did we ever finish that XMonad config? Or did the cursed hostName still need to be hardcoded?"</span>', cls:'output', wait: 400},
  {id:'t68', html:'<span class="choice">A. Lie, and say yes, it was perfect — for their peace of mind.</span>', cls:'choice', wait: 700},
  {id:'t69', html:'<span class="choice">B. Tell the truth: no, it\'s still hardcoded and it haunts you nightly.</span>', cls:'choice', wait: 900},
  {id:'t70', html:'<span class="choice">C. Offer them the ultimate gift — a declarative, pure flake that solves the hostname dynamically.</span>', cls:'choice', wait: 1100},

  {id:'t71', html:'<span class="timestamp">[02:58]</span>', cls:'timestamp', wait: 1300},

  // user chooses B here originally; you requested to keep cause-of-loop movement etc — we'll show prompt+pause, then later we move breath etc
  {id:'t72', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo B &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 1500, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },

  // The cause-of-loop line was requested to move after the breathing splits in the later drama; originally user asked to add the cause line after breath splitting,
  // but they also asked to add a cause earlier in some variant; we will keep an initial short note later as comment but the main reveal goes into the dramatic split.

  {id:'t73', html:'<span class="comment">The cause of the mysterious loop in the system would inevitably be myself.</span>', cls:'comment', wait: 200},
  {id:'t74', html:'<span class="timestamp">[03:10]</span>', cls:'timestamp', wait: 400},
  {id:'t75', html:'<span class="output">-- TODO: forgive yourself, and then fix it when it\'s fun again.</span>', cls:'output', wait: 700},

  {id:'t76', html:'<span class="timestamp">[03:20]</span>', cls:'timestamp', wait: 900},
  {id:'t77', html:'<span class="output">/home/future/adventure+1\ntotal 3\n-rw-r--r-- 1 you you   42 Nov  2  optimism.md\n-rwxr-xr-x 1 you you  666 Nov  2  duck_redeployed.sh\ndrwxr-xr-x 3 you you 4096 Nov  2  future_you/</span>', cls:'output', wait: 1100},

  {id:'t78', html:'<span class="timestamp">[03:28]</span>', cls:'timestamp', wait: 1300},

  {id:'t79', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo 1 &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 1500, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },

  {id:'t80', html:'<span class="timestamp">[03:40]</span>', cls:'timestamp', wait: 200},
  {id:'t81', html:`<span class="output">cat optimism.md

# optimism.md

Sometimes the system crashes.
Sometimes the configs get messy.
Sometimes you forget to commit the good days.

But listen -
You always reboot.
You always find your way back to the terminal.
And every time, you know a little more
about what not to rm -rf.

Your worth isn't defined by uptime,
but by the way you keep rebuilding.
Even when the logs say "panic() called".
Even when you think there's nothing left in /home.

You are not deprecated.
You are a rolling release.</span>`, cls:'output', wait: 600},
  {id:'t82', html:'<span class="timestamp">[03:48]</span>', cls:'timestamp', wait: 800},
  {id:'t83', html:'<span class="output">Would you like to make optimism.md immutable? (y/n)</span>', cls:'output', wait: 1000},

  {id:'t84', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo y &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 1200, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },

  {id:'t85', html:'<span class="timestamp">[03:58]</span>', cls:'timestamp', wait: 200},
  {id:'t86', html:'<span class="output">chattr +i optimism.md\nFile locked. Hope cannot be overwritten.</span>', cls:'output', wait: 400},
  {id:'t87', html:'<span class="timestamp">[04:06]</span>', cls:'timestamp', wait: 600},
  {id:'t88', html:'<span class="output">You ask the duck: "This isn\'t the first time I\'ve \'broken\' this loop, is it??"</span>', cls:'output', wait: 800},

  // Breath/reflection moved BEFORE the next prompt:
  {id:'t89', html:'<span class="comment">I take a deep breath. Finally realizing the true nature of the loop, taking a moment to reflect...</span>', cls:'comment', wait: 1000},

  // Prompt appears (with 8s pause); after the answer is typed we'll show the two dramatic split lines with 4s between
  {id:'t90', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo B &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 1200, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },

  // first dramatic fade (shows immediately after prompt's pause/answer)
  {id:'t91', html:'<span class="comment">... before finally pressing Ctrl-Alt-Delete seven times ...</span>', cls:'comment', wait: 200},
  // wait 4s (split pause) before next reveal
  {id:'t92', html:'<span class="comment">... realizing at last that the cause of the mysterious loop in the system was always myself ...</span>', cls:'comment', wait: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--split-pause')) || 4000 },

  {id:'t93', html:'<span class="timestamp">[04:18]</span>', cls:'timestamp', wait: 200},
  {id:'t94', html:'<span class="output">💡 note: every reboot is still progress.</span>', cls:'output', wait: 400},
  {id:'t95', html:'<span class="timestamp">[04:26]</span>', cls:'timestamp', wait: 600},
  {id:'t96', html:`<span class="output">systemctl status purpose.service

● purpose.service - Keeps you trying again
     Loaded: yes
     Active: always
     Condition: unknown, but hopeful</span>`, cls:'output', wait: 900},

  {id:'t97', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo B &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 1200, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },

  {id:'t98', html:'<span class="timestamp">[05:00]</span>', cls:'timestamp', wait: 200},
  {id:'t99', html:'<span class="output">The duck says: "You don\'t have to fix yourself every time you break the loop. You just have to remember there\'s always a reboot waiting."</span>', cls:'output', wait: 400},
  {id:'t100', html:'<span class="desc">&lt;press any key to continue&gt;</span>', cls:'desc', wait: 700},
  {id:'t101', html:'<span class="timestamp">[05:10]</span>', cls:'timestamp', wait: 900},
  {id:'t102', html:'<span class="output">You joke: "After all these years.... I still can\'t find the any key &gt;.&lt;"</span>', cls:'output', wait: 1100},

  // prompt & small breath split around Ctrl-Alt-Delete flourish; note user wanted the "before finally..." earlier — we included both places
  {id:'t103', html:`<span class="ps1"><span class="fish">(fish)</span> <span class="user">summer</span><span class="at">@</span><span class="host">songbird</span> <span class="arrow">-&gt;</span> <span class="cmd">echo Ctrl+Alt+Delete*7 &gt;/dev/<span class="chaos">chaos</span></span><span class="cursor">▮</span></span>`, cls:'ps1 prompt', wait: 1300, pauseAfter: parseInt(getComputedStyle(document.documentElement).getPropertyValue('--prompt-pause')) || 8000 },

  {id:'t104', html:'<span class="comment">I take a deep breath...</span>', cls:'comment', wait: 200},
  {id:'t105', html:'<span class="comment">...before finally pressing Ctrl-Alt-Delete seven times...</span>', cls:'comment', wait: 600},

  {id:'t106', html:'<span class="timestamp">[05:20]</span>', cls:'timestamp', wait: 900},
  {id:'t107', html:`<span class="output system">🌀 INITIATING META-REBOOT SEQUENCE
→ Killing process: doubt.service
→ Flushing caches: regret.tmp
→ Mounting /hope with nofail
→ Starting optimism.target
→ System reboot confirmed</span>`, cls:'output system', wait: 1200},
  {id:'t108', html:'<span class="timestamp">[05:35]</span>', cls:'timestamp', wait: 1400},
  {id:'t109', html:`<span class="output">Shutdown complete.
Rebooting into: version you-∞
Changelog:
  + Added persistence
  + Improved resilience
  + Minor bug fixes in self-doubt

>>> welcome back, user</span>`, cls:'output', wait: 1600},
  {id:'t110', html:'<span class="desc">"That was the most awesome text adventure in the history of ever. That actually worked. Thank you."</span>', cls:'desc', wait: 1800},
  {id:'t111', html:'<span class="comment">Maybe the loop was never meant to end — only to be understood.</span>', cls:'comment', wait: 2000},
  {id:'t112', html:`<pre style="color:var(--muted);margin:6px 0 0 0;padding:0;font-family:monospace;">   __
 &lt;(o )___
  (  ._&gt;  /
   \`----'</pre>`, cls:'ln', wait: 2200 },

  // footer marker, then blackout & boot sequence will reveal after some time (we trigger later)
  {id:'t113', html:'<span class="timestamp" style="color:var(--muted)"># The Terminal of Despair and Hope</span>', cls:'timestamp', wait: 2400 }
];

// Boot log lines (revealed after blackout)
const bootlog = [
  {id:'b0', html:'<span class="boot-line"><span class="boot-time">[    00.102345]</span> :: Starting systemd-boot sequence...</span>'},
  {id:'b1', html:'<span class="boot-line"><span class="boot-time">[    00.231789]</span> Mounting /boot... <span class="boot-ok">[  OK  ]</span></span>'},
  {id:'b2', html:'<span class="boot-line"><span class="boot-time">[    00.412345]</span> Mounting /home... <span class="boot-ok">[  OK  ]</span></span>'},
  {id:'b3', html:'<span class="boot-line"><span class="boot-time">[    00.678901]</span> Starting systemd-journald.service...</span>'},
  {id:'b4', html:'<span class="boot-line"><span class="boot-time">[    00.789012]</span> Started systemd-journald.service. <span class="boot-ok">[  OK  ]</span></span>'},
  {id:'b5', html:'<span class="boot-line"><span class="boot-time">[    01.023456]</span> Starting Remount Root and Kernel File Systems...</span>'},
  {id:'b6', html:'<span class="boot-line"><span class="boot-time">[    01.143210]</span> Remounted root filesystem. <span class="boot-ok">[  OK  ]</span></span>'},
  {id:'b7', html:'<span class="boot-line"><span class="boot-time">[    01.323456]</span> Starting Create Volatile Files and Directories...</span>'},
  {id:'b8', html:'<span class="boot-line"><span class="boot-time">[    01.489012]</span> Created volatile files. <span class="boot-ok">[  OK  ]</span></span>'},
  {id:'b9', html:'<span class="boot-line"><span class="boot-time">[    01.823456]</span> Starting Network Manager...</span>'},
  {id:'b10', html:'<span class="boot-line"><span class="boot-time">[    01.953210]</span> Network interfaces configured. <span class="boot-ok">[  OK  ]</span></span>'},
  {id:'b11', html:'<span class="boot-line"><span class="boot-time">[    02.123456]</span> Starting User Manager for UID 1000...</span>'},
  {id:'b12', html:'<span class="boot-line"><span class="boot-time">[    02.243456]</span> Started User Manager for UID 1000. <span class="boot-ok">[  OK  ]</span></span>'},
  {id:'b13', html:'<span class="boot-line"><span class="boot-time">[    02.523456]</span> Starting Session 1 of user summer...</span>'},
  {id:'b14', html:'<span class="boot-line"><span class="boot-time">[    02.773456]</span> Session 1 for user summer ready. <span class="boot-ok">[  OK  ]</span></span>'},
  {id:'b15', html:'<span class="boot-line"><span class="boot-time">[    03.023456]</span> Activating hardware watchdog and timers... <span class="boot-ok">[  OK  ]</span></span>'},
  {id:'b16', html:'<span class="boot-line" style="font-weight:600;color:#9fe6a6"><span class="boot-time">[    03.523456]</span> <span class="boot-ok">[  OK  ]</span> System boot complete — welcome back, summer.</span>'}
];

//
// Playback engine implementation
//
(async function play() {
  // append all seq items as hidden nodes (so they are in DOM order)
  const nodes = {};
  for (const item of seq) {
    nodes[item.id] = makeNode(item.id, item.html, item.cls);
  }

  // helper: reveal node with small transition delay
  const reveal = (id) => {
    const n = nodes[id];
    if (!n) return;
    // slight timeout to allow CSS transition path
    requestAnimationFrame(()=> {
      n.classList.add('reveal');
      // scroll to bottom
      terminal.scrollTop = terminal.scrollHeight;
    });
  };

  // iterate and reveal according to waits and prompt pauses
  for (let i=0;i<seq.length;i++) {
    const item = seq[i];
    const waitMs = item.wait || 0;
    await new Promise(r => setTimeout(r, waitMs));

    // If item is a prompt and has a pauseAfter, show prompt immediately and then wait pauseAfter ms before continuing
    const isPrompt = item.cls && item.cls.includes('prompt') && item.pauseAfter;
    if (isPrompt) {
      // reveal prompt node
      reveal(item.id);

      // make cursor within this prompt blink (it is the only visible cursor)
      const node = nodes[item.id];
      const c = node.querySelector('.cursor');
      if (c) c.classList.add('blink');

      // wait the pause time (8s)
      await new Promise(r => setTimeout(r, item.pauseAfter));

      // after pause, stop blinking cursor in that prompt
      if (c) c.classList.remove('blink');

      // then continue to next iteration, which will reveal next nodes in order
      continue;
    } else {
      // Normal reveal for non-prompt lines
      reveal(item.id);
    }
  }

  // After main narrative finished, small hold then blackout and boot log reveal sequence
  // We'll do a small delay to let footer display then reveal boot log lines
  await new Promise(r => setTimeout(r, 1200));

  // Insert blackout overlay (smooth full-screen fade)
  const blackout = document.createElement('div');
  blackout.style.position = 'fixed';
  blackout.style.left = '0';
  blackout.style.right = '0';
  blackout.style.top = '0';
  blackout.style.bottom = '0';
  blackout.style.background = 'rgba(0,0,0,0)';
  blackout.style.transition = 'background 900ms ease';
  document.body.appendChild(blackout);

  // fade to black
  await new Promise(r => setTimeout(r, 300));
  blackout.style.background = 'rgba(0,0,0,1)';
  await new Promise(r => setTimeout(r, 900));

  // reveal bootlog container (append lines)
  const bootContainer = document.createElement('div');
  bootContainer.style.position = 'fixed';
  bootContainer.style.left = '0';
  bootContainer.style.right = '0';
  bootContainer.style.top = '0';
  bootContainer.style.bottom = '0';
  bootContainer.style.padding = '22px';
  bootContainer.style.color = '#cfeecf';
  bootContainer.style.fontFamily = 'monospace';
  bootContainer.style.fontSize = '13px';
  bootContainer.style.display = 'flex';
  bootContainer.style.flexDirection = 'column';
  bootContainer.style.justifyContent = 'flex-start';
  bootContainer.style.alignItems = 'flex-start';
  bootContainer.style.overflow = 'auto';
  document.body.appendChild(bootContainer);

  // reveal boot lines with ~1.1s spacing to feel realistic
  for (let j=0;j<bootlog.length;j++) {
    const b = bootlog[j];
    const div = document.createElement('div');
    div.innerHTML = b.html;
    div.style.opacity = '0';
    div.style.transform = 'translateY(6px)';
    div.style.transition = 'opacity 420ms ease, transform 420ms ease';
    bootContainer.appendChild(div);
    // staggered reveal
    await new Promise(r => setTimeout(r, j==0 ? 400 : 1100));
    div.style.opacity = '1';
    div.style.transform = 'translateY(0)';
    bootContainer.scrollTop = bootContainer.scrollHeight;
  }

  // final boot cursor fade-in after a moment
  const finalCursor = document.createElement('div');
  finalCursor.className = 'boot-cursor';
  finalCursor.textContent = '▮';
  finalCursor.style.marginTop = '10px';
  bootContainer.appendChild(finalCursor);
  // small pause then turn it on (fade-in + blink)
  await new Promise(r => setTimeout(r, 800));
  finalCursor.classList.add('on');

})(); // play()

</script>
</body>
</html>
