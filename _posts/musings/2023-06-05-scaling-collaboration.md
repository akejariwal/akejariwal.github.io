---
layout: post
title: "Scaling Collaboration"
date: 2023-06-05
description: "Every so often, one reads something and feels <em>“Hmmm. This seems very similar to what X wrote in
              Y”</em>, where Y can be a book, paper, a blog post, a news article or some such. For some careers,
              writing is core to their earning bread-and-butter; consequently, content overlap is unavoidable across
              different writings. Having said that, it gets a bit annoying (and feels quite inefficient) when this
              happens on a routine basis. In my experience, this is indeed the case when reading news articles or
              technical/management pieces. Citations, while absolutely necessary, in their current formats do not help
              with minimizing content duplication, which in turn exacerbates the content deluge. To this end, I have
              penned my musings on the subject thus far.
              \n\nThanks to <a href='https://www.linkedin.com/in/bikashsharma/' target='_blank'
              rel='noopener'>Bikash</a>, <a href='https://www.linkedin.com/in/nikhil-johri/' target='_blank'
              rel='noopener'>Nikhil</a>, <a href='https://www.linkedin.com/in/yassarazam/' target='_blank'
              rel='noopener'>Yassar</a>, <a href='https://www.linkedin.com/in/eduard-tyantov-9924a6a8/'
              target='_blank' rel='noopener'>Eduard</a> for providing feedback."
categories: [musings, collaboration, publishing]
author: Arun Kejariwal
last_modified_at: 2026-12-13
---

<p class="tight wrap-host"><span class="fig-drop-r" aria-hidden="true"></span><span class="fig-float-right" id="fig-arxiv"><a class="plot-zoom" href="{{ site.baseurl }}/assets/images/musings/scaling-collaboration_arxiv-submissions.png" aria-label="Enlarge the figure"><img src="{{ site.baseurl }}/assets/images/musings/scaling-collaboration_arxiv-submissions.png" width="3840" height="2688" alt="Monthly arXiv submissions from January 2014 to March 2023: computer science rises from about 1,000-1,400 a month to about 7,000, overtaking mathematics in 2018; mathematics grows slowly from about 2,100 to 3,500; statistics stays below 700." decoding="async"></a></span>A few years back there was a wide boycott of a, then new, Nature journal <span class="cites">[<a class="cite" href="https://www.science.org/content/article/why-are-ai-researchers-boycotting-new-nature-journal-and-shunning-others" title="Why are AI researchers boycotting a new Nature journal—and shunning others? (Science, 2018)" target="_blank" rel="noopener">1</a>]</span> and a case was made for open publishing. In recent years, I have seen the low acceptance rates (which instituted artificial scarcity and consequently a false sense of prestige) at premier conferences been done away with. Many forums have embraced the poster format, which facilitates a much wider discussion of ideas than oral presentations within a fixed schedule. Personally, I am a big fan of <a href="https://arxiv.org/" title="arXiv" target="_blank" rel="noopener">arxiv</a> - it helps to solicit early feedback, does away with conference deadlines etc. (Of course, there are legitimate concerns around volume, as exemplified by the plot - esp. in the case of computer science - on the right <span class="cites">[<a href="https://info.arxiv.org/about/reports/submission_category_by_year.html" title="arXiv: submissions by category" target="_blank" rel="noopener">source</a>]</span>, the quality, ballooning of paper lengths<sup class="nref"><a aria-label="Note 1: page limits" href="#note-pagelimit" title="Note 1">1</a></sup> etc. Having said that, as it has been called out for long, only the ones with substance would stand the <em>Test of Time</em>. Right?)</p>

<p class="indent">Ensuring that one is <em>“truly”</em> advancing the state-of-the-art, not reinventing the wheel, calls for having a good grasp of prior work.</p>

<p class="santayana"><span class="sq"><em>"Those who cannot remember the past are condemned to repeat it."</em><span class="attr"><em>--George Santayana, The Life of Reason, 1905.</em></span></span></p>

<p class="indent">Now, how would a new grad - actually, it applies for seasoned researchers as well from a keeping abreast with the state-of-the-art perspective - ramp up given the accelerated publishing? Until a few years back (and even now, it’s not that uncommon), most papers referenced only recent work, very few cited prior work that is &gt;=20 yrs old. Despite some conferences exempting references from the page limits, still, in my observation, discussion of prior work has low coverage. To this end, surveys/<wbr>tutorials are helpful. The following are some example forums: <a href="https://dl.acm.org/journal/csur" title="ACM Computing Surveys" target="_blank" rel="noopener">ACM Computing Surveys</a>, <a href="https://proceedingsoftheieee.ieee.org/" title="Proceedings of the IEEE" target="_blank" rel="noopener">Proceedings of the IEEE</a>, <a href="https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=85" title="IEEE Annals of the History of Computing" target="_blank" rel="noopener">IEEE Annals of the History of Computing</a>, <a href="https://jair.org/index.php/jair/surveypapers" title="JAIR: survey papers" target="_blank" rel="noopener">JAIR (Surveys)</a>, <a href="https://imstat.org/journals-and-publications/annals-of-statistics/" title="The Annals of Statistics (IMS)" target="_blank" rel="noopener">Annals of Statistics</a>. As much as these are helpful, these get out-of-date pretty fast and many end up being mere regurgitations and lack synthesis of a higher level view. As much as there’s an increasing trend to include the URL of the cited work in the references (still, most limited to blogs, websites and the like, not so much to the PDF themselves<sup class="nref"><a aria-label="Note 2: PDFs behind paywalls" href="#note-paywall" title="Note 2">2</a></sup>), it’s still inefficient. Broadly, in my experience, inefficiencies are twofold:</p>

