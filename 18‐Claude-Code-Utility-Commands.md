<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Claude Code — Additional Commands</h1>
<p>This page explains additional Claude Code commands that are useful for help, hooks, GitHub integration, running the application, workflows, and voice mode.</p>
<p>You do not need to memorize all of these commands. Learn the commands that match your daily workflow and use the others when needed.</p>
<hr>
<h2><code>/help</code></h2>
<h3>What is <code>/help</code>?</h3>
<p><code>/help</code> shows help information and the commands available in Claude Code.</p>
<p>It is useful when you forget a command or want to discover what Claude Code can do.</p>
<h3>Example</h3>
<pre><code>/help
</code></pre>
<p>Claude Code will show available commands and help information.</p>
<h3>When is it useful?</h3>
<p>For example, you remember that Claude Code has a command for reviewing code, but you do not remember its exact name.</p>
<p>Use:</p>
<pre><code>/help
</code></pre>
<p>Then look for the command you need.</p>
<h3>Simple idea</h3>
<pre><code>/help
   ↓
Show available commands and help
</code></pre>
<hr>
<h2><code>/hooks</code></h2>
<h3>What is <code>/hooks</code>?</h3>
<p><code>/hooks</code> is used to view your configured Hooks.</p>
<p>A Hook is an action that can automatically run when a specific event happens in Claude Code.</p>
<p>Think of it as:</p>
<pre><code>Claude performs an action
        ↓
An event happens
        ↓
A Hook runs automatically
</code></pre>
<p>This is useful when you want certain actions to happen automatically instead of asking Claude to do them manually every time.</p>
<h3>Example</h3>
<p>Imagine you want code formatting to run after certain files are changed.</p>
<p>The idea could be:</p>
<pre><code>Claude changes code
      ↓
Hook detects the event
      ↓
Formatter runs
</code></pre>
<p>You can inspect your Hook configuration with:</p>
<pre><code>/hooks
</code></pre>
<h3>Important note</h3>
<p>Hooks are an advanced feature.</p>
<p>You do not need to configure them when starting a project. Add them when you have a real repetitive action that should happen automatically.</p>
<hr>
<h2><code>/install-github-app</code></h2>
<h3>What is <code>/install-github-app</code>?</h3>
<p><code>/install-github-app</code> helps install the Claude GitHub App for a repository.</p>
<p>It can also guide you through setting up related GitHub Actions workflows and required secrets.</p>
<p>This is useful when you want Claude and your GitHub repository to work together.</p>
<h3>Example</h3>
<pre><code>/install-github-app
</code></pre>
<p>Claude Code can guide you through selecting a repository and configuring the integration.</p>
<h3>Simple idea</h3>
<pre><code>GitHub Repository
       ↓
Claude GitHub App
       ↓
GitHub Actions
       ↓
Automated workflows
</code></pre>
<h3>When is it useful?</h3>
<p>For example, you may want to connect Claude with a project stored on GitHub and use GitHub-based automation.</p>
<p>This can be useful for workflows involving:</p>
<ul>
<li>Pull Requests</li>
<li>Code Review</li>
<li>GitHub Actions</li>
<li>CI/CD</li>
</ul>
<h3>Important note</h3>
<p>You do not need this command just because you use GitHub.</p>
<p>Use it when you actually want to connect Claude Code with your GitHub repository through the Claude GitHub App.</p>
<hr>
<h2><code>/run</code></h2>
<h3>What is <code>/run</code>?</h3>
<p><code>/run</code> is a bundled skill used to run your application and verify that a change actually works.</p>
<p>This is different from only checking whether tests pass.</p>
<p>For example:</p>
<blockquote>
<p>Tests pass ✅</p>
</blockquote>
<p>does not always mean:</p>
<blockquote>
<p>Application works correctly ✅</p>
</blockquote>
<p>A UI can still be broken, a route can be wrong, or an API request can fail while the application still builds successfully.</p>
<h3>Example</h3>
<p>You ask Claude:</p>
<blockquote>
<p>Add a Students page.</p>
</blockquote>
<p>The code may compile successfully:</p>
<blockquote>
<p>Build ✅</p>
</blockquote>
<p>But the actual application might have:</p>
<ul>
<li>Wrong route</li>
<li>Broken layout</li>
<li>API error</li>
<li>Console error</li>
<li>Missing data</li>
</ul>
<p>Using <code>/run</code> focuses on the real application behavior.</p>
<pre><code>/run
</code></pre>
<p>Conceptually:</p>
<pre><code>Implement change
       ↓
Run application
       ↓
Use / inspect application
       ↓
Verify the change
       ↓
Fix problems if needed
</code></pre>
<h3>Example for a UI change</h3>
<blockquote>
<p>Create a Dashboard with charts.</p>
</blockquote>
<p>A useful verification process is:</p>
<ul>
<li>Application starts ✅</li>
<li>Dashboard opens ✅</li>
<li>Charts appear ✅</li>
<li>Data appears ✅</li>
<li>No console errors ✅</li>
</ul>
<h3>Important idea</h3>
<pre><code>Tests verify code behavior.
Run verifies the real application.
</code></pre>
<p>Both can be useful.</p>
<hr>
<h2><code>/workflows</code></h2>
<h3>What are workflows?</h3>
<p>A workflow is a defined sequence of steps for completing a type of task.</p>
<p>Instead of allowing every task to be handled differently, you can define a repeatable process.</p>
<p>For example:</p>
<pre><code>Explore
   ↓
