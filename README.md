<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GitHub Profile README.md — Live Preview Studio</title>
  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Fira Code -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500;600&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <style>
    /* Authentic GitHub Dark Mode Design Tokens */
    :root {
      --gh-canvas-default: #0d1117;
      --gh-canvas-subtle: #161b22;
      --gh-canvas-inset: #010409;
      --gh-border-default: #30363d;
      --gh-border-muted: #21262d;
      --gh-fg-default: #e6edf3;
      --gh-fg-muted: #848d97;
      --gh-accent-fg: #2f81f7;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
      background-color: var(--gh-canvas-inset);
      color: var(--gh-fg-default);
      margin: 0;
      padding: 0;
    }

    .font-mono-code {
      font-family: 'Fira Code', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    /* Animated Typing Cursor for Style 1 */
    @keyframes blink {
      0%, 100% { opacity: 1; }
      50% { opacity: 0; }
    }
    .typing-cursor {
      display: inline-block;
      width: 3px;
      height: 1.15em;
      background-color: #00f7ff;
      vertical-align: text-bottom;
      margin-left: 3px;
      animation: blink 0.9s infinite;
    }

    /* Subtle Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #0d1117;
    }
    ::-webkit-scrollbar-thumb {
      background: #30363d;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #484f58;
    }

    /* Toast Animation */
    @keyframes toastIn {
      from { transform: translateY(16px); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }
    .toast-show {
      animation: toastIn 0.25s ease-out forwards;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Top Studio Controls Bar -->
  <header class="sticky top-0 z-30 border-b border-[#30363d] bg-[#161b22]/95 backdrop-blur-md">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-4 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
      
      <!-- App Title -->
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-lg bg-[#0d1117] border border-[#30363d] flex items-center justify-center shrink-0">
          <!-- GitHub Octocat Icon SVG -->
          <svg class="w-5 h-5 text-[#e6edf3]" fill="currentColor" viewBox="0 0 16 16">
            <path d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"/>
          </svg>
        </div>
        <div>
          <h1 class="text-base sm:text-lg font-semibold text-[#e6edf3] leading-tight">README.md Live Preview Studio</h1>
          <p class="text-xs text-[#848d97]">Test &amp; copy GitHub Profile designs in real time</p>
        </div>
      </div>

      <!-- Username Input & Copy Markdown Button -->
      <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
        <div class="flex items-center bg-[#0d1117] border border-[#30363d] rounded-lg px-3 py-2 focus-within:border-[#2f81f7] focus-within:ring-1 focus-within:ring-[#2f81f7] transition-all">
          <span class="text-xs font-medium text-[#848d97] mr-2 select-none">github.com/</span>
          <input
            id="usernameInput"
            type="text"
            value="mdhadiuzzaman"
            placeholder="GitHub Username"
            aria-label="GitHub Username"
            class="bg-transparent text-sm text-[#e6edf3] placeholder-[#484f58] focus:outline-none w-36 sm:w-44 font-mono-code"
          />
        </div>

        <button
          id="copyMarkdownBtn"
          type="button"
          class="inline-flex items-center justify-center gap-2 px-4 py-2 rounded-lg text-sm font-semibold text-white bg-[#238636] hover:bg-[#2ea043] active:bg-[#238636] border border-[#2ea043]/50 shadow-sm transition-all cursor-pointer select-none"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
          </svg>
          <span>Copy Markdown</span>
        </button>
      </div>
    </div>

    <!-- Style Switcher Tabs -->
    <div class="max-w-6xl mx-auto px-4 sm:px-6 overflow-x-auto">
      <nav class="flex space-x-2 pb-3" aria-label="README Design Styles">
        <button data-style="cyberpunk" class="tab-btn whitespace-nowrap px-4 py-2 rounded-lg text-xs sm:text-sm font-medium border transition-all cursor-pointer bg-[#1f6feb]/15 border-[#388bfd] text-[#58a6ff]">
          1. Cyberpunk Dark-Mode Neon
        </button>
        <button data-style="minimalist" class="tab-btn whitespace-nowrap px-4 py-2 rounded-lg text-xs sm:text-sm font-medium border transition-all cursor-pointer bg-[#0d1117] border-[#30363d] text-[#848d97] hover:text-[#e6edf3] hover:border-[#8b949e]">
          2. Minimalist Architect
        </button>
        <button data-style="bento" class="tab-btn whitespace-nowrap px-4 py-2 rounded-lg text-xs sm:text-sm font-medium border transition-all cursor-pointer bg-[#0d1117] border-[#30363d] text-[#848d97] hover:text-[#e6edf3] hover:border-[#8b949e]">
          3. Bento Grid Showcase
        </button>
        <button data-style="terminal" class="tab-btn whitespace-nowrap px-4 py-2 rounded-lg text-xs sm:text-sm font-medium border transition-all cursor-pointer bg-[#0d1117] border-[#30363d] text-[#848d97] hover:text-[#e6edf3] hover:border-[#8b949e]">
          4. Terminal / CLI Hacker
        </button>
      </nav>
    </div>
  </header>

  <!-- Main Authentic GitHub README Viewer Container -->
  <main class="flex-1 max-w-5xl w-full mx-auto px-4 sm:px-6 py-8">
    <div class="rounded-xl border border-[#30363d] bg-[#0d1117] overflow-hidden shadow-2xl">
      
      <!-- Subtle GitHub File Header -->
      <div class="flex items-center justify-between px-4 py-2.5 bg-[#161b22] border-b border-[#30363d] text-xs font-mono-code text-[#848d97]">
        <div class="flex items-center gap-2">
          <svg class="w-3.5 h-3.5 text-[#848d97]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
          </svg>
          <span><strong id="headerUsername" class="text-[#e6edf3] font-semibold">mdhadiuzzaman</strong> / README<span class="text-[#6e7681]">.md</span></span>
        </div>
        <span class="hidden sm:inline-flex items-center gap-1.5 text-[11px] text-[#848d97]">
          <span class="w-2 h-2 rounded-full bg-[#3fb950]"></span> Live Render
        </span>
      </div>

      <!-- Dynamic README Content Injection Target -->
      <article id="previewContent" class="p-6 sm:p-10 text-[#e6edf3] leading-relaxed">
        <!-- Populated dynamically via JS -->
      </article>
    </div>

    <!-- Tip Banner -->
    <p class="text-center text-xs text-[#848d97] mt-5">
      Tip: Replace <code class="px-1.5 py-0.5 rounded bg-[#161b22] border border-[#30363d] text-[#e6edf3]">YOUR_PORTFOLIO_LINK</code>, <code class="px-1.5 py-0.5 rounded bg-[#161b22] border border-[#30363d] text-[#e6edf3]">YOUR_LINKEDIN_LINK</code>, and <code class="px-1.5 py-0.5 rounded bg-[#161b22] border border-[#30363d] text-[#e6edf3]">YOUR_EMAIL</code> after copying the Markdown.
    </p>
  </main>

  <!-- Confirmation Toast -->
  <div id="toast" class="fixed bottom-6 right-6 z-50 hidden items-center gap-2.5 px-4 py-3 rounded-lg bg-[#238636] text-white text-sm font-medium shadow-xl border border-[#2ea043]">
    <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
    </svg>
    <span>Markdown copied to clipboard!</span>
  </div>

  <!-- Application Script -->
  <script>
    // Application State
    let currentStyle = 'cyberpunk';
    let currentUsername = 'mdhadiuzzaman';
    let typingInterval = null;

    // DOM References
    const usernameInput = document.getElementById('usernameInput');
    const headerUsername = document.getElementById('headerUsername');
    const previewContent = document.getElementById('previewContent');
    const copyMarkdownBtn = document.getElementById('copyMarkdownBtn');
    const tabButtons = document.querySelectorAll('.tab-btn');
    const toast = document.getElementById('toast');

    /**
     * Sanitize username for URLs and HTML display
     */
    function getSafeUsername() {
      const raw = usernameInput.value.trim();
      return raw ? raw.replace(/[^a-zA-Z0-9-]/g, '') : 'YOUR_USERNAME';
    }

    /**
     * Show confirmation toast without using alert()
     */
    function showToast(message) {
      toast.querySelector('span').textContent = message;
      toast.classList.remove('hidden');
      toast.classList.add('flex', 'toast-show');
      setTimeout(() => {
        toast.classList.add('hidden');
        toast.classList.remove('flex', 'toast-show');
      }, 2400);
    }

    /**
     * Start animated typing headline for Style 1 (Cyberpunk Neon)
     */
    function startTypingAnimation() {
      if (typingInterval) {
        clearInterval(typingInterval);
        typingInterval = null;
      }

      const target = document.getElementById('typingTarget');
      if (!target) return;

      const lines = [
        "Hi 👋, I'm MD Hadiuzzaman",
        "Frontend Developer & UI/UX Enthusiast",
        "Building Interactive 3D & Web Tools"
      ];

      let lineIdx = 0;
      let charIdx = 0;
      let isDeleting = false;
      let pauseTicks = 0;

      typingInterval = setInterval(() => {
        const currentLine = lines[lineIdx];

        if (pauseTicks > 0) {
          pauseTicks--;
          return;
        }

        if (!isDeleting) {
          charIdx++;
          target.textContent = currentLine.slice(0, charIdx);
          if (charIdx === currentLine.length) {
            isDeleting = true;
            pauseTicks = 18; // Pause at end of line
          }
        } else {
          charIdx--;
          target.textContent = currentLine.slice(0, charIdx);
          if (charIdx === 0) {
            isDeleting = false;
            lineIdx = (lineIdx + 1) % lines.length;
            pauseTicks = 4;
          }
        }
      }, 55);
    }

    /**
     * Render preview HTML for the currently selected style
     */
    function renderPreview() {
      const user = getSafeUsername();
      currentUsername = user;
      headerUsername.textContent = user;

      if (typingInterval) {
        clearInterval(typingInterval);
        typingInterval = null;
      }

      if (currentStyle === 'cyberpunk') {
        previewContent.innerHTML = `
          <div class="text-center space-y-5">
            <!-- Animated Typing Headline -->
            <div class="min-h-[44px] flex items-center justify-center">
              <h2 class="text-xl sm:text-3xl font-semibold font-mono-code text-[#00f7ff] drop-shadow-[0_0_12px_rgba(0,247,255,0.45)]">
                <span id="typingTarget"></span><span class="typing-cursor"></span>
              </h2>
            </div>

            <!-- Glowing Status Badges -->
            <div class="flex flex-wrap items-center justify-center gap-3">
              <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-md text-xs font-bold uppercase tracking-wider bg-[#00f7ff] text-black shadow-[0_0_15px_rgba(0,247,255,0.4)]">
                <svg class="w-3.5 h-3.5" fill="currentColor" viewBox="0 0 16 16"><path d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"/></svg>
                Status: Open to Opportunities
              </span>
              <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-md text-xs font-bold uppercase tracking-wider bg-[#bd00ff] text-white shadow-[0_0_15px_rgba(189,0,255,0.4)]">
                Focus: Dark Mode &amp; 3D UI
              </span>
            </div>
          </div>

          <hr class="my-7 border-[#21262d]" />

          <!-- About Me -->
          <section class="space-y-3">
            <h3 class="text-lg font-semibold text-[#e6edf3] flex items-center gap-2">⚡ About Me</h3>
            <ul class="list-disc list-inside space-y-2 text-sm sm:text-base text-[#c9d1d9]">
              <li>🔭 Building <strong class="text-white">interactive web applications</strong>, browser utilities, and <strong class="text-white">Chrome Extensions (Manifest V3)</strong>.</li>
              <li>🎨 Passionate about <strong class="text-white">dark-mode aesthetics</strong>, glassmorphism, and smooth screen transitions.</li>
              <li>🛠️ Comfortable bridging <strong class="text-white">administrative automation</strong> (structured records, marksheets, Excel) with <strong class="text-white">modern frontend engineering</strong>.</li>
            </ul>
          </section>

          <hr class="my-7 border-[#21262d]" />

          <!-- Tech Arsenal -->
          <section class="space-y-4">
            <h3 class="text-lg font-semibold text-[#e6edf3]">🛠️ Tech Arsenal</h3>
            <div class="flex flex-wrap justify-center gap-2.5">
              <img src="https://skillicons.dev/icons?i=html,css,js,ts,react,tailwind,vite,git,github,vscode,ps&theme=dark" alt="Tech Arsenal" class="max-w-full h-auto" onerror="this.style.display='none'" />
            </div>
          </section>

          <hr class="my-7 border-[#21262d]" />

          <!-- Live GitHub Telemetry -->
          <section class="space-y-4">
            <h3 class="text-lg font-semibold text-[#e6edf3]">📊 Live GitHub Telemetry</h3>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4 items-center justify-items-center">
              <img
                src="https://github-readme-stats.vercel.app/api?username=${user}&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00F7FF&icon_color=BD00FF"
                alt="GitHub Stats for ${user}"
                class="w-full max-w-[440px] rounded-lg border border-[#30363d]/60"
                onerror="this.src='https://placehold.co/440x180/161b22/00f7ff?text=GitHub+Stats+@${user}'"
              />
              <img
                src="https://github-readme-stats.vercel.app/api/top-langs/?username=${user}&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00F7FF"
                alt="Top Languages for ${user}"
                class="w-full max-w-[380px] rounded-lg border border-[#30363d]/60"
                onerror="this.src='https://placehold.co/380x180/161b22/bd00ff?text=Top+Languages+@${user}'"
              />
            </div>
          </section>

          <hr class="my-7 border-[#21262d]" />

          <!-- Connect Buttons -->
          <section class="space-y-4 text-center">
            <h3 class="text-lg font-semibold text-[#e6edf3] text-left">🌐 Connect With Me</h3>
            <div class="flex flex-wrap justify-center gap-3">
              <a href="https://github.com/${user}" target="_blank" rel="noopener" class="px-4 py-2 rounded-md text-xs font-bold uppercase tracking-wider bg-black border border-[#00f7ff]/50 text-[#00f7ff] hover:bg-[#00f7ff]/10 transition-colors">Portfolio</a>
              <a href="https://github.com/${user}" target="_blank" rel="noopener" class="px-4 py-2 rounded-md text-xs font-bold uppercase tracking-wider bg-[#0A66C2] text-white hover:opacity-90 transition-opacity">LinkedIn</a>
              <a href="mailto:YOUR_EMAIL" class="px-4 py-2 rounded-md text-xs font-bold uppercase tracking-wider bg-[#EA4335] text-white hover:opacity-90 transition-opacity">Email</a>
            </div>
          </section>
        `;
        startTypingAnimation();
      } else if (currentStyle === 'minimalist') {
        previewContent.innerHTML = `
          <div class="space-y-2 pb-4 border-b border-[#21262d]">
            <h2 class="text-3xl font-bold text-[#e6edf3] tracking-tight">MD Hadiuzzaman</h2>
            <p class="text-sm sm:text-base font-semibold text-[#c9d1d9]">Computer Science Diploma Graduate | Frontend Developer &amp; Technical Specialist</p>
            <p class="text-sm text-[#848d97] pt-1">
              I design clean, functional web tools, browser extensions, and automated documentation engines. Based in Khulna, Bangladesh.
            </p>
          </div>

          <!-- Featured Projects Table -->
          <section class="mt-7 space-y-3">
            <h3 class="text-lg font-semibold text-[#e6edf3]">Featured Projects</h3>
            <div class="overflow-x-auto rounded-lg border border-[#30363d]">
              <table class="w-full text-left text-sm border-collapse">
                <thead class="bg-[#161b22] text-[#e6edf3] border-b border-[#30363d]">
                  <tr>
                    <th class="px-4 py-3 font-semibold">Project</th>
                    <th class="px-4 py-3 font-semibold">Stack</th>
                    <th class="px-4 py-3 font-semibold">Description</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-[#21262d] text-[#c9d1d9]">
                  <tr class="hover:bg-[#161b22]/50">
                    <td class="px-4 py-3 font-semibold text-[#e6edf3] whitespace-nowrap">Developer Portfolio</td>
                    <td class="px-4 py-3 whitespace-nowrap text-[#848d97]">HTML, CSS, JS, React</td>
                    <td class="px-4 py-3">Zero-scroll single-stage portfolio featuring custom 3D and distortion transitions.</td>
                  </tr>
                  <tr class="hover:bg-[#161b22]/50">
                    <td class="px-4 py-3 font-semibold text-[#e6edf3] whitespace-nowrap">Academic &amp; Exam Utilities</td>
                    <td class="px-4 py-3 whitespace-nowrap text-[#848d97]">JS, TypeScript, CSS</td>
                    <td class="px-4 py-3">GPA audit engines, marksheet generators, and printable A4 report layouts.</td>
                  </tr>
                  <tr class="hover:bg-[#161b22]/50">
                    <td class="px-4 py-3 font-semibold text-[#e6edf3] whitespace-nowrap">Browser Media Tools</td>
                    <td class="px-4 py-3 whitespace-nowrap text-[#848d97]">Web Audio, JS, YouTube API</td>
                    <td class="px-4 py-3">Frontend-only DAW music editor and 3D video player interface.</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </section>

          <hr class="my-7 border-[#21262d]" />

          <!-- Core Stack Inline Code Badges -->
          <section class="space-y-3">
            <h3 class="text-lg font-semibold text-[#e6edf3]">Core Stack</h3>
            <div class="flex flex-wrap gap-2 font-mono-code text-xs">
              ${['HTML5','CSS3','JavaScript','TypeScript','React','Chrome Extensions (MV3)','Git','MS Excel / Word Automation']
                .map(skill => `<code class="px-2.5 py-1 rounded-md bg-[#161b22] border border-[#30363d] text-[#e6edf3]">${skill}</code>`)
                .join('')}
            </div>
          </section>

          <hr class="my-7 border-[#21262d]" />

          <!-- Activity Streak Stats Card -->
          <section class="space-y-3">
            <h3 class="text-lg font-semibold text-[#e6edf3]">Activity</h3>
            <img
              src="https://streak-stats.demolab.com?user=${user}&theme=dark&hide_border=true&background=0d1117"
              alt="GitHub Streak for ${user}"
              class="w-full max-w-[495px] rounded-lg border border-[#30363d]/60"
              onerror="this.src='https://placehold.co/495x195/161b22/e6edf3?text=Streak+Stats+@${user}'"
            />
          </section>

          <hr class="my-7 border-[#21262d]" />

          <!-- Footer Links -->
          <footer class="text-sm text-[#c9d1d9]">
            <strong class="text-[#e6edf3]">Links:</strong>
            <a href="https://github.com/${user}" target="_blank" rel="noopener" class="text-[#58a6ff] hover:underline ml-1">Portfolio</a>
            <span class="mx-2 text-[#484f58]">•</span>
            <a href="https://github.com/${user}" target="_blank" rel="noopener" class="text-[#58a6ff] hover:underline">LinkedIn</a>
            <span class="mx-2 text-[#484f58]">•</span>
            <a href="mailto:YOUR_EMAIL" class="text-[#58a6ff] hover:underline">Email</a>
          </footer>
        `;
      } else if (currentStyle === 'bento') {
        previewContent.innerHTML = `
          <div class="space-y-5">
            <!-- Waving Header Banner -->
            <div class="rounded-lg overflow-hidden border border-[#30363d]/60">
              <img
                src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=MD%20Hadiuzzaman&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=38&desc=Frontend%20Developer%20%7C%20UI%2FUX%20%7C%20Web%20Tools&descAlignY=60&descSize=16"
                alt="Waving Header Banner"
                class="w-full h-auto block"
                onerror="this.src='https://placehold.co/900x180/1f2937/ffffff?text=MD+Hadiuzzaman'"
              />
            </div>

            <!-- 2x2 Bento Dashboard Grid -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <!-- Cell 1: What I Build -->
              <div class="p-5 rounded-xl bg-[#161b22]/60 border border-[#30363d]">
                <h3 class="text-base font-semibold text-[#e6edf3] mb-3">🚀 What I Build</h3>
                <ul class="list-disc list-inside space-y-2 text-sm text-[#c9d1d9]">
                  <li><strong class="text-white">Interactive Web Apps:</strong> Glassmorphic UIs &amp; 3D visualizers</li>
                  <li><strong class="text-white">Utility Engines:</strong> Invoice, GPA &amp; BOQ generators</li>
                  <li><strong class="text-white">Extensions:</strong> Custom Chrome MV3 tools</li>
                </ul>
              </div>

              <!-- Cell 2: Tech Stack -->
              <div class="p-5 rounded-xl bg-[#161b22]/60 border border-[#30363d]">
                <h3 class="text-base font-semibold text-[#e6edf3] mb-3">🧰 Tech Stack</h3>
                <img
                  src="https://skillicons.dev/icons?i=html,css,js,ts,react,git,github,vscode&perline=4&theme=dark"
                  alt="Tech Stack Icons"
                  class="max-w-full h-auto"
                  onerror="this.style.display='none'"
                />
              </div>

              <!-- Cell 3: GitHub Stats -->
              <div class="p-5 rounded-xl bg-[#161b22]/60 border border-[#30363d]">
                <h3 class="text-base font-semibold text-[#e6edf3] mb-3">📈 GitHub Stats</h3>
                <img
                  src="https://github-readme-stats.vercel.app/api?username=${user}&show_icons=true&theme=transparent&hide_border=true&title_color=58A6FF&icon_color=58A6FF"
                  alt="GitHub Stats"
                  class="w-full h-auto rounded"
                  onerror="this.src='https://placehold.co/420x160/0d1117/58a6ff?text=GitHub+Stats+@${user}'"
                />
              </div>

              <!-- Cell 4: Top Languages -->
              <div class="p-5 rounded-xl bg-[#161b22]/60 border border-[#30363d]">
                <h3 class="text-base font-semibold text-[#e6edf3] mb-3">🧠 Top Languages</h3>
                <img
                  src="https://github-readme-stats.vercel.app/api/top-langs/?username=${user}&layout=compact&theme=transparent&hide_border=true&title_color=58A6FF"
                  alt="Top Languages"
                  class="w-full h-auto rounded"
                  onerror="this.src='https://placehold.co/420x160/0d1117/58a6ff?text=Top+Languages+@${user}'"
                />
              </div>
            </div>

            <!-- Waving Footer -->
            <div class="rounded-lg overflow-hidden">
              <img
                src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=80&section=footer"
                alt="Waving Footer"
                class="w-full h-auto block"
                onerror="this.style.display='none'"
              />
            </div>
          </div>
        `;
      } else if (currentStyle === 'terminal') {
        previewContent.innerHTML = `
          <div class="space-y-6">
            <!-- Sleek Bash Terminal Block -->
            <div class="rounded-xl border border-[#30363d] bg-[#161b22] overflow-hidden shadow-lg">
              <!-- Fake Terminal Window Chrome -->
              <div class="flex items-center justify-between px-4 py-2 bg-[#0d1117] border-b border-[#30363d]">
                <div class="flex items-center gap-2">
                  <span class="w-3 h-3 rounded-full bg-[#ff5f56]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#ffbd2e]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#27c93f]"></span>
                </div>
                <span class="text-xs font-mono-code text-[#848d97]">${user}@github:~</span>
                <div class="w-10"></div>
              </div>
              <pre class="p-5 overflow-x-auto text-xs sm:text-sm font-mono-code leading-relaxed text-[#e6edf3]"><code><span class="text-[#3fb950]">$</span> <span class="text-[#79c0ff]">whoami</span>
<span class="text-[#848d97]">&gt; MD Hadiuzzaman — Frontend Developer &amp; Computer Engineering Specialist</span>

<span class="text-[#3fb950]">$</span> <span class="text-[#79c0ff]">cat</span> skills.json
{
  <span class="text-[#7ee787]">"languages"</span>:  [<span class="text-[#a5d6ff]">"HTML5"</span>, <span class="text-[#a5d6ff]">"CSS3"</span>, <span class="text-[#a5d6ff]">"JavaScript"</span>, <span class="text-[#a5d6ff]">"TypeScript"</span>],
  <span class="text-[#7ee787]">"frameworks"</span>: [<span class="text-[#a5d6ff]">"React"</span>, <span class="text-[#a5d6ff]">"Chrome Extension MV3"</span>],
  <span class="text-[#7ee787]">"design"</span>:     [<span class="text-[#a5d6ff]">"Dark Mode UI"</span>, <span class="text-[#a5d6ff]">"Glassmorphism"</span>, <span class="text-[#a5d6ff]">"Photoshop"</span>],
  <span class="text-[#7ee787]">"hosting"</span>:    [<span class="text-[#a5d6ff]">"GitHub Pages"</span>, <span class="text-[#a5d6ff]">"Cloudflare Pages"</span>]
}

<span class="text-[#3fb950]">$</span> <span class="text-[#79c0ff]">ls</span> ./featured-projects
<span class="text-[#d2a8ff]">developer-portfolio/</span>   <span class="text-[#d2a8ff]">gpa-audit-engine/</span>   <span class="text-[#d2a8ff]">marksheet-generator/</span>   <span class="text-[#d2a8ff]">daw-web-app/</span>

<span class="text-[#3fb950]">$</span> <span class="text-[#79c0ff]">echo</span> <span class="text-[#a5d6ff]">"Let's build something cool together."</span></code></pre>
            </div>

            <!-- Activity Graph Card -->
            <div class="rounded-xl overflow-hidden border border-[#30363d]">
              <img
                src="https://github-readme-activity-graph.vercel.app/graph?username=${user}&theme=react-dark&hide_border=true&bg_color=0d1117"
                alt="GitHub Activity Graph for ${user}"
                class="w-full h-auto block"
                onerror="this.src='https://placehold.co/900x260/161b22/58a6ff?text=Activity+Graph+@${user}'"
              />
            </div>
          </div>
        `;
      }
    }

    /**
     * Generate raw GitHub README.md Markdown for the active style
     */
    function getMarkdownForStyle(style, user) {
      if (style === 'cyberpunk') {
        return `<div align="center">

<!-- Animated Typing Header -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&pause=1000&color=00F7FF&center=true&vCenter=true&width=600&lines=Hi+%F0%9F%91%8B%2C+I'm+MD+Hadiuzzaman;Frontend+Developer+%26+UI%2FUX+Enthusiast;Building+Interactive+3D+%26+Web+Tools" alt="Typing SVG" />

<br/>

<!-- Quick Status Badges -->
![Status](https://img.shields.io/badge/Status-Open%20to%20Opportunities-00f7ff?style=for-the-badge&logo=github&logoColor=black)
![Focus](https://img.shields.io/badge/Focus-Dark%20Mode%20%26%203D%20UI-bd00ff?style=for-the-badge)

</div>

---

### ⚡ About Me
- 🔭 Building **interactive web applications**, browser utilities, and **Chrome Extensions (Manifest V3)**.
- 🎨 Passionate about **dark-mode aesthetics**, glassmorphism, and smooth screen transitions.
- 🛠️ Comfortable bridging **administrative automation** (structured records, marksheets, Excel) with **modern frontend engineering**.

---

### 🛠️ Tech Arsenal
<div align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,ts,react,tailwind,vite,git,github,vscode,ps&theme=dark" />
</div>

---

### 📊 Live GitHub Telemetry
<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=${user}&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00F7FF&icon_color=BD00FF" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=${user}&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00F7FF" />
</div>

---

### 🌐 Connect With Me
<div align="center">
  <a href="YOUR_PORTFOLIO_LINK"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=google-chrome&logoColor=00F7FF" /></a>
  <a href="YOUR_LINKEDIN_LINK"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:YOUR_EMAIL"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</div>`;
      }

      if (style === 'minimalist') {
        return `# MD Hadiuzzaman
**Computer Science Diploma Graduate | Frontend Developer & Technical Specialist**

I design clean, functional web tools, browser extensions, and automated documentation engines. Based in Khulna, Bangladesh.

---

### Featured Projects

| Project | Stack | Description |
| :--- | :--- | :--- |
| **Developer Portfolio** | HTML, CSS, JS, React | Zero-scroll single-stage portfolio featuring custom 3D and distortion transitions. |
| **Academic & Exam Utilities** | JS, TypeScript, CSS | GPA audit engines, marksheet generators, and printable A4 report layouts. |
| **Browser Media Tools** | Web Audio, JS, YouTube API | Frontend-only DAW music editor and 3D video player interface. |

---

### Core Stack
\`HTML5\` \`CSS3\` \`JavaScript\` \`TypeScript\` \`React\` \`Chrome Extensions (MV3)\` \`Git\` \`MS Excel / Word Automation\`

---

### Activity
![GitHub Streak](https://streak-stats.demolab.com?user=${user}&theme=dark&hide_border=true&background=0d1117)

---

**Links:** [Portfolio](YOUR_PORTFOLIO_LINK) • [LinkedIn](YOUR_LINKEDIN_LINK) • [Email](mailto:YOUR_EMAIL)`;
      }

      if (style === 'bento') {
        return `<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=MD%20Hadiuzzaman&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=38&desc=Frontend%20Developer%20%7C%20UI%2FUX%20%7C%20Web%20Tools&descAlignY=60&descSize=16" width="100%" />
</div>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🚀 What I Build</h3>
      <ul>
        <li><b>Interactive Web Apps:</b> Glassmorphic UIs &amp; 3D visualizers</li>
        <li><b>Utility Engines:</b> Invoice, GPA &amp; BOQ generators</li>
        <li><b>Extensions:</b> Custom Chrome MV3 tools</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🧰 Tech Stack</h3>
      <img src="https://skillicons.dev/icons?i=html,css,js,ts,react,git,github,vscode&perline=4&theme=dark" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📈 GitHub Stats</h3>
      <img src="https://github-readme-stats.vercel.app/api?username=${user}&show_icons=true&theme=transparent&hide_border=true&title_color=58A6FF&icon_color=58A6FF" width="100%" />
    </td>
    <td width="50%" valign="top">
      <h3>🧠 Top Languages</h3>
      <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=${user}&layout=compact&theme=transparent&hide_border=true&title_color=58A6FF" width="100%" />
    </td>
  </tr>
</table>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=80&section=footer" width="100%" />
</div>`;
      }

      // Terminal / CLI Hacker
      return `\`\`\`bash
$ whoami
> MD Hadiuzzaman — Frontend Developer & Computer Engineering Specialist

$ cat skills.json
{
  "languages":  ["HTML5", "CSS3", "JavaScript", "TypeScript"],
  "frameworks": ["React", "Chrome Extension MV3"],
  "design":     ["Dark Mode UI", "Glassmorphism", "Photoshop"],
  "hosting":    ["GitHub Pages", "Cloudflare Pages"]
}

$ ls ./featured-projects
developer-portfolio/   gpa-audit-engine/   marksheet-generator/   daw-web-app/

$ echo "Let's build something cool together."
\`\`\`

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=${user}&theme=react-dark&hide_border=true&bg_color=0d1117" width="100%" />
</div>`;
    }

    /**
     * Copy raw Markdown using document.execCommand('copy') for iframe compatibility
     */
    function copyCurrentMarkdown() {
      const markdown = getMarkdownForStyle(currentStyle, getSafeUsername());
      try {
        const tempTextarea = document.createElement('textarea');
        tempTextarea.value = markdown;
        tempTextarea.setAttribute('readonly', '');
        tempTextarea.style.position = 'fixed';
        tempTextarea.style.left = '-9999px';
        document.body.appendChild(tempTextarea);
        tempTextarea.select();
        const copied = document.execCommand('copy');
        document.body.removeChild(tempTextarea);

        if (copied) {
          showToast('Markdown copied to clipboard!');
        } else {
          showToast('Copy failed — please try again.');
        }
      } catch (err) {
        console.error('Clipboard copy error:', err);
        showToast('Could not copy automatically.');
      }
    }

    // Tab Switching Logic
    tabButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        currentStyle = btn.dataset.style;

        tabButtons.forEach((b) => {
          b.className = 'tab-btn whitespace-nowrap px-4 py-2 rounded-lg text-xs sm:text-sm font-medium border transition-all cursor-pointer bg-[#0d1117] border-[#30363d] text-[#848d97] hover:text-[#e6edf3] hover:border-[#8b949e]';
        });

        btn.className = 'tab-btn whitespace-nowrap px-4 py-2 rounded-lg text-xs sm:text-sm font-medium border transition-all cursor-pointer bg-[#1f6feb]/15 border-[#388bfd] text-[#58a6ff]';

        renderPreview();
      });
    });

    // Debounced Username Input Listener
    let debounceTimer = null;
    usernameInput.addEventListener('input', () => {
      clearTimeout(debounceTimer);
      debounceTimer = setTimeout(renderPreview, 250);
    });

    // Copy Button Listener
    copyMarkdownBtn.addEventListener('click', copyCurrentMarkdown);

    // Initial Render
    renderPreview();
  </script>
</body>
</html>