<ul class="pdf-list"><li><span class="tag"><em>[Reading inefficiency]</em></span> The current flow is something like:<br>❶ Clicking a reference in the body of the paper takes the reader to the corresponding citation in the <em>References</em> section (this assumes that hyperref is enabled in the PDF) → ❷ Click on the URL (assuming it’s baked in the reference and the URL is still valid) → ❸ Search for the appropriate section in the target PDF<ul><li>A few ideas worth exploring (the underlying assumption being that, for the foreseeable future, PDF will continue be the format for publishing research; arguably, moving to Wikipedia model would be better)<ul><li>Akin to Google Docs, extend support for bookmarks (/anchor tags) in an URL to a PDF. This would help obviate the need for ❸ above. Leveraging tools such as <a href="https://github.com/pymupdf/PyMuPDF" title="PyMuPDF on GitHub" target="_blank" rel="noopener"><code class="mono">PyMuPDF</code></a> or some such to this end may help. When a PDF is not available, a stopgap could be to include (sub-) section number when citing the relevant prior work(s); for example, when using <code class="mono">bibtex</code>, see <a href="https://tex.stackexchange.com/questions/226561/how-to-refer-to-section-numbers-in-a-citation-call-out" title="How to refer to section numbers in a citation call-out (TeX Stack Exchange)" target="_blank" rel="noopener">this</a> or when using <code class="mono">biblatex</code>, see <a href="https://www.overleaf.com/learn/latex/Articles/Getting_started_with_BibLaTeX#:~:text=The%20citation%20commands%20have%20also,the%20end%20of%20the%20citation." title="Getting started with BibLaTeX (Overleaf)" target="_blank" rel="noopener">this</a>. Infact, I would argue that this should be a required field in every <code class="mono">.bib</code> file. Else, it becomes very cumbersome for a reader to comb through tens/<wbr>hundreds of pages of a paper (growing length of papers is exemplified by <a href="https://arxiv.org/pdf/2106.06020.pdf" title="Coordinate Independent Convolutional Networks: Isometry and Gauge Equivariant Convolutions on Riemannian Manifolds (arXiv:2106.06020, PDF)" target="_blank" rel="noopener">this</a>, <a href="https://openreview.net/pdf?id=O-6Pm_d_Q-" title="A paper on OpenReview (PDF)" target="_blank" rel="noopener">this</a>, <a href="https://arxiv.org/pdf/2204.02311.pdf" title="PaLM: Scaling Language Modeling with Pathways (arXiv:2204.02311, PDF)" target="_blank" rel="noopener">this</a>, <a href="https://arxiv.org/pdf/2108.07258.pdf" title="On the Opportunities and Risks of Foundation Models (arXiv:2108.07258, PDF)" target="_blank" rel="noopener">this</a>, <a href="https://cdn.openai.com/papers/gpt-4.pdf" title="GPT-4 Technical Report (OpenAI, PDF)" target="_blank" rel="noopener">this</a>, <a href="https://ai.google/static/documents/palm2techreport.pdf" title="PaLM 2 Technical Report (Google, PDF)" target="_blank" rel="noopener">this</a>, <a href="https://arxiv.org/pdf/2303.12712.pdf" title="Sparks of Artificial General Intelligence: Early experiments with GPT-4 (arXiv:2303.12712, PDF)" target="_blank" rel="noopener">this</a>) to find the relevant data/<wbr>discussion. In practice, it’s worse owing to the growing list of references in papers published as we speak and in the future.</li><li>Akin to blogs, have a reference in the body of a paper map directly to the corresponding doc on the WWW - be it <a href="https://dl.acm.org/" title="ACM Digital Library" target="_blank" rel="noopener">ACM</a>, <a href="https://ieeexplore.ieee.org/Xplore/home.jsp" title="IEEE Xplore" target="_blank" rel="noopener">IEEE</a>, <a href="http://jstor.org/" title="JSTOR" target="_blank" rel="noopener">JSTOR</a>, <a href="https://nature.com/" title="Nature" target="_blank" rel="noopener">Nature</a>, arxiv, or the like - akin to this doc.<sup class="nref"><a aria-label="Note 3: very dated prior work" href="#note-dated" title="Note 3">3</a></sup> This would help mask step ❷ above.</li><li>The north star, which would eliminate ❶ above, would be to have the ability the embed the relevant content from a reference in the doc being written, akin to how some blogs embed tweets instead of copy-pasting.</li></ul></li></ul><p class="in-li">Most companies I have worked at have had an email based culture - meaning, email was the medium for communication and collaboration. In my view, it is very inefficient on many fronts - poor search, lack of threaded conversations, lack of x-linking across emails. To this end, I love Meta’s <a href="https://work.workplace.com/company_creation" title="Workplace from Meta" target="_blank" rel="noopener">Workplace</a> product. Having used it for a while, while not being perfect either (for instance, as of now, it does not support bookmarks), it does not have the aforementioned limitations. It has been fantastic to share one’s learnings and engage in follow-ups as threaded conversations, as comments, on posts and notes. Of course, akin to the WWW, one can x-link other posts/<wbr>notes and docs. Anchor links to comments are supported - this obviates the need to search all the comments.</p></li><li class="wrap-host"><span class="fig-drop-r" aria-hidden="true"></span><span class="fig-float-right" id="fig-tree"><a class="plot-zoom" href="{{ site.baseurl }}/assets/images/musings/scaling-collaboration_llm-evolutionary-tree.jpg" aria-label="Enlarge the figure"><img src="{{ site.baseurl }}/assets/images/musings/scaling-collaboration_llm-evolutionary-tree.jpg" width="3840" height="3100" loading="lazy" alt="The evolutionary tree of modern large language models (2018-2023), from Yang et al.’s LLMsPracticalGuide: three branches grow from word embeddings (Word2Vec, GloVe, FastText) - encoder-only models such as BERT (pink), encoder-decoder models such as T5 (green) and decoder-only models such as the GPT series, LLaMA, PaLM and Claude (blue) - with open- and closed-source models marked, and a bar chart of models per organisation." decoding="async"></a><span class="fig-hint">Click on the figure to zoom in.</span></span><span class="tag"><em>[Content inefficiency]</em></span> There’s a lot of repetition of discussion of prior work across papers, blogs, articles. Likewise, given a problem statement, the Motivation/<wbr>Background section is repetitive across different publications. The inefficiency would, if anything, exacerbate as growth in online content accelerates, fueled by AI.<sup class="nref"><a aria-label="Note 4: the explosion of Transformer models" href="#note-transformers" title="Note 4">4</a></sup> Rapid progress in LLMs in the recent years (refer to the figure on the right, borrowed from <a href="https://github.com/Mooler0410/LLMsPracticalGuide" title="LLMsPracticalGuide on GitHub (the LLM evolutionary tree)" target="_blank" rel="noopener">here</a>) and on other fronts, for instance, creator side as exemplified by <a href="https://stablediffusionweb.com/" title="Stable Diffusion" target="_blank" rel="noopener">Stable Diffusion</a>, <a href="https://www.midjourney.com/app/" title="Midjourney" target="_blank" rel="noopener">Midjourney</a>, <a href="https://openai.com/product/dall-e-2" title="DALL·E 2 (OpenAI)" target="_blank" rel="noopener">DALL-E 2</a>, <a href="https://makeavideo.studio/" title="Make-A-Video (Meta AI)" target="_blank" rel="noopener">Make-A-Video</a> or on the product such as <a href="https://blog.google/products/search/generative-ai-search/" title="Generative AI in Search (Google, 2023)" target="_blank" rel="noopener">search</a>, <a href="https://sites.research.google/med-palm/" title="Med-PaLM (Google Research)" target="_blank" rel="noopener">medicine</a>, would all supercharge the content explosion and the associated consumption inefficiency.<p class="in-li indent">Following a Wikipedia model would be much better. Version control and explicit credit assignment may help address the concern around, for example, recognition and/<wbr>or career growth. (This reminds me of what my advisor used to jokingly say: <em>“What can you do? Grad students need to graduate, professors seek tenure and may have other ambitions such as fellowships, awards, becoming dean or some such.”</em>) Obvious benefits include centralization of discussion of prior work, crowdsourcing of error correction etc. A few further thoughts:</p><ul><li>Akin to how <a href="https://openreview.net/" title="OpenReview" target="_blank" rel="noopener">OpenReview</a> changed the landscape of peer reviewing, publishing one’s research as HTML with all the bells and whistles or any other web format, instead of as a PDF, would enable effective cross-referencing, which in turn would help minimize content duplication and the associated effort. Tools such as <a href="https://ctan.org/pkg/latex2html?lang=en" title="LaTeX2HTML (CTAN)" target="_blank" rel="noopener">LaTeX2HTML</a>, <a href="https://tug.org/tex4ht/" title="TeX4ht (TUG)" target="_blank" rel="noopener">TeX4ht</a>, <a href="http://jwork.org/rtextdoc/" title="RTextDoc" target="_blank" rel="noopener">RTextDoc</a> or some such can be leveraged for the same.</li><li>Many long-term - spanning multiple years in some cases - projects have a large number of collaborators. For instance, the <a href="https://www.sciencedirect.com/science/article/pii/S037026931200857X" title="Observation of a new particle in the search for the Standard Model Higgs boson with the ATLAS detector at the LHC (Physics Letters B, 2012)" target="_blank" rel="noopener">paper</a> of Standard Model Higgs boson published in <em>Physics Letters B</em> had over 5100 authors, the physics <a href="https://journals.aps.org/prl/pdf/10.1103/PhysRevLett.116.061102" title="Observation of Gravitational Waves from a Binary Black Hole Merger (Physical Review Letters, 2016, PDF)" target="_blank" rel="noopener">paper</a> titled <em>“Observation of Gravitational Waves from a Binary Black Hole Merger”</em> had over 1000 authors. Likewise, the <a href="https://arxiv.org/pdf/2206.04615.pdf" title="Beyond the Imitation Game: Quantifying and extrapolating the capabilities of language models (arXiv:2206.04615, PDF)" target="_blank" rel="noopener">paper</a> introducing <em>Beyond the Imitation Game benchmark (BIG-bench)</em> had 442 authors. It’s not uncommon that, in the interest of soliciting early/<wbr>periodic feedback, multiple papers are published over time and the authorship set grows along the way. This is exemplified by the excerpt from <a href="https://github.com/google/BIG-bench" title="BIG-bench on GitHub" target="_blank" rel="noopener">BIG-bench’s github</a>:<blockquote class="exec"><p><em>“New task submissions are encouraged. … However, they will be included in future BIG-bench releases, and the task authors will be included in the author list of future publications.”</em></p></blockquote>Again, having a centralized set up would help avoid fragmentation of the list of contributors.</li><li>Credit debates, as exemplified by <span class="cites">[<a class="cite" href="https://www.nytimes.com/2016/11/27/technology/artificial-intelligence-pioneer-jurgen-schmidhuber-overlooked.html" title="Jürgen Schmidhuber, an overlooked pioneer of artificial intelligence (The New York Times, 2016)" target="_blank" rel="noopener">2</a>, <a class="cite" href="https://www.reddit.com/r/MachineLearning/comments/b6bgft/dcritique_of_paper_by_deep_learning_conspiracy_by/" title="[D] Critique of paper by &#8220;Deep Learning Conspiracy&#8221; (r/MachineLearning, Reddit)" target="_blank" rel="noopener">3</a>, <a class="cite" href="https://www.reddit.com/r/MachineLearning/comments/g5ali0/d_schmidhuber_critique_of_honda_prize_for_dr/" title="[D] Schmidhuber: Critique of Honda Prize for Dr. Hinton (r/MachineLearning, Reddit)" target="_blank" rel="noopener">4</a>, <a class="cite" href="https://www.zdnet.com/article/metas-ai-guru-lecun-most-of-todays-ai-approaches-will-never-lead-to-true-intelligence/" title="Meta’s AI guru LeCun: Most of today’s AI approaches will never lead to true intelligence (ZDNET, 2022)" target="_blank" rel="noopener">5</a>]</span> (the comments, though a long read, merit attention as well), may or may not converge. There are similar ones in the realm of mathematics <span class="cites">[<a class="cite" href="https://en.wikipedia.org/wiki/Leibniz%E2%80%93Newton_calculus_controversy" title="Leibniz–Newton calculus controversy (Wikipedia)" target="_blank" rel="noopener">6</a>]</span> and physics <span class="cites">[<a class="cite" href="https://en.wikipedia.org/wiki/Relativity_priority_dispute" title="Relativity priority dispute (Wikipedia)" target="_blank" rel="noopener">7</a>]</span> as well. Having said that, the next gen would not have to scavenge to learn the broader picture.</li></ul></li></ul>

