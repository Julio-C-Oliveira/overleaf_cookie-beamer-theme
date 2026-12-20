# Cookie Beamer Theme — Complete LLM Guide

> Self-contained reference describing **every capability, visual layout pattern, component, option, color, font size, preloaded package, and customization hook** of this Cookie Beamer repository. Designed so an LLM can author, style, and modify presentations accurately **without reading `demo.pdf` or scanning `.sty` files**.

---

## 1. Repository Architecture & Build

```text
.
├── demo.tex                 # Root document (\documentclass[aspectratio=169]{beamer})
├── .latexmkrc               # Forces LuaLaTeX ($pdf_mode=4) + Biber ($bibtex_use=2) + SyncTeX
├── beamerthemecookie.sty    # Theme entry point (\usetheme[...]{cookie}); loads theme/*.sty
├── theme/                   # Modular theme internals (auto-loaded by beamerthemecookie.sty)
│   ├── fonttheme.sty        # Font families (Noto/Libertinus) & ALL \setbeamerfont sizes
│   ├── colortheme.sty       # Palette, light/dark modes, block & header/footer colors
│   ├── outertheme.sty       # Margins, bg images, progress bars, frametitle, footline, note page
│   ├── innertheme.sty       # Metadata, multi-author grids, lists, blocks, title/agenda/dividers/closing
│   ├── components.sty       # Cards, quotes, modals, badges, kickers, icons, mascot, TikZ styles
│   └── code.sty             # cookiecode, listings styles, algorithm2e, minted defaults
├── sections/
│   ├── 00-definitions.tex   # Preamble: extra packages, \usetheme, title, authors, metadata
│   ├── 00-template.tex      # Full showcase of theme examples (comment out in real decks)
│   ├── 01-introduction.tex  # Presentation sections (01..10 imported via \input in demo.tex)
│   └── ...10-references.tex
├── assets/                  # Images (e.g., assets/cookie-background.png)
└── refs.bib                 # BibLaTeX bibliography database
```

### Build & Preloaded Environment
- **Compile:** `latexmk demo.tex` (LuaLaTeX + Biber; never run `pdflatex` directly).
- **Preloaded by `beamerthemecookie.sty`:** `iftex`, `etoolbox`, `pgfopts`, `xcolor`, `tikz` (libraries: `calc`, `positioning`, `fit`, `backgrounds`, `arrows.meta`, `shapes.geometric`), `calc`, `microtype`, `adjustbox`, `listings`, `tcolorbox` (`skins`, `listings`, `breakable`), and optional `qrcode`, `tikzlings-penguins`, `tikzsymbols`, `algorithm2e` (`ruled,vlined,linesnumbered`).
- **Preloaded by `sections/00-definitions.tex`:** `amsmath`, `amssymb`, `booktabs`, `tabularx`, `tikz` (`shapes.multipart`), `babel` (`main=brazilian, english`), `ragged2e`, `csquotes`, `biblatex` (`backend=biber, style=authoryear, maxcitenames=2`).

---

## 2. Visual Anatomy of Built-in Slides

Understanding how Cookie lays out its built-in slides prevents overflow and visual clashes:

