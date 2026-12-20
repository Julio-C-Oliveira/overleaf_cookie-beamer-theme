# Cookie Beamer

**Cookie** is a standalone, LuaLaTeX-first Beamer theme. It keeps the
asymmetric, numbered visual language of `awesome-beamer`, while adopting the
low-noise configuration habits people like in Metropolis: optional progress
bars, section pages, compact blocks, predictable options, and useful defaults
for technical slides.

![Cookie demo preview](cookie-demo-preview.png)

## Quick start

Cookie is a modular Beamer theme (`beamerthemecookie.sty` plus the `theme/`
folder). There is no package installer, scaffold, or Cookie-specific CLI; clone
the repository directly or copy `beamerthemecookie.sty` and `theme/` beside the
Beamer document that uses it:

```sh
git clone https://github.com/Julio-C-Oliveira/overleaf_cookie-beamer-theme.git my-talk
cd my-talk
```

If this repository is already cloned locally, copying the entry point and
`theme/` folder into another presentation works too:

```sh
cp /path/to/overleaf_cookie-beamer-theme/beamerthemecookie.sty .
cp -r /path/to/overleaf_cookie-beamer-theme/theme .
```

Then write your deck:

```tex
\documentclass[aspectratio=169]{beamer}

\definecolor{myaccent}{HTML}{356AE6}
\usetheme[
  accent=myaccent,
  progressbar=foot,
  sectionpage=progressbar,
  subsectionpage=progressbar,
  numbering=fraction,
  block=fill
]{cookie}

\title{My talk}
\author{My name}
\date{\today}

\begin{document}
\maketitle

\section{First section}
\subsection{First idea}
\begin{frame}{A frame title}{A subtitle that clears the divider}
  Hello, cookie.
\end{frame}
\end{document}
```

Build the deck with LuaLaTeX. `latexmk` is convenient because it reruns TeX and
Biber when references, frame counts, or bibliography data change:

```sh
latexmk -lualatex my-talk.tex
```

Inside this repository, `.latexmkrc` already selects LuaLaTeX and Biber for the
demo, so `latexmk demo.tex` rebuilds `demo.pdf`.

## Theme options

| Option | Values | Default |
|---|---|---|
| `accent` | any defined `xcolor` color | `cookieAccentDefault` |
| `progressbar` | `none`, `head`, `frametitle`, `foot` | `foot` |
| `sectionpage` | `none`, `simple`, `progressbar` | `progressbar` |
| `subsectionpage` | `none`, `simple`, `progressbar` | `none` |
| `numbering` | `none`, `counter`, `fraction` | `fraction` |
| `numberrail` | `none`, `section`, `subsection` | `subsection` |
| `numberrailcolor` | `muted`, `accent` | `muted` |
| `block` | `transparent`, `fill` | `fill` |
| `background` | `light`, `dark` | `light` |
| `titleformat` | `regular`, `smallcaps`, `allcaps` | `regular` |
| `fonts` | `auto`, `none` | `auto` |
| `mathfonts` | `libertinus`, `none` | `libertinus` |
| `toc` | `none`, `aftertitle` | `none` |
| `closing` | `none`, `contact` | `none` |
| `covered` | `invisible`, `transparent` | `invisible` |
| `notes` | `hide`, `show`, `second`, `only` | `hide` |
| `lang` | `pt`, `en` | `pt` |

`coloraccent=<color>` is accepted as an alias for `accent=<color>`. `portuguese` and `english` are accepted as aliases for `lang=pt` and `lang=en`.

The structural number rail uses dimmed accent colors by default so values such
as `1.1` support the title instead of competing with it. Use
`numberrailcolor=accent` for a brighter accent treatment.

The progress subsection page reports the current subsection and the number of
subsections in its section. Run LuaLaTeX twice after changing the section
structure; `latexmk` handles this automatically.

## Language and internal labels

Built-in labels default to Portuguese (`lang=pt`) and switch to English with
`lang=en` (or mid-deck via `\cookieset{lang=en}`). Every label can also be
overridden individually in the preamble:

```tex
\cookieagendakicker{ROTEIRO}            % default: ROTEIRO (pt) / ROADMAP (en)
\cookieagendatitle{Agenda}              % default: Agenda
\cookieagendawatermark{UFPA}            % set empty {} to hide the watermark
\cookiesectionlabel{SEÇÃO}              % default: SEÇÃO (pt) / SECTION (en)
\cookienoteslabel{Notas do apresentador}% default: Notas do apresentador (pt) / Speaker notes (en)
\cookienotescriptlabel{Roteiro de fala} % default: Roteiro de fala (pt) / Speaking script (en)
\cookienotehintlabel{Observações}       % default: Observações (pt) / Notes & cues (en)
\cookiealgoname{Algoritmo}              % default: Algoritmo (pt) / Algorithm (en)
\cookiealgolistname{Lista de Algoritmos}% default: Lista de Algoritmos (pt) / List of Algorithms (en)
\cookiealgoinput{Entrada}               % default: Entrada (pt) / Input (en)
\cookiealgooutput{Saída}                % default: Saída (pt) / Output (en)
```