<p class="tight">A highly connected and <em>open</em> web of research publications may enable leveraging tools such as <a href="https://chat.openai.com/" title="ChatGPT" target="_blank" rel="noopener">ChatGPT</a>, <a href="https://bard.google.com/" title="Bard (now Gemini)" target="_blank" rel="noopener">Bard</a> or the like to summarize/<wbr>distill the key ideas, determine lineage and surface gaps/<wbr>research opportunities.</p>

<p class="indent">Of course, the elephant in the room that I have not addressed thus far is in regard to writing books. This is a bit tricky as, besides seeking recognition, the economics <span class="cites">[<a class="cite" href="https://priceonomics.com/can-authors-make-money-selling-books/" title="The Economics of Writing a Book (Priceonomics)" target="_blank" rel="noopener">8</a>, <a class="cite" href="https://news.ycombinator.com/item?id=17014128" title="The Economics of Writing a Technical Book (discussion on Hacker News)" target="_blank" rel="noopener">9</a>, <a class="cite" href="https://www.societyofauthors.org/getmedia/d927b0e6-12fb-424f-8940-b0d07cdc93a5/The-economics-of-publishing.aspx" title="The economics of publishing (The Society of Authors)" target="_blank" rel="noopener">10</a>, <a class="cite" href="https://hookedondata.org/posts/2021-04-06_publishing-a-technical-book-part-1/" title="Publishing a Technical Book (Part 1): Why Do It? (Hooked on Data, 2021)" target="_blank" rel="noopener">12</a>]</span> kick in.<sup class="nref"><a aria-label="Note 5: science and technology" href="#note-scope" title="Note 5">5</a></sup> Clearly, in cases such as <a href="https://www.amazon.com/Introduction-Algorithms-fourth-Thomas-Cormen-ebook/dp/B094WZNKP2/" title="Introduction to Algorithms, 4th edition (Cormen, Leiserson, Rivest and Stein), on Amazon" target="_blank" rel="noopener">The CLR Book</a>, <a href="https://www.amazon.com/Computer-Architecture-Quantitative-Approach-Kaufmann/dp/0128119055/" title="Computer Architecture: A Quantitative Approach (Hennessy and Patterson), on Amazon" target="_blank" rel="noopener">TheCompArch Book</a>, <a href="https://www.amazon.com/Molecular-Biology-Seventh-Bruce-Alberts-ebook/dp/B09J327GMT/" title="Molecular Biology of the Cell, 7th edition (Alberts et al.), on Amazon" target="_blank" rel="noopener">Molecular Biology of the Cell</a> - these are widely used as textbooks around the globe - the economics would, most likely, be pretty lucrative. Over a long period, the economics may also play out for books such as <a href="https://www.amazon.com/Compilers-Principles-Techniques-Tools-2nd/dp/0321486811" title="Compilers: Principles, Techniques, and Tools, 2nd edition (Aho, Lam, Sethi and Ullman), on Amazon" target="_blank" rel="noopener">The Dragon Book</a>, <a href="https://www.amazon.com/Operating-System-Concepts-Abraham-Silberschatz-ebook/dp/B07CVKH7BD/" title="Operating System Concepts (Silberschatz, Galvin and Gagne), on Amazon" target="_blank" rel="noopener">The OS Book</a>, <a href="https://www.amazon.com/Computer-Programming-Volumes-1-4B-Boxed/dp/0137935102" title="The Art of Computer Programming, Volumes 1-4B (Donald E. Knuth), on Amazon" target="_blank" rel="noopener">TAOCP</a> and the like. However, I am not sure about the most. If the ROI - long-term cumulative royalty vs. time/<wbr>effort investment - is not compelling, does it make sense to embrace an open model - be it publishing on GitHub or Wikibooks or some such. Why?</p>