| Slide Type | Visual Geometry & Behavior |
|---|---|
| **Title Page (`\maketitle`)** | Asymmetric 16:9 split. Left area (`.58\paperwidth`, left margin `.070\paperwidth`): tagline kicker → bold title → bold subtitle → short accent rule → author block (`.53\paperwidth` safe width left of diagonal cut) → `location / date` pinned to bottom. Right angled wedge (from `.69\paperwidth` top to `.57\paperwidth` bottom): `cookieAccent` fill (or clipped `\cookietitleimage` with translucent tint) + centered `\titlegraphic`. |
| **Agenda (`\makeagenda`)** | Left vertical accent bar (`.012` + `.060\paperwidth` soft strip), `ROTEIRO` / `ROADMAP` kicker (`\cookieagendakicker`), `Agenda` title (`\cookieagendatitle`), short rule, faint `UFPA` watermark bottom-right (`\cookieagendawatermark`, pass `{}` to hide), and vertically centered TOC on the right (`.360\paperwidth` start, `.58\paperwidth` wide). **Automatically splits into 2 columns when total sections > 6** (hides subsections by default). |
| **Section Divider (`\section{...}`)** | Left accent bar, vertically centered stacked block (`.72\paperwidth`): large accent section number → multi-line-safe bold title → optional section progress bar (`progressbar` mode), plus two small accent circles top-right. |
| **Subsection Divider (`\subsection{...}`)** | Left accent bar, vertically centered stacked block (`.62\paperwidth`): `SEÇÃO X / TITLE` (or `SECTION X / TITLE` via `\cookiesectionlabel`) kicker → multi-line-safe title → local subsection progress bar + `i / N` counter (or short rule in `simple` mode), plus faint `X.Y` watermark top-right. |
| **Content Frame** | Top header band with structural `number rail` (`1.1`, `.065\paperwidth`) left of title/subtitle + hairline divider (or progress bar if `progressbar=frametitle`). Body margins: left `.070\paperwidth`, right `.055\paperwidth`. Bottom footline: auto-width author slot + short title + right-aligned current section + solid accent frame-number badge (`.18\paperwidth`). |
| **Standout / Closing** | Full `cookieAccent` canvas, crisp white typography, no header/footer. Closing slide (`\makeclosing`): `.62\paperwidth` left column (title, message, multi-author grid) + `.25\paperwidth` right column (white-bordered clickable QR code + label + closing graphic/penguin via `\cookieclosinggraphic`, or large graphic if no QR). Automatically expands the left column to full `\textwidth` when both QR and `\cookieclosinggraphic{}` are empty. |
| **Speaker Notes (`note page`)** | Compact light-paper page with left accent bar, top `.015\paperheight` margin, vertically centered header row (`.72\textwidth` kicker + short frametitle + `section / subsection` breadcrumb omitting `/` when outside a subsection) paired with a `0.18`-scale slide thumbnail (`.24\textwidth`), hairline `\hrule`, and full-width `\insertnote` body. |

---

## 3. Theme Options (`\usetheme[...]{cookie}` & `\cookieset{...}`)

| Option | Values *(default first)* | Effect |
|---|---|---|
| `accent` | `cookieAccentDefault` \| any `xcolor` | Primary theme accent color (alias: `coloraccent`) |
| `background` | `light` \| `dark` | Canvas (`cookiePaper` vs `cookieInk`) and ink polarity |
| `progressbar` | `foot` \| `head` \| `frametitle` \| `none` | Position of the deck-wide progress rule with dot |
| `sectionpage` | `progressbar` \| `simple` \| `none` | Divider slide inserted automatically at `\section{...}` |
| `subsectionpage` | `none` \| `simple` \| `progressbar` | Divider slide inserted automatically at `\subsection{...}` |
| `numbering` | `fraction` \| `counter` \| `none` | Footline badge format (`2 / 26` vs `2` vs hidden) |
| `numberrail` | `subsection` \| `section` \| `none` | Structural prefix left of `frametitle` (`1.1`, `1`, or off) |
| `numberrailcolor` | `muted` \| `accent` | Dimmed vs bright accent color on the number rail |
| `block` | `fill` \| `transparent` | Soft tinted box vs borderless Beamer blocks |
| `titleformat` | `regular` \| `smallcaps` \| `allcaps` | Case styling applied to slide & divider titles |
| `fonts` | `auto` \| `none` | Auto-load Noto Sans / Mono (`none` for custom `fontspec`) |
| `mathfonts` | `libertinus` \| `none` | Load `unicode-math` + Libertinus Math |
| `toc` | `none` \| `aftertitle` | Auto-insert `\makeagenda` right after `\maketitle` |
| `closing` | `none` \| `contact` | Auto-insert `\makeclosing` at `\end{document}` |
| `covered` | `invisible` \| `transparent` | Hide vs faintly dim uncovered overlay elements |
| `notes` | `hide` \| `show` \| `second` \| `only` | Speaker notes rendering mode |
| `lang` | `pt` \| `en` | Language of built-in labels (agenda, subsection, notes, closing defaults, `algorithm2e`) |