Closing-slide defaults (`\cookieclosingtitle`, `\cookieclosingtext`, and
`\cookieclosingqrlabel`) also follow `lang` (`Obrigado` / `Perguntas?` /
`Escaneie para os slides` vs. `Thank you` / `Questions?` / `Scan for the
slides`) whenever not set explicitly.

## LuaLaTeX and fonts

With `fonts=auto`, Cookie selects installed Noto fonts when available:

1. Noto Sans for main text and sans text.
2. Noto Sans Mono for code and monospaced text.
3. TeX Gyre Heros / DejaVu Sans Mono as fallbacks.

With `mathfonts=libertinus`, Cookie loads `unicode-math` and uses Libertinus
Math when available. Text remains in Noto; the Libertinus setup is math-only.
Use `mathfonts=none` before loading a custom math package yourself.

No fonts are bundled. To use your own setup, choose `fonts=none` and load
`fontspec` yourself:

```tex
\usetheme[fonts=none]{cookie}
\usepackage{fontspec}
\setmainfont{Your Text Font}
\setsansfont{Your Sans Font}
\setmonofont{Your Mono Font}
```

All font families and per-element font sizes (title page, multi-author grids,
agenda, section dividers, footline, closing slide, and listings) are
centralized in `theme/fonttheme.sty`. Edit that file directly or override any
`\setbeamerfont{cookie ...}` entry after `\usetheme[...]{cookie}`.

## Authors, metadata, title images, and the closing QR

For one or multiple authors with individual emails and institutions, register
each author with `\cookieaddauthor`:

```tex
\cookieaddauthor[Mars]{SeniorMars}{seniormars@rice.edu}{Rice University}
\cookieaddauthor[Júlio]{Júlio C}{julio3.oliveir@gmail.com}{UFPA}

% Optional: override the automatically generated footline label
% \cookieshortauthor{Mars, Júlio \& Ana}

% Optional: reset the author list
% \cookieclearauthors
```

- `[Short Name]` is optional (defaults to the full name); `{email}` and
  `{institution}` may be left empty (`{}`).
- **Title & closing slides:** render a single column for 1 author or an
  adaptive 2-column grid for 2+ authors (with clickable `mailto:` links and
  progressive sizing for 2, 3–4, and 5+ authors).
- **Footline:** auto-generates `Author1` (1 author), `Author1 & Author2`
  (2 authors), or `Author1 et al.` (3+ authors), expanding the author slot
  automatically without overlapping the short title.
- **Compatibility:** if `\cookieaddauthor` is not called, standard `\author`,
  `\cookieemail`, `\institute`, and `\cookieuni` continue to work as before.

All extended title-page fields are optional and safe when empty:

```tex
\cookielocation{Your City}
\cookietagline{A short kicker above the title}
\cookietitleimage{assets/title-image.jpg}
```

`\cookietitleimage` clips an image into the colored title-page wedge. Standard
Beamer `\titlegraphic{...}` also works.

The closing slide can include contact details, the Cookie penguin, and an
optional clickable QR code:

```tex
\cookieclosingtitle{Thank you}
\cookieclosingtext{Questions?}
\cookieclosingqr{https://example.org/my-slides}
\cookieclosingqrlabel{Slides and source}
% Optional: replace or hide the default Cookie penguin on the closing slide
% \cookieclosinggraphic{\includegraphics[height=1.4cm]{assets/logo.png}}
% \cookieclosinggraphic{}
\makeclosing
```

Add `closing=contact` to insert the closing slide automatically. Cookie uses
`qrcode` when it is installed and falls back to a clickable URL otherwise. If
both `\cookieclosingqr` and `\cookieclosinggraphic{}` are empty, the left text
column expands automatically across the slide.

## Background images on ordinary frames

Use frame keys for a local, full-canvas background:

```tex
\begin{frame}[
  bgimage=assets/photo.jpg,
  bgfit=cover,
  bgoverlay=cookieInk,
  bgoverlayopacity=.56
]{A readable photo slide}
  Content goes here.
\end{frame}
```

Available frame keys:

| Key | Values / meaning |
|---|---|
| `bgimage` | image filename |
| `bgfit` | `cover`, `contain`, or `stretch` |
| `bgopacity` | image opacity from `0` to `1` |
| `bgoverlay` | any defined color |
| `bgoverlayopacity` | wash opacity from `0` to `1` |

The frame keys only draw the image and wash. For a dark photo slide, set local
text colors yourself:

```tex
{
\setbeamercolor{normal text}{fg=white,bg=}
\setbeamercolor{frametitle}{fg=white,bg=}
\begin{frame}[bgimage=assets/photo.jpg,bgoverlay=cookieInk,bgoverlayopacity=.56]{Title}
  \color{white}
  Content goes here.
\end{frame}
}
```

The settings reset after the frame. A global image is also available:

```tex
\cookiebackgroundimage{assets/photo.jpg}
% subsequent frames
\cookieclearbackgroundimage
```

## Components

Cookie uses ordinary Beamer components and adds a few small helpers:

```tex
\cookiekicker{Small uppercase label}
\cookiebadge{compact badge}
\cookieseparator
\cookiecheck
\cookiecross
\cookiepenguin[scale=.55]
```

A light card works well in columns (`halign=flush left` is enabled by default
to avoid stretched word spacing in narrow cards):

```tex
\begin{cookiecard}[title=Result]
  Compact supporting content.
\end{cookiecard}
```

For compact quantitative highlights (results, benchmarks, metrics), use
`\cookiekpi[<color>]{<kicker>}{<value>}{<caption>}` (color defaults to
`cookieAccent`; caption can be `{}`):

```tex
\cookiekpi{Throughput}{1.42\,M/s}{Peak sustained ingestion}
\cookiekpi[cookieExample]{Reduction}{-42\%}{vs. centralized baseline}
```

A themed `listings` code card requires no shell escape:

```tex
\begin{frame}[fragile]{Code}
  \begin{cookiecode}[title=Example]{C}
int square(int x) {
  return x * x;
}
  \end{cookiecode}
\end{frame}
```

For ordinary `lstlisting`, select the supplied style:

```tex
\lstset{style=cookie}
```

Algorithms use `algorithm2e` with Cookie's line numbers, keywords, captions,
and comments:

```tex
\begin{frame}{Algorithm}
  \begin{algorithm}[H]
    \caption{Projected gradient descent}
    \KwIn{Objective $f$, feasible set $C$, initial point $x_0$}
    \KwOut{Approximate minimizer $x_t$}
    \For{$t = 0,1,\ldots,T-1$}{
      $g_t \leftarrow \nabla f(x_t)$\tcp*{gradient}
      $x_{t+1} \leftarrow \Pi_C(x_t-\eta_t g_t)$\;
    }
    \Return $x_T$\;
  \end{algorithm}
\end{frame}
```

Cookie loads `algorithm2e` with `ruled`, `vlined`, and `linesnumbered` when it
is available. Load `algorithm2e` before the theme if a deck needs different
package options.

A quote card is intended for short transitions or a single load-bearing idea:

```tex
\begin{cookiequote}[Donald Knuth]
  Science is what we understand well enough to explain to a computer.
\end{cookiequote}
```

The `wide` environment gives diagrams and tables extra horizontal room:

```tex
\begin{wide}
  % wide content
\end{wide}
```

Three-column slides use standard Beamer layout and inherit Cookie's spacing:

```tex
\begin{columns}[T,onlytextwidth]
  \column{.29\textwidth} ...
  \column{.36\textwidth} ...
  \column{.29\textwidth} ...
\end{columns}
```

## Agenda, overlays, and animations

A reusable agenda frame is available independently of `toc=aftertitle`:

```tex
\makeagenda
\makeagenda[currentsection]
```

A Metropolis-style emphasis frame is available:

```tex
\begin{frame}[standout,noframenumbering]
  One idea per slide.
\end{frame}
```

Useful TikZ styles are included:

```tex
cookie node
cookie accent node
cookie arrow
visible on=<2->
muted on=<3>
```

Cookie includes a foreground modal compatible with old awesome-beamer slides:

```tex
\begin{modal}<3>[Key detail]
  This card appears on overlay 3.
\end{modal}
```

The explicit name `cookiemodal` is equivalent. Standard Beamer commands such as
`\pause`, `\only`, `\uncover`, `\onslide`, `onlyenv`, and item overlays work
unchanged. Two compact helpers are available:

```tex
\cookiereveal<2->{content}  % like \uncover, preserving space
\cookiefocus<3>{content}    % muted except on overlay 3
```