<ul class="pdf-list"><li>The desire for recognition can be addressed in a straightforward fashion by proper accreditation.</li><li>More importantly, one would get a much wider audience than what one gets in the current highly fragmented book publishing space.<ul><li>A pseudo-classic example to this end is <a href="https://www.amazon.com/Feynman-Lectures-Physics-boxed-set/dp/0465023827" title="The Feynman Lectures on Physics (boxed set), on Amazon" target="_blank" rel="noopener">The Feynman Lectures on Physics</a> - the digital format (check <a href="https://www.feynmanlectures.caltech.edu/info/" title="The Feynman Lectures on Physics, online edition (Caltech)" target="_blank" rel="noopener">here</a>) is awesome - one can search, can navigate as one does on WWW, can zoom in on figures etc. Wouldn’t it be cool to have something similar for Pauling’s <a href="https://archive.org/details/generalchemistry00paul_0" title="General Chemistry (Linus Pauling), Internet Archive" target="_blank" rel="noopener">General Chemistry</a> and Kuhn’s <a href="https://archive.org/details/ThomasS.KuhnTheStructureOfScientificRevolutions" title="The Structure of Scientific Revolutions (Thomas S. Kuhn), Internet Archive" target="_blank" rel="noopener">The Structure Of Scientific Revolutions</a>. <a href="https://www.gutenberg.org/" title="Project Gutenberg" target="_blank" rel="noopener">Project Gutenberg</a> and the <a href="https://archive.org/" title="Internet Archive" target="_blank" rel="noopener">Internet Archive</a> are fantastic steps in this direction (for instance, Darwin’s Origin of Species is available <a href="https://www.gutenberg.org/files/2009/2009-h/2009-h.htm" title="On the Origin of Species (Charles Darwin), Project Gutenberg" target="_blank" rel="noopener">here</a>).</li><li>Opening up for commentary/<wbr>dialogue and for augmentation by subject matter experts would serve the future generations well.</li></ul></li><li>Last but not least, the revisions would be community driven<sup class="nref"><a aria-label="Note 6: the appendices of the computer architecture book" href="#note-comparch" title="Note 6">6</a></sup> and hence, books would live well beyond their authors! 😀</li></ul>