- **Mid-deck override:** `\cookieset{background=dark,accent=cookieWarm,covered=transparent,lang=en}`.
- **Compatibility aliases:** `english` (`lang=en`), `portuguese` (`lang=pt`), `german`, `color`, `notoc`, `secslide`, `subsecslide`, `nonumbersinframetitle`.

---

## 4. Preamble, Multi-Author & Metadata (`sections/00-definitions.tex`)

```latex
\definecolor{cookieDemoBlue}{HTML}{356AE6}
\usetheme[
  accent=cookieDemoBlue, lang=en, progressbar=foot,
  sectionpage=progressbar, subsectionpage=progressbar,
  numbering=fraction, numberrail=subsection,
  block=fill, notes=hide, toc=aftertitle, closing=contact
]{cookie}

\title[Short Title]{Full Presentation Title}
\subtitle{Concise subtitle shown below title}
\cookietagline{Small uppercase kicker above title}
\cookietitleimage{assets/cookie-background.png} % clipped into right wedge
\cookielocation{Belém, PA}
\date{\today}

% Optional vector or image logo centered inside the right title wedge:
\titlegraphic{\includegraphics[height=2.2cm]{assets/logo.png}}

% Multi-author API (recommended — call once per author)
% Syntax: \cookieaddauthor[Short Name]{Full Name}{Email}{Institution}
\cookieaddauthor[Mars]{SeniorMars}{seniormars@rice.edu}{Rice University}
\cookieaddauthor[Júlio]{Júlio C}{julio3.oliveir@gmail.com}{UFPA}
% \cookieaddauthor[Ana]{Ana Silva}{ana@ufpa.br}{ICEN / UFPA}

% Optional overrides:
% \cookieshortauthor{Mars, Júlio \& Ana}  % override auto footline author label
% \cookieclearauthors                     % clear registry

% Closing slide fields (default values follow lang=pt|en when omitted)
\cookieclosingtitle{Thank you}
\cookieclosingtext{Questions and feedback are welcome.}
\cookieclosingqr{https://example.org/project}
\cookieclosingqrlabel{Scan for slides and code}
% \cookieclosinggraphic{}                                  % hide default penguin
% \cookieclosinggraphic{\includegraphics[height=1.4cm]{...}} % replace with custom logo/TikZ

% Optional internal label overrides (all default dynamically to lang=pt|en)
% \cookieagendakicker{ROTEIRO}             % pt: ROTEIRO | en: ROADMAP
% \cookieagendatitle{Agenda}               % pt/en: Agenda
% \cookieagendawatermark{UFPA}             % pass {} to hide watermark
% \cookiesectionlabel{SEÇÃO}               % pt: SEÇÃO | en: SECTION
% \cookienoteslabel{Notas do apresentador} % pt: Notas do apresentador | en: Speaker notes
% \cookienotescriptlabel{Roteiro de fala}  % pt: Roteiro de fala | en: Speaking script
% \cookienotehintlabel{Observações}        % pt: Observações | en: Notes & cues
% \cookiealgoname{Algoritmo}               % pt: Algoritmo | en: Algorithm
% \cookiealgolistname{Lista de Algoritmos} % pt: Lista de Algoritmos | en: List of Algorithms
% \cookiealgoinput{Entrada}                % pt: Entrada | en: Input
% \cookiealgooutput{Saída}                 % pt: Saída | en: Output
```

### Multi-Author Scaling & Rules
- `[Short Name]` defaults to `{Full Name}` if omitted; `{Email}` or `{Institution}` can be empty `{}` with no extra whitespace.
- **Title & Closing Grids:** 1 author → 1 column (`11.5 / 9.5 / 9.5pt`); 2 authors → 2 columns (`11 / 9 / 9pt`); 3–4 authors → 2×2 grid (`10 / 8.2 / 8.2pt`); 5+ authors → compact 2-column grid (`9 / 7.5 / 7.5pt`). Emails render as valid clickable `mailto:` links.
- **Footline Auto-Formatting:** 1 author → `Short1`; 2 authors → `Short1 & Short2`; 3+ authors → `Short1 et al.` (always overridable via `\cookieshortauthor{...}`). The footline box keeps a `.135\paperwidth` minimum width and smoothly expands if longer so it never collides with `\insertshorttitle`.
- **Global `\institute`/`\cookieuni`:** Suppressed automatically whenever `\cookieaddauthor` is used (backwards-compatible fallback to `\author`, `\cookieemail`, `\institute`, `\cookieuni` if `\cookieaddauthor` is never called).

