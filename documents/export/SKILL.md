---
name: document-export
description: Convert documents with pandoc to HTML, Word, PDF, ODT, or EPUB, and back to Markdown.
---

# Skill: document export

For turning a document into another format: Markdown (or HTML, Word,
ODT, reStructuredText, LaTeX…) into a self-contained HTML page, a Word
`.docx`, a PDF, ODT or EPUB — one file or a whole folder of them. Works in
any project folder.

## Ground rules

- The tool is **pandoc**. Never write a converter of your own — no Python
  or Node "Markdown to HTML generator", no hand-made template, no script
  saved into the project to do pandoc's job. If pandoc cannot be had, say
  so and stop (see below); a half-made generator is worse than none.
- The source files are never changed. Output goes next to the source
  under the same name with the new extension, unless the user named a
  place; an existing output of the same name is overwritten only when the
  user asked for a re-export.
- Run pandoc through `bash`, from the project folder, with paths quoted.

## 1. Make sure pandoc is there

1. `bash`: `pandoc --version` (for PDF also `typst --version`).
2. Missing → call `install` with `pandoc` (and `typst` for PDF). The user
   is asked before anything is installed. Never `brew install` it with
   `bash`.
3. If the user declines, or the install fails: tell them in one sentence
   what is missing and how to get it (`brew install pandoc`), and stop the
   export. Do not fall back to a converter of your own.

## 2. Convert

Pick the command by the output the user wants. Always `--standalone`, and
a title from the first heading when the source has no metadata
(`--metadata title="…"`), or pandoc warns and leaves the `<title>` empty.

- **HTML, one file that opens anywhere** (images, CSS inlined):
  `pandoc in.md -s --embed-resources --toc --metadata title="T" -o in.html`
  For a nicer page add `--css style.css` only if the user gave one or the
  project has one; the embedded default is readable as it is. Math:
  `--mathml`. Code is highlighted by default (`--highlight-style=tango`).
- **HTML to read and search** — a report, an analysis, anything long the
  user will look things up in: the page above with a contents column on
  the left and a search box over it (any case, diacritics ignored, Enter
  for the next match). Write the block below, as it is, to
  `.wident/export/search.html` with `write` (once; it is the same every
  time), then add `--toc --toc-depth=3
--include-after-body=.wident/export/search.html` to the HTML command.
  Never write another search page or script of your own.
- **Word**: `pandoc in.md -o in.docx`. A house style: `--reference-doc
template.docx` when the user has one.
- **PDF**: `pandoc in.md --pdf-engine=typst -o in.pdf`. If typst is not
  wanted, export HTML and say it can be printed to PDF from the browser.
- **ODT / EPUB**: `-o in.odt`, `-o in.epub` (`--metadata title=` needed).
- **Into Markdown** (from .docx, .html, .odt):
  `pandoc in.docx -t gfm --extract-media=media -o in.md`.
- **A folder**: one pandoc call per file in a single `bash` loop, e.g.
  `for f in docs/*.md; do pandoc "$f" -s --embed-resources -o "${f%.md}.html"; done`
  — or several inputs into one output when the user wants one document
  (`pandoc a.md b.md c.md -s --toc -o all.html`, in the order they asked).

Relative image paths resolve from where pandoc runs: run it from the
source's folder or pass `--resource-path` with that folder.

## 3. Check and report

- Read pandoc's warnings: a missing image or an unknown option is in
  them. Fix and run again once; do not loop.
- Confirm the file exists and is not empty (`ls -l`). For HTML, `grep -c
'<img' out.html` against the images in the source tells whether they
  were embedded.
- Report the path of each file written and the command used, so the user
  can run it again.

## The search block

