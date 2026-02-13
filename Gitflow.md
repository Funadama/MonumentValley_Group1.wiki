<html>
<body>
<p data-start="653" data-end="836"><strong data-start="653" data-end="667">Categories</strong><br data-start="667" data-end="670">
The branch you create should always match the trello todo. There are a few predefined categories a branch could fall under. These are:</p>
<ul data-start="837" data-end="888">
<li data-start="837" data-end="851">
<p data-start="839" data-end="851"><code data-start="839" data-end="849">feature/</code></p>
</li>
<li data-start="852" data-end="862">
<p data-start="854" data-end="862"><code data-start="854" data-end="860">bug/</code></p>
</li>
<li data-start="863" data-end="873">
<p data-start="865" data-end="873"><code data-start="865" data-end="871">art/</code></p>
</li>
<li data-start="874" data-end="888">
<p data-start="876" data-end="888"><code data-start="876" data-end="886">release/</code></p>
</li>
</ul>
<p data-start="890" data-end="995">After the category, you should add <code data-start="925" data-end="928">_</code> followed by the user story number and the issue name (all lowercase), (And spaces are writing as dashes).</p>

</div></div>
<p data-start="985" data-end="1012"><strong data-start="985" data-end="1010">Example branch names:</strong></p>
<ul data-start="1013" data-end="1101">
<li data-start="1013" data-end="1045">
<p data-start="1015" data-end="1045"><code data-start="1015" data-end="1043">feature/15_player-movement</code></p>
</li>
<li data-start="1046" data-end="1074">
<p data-start="1048" data-end="1074"><code data-start="1048" data-end="1072">bug/22_fix-pathfinding</code></p>
</li>
<li data-start="1075" data-end="1101">
<p data-start="1077" data-end="1101"><code data-start="1077" data-end="1099">art/18_enemy-sprites</code></p>
</li>
</ul>
<hr data-start="1103" data-end="1106">
<h2 data-start="1108" data-end="1124">2. Versioning</h2>
<p data-start="1126" data-end="1177">We follow a 3-part versioning system: <code data-start="1164" data-end="1177">{0}.{1}.{2}</code></p>
<ul data-start="1179" data-end="1298">
<li data-start="1179" data-end="1207">
<p data-start="1181" data-end="1207"><strong data-start="1181" data-end="1188">{0}</strong> – Public release</p>
</li>
<li data-start="1208" data-end="1243">
<p data-start="1210" data-end="1243"><strong data-start="1210" data-end="1217">{1}</strong> – Weekly sprint release</p>
</li>
<li data-start="1244" data-end="1298">
<p data-start="1246" data-end="1298"><strong data-start="1246" data-end="1253">{2}</strong> – Bugfix release outside of regular sprint</p>
</li>
</ul>
<p data-start="1300" data-end="1384"><strong data-start="1300" data-end="1312">Example:</strong> <code data-start="1313" data-end="1320">1.5.0</code> → public release with weekly features<br data-start="1358" data-end="1361">
<code data-start="1361" data-end="1368">0.6.1</code> → bugfix only</p>
<hr data-start="1386" data-end="1389">
<h2 data-start="1391" data-end="1408">3. Branch Flow</h2>
<pre class="overflow-visible! px-0!" data-start="1410" data-end="1460"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>feature/bug/art → develop → release → main
</span></span></code></div></div></pre>
<p data-start="1462" data-end="1472"><strong data-start="1462" data-end="1472">Steps:</strong></p>
<ol data-start="1474" data-end="1663">
<li data-start="1474" data-end="1555">
<p data-start="1477" data-end="1555">Create a branch for your task (feature/bug/art) using the naming convention.</p>
</li>
<li data-start="1556" data-end="1584">
<p data-start="1559" data-end="1584">Implement your changes.</p>
</li>
<li data-start="1585" data-end="1612">
<p data-start="1588" data-end="1612">Push branch to GitHub.</p>
</li>
<li data-start="1613" data-end="1663">
<p data-start="1616" data-end="1663">Create a <strong data-start="1625" data-end="1647">Merge Request (MR)</strong> to <code data-start="1651" data-end="1660">develop</code>.</p>
</li>
</ol>
<hr data-start="1665" data-end="1668">
<h2 data-start="1670" data-end="1704">4. Merge Requests &amp; Code Review</h2>
<ul data-start="1706" data-end="1780">
<li data-start="1706" data-end="1765">
<p data-start="1708" data-end="1765">Every MR must be <strong data-start="1725" data-end="1762">reviewed by a different developer</strong>.</p>
</li>
<li data-start="1766" data-end="1780">
<p data-start="1768" data-end="1780">MR template:</p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="1782" data-end="1907"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-selector-tag">Trello</span></span><span> </span><span><span class="hljs-selector-tag">Link</span></span><span>: </span><span><span class="hljs-selector-attr">[link to the Trello card]</span></span><span>