---

## 5. Slide Layout Cookbook (Copy-Pasteable Recipes)

### 5.1 Three-Column Pillar Slide + Bottom Badges
```latex
\begin{frame}{Core contributions}
  \begin{columns}[T,onlytextwidth]
    \column{.31\textwidth}
      \cookiekicker{Architecture}\par\vspace{.55em}
      Modular theme split into six focused `.sty` files.
    \column{.31\textwidth}
      \cookiekicker{Typography}\par\vspace{.55em}
      System Noto Sans, Noto Mono, and Libertinus Math.
    \column{.31\textwidth}
      \cookiekicker{Automation}\par\vspace{.55em}
      LuaLaTeX and Biber managed via `.latexmkrc`.
  \end{columns}

  \vfill
  \cookiebadge{LuaLaTeX} \hspace{.35em}
  \cookiebadge{modular} \hspace{.35em}
  \cookiebadge{multi-author}
\end{frame}
```

### 5.2 Asymmetric Split: Bullets + Vertical TikZ Flow
```latex
\begin{frame}{Pipeline overview}{From raw data to deployed model}
  \begin{columns}[T,onlytextwidth]
    \column{.58\textwidth}
      \begin{itemize}
        \item First-level point (accent dot).
        \begin{itemize}
          \item Second-level detail (muted dot).
          \begin{itemize}
            \item Third-level note (hairline dot).
          \end{itemize}
        \end{itemize}
      \end{itemize}
    \column{.36\textwidth}
      \begin{tikzpicture}[node distance=5mm]
        \node[cookie accent node,minimum width=3.6cm] (a) {Ingest};
        \node[cookie node,below=of a,minimum width=3.6cm] (b) {Train};
        \node[cookie node,below=of b,minimum width=3.6cm] (c) {Evaluate};
        \draw[cookie arrow] (a) -- (b);
        \draw[cookie arrow] (b) -- (c);
      \end{tikzpicture}
  \end{columns}
\end{frame}
```

### 5.3 Side-by-Side Comparison (`cookiecard` — Center Narrative — `cookiecard`) & KPI Cards
*(`cookiecard` sets `halign=flush left` by default to prevent stretched justification inside narrow columns; pass `halign=center` or `\centering` when centering media. For compact quantitative highlights, use `\cookiekpi[<color>]{<kicker>}{<value>}{<caption>}` where `<color>` defaults to `cookieAccent` and `<caption>` may be `{}`.)*

```latex
% Quantitative KPI strip (3 equal columns)
\begin{columns}[T,onlytextwidth]
  \column{.31\textwidth} \cookiekpi{Throughput}{1.42\,M/s}{Peak sustained ingestion}
  \column{.31\textwidth} \cookiekpi[cookieExample]{Reduction}{-42\%}{vs. centralized baseline}
  \column{.31\textwidth} \cookiekpi[cookieWarm]{P99 latency}{18.4\,ms}{Under bursty load}
\end{columns}
```
```latex
\begin{frame}{Tradeoff comparison}
  \begin{columns}[T,onlytextwidth]
    \column{.29\textwidth}
      \begin{cookiecard}[title=Approach A]
        \centering
        % figure or tikzpicture here
        \vspace{.35em}
        \footnotesize Lower variance, slower convergence.
      \end{cookiecard}
    \column{.36\textwidth}
      \vspace{1em}
      \cookiekicker{Same objective}\par\vspace{.65em}
      \textbf{Left:} optimizes stability.\par\vspace{.75em}
      \textbf{Right:} optimizes latency.
    \column{.29\textwidth}
      \begin{cookiecard}[title=Approach B]
        \centering
        % figure or tikzpicture here
        \vspace{.35em}
        \footnotesize Faster response, higher variance.
      \end{cookiecard}
  \end{columns}
\end{frame}
```

### 5.4 Full-Bleed Background Image Frame (Dark Overlay + Readable Light Text)
Wrap the frame in `{ ... }` so local color overrides do not leak to subsequent slides (frame `bg*` keys auto-reset after shipout):