Plan
   ↓
Implement
   ↓
Test
   ↓
Review
</code></pre>
<h3>Example</h3>
<p>A Feature Workflow might be:</p>
<ol>
<li>Understand requirements</li>
<li>Inspect the existing code</li>
<li>Identify affected files</li>
<li>Create a plan</li>
<li>Implement the feature</li>
<li>Run tests</li>
<li>Verify the application</li>
<li>Review the changes</li>
</ol>
<p>This creates a more consistent development process.</p>
<h3>CLAUDE.md vs Workflows</h3>
<p>These concepts are related but different.</p>
<p><strong>CLAUDE.md</strong> answers:</p>
<blockquote>
<p>What should Claude always know about my project?</p>
</blockquote>
<p>Example:</p>
<ul>
<li>Use React.</li>
<li>Use JavaScript.</li>
<li>Use Material UI.</li>
<li>Do not use Tailwind.</li>
<li>Keep Controllers thin.</li>
</ul>
<p>A <strong>workflow</strong> answers:</p>
<blockquote>
<p>What steps should Claude follow for this type of task?</p>
</blockquote>
<p>Example:</p>
<pre><code>Explore
→ Plan
→ Implement
→ Test
→ Review
</code></pre>
<h3>Simple idea</h3>
<pre><code>CLAUDE.md = Project rules and context
Workflow  = Steps for completing a task
</code></pre>
<hr>
<h2><code>/voice</code></h2>
<h3>What is <code>/voice</code>?</h3>
<p><code>/voice</code> controls Voice Mode behavior in Claude Code.</p>
<p>The command supports:</p>
<ul>
<li><code>/voice hold</code></li>
<li><code>/voice tap</code></li>
<li><code>/voice off</code></li>
</ul>
<h3><code>/voice hold</code></h3>
<pre><code>/voice hold
</code></pre>
<p>Uses the hold behavior for voice interaction.</p>
<h3><code>/voice tap</code></h3>
<pre><code>/voice tap
</code></pre>
<p>Uses the tap behavior for voice interaction.</p>
<h3><code>/voice off</code></h3>
<pre><code>/voice off
</code></pre>
<p>Turns voice interaction off.</p>
<h3>Simple idea</h3>
<pre><code>/voice hold = Hold-based voice interaction
/voice tap  = Tap-based voice interaction
/voice off  = Disable voice
</code></pre>
<p>This command is mostly about personal interaction preferences rather than software development.</p>
<hr>
<h2>How these commands fit into a workflow</h2>
<p>These commands are easier to understand when you see where they fit in a real development process.</p>
<p>For example, imagine you want to add a new feature.</p>
<p><strong>Step 1 — Plan</strong></p>
<pre><code>/plan
</code></pre>
<p>Claude investigates the task and creates an implementation plan.</p>
<p><strong>Step 2 — Implement</strong></p>
<p>Claude makes the required code changes.</p>
<p><strong>Step 3 — Run the application</strong></p>
<pre><code>/run
</code></pre>
<p>Claude verifies that the application actually works.</p>
<p><strong>Step 4 — Review changes</strong></p>
<pre><code>/diff
</code></pre>
<p>Check what changed. Then:</p>
<pre><code>/code-review
</code></pre>
<p>Review the code for possible problems.</p>
<p><strong>Step 5 — Security review</strong></p>
<pre><code>/security-review
</code></pre>
<p>Review the changes for security issues.</p>
<h3>Example Complete Workflow</h3>
<p>A simplified workflow can look like this:</p>
<pre><code>New Feature
    ↓
/plan
    ↓
Understand + Plan
    ↓
Implement
    ↓
/run
    ↓
Verify the real application
    ↓
/diff
    ↓
Inspect changes
    ↓
/code-review
    ↓
Review code quality
    ↓
/security-review
    ↓
Check security
    ↓
Commit
</code></pre>
<hr>
<h2>Quick Reference</h2>

Command | Description
-- | --
/help | Shows help and available commands.
/hooks | Shows configured Hooks.
/install-github-app | Helps install the Claude GitHub App for a repository.
/run | Runs and verifies the real application.
/workflows | Works with task workflows.
/voice | Controls Voice Mode (hold, tap, off).


<hr>
<h2>Which commands are most useful for everyday development?</h2>
<p>For a typical project, the most useful commands from this page are usually:</p>
<ul>
<li><code>/help</code></li>
<li><code>/run</code></li>
<li><code>/install-github-app</code></li>
</ul>
<p>The others become more useful when your project needs them:</p>
<ul>
<li><code>/hooks</code></li>
<li><code>/workflows</code></li>
<li><code>/voice</code></li>
</ul>
<p>You do not need to learn everything at once.</p>
<p>The best approach is to learn commands as they become useful in your actual workflow.</p></body></html><!--EndFragment-->
</body>
</html>