<p>Arguably, we owe it to the future generations to contain the content deluge, make content publishing open and collaborative. #LessIsMore</p>

<div class="popup note" id="pop-note-pagelimit" data-pop="note-pagelimit" role="dialog" aria-modal="true" aria-label="Note 1" hidden><div class="popup-card" tabindex="-1"><button class="popup-close" type="button" aria-label="Close">&times;</button>
<ul class="notes"><li class="fn" id="note-pagelimit">
<p><sup class="fn-mark">1</sup>Most conferences enforce a page limit. This serves as a good forcing function to write succinctly (earlier, I had shared my musings on this topic <a href="{{ site.baseurl }}/2023-05-04-if-i-had-more-time-i-would-have-written-shorter.html" title="If I Had More Time, I Would Have Written Shorter (this blog, May 2023)">here</a>). At times, it feels that with no page limits, the onus that resided with the authors has now shifted to the reviewers. This is particularly unfortunate as reviewing is voluntary.</p>
</li></ul>
</div></div>

<div class="popup note" id="pop-note-paywall" data-pop="note-paywall" role="dialog" aria-modal="true" aria-label="Note 2" hidden><div class="popup-card" tabindex="-1"><button class="popup-close" type="button" aria-label="Close">&times;</button>
<ul class="notes"><li class="fn" id="note-paywall">
<p><sup class="fn-mark">2</sup>Increasingly, PDFs are available either on arxiv, authors’ personal webpage or the like. Still, many papers, especially from the yesteryears, may be behind a paywall.</p>
</li></ul>
</div></div>