```latex
{
\setbeamercolor{normal text}{fg=white,bg=}
\setbeamercolor{frametitle}{fg=white,bg=}
\setbeamercolor{framesubtitle}{fg=white!78,bg=}
\setbeamercolor{footline}{fg=white!78,bg=cookieInk!72}
\begin{frame}[
  bgimage=assets/cookie-background.png,
  bgfit=cover,           % cover | contain | stretch
  bgopacity=1,           % 0..1
  bgoverlay=cookieInk,   % wash color
  bgoverlayopacity=.56   % 0..1
]{Full-bleed photo slide}{Readable contrast over dark wash}
  \color{white}
  \begin{columns}[T,onlytextwidth]
    \column{.57\textwidth}
      \Large Headline statement over the background.\par\vspace{.8em}
      \normalsize Supporting context in regular size.
    \column{.38\textwidth}
      \begin{cookiecard}[title=Highlight]
        Cards remain light (`cookieSoft`/`cookieInk`) for crisp contrast.
      \end{cookiecard}
  \end{columns}
\end{frame}
}
```
- **Deck-wide background image:** `\cookiebackgroundimage{assets/bg.jpg}` ... `\cookieclearbackgroundimage`.

### 5.5 Standout, Quote & Wide Frames
```latex
% Full-accent standout slide (centered, large white text)
\begin{frame}[standout,noframenumbering]
  One idea per slide.
\end{frame}

% Custom-colored standout shorthand
\cookieplain[cookieExample]{Key takeaway in emerald green.}

% Editorial quote slide
\begin{frame}{Guiding principle}
  \begin{cookiequote}[Donald Knuth]
    Science is what we understand well enough to explain to a computer.
  \end{cookiequote}
\end{frame}

% Extra-wide content inside a normal frame (91% of \paperwidth)
\begin{frame}{Wide diagram}
  \begin{wide}
    \centering
    % wide TikZ diagram or wide table
  \end{wide}
\end{frame}
```

---

## 6. Blocks, Math & Tables

```latex
% Standard Beamer blocks (ALWAYS use curly braces {Title})
\begin{block}{Plain block} ... \end{block}
\begin{exampleblock}{Example block} ... \end{exampleblock}
\begin{alertblock}{Alert block} ... \end{alertblock}

% Styled math theorem environments (distinct palettes + smiley QED via tikzsymbols)
\begin{definition}[Divisibility]
  For $a,b\in\mathbb Z$, $a\mid b \iff \exists c\in\mathbb Z,\; ac=b$.
\end{definition}
\begin{theorem}
  $\forall a\in\mathbb Z,\; a\mid 0$.
\end{theorem}
\begin{proof}
  Choose $c=0$; then $a\cdot 0 = 0$.
\end{proof}
```
*(Underlying wrappers also exist as `cookiedefinitionblock`, `cookietheoremblock`, `cookieproofblock`.)*

```latex
% Clean comparison table (booktabs + tabularx + Cookie icons)
\begin{tabularx}{.85\textwidth}{@{}Xccc@{}}
  \toprule
  Capability & Tool A & Tool B & Cookie \\
  \midrule
  Progress bar & \cookiecheck & \cookiecross & \cookiecheck \\
  \bottomrule
\end{tabularx}

% Numeric table with aligned right columns and thin-space thousands separators
\small
\begin{tabularx}{\textwidth}{@{}Xrrr@{}}
  \toprule
  Dataset & Samples & Features & Acc. (\%) \\
  \midrule
  Benchmark A & 1\,716 & 2\,904 & 94.20 \\
  \bottomrule
\end{tabularx}
```

---

## 7. Overlays, Modals & Animated TikZ Diagrams

Cookie's overlay philosophy: **never let elements jump**—keep nodes in the layout from slide 1 and change opacity via `visible on` / `muted on`.

