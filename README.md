<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Grok CLI on Android — Termux + Ubuntu Field Manual</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #0B0E13;
    --bg-panel: #10141C;
    --bg-raised: #161B25;
    --line: #232A38;
    --text: #E7E4DA;
    --text-dim: #8B92A3;
    --amber: #E8A33D;
    --amber-dim: #7A5A2A;
    --blue: #6C93C7;
    --green: #7FBF7A;
    --red: #D9705E;
    --radius: 3px;
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:
      radial-gradient(1200px 600px at 15% -10%, rgba(232,163,61,0.06), transparent),
      var(--bg);
    color:var(--text);
    font-family:'IBM Plex Mono', ui-monospace, monospace;
    font-size:15px;
    line-height:1.7;
  }
  @media (prefers-reduced-motion: reduce){
    *{animation-duration:0.01ms !important; animation-iteration-count:1 !important; transition-duration:0.01ms !important;}
  }

  a{color:var(--blue); text-decoration:none; border-bottom:1px solid rgba(108,147,199,0.35);}
  a:hover{color:var(--amber); border-bottom-color:var(--amber);}
  a:focus-visible, button:focus-visible, .copy-btn:focus-visible{
    outline:2px solid var(--amber); outline-offset:2px;
  }

  .wrap{max-width:760px; margin:0 auto; padding:0 24px 120px;}

  /* ---------- HERO ---------- */
  header.hero{
    border-bottom:1px solid var(--line);
    padding:56px 0 40px;
    margin-bottom:8px;
  }
  .kicker{
    font-family:'Space Grotesk', sans-serif;
    font-size:12px;
    letter-spacing:0.18em;
    text-transform:uppercase;
    color:var(--text-dim);
    margin:0 0 18px;
  }
  .kicker::before{content:"◆ "; color:var(--amber);}

  h1.title{
    font-family:'Space Grotesk', sans-serif;
    font-weight:700;
    font-size:clamp(28px, 5vw, 42px);
    line-height:1.15;
    margin:0 0 14px;
    letter-spacing:-0.01em;
  }
  h1.title .accent{color:var(--amber);}

  .subtitle{
    color:var(--text-dim);
    font-size:15.5px;
    max-width:56ch;
    margin:0 0 28px;
  }

  .warn-banner{
    display:flex;
    gap:10px;
    align-items:flex-start;
    background:rgba(217,112,94,0.08);
    border:1px solid rgba(217,112,94,0.35);
    border-radius:var(--radius);
    padding:12px 14px;
    font-size:13.5px;
    color:#EBC3BA;
  }
  .warn-banner .glyph{color:var(--red); font-weight:700;}

  /* ---------- TERMINAL (signature element) ---------- */
  .terminal{
    margin-top:32px;
    background:var(--bg-panel);
    border:1px solid var(--line);
    border-radius:6px;
    overflow:hidden;
    box-shadow:0 20px 60px -25px rgba(0,0,0,0.7);
  }
  .terminal-bar{
    display:flex;
    align-items:center;
    gap:8px;
    padding:10px 14px;
    background:var(--bg-raised);
    border-bottom:1px solid var(--line);
  }
  .dot{width:10px; height:10px; border-radius:50%;}
  .dot.r{background:#5f4a4a;}
  .dot.y{background:#5f5a3f;}
  .dot.g{background:#3f5a44;}
  .terminal-title{margin-left:8px; font-size:12px; color:var(--text-dim);}
  .terminal-body{
    padding:18px 16px 22px;
    font-size:13.5px;
    min-height:140px;
  }
  .terminal-body .line{white-space:pre-wrap; word-break:break-word;}
  .prompt{color:var(--green);}
  .path{color:var(--blue);}
  .cmd{color:var(--text);}
  .out{color:var(--text-dim);}
  .cursor{display:inline-block; width:8px; height:15px; background:var(--amber); vertical-align:text-bottom; animation:blink 1s steps(1) infinite;}
  @keyframes blink{50%{opacity:0;}}

  /* ---------- NAV / TOC ---------- */
  nav.toc{
    margin:36px 0 8px;
    padding:16px 18px;
    background:var(--bg-panel);
    border:1px solid var(--line);
    border-radius:var(--radius);
    font-size:13px;
  }
  nav.toc .label{color:var(--text-dim); letter-spacing:0.08em; text-transform:uppercase; font-size:11px; margin-bottom:10px; display:block;}
  nav.toc ol{margin:0; padding:0; list-style:none; columns:2; column-gap:24px;}
  nav.toc li{margin-bottom:6px; break-inside:avoid;}
  nav.toc a{border-bottom:none; color:var(--text);}
  nav.toc a:hover{color:var(--amber);}
  nav.toc .n{color:var(--amber-dim); margin-right:6px;}

  /* ---------- SECTIONS ---------- */
  section{
    padding:44px 0;
    border-bottom:1px solid var(--line);
    scroll-margin-top:24px;
  }
  section:last-of-type{border-bottom:none;}

  .section-head{
    display:flex;
    align-items:baseline;
    gap:12px;
    margin-bottom:8px;
  }
  .section-tag{
    font-family:'Space Grotesk', sans-serif;
    font-size:11px;
    color:var(--bg);
    background:var(--amber);
    padding:2px 8px;
    border-radius:2px;
    font-weight:700;
    letter-spacing:0.04em;
    white-space:nowrap;
  }
  h2{
    font-family:'Space Grotesk', sans-serif;
    font-size:22px;
    font-weight:600;
    margin:0;
  }
  .section-desc{color:var(--text-dim); margin:10px 0 20px; max-width:60ch; font-size:14px;}

  /* ---------- CODE BLOCKS ---------- */
  .code-block{
    position:relative;
    background:var(--bg-panel);
    border:1px solid var(--line);
    border-radius:var(--radius);
    margin:14px 0 20px;
    overflow:hidden;
  }
  .code-block pre{
    margin:0;
    padding:16px 46px 16px 16px;
    overflow-x:auto;
    font-size:13.5px;
    line-height:1.6;
  }
  .code-block code{color:var(--text);}
  .code-block .comment{color:var(--text-dim);}
  .copy-btn{
    position:absolute;
    top:10px; right:10px;
    background:var(--bg-raised);
    border:1px solid var(--line);
    color:var(--text-dim);
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    padding:5px 9px;
    border-radius:2px;
    cursor:pointer;
    transition:color .15s, border-color .15s;
  }
  .copy-btn:hover{color:var(--amber); border-color:var(--amber-dim);}
  .copy-btn.copied{color:var(--green); border-color:var(--green);}

  /* ---------- STEP LIST ---------- */
  .steps{list-style:none; margin:18px 0; padding:0;}
  .steps li{
    position:relative;
    padding-left:34px;
    margin-bottom:10px;
    font-size:14.5px;
    color:var(--text);
  }
  .steps li::before{
    content:counter(s);
    counter-increment:s;
    position:absolute; left:0; top:1px;
    width:22px; height:22px;
    border:1px solid var(--amber-dim);
    border-radius:50%;
    color:var(--amber);
    font-size:11px;
    display:flex; align-items:center; justify-content:center;
  }
  .steps{counter-reset:s;}

  /* ---------- REQUIREMENTS GRID ---------- */
  .reqs{
    display:grid;
    grid-template-columns:repeat(auto-fit, minmax(150px,1fr));
    gap:10px;
    margin-top:16px;
  }
  .req{
    border:1px solid var(--line);
    border-radius:var(--radius);
    padding:12px 14px;
    background:var(--bg-panel);
    font-size:13px;
    color:var(--text-dim);
  }
  .req strong{display:block; color:var(--text); font-family:'Space Grotesk',sans-serif; font-size:13.5px; margin-bottom:2px;}

  /* ---------- TROUBLESHOOT ---------- */
  .issue{
    border-left:2px solid var(--red);
    padding:4px 0 4px 16px;
    margin:18px 0;
  }
  .issue .err{
    font-size:13px;
    color:#EBC3BA;
    background:rgba(217,112,94,0.08);
    padding:8px 10px;
    border-radius:2px;
    display:inline-block;
    margin:6px 0 10px;
  }
  .fix-label{color:var(--green); font-size:12px; letter-spacing:0.05em; text-transform:uppercase; margin-bottom:4px;}

  /* ---------- FOOTER / CREDITS ---------- */
  footer{
    padding:48px 0 10px;
  }
  .credit-row{
    display:flex;
    flex-wrap:wrap;
    gap:12px;
    margin:18px 0 28px;
  }
  .credit-card{
    flex:1 1 220px;
    border:1px solid var(--line);
    background:var(--bg-panel);
    border-radius:var(--radius);
    padding:16px;
    transition:border-color .15s;
  }
  .credit-card:hover{border-color:var(--amber-dim);}
  .credit-card .label{color:var(--text-dim); font-size:11px; text-transform:uppercase; letter-spacing:0.08em; margin-bottom:6px;}
  .credit-card a{font-size:14px; font-weight:600; border-bottom:none; color:var(--text);}
  .credit-card a:hover{color:var(--amber);}

  .star-cta{
    text-align:center;
    padding:28px 20px;
    border:1px dashed var(--amber-dim);
    border-radius:6px;
    margin:20px 0 30px;
  }
  .star-cta p{margin:0 0 4px; font-family:'Space Grotesk',sans-serif; font-size:16px;}
  .star-cta span{color:var(--text-dim); font-size:13px;}

  .fine-print{
    color:var(--text-dim);
    font-size:12px;
    text-align:center;
    border-top:1px solid var(--line);
    padding-top:20px;
  }
  .fine-print a{color:var(--text-dim); border-bottom-color:var(--line);}

  ::selection{background:rgba(232,163,61,0.3);}
</style>
</head>
<body>
<div class="wrap">

  <header class="hero">
    <p class="kicker">Field Manual · Android / Termux / Ubuntu</p>
    <h1 class="title">Grok CLI on <span class="accent">Android</span></h1>
    <p class="subtitle">A complete install path for running the official xAI Grok CLI on an Android phone, inside a proot Ubuntu environment — with the fix for the DNS issue that breaks it under native Termux.</p>

    <div class="warn-banner">
      <span class="glyph">!</span>
      <span>Native Termux can fail to log in due to DNS resolution errors. Running Grok inside proot Ubuntu sidesteps this reliably — see <a href="#troubleshooting">Troubleshooting</a>.</span>
    </div>

    <div class="terminal" role="img" aria-label="Terminal showing the Grok CLI install command being typed and run">
      <div class="terminal-bar">
        <span class="dot r"></span><span class="dot y"></span><span class="dot g"></span>
        <span class="terminal-title">ubuntu@proot: ~</span>
      </div>
      <div class="terminal-body" id="termBody"></div>
    </div>
  </header>

  <nav class="toc" aria-label="Table of contents">
    <span class="label">Contents</span>
    <ol>
      <li><span class="n">01</span><a href="#requirements">Requirements</a></li>
      <li><span class="n">02</span><a href="#install-termux">Set up Termux + Ubuntu</a></li>
      <li><span class="n">03</span><a href="#install-grok">Install Grok CLI</a></li>
      <li><span class="n">04</span><a href="#login">Log in</a></li>
      <li><span class="n">05</span><a href="#usage">Usage</a></li>
      <li><span class="n">06</span><a href="#update">Update &amp; relaunch</a></li>
      <li><span class="n">07</span><a href="#troubleshooting">Troubleshooting</a></li>
      <li><span class="n">08</span><a href="#credits">Credits &amp; license</a></li>
    </ol>
  </nav>

  <!-- 01 REQUIREMENTS -->
  <section id="requirements">
    <div class="section-head"><span class="section-tag">01</span><h2>Requirements</h2></div>
    <p class="section-desc">Nothing exotic — a phone, a terminal emulator, and an xAI account.</p>
    <div class="reqs">
      <div class="req"><strong>Android device</strong>Any modern build</div>
      <div class="req"><strong>Termux</strong>Latest version, from F-Droid</div>
      <div class="req"><strong>Network</strong>Stable internet connection</div>
      <div class="req"><strong>xAI account</strong>For device-code login</div>
    </div>
  </section>

  <!-- 02 TERMUX + UBUNTU -->
  <section id="install-termux">
    <div class="section-head"><span class="section-tag">02</span><h2>Set up Termux + Ubuntu</h2></div>
    <p class="section-desc">Update Termux itself first, then bring up an Ubuntu userland with proot-distro. Everything Grok-related happens inside this Ubuntu shell.</p>

    <div class="code-block">
      <button class="copy-btn" data-copy="pkg update && pkg upgrade -y">copy</button>
      <pre><code><span class="comment"># update Termux packages</span>
pkg update &amp;&amp; pkg upgrade -y</code></pre>
    </div>

    <div class="code-block">
      <button class="copy-btn" data-copy="pkg install proot-distro -y&#10;proot-distro install ubuntu&#10;proot-distro login ubuntu">copy</button>
      <pre><code><span class="comment"># install and enter Ubuntu</span>
pkg install proot-distro -y
proot-distro install ubuntu
proot-distro login ubuntu</code></pre>
    </div>
  </section>

  <!-- 03 INSTALL GROK -->
  <section id="install-grok">
    <div class="section-head"><span class="section-tag">03</span><h2>Install Grok CLI</h2></div>
    <p class="section-desc">From inside the Ubuntu shell:</p>

    <div class="code-block">
      <button class="copy-btn" data-copy="apt update&#10;apt install -y curl git&#10;&#10;curl -fsSL https://x.ai/cli/install.sh | bash">copy</button>
      <pre><code><span class="comment"># dependencies + official installer</span>
apt update
apt install -y curl git

curl -fsSL https://x.ai/cli/install.sh | bash</code></pre>
    </div>

    <div class="code-block">
      <button class="copy-btn" data-copy="grok --version">copy</button>
      <pre><code><span class="comment"># confirm it worked</span>
grok --version</code></pre>
    </div>
  </section>

  <!-- 04 LOGIN -->
  <section id="login">
    <div class="section-head"><span class="section-tag">04</span><h2>Log in</h2></div>
    <div class="code-block">
      <button class="copy-btn" data-copy="grok login">copy</button>
      <pre><code>grok login</code></pre>
    </div>
    <p class="section-desc" style="margin-top:0;">This prints a URL and a device code. To finish authenticating:</p>
    <ol class="steps">
      <li>Open the printed URL in your phone's browser.</li>
      <li>Sign in to your xAI account.</li>
      <li>Enter the device code shown in the terminal.</li>
      <li>Return to Termux — the CLI picks up the session automatically.</li>
    </ol>
  </section>

  <!-- 05 USAGE -->
  <section id="usage">
    <div class="section-head"><span class="section-tag">05</span><h2>Usage</h2></div>
    <p class="section-desc">Interactive session:</p>
    <div class="code-block">
      <button class="copy-btn" data-copy="grok">copy</button>
      <pre><code>grok</code></pre>
    </div>
    <p class="section-desc" style="margin-top:0;">One-off prompt:</p>
    <div class="code-block">
      <button class="copy-btn" data-copy='grok "Hello"'>copy</button>
      <pre><code>grok "Hello"</code></pre>
    </div>
  </section>

  <!-- 06 UPDATE -->
  <section id="update">
    <div class="section-head"><span class="section-tag">06</span><h2>Update &amp; relaunch</h2></div>
    <p class="section-desc">Keep the CLI current:</p>
    <div class="code-block">
      <button class="copy-btn" data-copy="grok update">copy</button>
      <pre><code>grok update</code></pre>
    </div>
    <p class="section-desc" style="margin-top:0;">Every time you reopen Termux, re-enter Ubuntu before launching Grok:</p>
    <div class="code-block">
      <button class="copy-btn" data-copy="proot-distro login ubuntu&#10;grok">copy</button>
      <pre><code>proot-distro login ubuntu
grok</code></pre>
    </div>
  </section>

  <!-- 07 TROUBLESHOOTING -->
  <section id="troubleshooting">
    <div class="section-head"><span class="section-tag">07</span><h2>Troubleshooting</h2></div>

    <div class="issue">
      <div>DNS resolution failure on native Termux:</div>
      <div class="err">dns error: failed to lookup address information</div>
      <div class="fix-label">Fix</div>
      <p style="margin:0 0 4px; font-size:14px;">Run Grok inside the Ubuntu proot environment instead of native Termux — its resolver isn't affected by the same issue.</p>
      <div class="code-block" style="margin-top:10px;">
        <button class="copy-btn" data-copy="proot-distro login ubuntu">copy</button>
        <pre><code>proot-distro login ubuntu</code></pre>
      </div>
    </div>
  </section>

  <!-- 08 CREDITS -->
  <section id="credits">
    <div class="section-head"><span class="section-tag">08</span><h2>Credits &amp; license</h2></div>
    <p class="section-desc">This page documents installation steps only. Grok CLI itself is built and maintained by xAI.</p>

    <div class="credit-row">
      <div class="credit-card">
        <div class="label">Official installer</div>
        <a href="https://x.ai/cli/install.sh" target="_blank" rel="noopener">x.ai/cli/install.sh</a>
      </div>
      <div class="credit-card">
        <div class="label">Official site</div>
        <a href="https://x.ai" target="_blank" rel="noopener">x.ai</a>
      </div>
    </div>

    <p class="section-desc">Guide maintained by Infinity Codes Free.</p>
    <div class="credit-row">
      <div class="credit-card">
        <div class="label">YouTube</div>
        <a href="https://www.youtube.com/@Infinitycodesfree" target="_blank" rel="noopener">@Infinitycodesfree</a>
      </div>
      <div class="credit-card">
        <div class="label">Telegram</div>
        <a href="https://t.me/Infinitycodesfree" target="_blank" rel="noopener">t.me/Infinitycodesfree</a>
      </div>
    </div>
  </section>

  <footer>
    <div class="star-cta">
      <p>⭐ Found this useful?</p>
      <span>Star the repository and share it so the next person skips the DNS error.</span>
    </div>
    <div class="fine-print">
      Independent guide, not affiliated with or endorsed by xAI. "Grok" and the Grok CLI are products of xAI.
    </div>
  </footer>

</div>

<script>
(function(){
  // Copy-to-clipboard for code blocks
  document.querySelectorAll('.copy-btn').forEach(function(btn){
    btn.addEventListener('click', function(){
      var text = btn.getAttribute('data-copy') || '';
      navigator.clipboard.writeText(text.replace(/&#10;/g, "\n")).then(function(){
        var original = btn.textContent;
        btn.textContent = 'copied';
        btn.classList.add('copied');
        setTimeout(function(){
          btn.textContent = original;
          btn.classList.remove('copied');
        }, 1400);
      }).catch(function(){});
    });
  });

  // Signature element: typed boot sequence in the hero terminal
  var body = document.getElementById('termBody');
  var script = [
    {type:'cmd', text:'curl -fsSL https://x.ai/cli/install.sh | bash'},
    {type:'out', text:'Installing Grok CLI ... done'},
    {type:'cmd', text:'grok --version'},
    {type:'out', text:'grok-cli 1.x'},
    {type:'cmd', text:'grok login'},
    {type:'out', text:'Visit the URL shown, enter your device code, and you are in.'}
  ];

  var reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  function renderStatic(){
    body.innerHTML = '';
    script.forEach(function(item){
      var div = document.createElement('div');
      div.className = 'line';
      if(item.type === 'cmd'){
        div.innerHTML = '<span class="prompt">ubuntu $</span> <span class="cmd">' + item.text + '</span>';
      } else {
        div.innerHTML = '<span class="out">' + item.text + '</span>';
      }
      body.appendChild(div);
    });
  }

  if(reduceMotion){
    renderStatic();
    return;
  }

  var li = 0, ci = 0;
  var currentLine = null;

  function step(){
    if(li >= script.length){
      var cur = document.createElement('span');
      cur.className = 'cursor';
      body.appendChild(cur);
      return;
    }
    var item = script[li];
    if(ci === 0){
      currentLine = document.createElement('div');
      currentLine.className = 'line';
      body.appendChild(currentLine);
    }
    if(item.type === 'cmd'){
      var prefix = '<span class="prompt">ubuntu $</span> ';
      currentLine.innerHTML = prefix + '<span class="cmd">' + item.text.slice(0, ci) + '</span><span class="cursor"></span>';
      ci++;
      if(ci <= item.text.length){
        setTimeout(step, 18 + Math.random() * 22);
      } else {
        currentLine.innerHTML = prefix + '<span class="cmd">' + item.text + '</span>';
        li++; ci = 0;
        setTimeout(step, 260);
      }
    } else {
      currentLine.innerHTML = '<span class="out">' + item.text + '</span>';
      li++; ci = 0;
      setTimeout(step, 380);
    }
  }
  step();
})();
</script>

</body>
</html>