<div class="popup note" id="pop-note-dated" data-pop="note-dated" role="dialog" aria-modal="true" aria-label="Note 3" hidden><div class="popup-card" tabindex="-1"><button class="popup-close" type="button" aria-label="Close">&times;</button>
<ul class="notes"><li class="fn" id="note-dated">
<p><sup class="fn-mark">3</sup>A potential challenge in this regard could be when referencing <em>very</em> dated (say, &gt;100 yrs) prior work which is not available online.</p>
</li></ul>
</div></div>

<div class="popup note" id="pop-note-transformers" data-pop="note-transformers" role="dialog" aria-modal="true" aria-label="Note 4" hidden><div class="popup-card" tabindex="-1"><button class="popup-close" type="button" aria-label="Close">&times;</button>
<ul class="notes"><li class="fn" id="note-transformers">
<p><sup class="fn-mark">4</sup>Explosion in the number of Transformer models in the last few years (check out <a href="https://amatriain.net/blog/transformer-models-an-introduction-and-catalog-2d1e9039f376/" title="Transformer models: an introduction and catalog (Xavier Amatriain)" target="_blank" rel="noopener">this</a>) exemplifies the AI acceleration.</p>
</li></ul>
</div></div>

<div class="popup note" id="pop-note-scope" data-pop="note-scope" role="dialog" aria-modal="true" aria-label="Note 5" hidden><div class="popup-card" tabindex="-1"><button class="popup-close" type="button" aria-label="Close">&times;</button>
<ul class="notes"><li class="fn" id="note-scope">
<p><sup class="fn-mark">5</sup>The discussion here is mostly centered around science and technology.</p>
</li></ul>
</div></div>

<div class="popup note" id="pop-note-comparch" data-pop="note-comparch" role="dialog" aria-modal="true" aria-label="Note 6" hidden><div class="popup-card" tabindex="-1"><button class="popup-close" type="button" aria-label="Close">&times;</button>
<ul class="notes"><li class="fn" id="note-comparch">
<p><sup class="fn-mark">6</sup>For instance, the appendices in the latest edition of <a href="https://www.amazon.com/Computer-Architecture-Quantitative-Approach-Kaufmann/dp/0128119055/" title="Computer Architecture: A Quantitative Approach (Hennessy and Patterson), on Amazon" target="_blank" rel="noopener">TheCompArch Book</a> is authored by subject matter experts, not the primary authors of the book.</p>
</li></ul>
</div></div>

<div class="plot-lightbox" id="plot-lightbox" role="dialog" aria-modal="true" aria-label="Enlarged figure. Press Escape or click to close." hidden>
  <button type="button" class="plot-lightbox-close" aria-label="Close">&times;</button>
  <img id="plot-lightbox-img" src="data:," alt="" hidden>
</div>