### 7.1 Layered System Diagram (Fixed Geometry Across Overlays)
```latex
\begin{frame}{Layered architecture}{Focus shifts without moving nodes}
  \begin{wide}
    \centering
    \begin{tikzpicture}[
      box/.style={cookie node,minimum width=2.4cm,minimum height=.8cm,font=\small\bfseries},
      lbl/.style={anchor=east,text=cookieMuted,font=\small\bfseries}
    ]
      \begin{scope}[muted on=<2>]
        \node[lbl] at (-3.8,1.1) {Layer 1};
        \node[box] (a1) at (-2,1.1) {Client};
        \node[box] (b1) at (2,1.1) {API};
        \draw[cookie arrow] (a1) -- (b1);
      \end{scope}
      \begin{scope}[muted on=<1>]
        \node[lbl] at (-3.8,-0.5) {Layer 2};
        \node[box] (a2) at (-2,-0.5) {Queue};
        \node[box] (b2) at (2,-0.5) {Worker};
        \draw[cookie arrow] (a2) -- (b2);
      \end{scope}
    \end{tikzpicture}
    \par\vspace{.5em}
    \only<1>{\small First, inspect the external API boundary.}
    \only<2>{\small Then focus on internal async workers.}
    \only<3>{\small Finally, compare both layers together.}
  \end{wide}
\end{frame}
```

### 7.2 Synchronized Flowchart + Bullets + Modal Overlay
```latex
\begin{frame}{Progressive reveal with modal}
  \begin{columns}[T,onlytextwidth]
    \column{.36\textwidth}
      \resizebox{\linewidth}{!}{%
      \begin{tikzpicture}[node distance=8mm]
        \node[cookie accent node] (req) {Request};
        \node[cookie node,below=of req,visible on=<2->] (val) {Validate};
        \draw[cookie arrow,visible on=<2->] (req) -- (val);
      \end{tikzpicture}}
    \column{.58\textwidth}
      \begin{itemize}
        \item<1-> \textcolor{cookieAccent}{Step 1.} Anchor the initial node.
        \item<2-> \textcolor{cookieAccent}{Step 2.} Reveal downstream branch.
      \end{itemize}
      \cookiereveal<2->{Reserves vertical space before slide 2.}
      \cookiefocus<1>{Highlighted on slide 1, dimmed afterward.}
  \end{columns}

  % Centered foreground modal (alias: \begin{modal}<3>[Title]...\end{modal})
  \begin{cookiemodal}<3>[Key insight]
    \raggedright
    Nodes exist from overlay 1; opacity changes keep the layout rock-steady.
  \end{cookiemodal}
\end{frame}
```

- **Built-in TikZ styles (`theme/components.sty`):** `cookie node`, `cookie accent node`, `cookie arrow`, `invisible`, `muted`, `visible on=<spec>`, `hidden on=<spec>`, `muted on=<spec>`, `unmuted on=<spec>`, `alt=<spec>{then}{else}`.
- **Inline micro-helpers (`theme/components.sty`):** `\cookiekicker{...}`, `\cookiebadge{...}`, `\cookieseparator`, `\cookiecheck`, `\cookiecross`, `\cookiepenguin[scale=.4]`.
  - *Tip:* If placing `\cookiepenguin` inside another `tikzpicture` node, pre-render it once in the preamble via `\newsavebox{\myPenguin}\savebox{\myPenguin}{\cookiepenguin[scale=.31]}` and use `\usebox{\myPenguin}` to avoid nested `tikzpicture` issues.

---

## 8. Code Listings & Algorithms (`theme/code.sty`)

> **Rule:** Always pass `[fragile]` to any `\begin{frame}[fragile]{...}` containing `cookiecode`, `lstlisting`, `minted`, or `\verb`.

```latex
% Split slide: code box on left, explanation + badges on right
\begin{frame}[fragile]{Code example}
  \begin{columns}[T,onlytextwidth]
    \column{.54\textwidth}
      \begin{cookiecode}[title=Vector square]{C}
void square4(float *x) {
  for (int i = 0; i < 4; ++i) x[i] *= x[i];
}
      \end{cookiecode}
    \column{.42\textwidth}
      \begin{block}{Highlights}
        \begin{itemize}
          \item Uses `listings` (no `--shell-escape`).
          \item Supports any `tcolorbox` key (`title=...`).
        \end{itemize}
      \end{block}
      \cookiebadge{listings} \hspace{.25em} \cookiebadge{Noto Mono}
  \end{columns}
\end{frame}
```
- Standalone listings: `\lstset{style=cookie}` (framed, tinted) or `style=cookiebare` (frameless).
- Algorithms (`algorithm2e` pre-configured with `ruled`, `vlined`, `linesnumbered`, localized caption name (`Algoritmo` vs `Algorithm` via `\cookiealgoname`/`\cookiealgolistname`) and `\KwIn`/`\KwOut` (`Entrada`/`Saída` vs `Input`/`Output` via `\cookiealgoinput`/`\cookiealgooutput`), keeping pseudocode keywords in English, with themed keywords/comments/line numbers):

