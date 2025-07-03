<p>This document outlines secure domain verification strategies for a chatbot platform. It covers:</p>
<ul>
<li>
<p>Static sites (e.g. Next.js, HTML/CSS/JS)</p>
</li>
<li>
<p>Dynamic CMS platforms (e.g. WordPress)</p>
</li>
<li>
<p>Roles of API Key and Secret Token</p>
</li>
<li>
<p>Best practices for securing chatbot access</p>
</li>
</ul>
<hr>
<h2>🔒 Threat Model</h2>
<blockquote>
<p>A malicious user registers an account and inputs a domain they don’t own.<br>
They receive a chatbot script and inject it via DevTools or browser extension into that domain’s HTML.<br>
The chatbot works — even though they don’t control the domain.</p>
</blockquote>
<h3>❗This must be prevented by verifying domain ownership before:</h3>
<ul>
<li>
<p>Crawling/indexing</p>
</li>
<li>
<p>Serving chatbot widgets</p>
</li>
<li>
<p>Responding to chatbot API requests</p>
</li>
</ul>
<hr>
<h2>✅ Strategy 1: Static Sites (e.g. Next.js, Astro, Jekyll)</h2>
<h3>🔐 Goal:</h3>
<p>Prove the user controls the domain they register.</p>
<h3>✅ Recommended Verification Methods:</h3>
<h4>1. DNS TXT Record (Most secure)</h4>
<ul>
<li>
<p>Ask the user to add:</p>
<pre><code>_chatbot-verification.example.com TXT "chatbot=abc123"
</code></pre>
</li>
<li>
<p>Server resolves this using a DNS library (e.g. <code inline="">dnspython</code>)</p>
</li>
</ul>
<h4>2. Meta Tag</h4>
<ul>
<li>
<p>Ask user to add:</p>
<pre><code class="language-html">&lt;meta name="chatbot-verification" content="abc123" /&gt;
</code></pre>
</li>
</ul>
<h4>3. Static File</h4>
<ul>
<li>
<p>Ask user to upload a file:</p>
<pre><code>/.well-known/chatbot-verification.txt → contains "abc123"
</code></pre>
</li>
</ul>
<h3>🔁 Verification Flow:</h3>
<pre><code class="language-text">User registers domain → Server issues token → User adds record/tag/file → Server verifies → Marks domain as "verified"
</code></pre>
<hr>
<h2>✅ Strategy 2: WordPress Plugin</h2>
<h3>🧩 Assumption:</h3>
<p>If the user can install your plugin in their WordPress admin, they control the domain.</p>
<h3>✅ Plugin-Based Verification Flow:</h3>
<ol>
<li>
<p>User signs up on your chatbot dashboard.</p>
</li>
<li>
<p>They register a domain (e.g. <code inline="">example.com</code>)</p>
</li>
<li>
<p>You issue:</p>
<ul>
<li>
<p><code inline="">api_key</code>: public, safe to embed</p>
</li>
<li>
<p><code inline="">secret_token</code>: private, plugin-side only</p>
</li>
</ul>
</li>
<li>
<p>User installs your WordPress plugin and pastes the keys.</p>
</li>
<li>
<p>Plugin sends secure request:</p>
<pre><code class="language-http">POST /api/verify-plugin
{
  "api_key": "pk_live_abc123",
  "secret_token": "sk_live_def456",
  "site_url": "https://example.com"
}
</code></pre>
</li>
<li>
<p>Backend verifies:</p>
<ul>
<li>
<p>Keys match</p>
</li>
<li>
<p>Domain matches</p>
</li>
</ul>
</li>
<li>
<p>✅ Marks domain as verified</p>
</li>
</ol>
<hr>
<h2>🔐 Runtime Protection</h2>
<p>For both static and dynamic websites, your backend must:</p>
<ul>
<li>
<p>Accept chatbot API requests only with a valid <code inline="">api_key</code></p>
</li>
<li>
<p>Check request <code inline="">Origin</code> or <code inline="">Referer</code> header against the verified domain</p>
</li>
<li>
<p>Block all access if:</p>
<ul>
<li>
<p>Domain not verified</p>
</li>
<li>
<p>Origin mismatch</p>
</li>
<li>
<p>Widget ID/api_key invalid</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🔑 API Key vs Secret Token</h2>

Item | API Key | Secret Token
-- | -- | --
Purpose | Identify widget/user/domain | Authenticate server/plugin
Exposure | Safe in frontend (<script>) | Keep backend-only
Used in | Chatbot embed, init requests | Plugin → backend, verify ownership
Analogy | Username | Password
Required for static site | ✅ Yes | ❌ No
Required for plugin flow | ✅ Yes | ✅ Yes


<hr>
<h2>🛡️ Best Practices</h2>
<ul>
<li>
<p>Never allow crawling/indexing before domain is verified</p>
</li>
<li>
<p>Never expose secret tokens in frontend scripts</p>
</li>
<li>
<p>Always check <code inline="">Origin</code>/<code inline="">Referer</code> header on API calls</p>
</li>
<li>
<p>Bind script/widget IDs to domain and user</p>
</li>
<li>
<p>Use signed or encrypted widget IDs if needed</p>
</li>
<li>
<p>Allow revoking or rotating API keys/tokens via dashboard</p>
</li>
</ul>
</body>
</html>