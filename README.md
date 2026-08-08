[blog.html](https://github.com/user-attachments/files/30862091/blog.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>sugarplum diaries 🍑</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --blush: #FFF3F8;
    --pink-soft: #FBD9E7;
    --pink-mid: #F5A8C9;
    --pink-bold: #EF7BAE;
    --lav-soft: #E6DBF7;
    --lav-mid: #C9AEEB;
    --purple-bold: #9B6FC6;
    --plum: #4A2E52;
    --plum-soft: #7A6383;
    --white: #FFFFFF;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Quicksand', sans-serif;
    background: var(--blush);
    color: var(--plum);
    -webkit-font-smoothing: antialiased;
    overflow-x: hidden;
  }

  h1, h2, h3, .display {
    font-family: 'Fredoka', sans-serif;
    color: var(--plum);
  }

  a { color: inherit; text-decoration: none; }

  /* ===== BACKGROUND BLOBS (signature ambient touch) ===== */
  .blob {
    position: fixed;
    border-radius: 50%;
    filter: blur(60px);
    opacity: 0.55;
    z-index: 0;
    pointer-events: none;
  }
  .blob-1 { width: 420px; height: 420px; background: var(--pink-soft); top: -120px; left: -140px; }
  .blob-2 { width: 380px; height: 380px; background: var(--lav-soft); top: 40%; right: -160px; }
  .blob-3 { width: 340px; height: 340px; background: var(--pink-soft); bottom: -100px; left: 10%; }

  /* ===== HEADER ===== */
  header {
    position: sticky;
    top: 0;
    z-index: 20;
    background: rgba(255, 243, 248, 0.85);
    backdrop-filter: blur(10px);
    border-bottom: 2px solid var(--pink-soft);
    padding: 16px 20px;
  }

  .header-inner {
    max-width: 560px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .logo {
    font-family: 'Fredoka', sans-serif;
    font-size: 1.35rem;
    font-weight: 600;
    color: var(--pink-bold);
    display: flex;
    align-items: center;
    gap: 6px;
    white-space: nowrap;
  }

  .header-spacer { flex: 1; }

  .header-icon-btn {
    width: 38px;
    height: 38px;
    border-radius: 50%;
    background: var(--white);
    border: 2px solid var(--pink-mid);
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    flex-shrink: 0;
    transition: transform 0.15s ease, background 0.15s ease;
  }
  .header-icon-btn:hover { background: var(--pink-soft); transform: scale(1.06); }
  .header-icon-btn svg { width: 18px; height: 18px; stroke: var(--pink-bold); fill: none; }

  /* ===== FEED ===== */
  .feed {
    position: relative;
    z-index: 1;
    max-width: 560px;
    margin: 0 auto;
    padding: 28px 16px 100px 16px;
    display: flex;
    flex-direction: column;
    gap: 22px;
  }

  .intro {
    text-align: center;
    padding: 18px 12px 6px 12px;
  }
  .intro h1 {
    font-size: 1.9rem;
    line-height: 1.25;
    margin-bottom: 8px;
  }
  .intro p {
    color: var(--plum-soft);
    font-size: 0.95rem;
  }

  /* ===== POST CARD ===== */
  .post {
    background: var(--white);
    border-radius: 26px;
    padding: 20px 20px 14px 20px;
    box-shadow: 0 8px 24px rgba(155, 111, 198, 0.12);
    border: 1px solid rgba(245, 168, 201, 0.35);
    scroll-margin-top: 90px;
  }

  .post-head {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 12px;
  }

  .post-avatar {
    width: 46px;
    height: 46px;
    border-radius: 50%;
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.3rem;
  }

  .post-who { flex: 1; min-width: 0; }
  .post-name {
    font-weight: 700;
    font-size: 0.95rem;
    color: var(--plum);
    display: flex;
    align-items: center;
    gap: 5px;
  }
  .post-meta {
    font-size: 0.78rem;
    color: var(--plum-soft);
  }

  .post-tag {
    font-size: 0.68rem;
    font-weight: 700;
    padding: 4px 11px;
    border-radius: 999px;
    white-space: nowrap;
    letter-spacing: 0.02em;
  }

  .post h2 {
    font-size: 1.25rem;
    margin-bottom: 8px;
    line-height: 1.3;
  }

  .post p {
    font-size: 0.93rem;
    line-height: 1.6;
    color: #5c4863;
    margin-bottom: 12px;
  }

  .post-visual {
    width: 100%;
    height: 170px;
    border-radius: 18px;
    margin-bottom: 14px;
    position: relative;
    overflow: hidden;
  }
  .post-visual::after {
    content: attr(data-label);
    position: absolute;
    bottom: 10px;
    left: 14px;
    color: rgba(255,255,255,0.95);
    font-family: 'Fredoka', sans-serif;
    font-size: 0.85rem;
    text-shadow: 0 2px 6px rgba(0,0,0,0.2);
  }

  .visual-1 { background: linear-gradient(135deg, #FBD9E7 0%, #F5A8C9 55%, #EF7BAE 100%); }
  .visual-2 { background: linear-gradient(135deg, #E6DBF7 0%, #C9AEEB 55%, #9B6FC6 100%); }
  .visual-3 { background: linear-gradient(135deg, #FDEFF6 0%, #F5A8C9 45%, #C9AEEB 100%); }

  .post-actions {
    display: flex;
    align-items: center;
    gap: 6px;
    border-top: 1px solid #FBEAF2;
    padding-top: 10px;
  }

  .action-btn {
    display: flex;
    align-items: center;
    gap: 6px;
    background: none;
    border: none;
    cursor: pointer;
    padding: 7px 10px;
    border-radius: 999px;
    font-family: 'Quicksand', sans-serif;
    font-size: 0.82rem;
    font-weight: 600;
    color: var(--plum-soft);
    transition: background 0.15s ease, color 0.15s ease;
  }
  .action-btn svg { width: 17px; height: 17px; stroke: currentColor; fill: none; transition: fill 0.15s ease; }

  .action-btn.like:hover { background: #FFE7F0; color: var(--pink-bold); }
  .action-btn.comment:hover { background: #F0E8FB; color: var(--purple-bold); }
  .action-btn.share:hover { background: #FFF1E4; color: #E0985A; }

  .action-btn.like.liked { color: var(--pink-bold); }
  .action-btn.like.liked svg { fill: var(--pink-bold); }

  .action-spacer { flex: 1; }

  .save-btn {
    background: none;
    border: none;
    cursor: pointer;
    padding: 7px;
    border-radius: 999px;
    color: var(--plum-soft);
    transition: background 0.15s ease, color 0.15s ease;
  }
  .save-btn svg { width: 17px; height: 17px; stroke: currentColor; fill: none; }
  .save-btn:hover { background: #F0E8FB; color: var(--purple-bold); }
  .save-btn.saved { color: var(--purple-bold); }
  .save-btn.saved svg { fill: var(--purple-bold); }

  /* ===== END OF FEED ===== */
  .feed-end {
    text-align: center;
    padding: 30px 12px 10px 12px;
    color: var(--plum-soft);
    font-size: 0.85rem;
  }
  .feed-end span { display: block; font-size: 1.4rem; margin-bottom: 6px; }

  @media (max-width: 480px) {
    .post { border-radius: 20px; padding: 16px 16px 12px 16px; }
    .intro h1 { font-size: 1.55rem; }
  }
</style>
</head>
<body>

<div class="blob blob-1"></div>
<div class="blob blob-2"></div>
<div class="blob blob-3"></div>

<header>
  <div class="header-inner">
    <div class="logo">🍑 sugarplum diaries</div>
    <div class="header-spacer"></div>
    <div class="header-icon-btn" title="Search">
      <svg viewBox="0 0 24 24" stroke-width="2.2"><circle cx="11" cy="11" r="7"/><path d="M21 21l-4.3-4.3"/></svg>
    </div>
    <div class="header-icon-btn" title="Notifications">
      <svg viewBox="0 0 24 24" stroke-width="2.2"><path d="M18 8a6 6 0 0 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.7 21a2 2 0 0 1-3.4 0"/></svg>
    </div>
  </div>
</header>

<main class="feed">

  <div class="intro">
    <h1>hi bestie, welcome to my lil corner 💌</h1>
    <p>soft thoughts, thrifted finds & matcha-fueled overthinking — scroll on down</p>
  </div>

  <!-- POST 1 -->
  <article class="post">
    <div class="post-head">
      <div class="post-avatar" style="background:linear-gradient(135deg,#FBD9E7,#EF7BAE);">🎀</div>
      <div class="post-who">
        <div class="post-name">mira <span>✨</span></div>
        <div class="post-meta">@mira.writes · 2h ago</div>
      </div>
      <div class="post-tag" style="background:#FFE3EF; color:var(--pink-bold);">journal</div>
    </div>
    <h2>things I'm romanticizing about october</h2>
    <p>the way my coffee order changes to something pumpkin-shaped, walking home when it's already dark at 6pm, and finally justifying a fourth cardigan. is this a personality or a season, we may never know.</p>
    <div class="post-visual visual-1" data-label="cardigan szn 🍂"></div>
    <div class="post-actions">
      <button class="action-btn like" onclick="this.classList.toggle('liked')">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M20.8 4.6a5.5 5.5 0 0 0-7.8 0L12 5.6l-1-1a5.5 5.5 0 0 0-7.8 7.8l1 1L12 21l7.8-7.6 1-1a5.5 5.5 0 0 0 0-7.8z"/></svg>
        128
      </button>
      <button class="action-btn comment">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M21 11.5a8.38 8.38 0 0 1-8.5 8.4 8.5 8.5 0 0 1-4-1L3 20l1.1-5.5A8.4 8.4 0 0 1 12.5 3 8.4 8.4 0 0 1 21 11.5z"/></svg>
        24
      </button>
      <button class="action-btn share">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M4 12v7a1 1 0 0 0 1 1h14a1 1 0 0 0 1-1v-7"/><path d="M16 6l-4-4-4 4"/><path d="M12 2v14"/></svg>
        share
      </button>
      <div class="action-spacer"></div>
      <button class="save-btn" onclick="this.classList.toggle('saved')">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M6 3h12a1 1 0 0 1 1 1v17l-7-4-7 4V4a1 1 0 0 1 1-1z"/></svg>
      </button>
    </div>
  </article>

  <!-- POST 2 -->
  <article class="post">
    <div class="post-head">
      <div class="post-avatar" style="background:linear-gradient(135deg,#E6DBF7,#9B6FC6);">🍄</div>
      <div class="post-who">
        <div class="post-name">poppy</div>
        <div class="post-meta">@poppy.thrifts · 5h ago</div>
      </div>
      <div class="post-tag" style="background:#EFE3FB; color:var(--purple-bold);">thrift haul</div>
    </div>
    <h2>found a lilac cardigan for £2 and I've never felt more powerful</h2>
    <p>went in for "just browsing," left holding a bag of things I don't need but absolutely deserve. the tiny mushroom pin was fate honestly, I don't make the rules.</p>
    <div class="post-visual visual-2" data-label="today's loot 🧺"></div>
    <div class="post-actions">
      <button class="action-btn like" onclick="this.classList.toggle('liked')">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M20.8 4.6a5.5 5.5 0 0 0-7.8 0L12 5.6l-1-1a5.5 5.5 0 0 0-7.8 7.8l1 1L12 21l7.8-7.6 1-1a5.5 5.5 0 0 0 0-7.8z"/></svg>
        342
      </button>
      <button class="action-btn comment">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M21 11.5a8.38 8.38 0 0 1-8.5 8.4 8.5 8.5 0 0 1-4-1L3 20l1.1-5.5A8.4 8.4 0 0 1 12.5 3 8.4 8.4 0 0 1 21 11.5z"/></svg>
        61
      </button>
      <button class="action-btn share">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M4 12v7a1 1 0 0 0 1 1h14a1 1 0 0 0 1-1v-7"/><path d="M16 6l-4-4-4 4"/><path d="M12 2v14"/></svg>
        share
      </button>
      <div class="action-spacer"></div>
      <button class="save-btn" onclick="this.classList.toggle('saved')">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M6 3h12a1 1 0 0 1 1 1v17l-7-4-7 4V4a1 1 0 0 1 1-1z"/></svg>
      </button>
    </div>
  </article>

  <!-- POST 3 -->
  <article class="post">
    <div class="post-head">
      <div class="post-avatar" style="background:linear-gradient(135deg,#FDEFF6,#C9AEEB);">🌙</div>
      <div class="post-who">
        <div class="post-name">wren <span>🌷</span></div>
        <div class="post-meta">@wrensoftly · 1d ago</div>
      </div>
      <div class="post-tag" style="background:#FFE3EF; color:var(--pink-bold);">self care</div>
    </div>
    <h2>a very unserious guide to resetting your whole life in one evening</h2>
    <p>step one: change your sheets like you're checking into a hotel. step two: matcha, but make it a whole ceremony. step three: text back exactly one (1) person. that's it, that's the glow up.</p>
    <div class="post-visual visual-3" data-label="soft reset checklist 🫧"></div>
    <div class="post-actions">
      <button class="action-btn like" onclick="this.classList.toggle('liked')">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M20.8 4.6a5.5 5.5 0 0 0-7.8 0L12 5.6l-1-1a5.5 5.5 0 0 0-7.8 7.8l1 1L12 21l7.8-7.6 1-1a5.5 5.5 0 0 0 0-7.8z"/></svg>
        509
      </button>
      <button class="action-btn comment">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M21 11.5a8.38 8.38 0 0 1-8.5 8.4 8.5 8.5 0 0 1-4-1L3 20l1.1-5.5A8.4 8.4 0 0 1 12.5 3 8.4 8.4 0 0 1 21 11.5z"/></svg>
        88
      </button>
      <button class="action-btn share">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M4 12v7a1 1 0 0 0 1 1h14a1 1 0 0 0 1-1v-7"/><path d="M16 6l-4-4-4 4"/><path d="M12 2v14"/></svg>
        share
      </button>
      <div class="action-spacer"></div>
      <button class="save-btn" onclick="this.classList.toggle('saved')">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M6 3h12a1 1 0 0 1 1 1v17l-7-4-7 4V4a1 1 0 0 1 1-1z"/></svg>
      </button>
    </div>
  </article>

  <!-- POST 4 -->
  <article class="post">
    <div class="post-head">
      <div class="post-avatar" style="background:linear-gradient(135deg,#FBD9E7,#9B6FC6);">🐚</div>
      <div class="post-who">
        <div class="post-name">mira <span>✨</span></div>
        <div class="post-meta">@mira.writes · 2d ago</div>
      </div>
      <div class="post-tag" style="background:#EFE3FB; color:var(--purple-bold);">friendship</div>
    </div>
    <h2>my best friend sent me a voice note that was 11 minutes long</h2>
    <p>no context, no warning, just pure unfiltered stream of consciousness about her coworker's lunch choices. this is genuinely the love language nobody talks about enough.</p>
    <div class="post-actions">
      <button class="action-btn like" onclick="this.classList.toggle('liked')">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M20.8 4.6a5.5 5.5 0 0 0-7.8 0L12 5.6l-1-1a5.5 5.5 0 0 0-7.8 7.8l1 1L12 21l7.8-7.6 1-1a5.5 5.5 0 0 0 0-7.8z"/></svg>
        76
      </button>
      <button class="action-btn comment">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M21 11.5a8.38 8.38 0 0 1-8.5 8.4 8.5 8.5 0 0 1-4-1L3 20l1.1-5.5A8.4 8.4 0 0 1 12.5 3 8.4 8.4 0 0 1 21 11.5z"/></svg>
        19
      </button>
      <button class="action-btn share">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M4 12v7a1 1 0 0 0 1 1h14a1 1 0 0 0 1-1v-7"/><path d="M16 6l-4-4-4 4"/><path d="M12 2v14"/></svg>
        share
      </button>
      <div class="action-spacer"></div>
      <button class="save-btn" onclick="this.classList.toggle('saved')">
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M6 3h12a1 1 0 0 1 1 1v17l-7-4-7 4V4a1 1 0 0 1 1-1z"/></svg>
      </button>
    </div>
  </article>

  <div class="feed-end">
    <span>🎀</span>
    you've reached the end... for now
  </div>

</main>

</body>
</html>