```latex
\begin{frame}{Algorithm example}{Readable line numbers and inline comments}
  \begin{algorithm}[H]
    \caption{Projected gradient descent}
    \KwIn{Objective $f$, set $C$, initial $x_0$, step sizes $\eta_t$}
    \KwOut{Approximate minimizer $x_t$}
    \For{$t = 0,1,\ldots,T-1$}{
      $g_t \leftarrow \nabla f(x_t)$\tcp*{gradient}
      $x_{t+1} \leftarrow \Pi_C(x_t - \eta_t g_t)$\;
    }
    \Return $x_T$\;
  \end{algorithm}
\end{frame}
```

---

## 9. Speaker Notes & Citations

```latex
% Speaker notes inside any frame (switch notes=second|show|only in \usetheme)
% Use optional \cookienotescript[<heading>]{...} and \cookienotehint[<heading>]{...}
% for structured speaking scripts vs. timing/Q&A cues (compact ~8pt body, bilingual defaults).
\begin{frame}{Results summary}
  Audience content here.
  \note{
    \cookienotescript{Walk through the ablation table before stating the gain.}
    \cookienotehint{Spend 45s here; emphasize row 3 if asked about overhead.}
  }
\end{frame}

% Citations (BibLaTeX + Biber configured in sections/00-definitions.tex)
Prior work builds on Beamer \parencite{tantau2025} and Metropolis \parencite{metropolis}.

% References frame (usually in sections/10-references.tex)
\begin{frame}[allowframebreaks]{References}
  \printbibliography[heading=none]
\end{frame}
```

---

## 10. Color Palette & Centralized Font Reference

### Colors (`theme/colortheme.sty`)
| Name | Hex / Value | Usage |
|---|---|---|
| `cookieInk` | `#20242E` | Primary dark text / dark-mode background |
| `cookiePaper` | `#FBFAF7` | Warm off-white light-mode background |
| `cookieAccent` | dynamic (`#2D68F0` default) | Active accent color (`accent=...`) |
| `cookieMuted` | `#717784` | Subtitles, footline, secondary labels |
| `cookieLine` | `#DADDE4` | Dividers, borders, progress bar track |
| `cookieSoft` | `#F0F2F6` | Footline, card & quote fills |
| `cookieAlert` | `#CF3F4F` | Alert blocks, `\cookiecross` |
| `cookieExample` | `#27845F` | Example blocks, `\cookiecheck`, code strings |
| `cookieWarm` | `#F2A900` | Warm highlight, mascot accents |
| `cookieTheorem` | `#6757C8` | Theorem block tint |

### Centralized Font Sizes (`theme/fonttheme.sty`)
Edit defaults in `theme/fonttheme.sty` or override per deck in `sections/00-definitions.tex` with `\setbeamerfont{<token>}{size=\fontsize{pt}{lead},series=...}`:

