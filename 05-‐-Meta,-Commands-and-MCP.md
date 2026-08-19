<html>
<body>
<!--StartFragment--><html><head></head><body><h1>05 - Meta, Command, MCP</h1>
<p>These three concepts are related but different.</p>
<h2>Meta</h2>
<p>Meta defines how the Agent should work.</p>
<p><strong>Example:</strong></p>
<p><code>meta/agents/software-developer.md</code></p>
<pre><code class="language-markdown"># Software Developer

Rules:
- Use React + MUI.
- Use ASP.NET Core for backend.
- Use DTOs.
- Use the Service Layer.
- Follow the existing project structure.
- Do not create duplicate patterns.
</code></pre>
<p><strong>Mental model:</strong></p>
<pre><code>META
  ↓
How should I work?
</code></pre>
<h2>Command</h2>
<p>A Command defines a repeatable workflow or task.</p>
<p><strong>Example:</strong></p>
<p><code>.claude/commands/add-student.md</code></p>
<pre><code class="language-markdown"># Add Student

1. Inspect the existing Student implementation.
2. Inspect related DTOs.
3. Follow the existing Service Layer pattern.
4. Implement the feature.
5. Add validation.
6. Run tests.
7. Summarize the changes.
</code></pre>
<p>Then:</p>
<pre><code>/add-student
</code></pre>
<p><strong>Mental model:</strong></p>
<pre><code>COMMAND
  ↓
What should I do?
</code></pre>
<h2>MCP</h2>
<p><strong>MCP = Model Context Protocol.</strong></p>
<p>It allows an AI system to interact with external tools and systems through a standardized interface.</p>
<p><strong>Examples:</strong></p>
<ul>
<li>GitHub</li>
<li>Databases</li>
<li>File systems</li>
<li>APIs</li>
<li>Development tools</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code>Agent
 ↓
GitHub MCP
 ↓
Get PR
 ↓
Analyze PR
</code></pre>
<p><strong>Mental model:</strong></p>
<pre><code>MCP
  ↓
What tools can I use/access?
</code></pre>
<h2>Simple Comparison</h2>

Concept | Main Purpose
-- | --
Meta | Rules and knowledge
Command | Workflow / task
MCP | Tools / external capabilities


<pre><code>Meta    = Brain
Command = Workflow
MCP     = Hands
</code></pre></body></html><!--EndFragment-->
</body>
</html>