Choose `covered=transparent` to make ordinary covered material faintly visible.
The full demo includes an animated, three-layer system diagram whose geometry
stays fixed while the visual focus changes.

## Speaker notes

Cookie uses native Beamer `\note{...}` commands and adds a compact note page
layout with the header and a `0.18`-scale slide thumbnail aligned on the same
row, leaving maximum space for speaker notes. Header typography is centralized
in `theme/fonttheme.sty` (`cookie note kicker`, `cookie note title`,
`cookie note meta`, and `note page`), and the kicker text can be customized
with `\cookienoteslabel{...}`. Choose the output mode in the theme options:

```tex
\usetheme[notes=second]{cookie} % slide on the left, notes on the right
```

```tex
\begin{frame}{Main claim}
  The audience sees this.

  \note{
    \cookienotescript{Open with the motivating question and transition to the diagram.}
    \cookienotehint{Spend 45 seconds here; anticipate questions on latency.}
  }
\end{frame}
```

`\cookienotescript[<heading>]{...}` and `\cookienotehint[<heading>]{...}` use
compact dedicated typography (`cookie note section kicker` / `cookie note
section body` in `theme/fonttheme.sty`) and adapt their default headings to
`lang=pt|en`.

`notes=show` emits note pages after slides, `notes=only` emits only note pages,
and `notes=hide` creates the ordinary audience deck.

## Citations and bibliography

Cookie does not replace the standard bibliography stack. The demo uses
BibLaTeX and Biber:

```tex
\usepackage[backend=biber,style=authoryear]{biblatex}
\addbibresource{refs.bib}

% later
A cited claim \parencite{my-source}.

\begin{frame}[allowframebreaks]{References}
  \printbibliography[heading=none]
\end{frame}
```

The theme styles bibliography colors and markers while leaving citation style
and data ownership to BibLaTeX.

## Blocks and old decks

Cookie uses standard Beamer block syntax:

```tex
\begin{block}{Standard Beamer title}
  ...
\end{block}
```

When porting an awesome-beamer deck, replace `\begin{block}[Title]` with
`\begin{block}{Title}`. The same standard syntax applies to `alertblock` and
`exampleblock`. Beamer theorem environments such as `definition`, `theorem`,
and `proof` use related but distinct palettes. Proofs end with Cookie's accent
smiley QED when `tikzsymbols` is available.

## Moving from awesome-beamer

1. Copy `beamerthemecookie.sty` and the `theme/` folder into the project.
2. Remove the `awesome-beamer` and `smile` input-path/submodule setup.
3. Replace the theme line.

```tex
% Before
\usetheme[english,coloraccent=forest,secslide,subsecslide]{awesome}

% After
\usetheme[
  accent=forest,
  sectionpage=progressbar,
  subsectionpage=progressbar
]{cookie}
```

Compatibility aliases are retained for `english` (`lang=en`), `portuguese`
(`lang=pt`), `german`, `color`, `notoc`, `secslide`, `subsecslide`, and
`nonumbersinframetitle`. Cookie does not recreate
every general-purpose macro from `smile.sty`; load specialized packages and
TikZ libraries explicitly when a deck uses them.

## Files

- `beamerthemecookie.sty` - theme entry point (packages, options, and module loader).
- `theme/fonttheme.sty` - centralized font families and all `\setbeamerfont` sizes.
- `theme/colortheme.sty` - color palette, light/dark modes, and block colors.
- `theme/outertheme.sty` - margins, background images, progress bars, frametitle, footline, and note page.
- `theme/innertheme.sty` - metadata, multi-author registry/grids, lists, blocks, title page, agenda, section/subsection dividers, standout frames, and closing slide.
- `theme/components.sty` - reusable UI helpers (`cookiecard`, `cookiequote`, `cookiemodal`, `cookiebadge`, `cookiekicker`, `cookiepenguin`, TikZ overlay styles).
- `theme/code.sty` - `cookiecode`, `listings` styles, `algorithm2e`, and `minted` defaults.
- `demo.tex` / `sections/` / `demo.pdf` - modular demo presentation showcasing blocks, theorem/proof, math, code, overlays, system diagrams, quotes, notes source, citations, QR closing, three-column composition, and image backgrounds.
- `refs.bib` - bibliography data used by the demo.
- `assets/cookie-background.png` - demo image; replace it with your own.
- `.latexmkrc` - local demo builds with LuaLaTeX and Biber.

## License and credit

Cookie is released under the BSD 3-Clause License. Its visual direction and
migration interface are based in part on Lukas Pietzschmann's
`awesome-beamer`, also BSD-3-Clause. Metropolis inspired the option surface and
progress-bar approach. See `LICENSE` for notices.