| Area | Token (`\setbeamerfont{...}`) | Default Size / Weight |
|---|---|---|
| **Content** | `normal text` / `frametitle` / `framesubtitle` / `number rail` | `11.8/14.4` · `17/20 bold` · `9.5/12` · `17/20 bold` |
| **Content** | `cookie kicker` / `cookie badge` / `cookie kpi {value,label}` | `7.5/9 bold` · `\scriptsize bold` · `14/17 bold` · `7.5/9.5` |
| **Content** | `cookie quote` / `cookie quote author` / `cookie listing` | `16/21 italic` · `\small bold` · `\ttfamily\small` |
| **Content** | `note page` / `cookie note {kicker,title,meta}` | `\small` · `6/7.5 bold` · `11/13 bold` · `8/9.5` |
| **Content** | `cookie note section {kicker,body}` | `6/7.5 bold` · `8/10.2` |
| **Content** | `caption` / `block title` | `\scriptsize` · `bold` |
| **Title Page** | `title` / `subtitle` / `date` | `27/31 bold` · `11.4/15` · `\small` |
| **Title Authors** | `cookie title author 1 {name,email,institute}` | `11.5/13.5 bold` · `9.5/11.5` · `9.5/11.5` |
| **Title Authors** | `cookie title author 2 {name,email,institute}` | `11/13 bold` · `9/11` · `9/11` |
| **Title Authors** | `cookie title author 4 {name,email,institute}` (3–4 authors) | `10/12 bold` · `8.2/10` · `8.2/10` |
| **Title Authors** | `cookie title author 5 {name,email,institute}` (5+ authors) | `9/10.8 bold` · `7.5/9` · `7.5/9` |
| **Agenda** | `cookie agenda {watermark,kicker,title}` | `86/86 bold` · `7.5/9 bold` · `31/35 bold` |
| **Agenda TOC** | `cookie agenda {section,section number,subsection,subsection number}` | `9.3/11 bold` · `12/13.2 bold` · `8.3/10` · `7.7/9 bold` |
| **Dividers** | `section title` / `cookie section number` | `27/31 bold` · `46/46 bold` |
| **Dividers** | `subsection title` / `cookie subsection {kicker,counter,watermark}` | `22/26 bold` · `7.5/9 bold` · `6.8/8 bold` · `58/58 bold` |
| **Footline** | `footline` / `footline number` | `6.8/8` · `7.2/8.4 bold` |
| **Closing** | `standout` / `cookie closing text` / `cookie closing qr label` | `29/34 bold` · `\Large` · `7.2/9` |
| **Closing Authors** | `cookie closing author {1,2,4,5} {name,email,institute}` | Mirrors Title Authors (`11.5` → `11` → `10` → `9pt` names) |

---

## 11. Common Customizations & Strict Guardrails

### Where to Customize Theme Internals
- **Change font sizes or families:** `theme/fonttheme.sty`.
- **Change brand palette or dark mode colors:** `theme/colortheme.sty`.
- **Change built-in language or labels (Agenda kicker/title/watermark, section divider, notes kickers, algorithm caption/`\KwIn`/`\KwOut`, closing defaults):** use `lang=pt|en` in `\usetheme` / `\cookieset` and/or `\cookieagendakicker`, `\cookieagendatitle`, `\cookieagendawatermark`, `\cookiesectionlabel`, `\cookienoteslabel`, `\cookienotescriptlabel`, `\cookienotehintlabel`, `\cookiealgoname`, `\cookiealgolistname`, `\cookiealgoinput`, `\cookiealgooutput` in `sections/00-definitions.tex`.
- **Replace or hide the closing slide mascot:** call `\cookieclosinggraphic{...}` (image or TikZ) or `\cookieclosinggraphic{}` (empty) in `sections/00-definitions.tex`.
- **Change footline / header / progress bar geometry:** `theme/outertheme.sty`.
- **Add new slide content:** edit `sections/01-*.tex` .. `10-references.tex` (imported by `demo.tex`); keep preamble config in `sections/00-definitions.tex`.

### Guardrails for LLMs
1. **Always use `[fragile]`** on frames with `cookiecode`, `lstlisting`, `minted`, or `\verb`.
2. **Always use `\cookieaddauthor`** for authors in `sections/00-definitions.tex`; do not mix it with `\author`/`\cookieemail`/`\institute`/`\cookieuni`.
3. **Never hardcode `\fontsize`** inside slides or `.sty` templates—adjust or override `\setbeamerfont{...}` in `theme/fonttheme.sty`.
4. **Never nest `tikzpicture` directly** (e.g., `\cookiepenguin` inside a TikZ node)—wrap it in a `\savebox` first.
5. **Use standard Beamer block syntax** (`\begin{block}{Title}`, curly braces—never `[Title]`).
6. **Keep `babel` to installed locales** (`main=brazilian, english`; do not add `polish`).
7. **Always compile with `latexmk demo.tex`** (LuaLaTeX + Biber), never `pdflatex`.