</span><span><span class="hljs-selector-tag">Description</span></span><span>: </span><span><span class="hljs-selector-attr">[what you did]</span></span><span>

</span><span><span class="hljs-selector-tag">Testing</span></span><span> </span><span><span class="hljs-selector-tag">Instructions</span></span><span>: </span><span><span class="hljs-selector-attr">[how to test your changes]</span></span><span>
</span></span></code></div></div></pre>
<ul data-start="1909" data-end="2063">
<li data-start="1909" data-end="1955">
<p data-start="1911" data-end="1955">Only after approval, merge into <code data-start="1943" data-end="1952">develop</code>.</p>
</li>
<li data-start="1956" data-end="2063">
<p data-start="1958" data-end="2063"><strong data-start="1958" data-end="1978">Release branches</strong> are created weekly from <code data-start="2003" data-end="2012">develop</code>. All changes in that sprint go into the release.</p>
</li>
</ul>
<hr data-start="2065" data-end="2068">
<h2 data-start="2070" data-end="2083">5. Commits</h2>
<ul data-start="2085" data-end="2180">
<li data-start="2085" data-end="2148">
<p data-start="2087" data-end="2148">Each commit must include a <strong data-start="2114" data-end="2145">description of what you did</strong>.</p>
</li>
<li data-start="2149" data-end="2180">
<p data-start="2151" data-end="2180">Use conventional structure:</p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="2182" data-end="2249"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml"><span class="hljs-tag">

explanation of code.
</span></span></code></div></div></pre>
<ul data-start="2251" data-end="2332">
<li data-start="2251" data-end="2332">
<p data-start="2253" data-end="2332">Include the <strong data-start="2265" data-end="2301">user story number and issue name</strong> in the commit if applicable.</p>
</li>
</ul>
<p data-start="2334" data-end="2348"><strong data-start="2334" data-end="2346">Example:</strong></p>
<pre class="overflow-visible! px-0!" data-start="2350" data-end="2423"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">feature/15_player-movement: Implement player movement grid system</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2425" data-end="2428">
<h2 data-start="2430" data-end="2454">6. Trello Integration</h2>
<ul data-start="2456" data-end="2660">
<li data-start="2456" data-end="2506">
<p data-start="2458" data-end="2506">Each MR starts with a link to the Trello card.</p>
</li>
<li data-start="2507" data-end="2561">
<p data-start="2509" data-end="2561">Trello card tracks progress of user stories/tasks.</p>
</li>
<li data-start="2562" data-end="2660">
<p data-start="2564" data-end="2594">MR description must include:</p>
<ol data-start="2597" data-end="2660">
<li data-start="2597" data-end="2614">
<p data-start="2600" data-end="2614">What you did</p>
</li>
<li data-start="2617" data-end="2633">
<p data-start="2620" data-end="2633">How to test</p>
</li>
<li data-start="2636" data-end="2660">
<p data-start="2639" data-end="2660">Link to Trello task</p>
</li>
</ol>
</li>
</ul>
<hr data-start="2662" data-end="2665">
<h2 data-start="2667" data-end="2695">7. Weekly Release Process</h2>
<ol data-start="2697" data-end="2771">
<li data-start="2697" data-end="2771">
<p data-start="2700" data-end="2771">At the end of the sprint, create a <strong data-start="2735" data-end="2753">release branch</strong> from <code data-start="2759" data-end="2768">develop</code>:</p>
</li>
</ol>
<pre class="overflow-visible! px-0!" data-start="2773" data-end="2805"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">release</span></span><span>/{weekly-</span><span><span class="hljs-keyword">version</span></span><span>}
</span></span></code></div></div></pre>
<ol start="2" data-start="2807" data-end="2972">
<li data-start="2807" data-end="2839">
<p data-start="2810" data-end="2839">QA test the release branch.</p>
</li>
<li data-start="2840" data-end="2878">
<p data-start="2843" data-end="2878">Merge release branch into <code data-start="2869" data-end="2875">main</code>.</p>
</li>
<li data-start="2879" data-end="2915">
<p data-start="2882" data-end="2915">Tag the release version in Git.</p>
</li>
<li data-start="2916" data-end="2972">
<p data-start="2919" data-end="2972">Merge back into <code data-start="2935" data-end="2944">develop</code> if hotfixes were applied.</p></li></ol><!--EndFragment-->
</body>
</html>