```html
<style>
  #TOC {
    position: fixed;
    top: 0;
    left: 0;
    bottom: 0;
    width: 17rem;
    overflow: auto;
    padding: 4rem 1rem 1rem;
    border-right: 1px solid #ddd;
    background: #fafafa;
    font-size: 0.9rem;
  }
  #TOC ul {
    padding-left: 1rem;
  }
  body {
    margin-left: 19rem !important;
    max-width: 60rem;
  }
  #find {
    position: fixed;
    top: 0;
    left: 0;
    width: 17rem;
    padding: 0.6rem 1rem;
    background: #fafafa;
    border-bottom: 1px solid #ddd;
    z-index: 2;
    box-sizing: border-box;
  }
  #find input {
    width: 100%;
    box-sizing: border-box;
    padding: 0.3rem;
  }
  #find small {
    color: #666;
  }
  mark.hit {
    background: #ffe066;
    color: #000;
  }
  mark.hit.now {
    background: #ff9f1c;
  }
  @media (prefers-color-scheme: dark) {
    #TOC,
    #find {
      background: #1e1e1e;
      border-color: #444;
    }
    #find small {
      color: #aaa;
    }
  }
  @media (max-width: 800px) {
    #TOC {
      position: static;
      width: auto;
      border: 0;
      padding: 1rem 0;
    }
    body {
      margin-left: auto !important;
    }
    #find {
      position: sticky;
      width: auto;
    }
  }
</style>
<div id="find">
  <input
    type="search"
    placeholder="Search"
    aria-label="Search"
  /><small></small>
</div>
<script>
  (function () {
    var box = document.querySelector("#find input"),
      info = document.querySelector("#find small"),
      hits = [],
      now = -1;
    function clear() {
      hits.forEach(function (m) {
        var p = m.parentNode;
        p.replaceChild(document.createTextNode(m.textContent), m);
        p.normalize();
      });
      hits = [];
      now = -1;
    }
    function fold(s) {
      return s.normalize("NFD").replace(/[̀-ͯ]/g, "").toLowerCase();
    }
    function find(q) {
      clear();
      q = fold(q.trim());
      if (q.length < 2) {
        info.textContent = "";
        return;
      }
      var walk = document.createTreeWalker(
        document.body,
        NodeFilter.SHOW_TEXT,
        {
          acceptNode: function (n) {
            var e = n.parentNode;
            if (!e || e.closest("#find,#TOC,script,style"))
              return NodeFilter.FILTER_REJECT;
            return fold(n.nodeValue).indexOf(q) >= 0
              ? NodeFilter.FILTER_ACCEPT
              : NodeFilter.FILTER_REJECT;
          },
        },
      );
      var nodes = [];
      while (walk.nextNode()) nodes.push(walk.currentNode);
      nodes.forEach(function (n) {
        var text = n.nodeValue,
          f = fold(text),
          at = 0,
          i,
          frag = document.createDocumentFragment();
        while ((i = f.indexOf(q, at)) >= 0) {
          frag.appendChild(document.createTextNode(text.slice(at, i)));
          var m = document.createElement("mark");
          m.className = "hit";
          m.textContent = text.slice(i, i + q.length);
          frag.appendChild(m);
          hits.push(m);
          at = i + q.length;
        }
        frag.appendChild(document.createTextNode(text.slice(at)));
        n.parentNode.replaceChild(frag, n);
      });
      go(0);
    }
    function go(i) {
      if (!hits.length) {
        info.textContent = box.value.trim().length < 2 ? "" : "0";
        return;
      }
      if (now >= 0) hits[now].classList.remove("now");
      now = (i + hits.length) % hits.length;
      hits[now].classList.add("now");
      hits[now].scrollIntoView({ block: "center" });
      info.textContent = now + 1 + " / " + hits.length + " — Enter";
    }
    var t;
    box.addEventListener("input", function () {
      clearTimeout(t);
      t = setTimeout(function () {
        find(box.value);
      }, 200);
    });
    box.addEventListener("keydown", function (e) {
      if (e.key === "Enter") {
        e.preventDefault();
        go(now + (e.shiftKey ? -1 : 1));
      }
    });
  })();
</script>
```