<style>
/* ---------- type: the blog's own (Arial 16px), as in the other posts ---------- */
.post-content { font-family: Arial, "Helvetica Neue", Helvetica, "Liberation Sans", sans-serif; font-size: 16px; color: #000; }
.post-content a { color: #1155cc; }
.post-content a:hover { text-decoration: underline; }
.post-content p, .post-content li { text-align: justify !important; text-justify: inter-word; }
.post-content li { margin-bottom: 3px; }

/* Superscripts open the pop-up with the note; bracketed numbers link to sources */
.post-content sup.nref { font-size: 0.7em; font-weight: 700; line-height: 0; vertical-align: super; margin-left: 1px; }
.post-content sup.nref a { color: #674ea7; text-decoration: none; padding: 0 1px; }
.post-content sup.nref a:hover { text-decoration: underline; }
.post-content .cites { white-space: nowrap; }
.post-content a.cite { text-decoration: none; padding: 0 1px; }
.post-content a.cite:hover { text-decoration: underline; }

/* ---------- as in the PDF: follow-on paragraphs without a gap and with an indented first line ---------- */
.post-content p.tight { margin-bottom: 0; }
.post-content p.indent { text-indent: 0.9em; }
.post-content p.in-li { margin: 0 0 3px 0; }

/* the bullet tags, italic and dark red; the names set in a typewriter face */
.post-content .tag { color: #85200c; }
.post-content code.mono { font-family: "Courier New", Courier, monospace; font-size: 15.5px; background: none; border: 0; padding: 0; color: inherit; }
.post-content a code.mono { color: #1155cc; }

/* ---------- lists: three levels as in the PDF (disc, circle, square), each indented ---------- */
.post-content ul.pdf-list { margin-left: 48px; }
.post-content ul.pdf-list ul { margin: 3px 0 0 47px; list-style-type: circle !important; }
.post-content ul.pdf-list ul ul { list-style-type: square !important; }

/* ---------- quotes ---------- */
.post-content blockquote { border: 0; padding: 0; color: #000; font-size: 16px; letter-spacing: 0; font-style: normal; }
.post-content blockquote > p { margin-bottom: 0; }
/* the excerpt from BIG-bench's GitHub: a size smaller, indented from both margins */
.post-content blockquote.exec { margin: 6px 6.8% 6px 6.8%; font-size: 14px; line-height: 1.5; }
/* Santayana: the quote centred on its own line, the attribution right-aligned under the quote's end */
.post-content p.santayana { text-align: center !important; }
.post-content p.santayana .sq { display: inline-block; text-align: center; }
.post-content p.santayana .attr { display: block; text-align: right; }

/* ---------- the figures: floated right as in the PDF, from the third line of their paragraph/bullet ---------- */
.post-content .fig-drop-r { float: right; width: 0; height: 3em; }
.post-content .fig-float-right { float: right; clear: right; margin: 4px 0 6px 16px; line-height: 0; text-indent: 0; }
.post-content #fig-arxiv { width: 41%; }
.post-content #fig-tree { width: 47%; }
.post-content .fig-float-right img { display: block; width: 100%; height: auto; }
.post-content a.plot-zoom { display: block; line-height: 0; cursor: zoom-in; }
.post-content .fig-hint { display: block; margin: 3px 0 0 0; font-size: 13px; line-height: 1.4; font-style: italic; color: #6b7280; text-align: center; }

/* ---------- pop-ups (the notes) ---------- */
html.pop-open { overflow: hidden; }
.post-content .popup { position: fixed; inset: 0; z-index: 1041; display: flex; padding: 32px 20px 44px; overflow-y: auto; overscroll-behavior: contain; background: rgba(31, 30, 28, 0.36); }
.post-content .popup[hidden] { display: none !important; }
.post-content .popup-card { box-sizing: border-box; position: relative; margin: auto; width: 100%; max-width: 1109px; background: #ffffff; border-radius: 12px; box-shadow: 0 24px 64px rgba(31, 30, 28, 0.30), 0 2px 8px rgba(31, 30, 28, 0.12); padding: 16px 32px 22px 32px; outline: none; }
.post-content .popup.note .popup-card { max-width: 796px; padding: 14px 28px 12px 28px; }
.post-content .popup-close { position: absolute; top: 6px; right: 8px; width: 32px; height: 32px; padding: 0; border: 0; border-radius: 6px; background: none; color: #55534d; font: 26px/1 Arial, sans-serif; cursor: pointer; }
.post-content .popup.note ul.notes > li.fn:first-child > :first-child { padding-right: 26px; }
.post-content .popup-close:hover { background: #f6f5f1; color: #1f1e1c; }
.post-content .popup.note ul.notes { font-size: 13.1px; line-height: 1.5; list-style: none; margin: 0; padding: 0; }
.post-content .popup.note ul.notes > li.fn { margin: 0; padding: 0; }
.post-content .popup.note ul.notes > li.fn > p { margin: 0 0 6px 0; }
.post-content .popup.note ul.notes > li.fn > :last-child { margin-bottom: 2px; }
.post-content .popup.note sup.fn-mark { font-size: 0.75em; line-height: 0; vertical-align: super; margin-right: 3px; }

/* ---------- enlarged figure ---------- */
.plot-lightbox { position: fixed; inset: 0; z-index: 9999; display: flex; align-items: center; justify-content: center; background: rgba(17, 17, 17, 0.78); cursor: zoom-out; }
.plot-lightbox[hidden] { display: none; }
.plot-lightbox img { width: min(92vw, 1760px); height: auto; max-height: 92vh; object-fit: contain; background: #ffffff; border-radius: 4px; box-shadow: 0 12px 40px rgba(0, 0, 0, 0.45); }
.plot-lightbox img[hidden] { display: none; }
.plot-lightbox-close { position: absolute; top: 10px; right: 18px; border: 0; background: none; color: #ffffff; font: 36px/1 Arial, sans-serif; cursor: pointer; }

/* ---------- narrow screens: the figures stop floating and sit on their own ---------- */
@media screen and (max-width: 680px) {
  .post-content .fig-drop-r { display: none; }
  .post-content .fig-float-right, .post-content #fig-arxiv, .post-content #fig-tree { float: none; clear: none; display: block; width: 100%; margin: 4px auto 12px auto; }
  .post-content ul.pdf-list { margin-left: 26px; }
  .post-content ul.pdf-list ul { margin-left: 22px; }
}
@media screen and (max-width: 800px) {
  .post-content .popup { padding: 52px 6px 20px 6px; }
  .post-content .popup-card { padding: 12px 16px 18px 16px; }
  .post-content .popup.note .popup-card { padding: 12px 16px 10px 16px; }
  .plot-lightbox img { width: 96vw; }
}
</style>

<script>
(function () {
  'use strict';
  var root = document.documentElement;

  /* Fit the title on one line of the text column, whatever font the reader's OS supplies */
  var title = document.querySelector('.post-header .post-title');
  if (title) {
    var fit = function () {
      title.style.fontSize = '';
      if (!window.matchMedia('(min-width: 801px)').matches) { return; }
      var size = 42;
      title.style.fontSize = size + 'px';
      var oneLine = function () { return title.getBoundingClientRect().height < size * 1.5; };
      while (!oneLine() && size > 22) { size -= 0.5; title.style.fontSize = size + 'px'; }
      title.style.fontSize = (size * 0.75) + 'px';   /* then 75% of the size that fits on one line */
    };
    fit();
    window.addEventListener('resize', fit);
  }

  /* Pop-ups: a link to anything inside one opens it. Escape, the close button or a click outside the card closes it. */
  var POP = (function () {
    var stack = [], downOnBackdrop = false;
    function of(el) { return el && el.closest ? el.closest('.popup') : null; }
    function card(p) { return p ? p.querySelector('.popup-card') : null; }
    function top() { return stack.length ? stack[stack.length - 1] : null; }
    function hide(p) { p.hidden = true; p.style.zIndex = ''; }
    function open(p, target, opener) {
      if (!p) { return; }
      var i = stack.indexOf(p);
      if (i >= 0) {
        while (stack.length > i + 1) { hide(stack.pop()); }
      } else {
        p._opener = opener || document.activeElement;
        stack.push(p);
        p.hidden = false;
        p.style.zIndex = String(1040 + stack.length);
      }
      root.classList.add('pop-open');
      p.scrollTop = 0;
      var c = card(p);
      if (c) { try { c.focus({ preventScroll: true }); } catch (err) { c.focus(); } }
    }
    function closeTop() {
      var p = stack.pop();
      if (!p) { return false; }
      hide(p);
      if (!stack.length) { root.classList.remove('pop-open'); }
      var o = p._opener;
      p._opener = null;
      if (o && o.focus && document.contains(o) && of(o) === top()) { try { o.focus({ preventScroll: true }); } catch (err) { /* ignore */ } }
      return true;
    }
    function closeAll() { while (stack.length) { closeTop(); } }
    function targetOf(hash) {
      var id = (hash || '').replace(/^#/, '');
      try { id = decodeURIComponent(id); } catch (err) { /* keep it */ }
      return id ? document.getElementById(id) : null;
    }
    document.addEventListener('mousedown', function (e) { var t = top(); downOnBackdrop = !!t && e.target === t; }, true);
    document.addEventListener('click', function (e) {
      if (e.defaultPrevented || e.button) { return; }
      if (e.target.closest && e.target.closest('.popup-close')) { e.preventDefault(); closeTop(); return; }
      var a = e.target.closest ? e.target.closest('a[href^="#"]') : null;
      if (a && !a.classList.contains('plot-zoom')) {
        var t = targetOf(a.getAttribute('href'));
        if (!t) { return; }
        var p = of(t);
        if (p) { e.preventDefault(); open(p, t, a); return; }
        if (stack.length) {
          e.preventDefault();
          closeAll();
          t.scrollIntoView({ behavior: 'auto', block: 'start' });
        }
        return;
      }
      var tp = top();
      if (tp && e.target === tp && downOnBackdrop) { closeTop(); }
    });
    window.addEventListener('hashchange', function () { var t = targetOf(location.hash), p = of(t); if (p) { open(p, t); } });
    return {
      top: top, closeTop: closeTop,
      fromHash: function () { var t = targetOf(location.hash), p = of(t); if (p) { open(p, t); } }
    };
  })();

  /* Enlarge: the figure opens in a centred viewer; Escape or a click closes it */
  var box = document.getElementById('plot-lightbox');
  var big = document.getElementById('plot-lightbox-img');
  var opener = null;
  function closeBox() {
    if (!box || box.hidden) { return false; }
    box.hidden = true;
    big.removeAttribute('src'); big.hidden = true;
    root.style.overflow = '';
    if (opener) { try { opener.focus({ preventScroll: true }); } catch (err) { opener.focus(); } opener = null; }
    return true;
  }
  if (box && big) {
    document.body.appendChild(box);   /* so no ancestor can clip or offset it */
    document.addEventListener('click', function (e) {
      var link = e.target.closest ? e.target.closest('a.plot-zoom') : null;
      if (!link) { return; }
      e.preventDefault();
      var img = link.querySelector('img');
      opener = link;
      /* the viewer shows the figure's own image, uncropped */
      big.src = img ? (img.currentSrc || img.src) : link.href;
      big.alt = img ? img.alt : '';
      big.hidden = false;
      box.hidden = false;
      root.style.overflow = 'hidden';
      box.querySelector('.plot-lightbox-close').focus();
    });
    box.addEventListener('click', function () { closeBox(); });
  }
  document.addEventListener('keydown', function (e) {
    if (e.key !== 'Escape') { return; }
    if (closeBox()) { e.preventDefault(); return; }
    if (POP.top()) { e.preventDefault(); POP.closeTop(); }
  });

  POP.fromHash();
})();
</script>
