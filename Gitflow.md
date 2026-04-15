<html><head></head><body><h1>Git Conventies</h1>
<p>Deze pagina beschrijft hoe wij werken met Git: naamgeving, branches, merging, verantwoordelijkheden, en asset-beheer.</p>
<hr>
<h2>Branch-naamgeving</h2>
<p>Elke branch begint met de naam van de ontwikkelaar, gevolgd door een korte beschrijving van het onderwerp:</p>
<pre><code>&lt;naam&gt;/&lt;onderwerp&gt;
</code></pre>
<p><strong>Voorbeelden:</strong></p>
<pre><code>jan/login-fix
sara/product-page-redesign
tom/api-auth-refactor
</code></pre>
<p>Gebruik lowercase en koppeltekens (geen spaties of underscores).</p>
<hr>
<h2>Waarvoor maak je een branch?</h2>
<p>Branches worden primair gebruikt als <strong>persoonlijke werkomgeving</strong> — voor het testen, ontwikkelen, en uitproberen van wijzigingen zonder de gedeelde codebase te beïnvloeden.</p>
<hr>
<h2>Commit-naamgeving</h2>
<p>Gebruik duidelijke, beschrijvende commit-berichten in de gebiedende wijs (imperatief):</p>
<pre><code>Add login validation
Fix broken image link on homepage
Refactor API response handler
</code></pre>
<p>Vermijd vage berichten zoals <code>update</code>, <code>fix</code>, of <code>wip</code>.</p>
<hr>
<h2>Waar staat de final version?</h2>
<p>De definitieve, stabiele versie van het project staat op de <strong><code>main</code></strong> branch. De <strong><code>develop</code></strong> branch is de integratiebranch waar alle nieuwe wijzigingen samenkomen voordat ze naar <code>main</code> gaan.</p>
<pre><code>main        ← stabiele productieversie
develop     ← actieve ontwikkeling, wordt getest voor merge naar main
&lt;naam&gt;/...  ← persoonlijke werkbranches
</code></pre>
<hr>
<h2>Mergen via Pull Requests</h2>
<p>Om wijzigingen van een persoonlijke branch naar <code>develop</code> te mergen, <strong>moet er een Pull Request (PR) aangemaakt worden</strong>.</p>
<h3>Proces</h3>
<ol>
<li>Maak een PR aan vanuit jouw branch naar <code>develop</code></li>
<li>De PR wordt beoordeeld door de <strong>repo owner</strong></li>
<li>Na goedkeuring wordt de branch gemerged</li>
</ol>
<blockquote>
<p><strong>Alleen de repo owner heeft review-rechten.</strong> Een PR kan niet gemerged worden zonder goedkeuring.</p>
</blockquote>
<h3>Wat zet je in een PR-beschrijving?</h3>
<ul>
<li>Wat is er veranderd?</li>
<li>Waarom is deze wijziging nodig?</li>
<li>Zijn er afhankelijkheden of aandachtspunten?</li>
</ul>
<hr>
<h2>Conflicten oplossen</h2>
<p>Als er een merge conflict ontstaat:</p>
<ol>
<li>Haal de laatste versie van <code>develop</code> op in jouw branch:
<pre><code class="language-bash">git fetch origingit merge origin/develop
</code></pre></li>
<li>Los de conflicten op in jouw editor</li>
<li>Commit de opgeloste bestanden</li>
<li>Push jouw branch en maak (of update) de PR</li>
</ol>
<p>Neem bij twijfel contact op met de repo owner voordat je mergt.</p>
<hr>
<h2>Verantwoordelijkheden</h2>

Rol | Verantwoordelijkheid
-- | --
Ontwikkelaar | Eigen branch bijhouden, PR aanmaken, conflicten oplossen
Repo owner | PR's reviewen en goedkeuren, develop en main beheren


<hr>
<h2>Welke assets worden gecommit?</h2>
<p>Commit wél:</p>
<ul>
<li>Broncode (<code>.js</code>, <code>.ts</code>, <code>.html</code>, <code>.css</code>, etc.)</li>
<li>Configuratiebestanden (<code>.env.example</code>, <code>package.json</code>, etc.)</li>
<li>Documentatie (<code>README.md</code>, wiki-pagina's)</li>
<li>Kleine afbeeldingen die direct bij de code horen (iconen, logo's &lt; ~500 KB)</li>
</ul>
<p>Commit <strong>niet</strong>:</p>
<ul>
<li>Grote media-bestanden (video, hoge-resolutie afbeeldingen, 3D-assets)</li>
<li>Gegenereerde bestanden (<code>/dist</code>, <code>/build</code>, <code>node_modules</code>)</li>
<li>Persoonlijke of gevoelige configuratie (<code>.env</code> met echte credentials)</li>
<li>IDE-specifieke bestanden (<code>.vscode/</code>, <code>.idea/</code>)</li>
</ul>
<p>Zorg dat deze uitgesloten zijn via <code>.gitignore</code>.</p>
<hr>
<h2>Grote bestanden</h2>
<p>Grote assets (zoals video's, afbeeldingspakketten, of andere binaire bestanden) worden <strong>niet</strong> in de repository opgeslagen. Deze worden gedeeld via <strong>Google Drive</strong>.</p>
<p>Zorg dat de relevante Drive-map gelinkt of gedocumenteerd is in de <code>README.md</code> zodat teamleden weten waar ze die bestanden kunnen vinden.</p></body></html>