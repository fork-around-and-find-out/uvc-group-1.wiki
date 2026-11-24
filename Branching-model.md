<html><head></head><body><h2>Branching model</h2>
<p>We use a simplified version of <strong>Git Flow</strong>. It gives us a stable <code>main</code> branch for releases, a <code>dev</code> branch where features come together, and separate branches for features, releases and hotfixes.</p>
<h3>Why this model</h3>
<ul>
<li><strong>Multiple features at once:</strong> five people work on different organisations (Control Tower, Warehouse, Hong Kong, PRINTZ, DHL) at the same time. Each feature gets its own branch, so unfinished work never breaks someone else's.</li>
<li><strong>Multiple releases:</strong> we deliver a release at the end of every sprint (3 in total). A release branch lets us prepare and test a release while the rest of the team keeps working on the next sprint.</li>
<li><strong>Hotfixes:</strong> if a bug is found in a release (for example just before a client demo), we can fix it straight from <code>main</code> without taking unfinished features along.</li>
<li><strong>Simpler alternatives don't fit:</strong> with only a <code>main</code> branch (GitHub Flow), every merge goes straight into the release, so there is no safe place to finish and test a sprint's work before the demo.</li>
</ul>
<h3>Why the current model changes</h3>
<p>Right now, every branch is created from <code>main</code> and merged straight back into it. This causes a few problems:</p>
<ul>
<li><strong>No stable version.</strong> Everything goes directly into <code>main</code>, so there is no tested version to show at a demo, and no place to prepare a release.</li>
<li><strong>No releases or tags.</strong> The repository has 0 tags, so we can't tell which version was shown at which demo, or go back to it.</li>
<li><strong>Inconsistent branch names.</strong> Names like <code>webshop_ldot</code>, <code>uxd-testing</code>, <code>persona</code> and <code>lukas/use-case-specification/re-order-stock</code> follow different styles and aren't linked to an issue, so it's hard to see what each branch is for or whether it's still in use.</li>
<li><strong>Long-lived branches per organisation.</strong> Branches like <code>webshop_ldot</code> and <code>warehouse_ldot</code> stay open for a long time, so they drift away from <code>main</code> and cause big merge conflicts later.</li>
</ul>
<p>The model below fixes this with a <code>dev</code> branch, release tags, and short-lived branches named after their issue.</p>
<h3>Branches</h3>

Branch | Purpose | Branches off | Merges into | Lifetime
-- | -- | -- | -- | --
main | Released, working versions only. Every commit is a release with a tag. | – | – | Permanent
dev | All finished features for the next release | main | release/* | Permanent
feature/* | One user story or coding task | dev | dev | Until merged
docs/* | One product or document (persona, requirements, diagrams, wiki) | dev | dev | Until merged
release/* | Preparing and testing one release | dev | main and dev | Until released
hotfix/* | An urgent fix to a release | main | main and dev | Until merged


<p>Each release matches a GitHub milestone (<code>demo 1</code>, <code>demo 2</code>, …): a release is ready when all issues in its milestone are closed.</p>
<p><strong>Why:</strong> the client demo is always on a working, tested version, while new work continues without waiting.</p>
<h3>Hotfixes</h3>
<ol>
<li>Create <code>hotfix/v&lt;version&gt;</code> from <code>main</code>, for example <code>hotfix/v1.0.1</code>.</li>
<li>Fix only the bug.</li>
<li>Open a pull request into <code>main</code>, get 1 review, merge, and tag the new version (<code>v1.0.1</code>).</li>
<li>Merge the hotfix into <code>dev</code> too (and into an open <code>release/*</code> branch, if there is one), so the bug doesn't come back.</li>
</ol>
<p><strong>Why:</strong> a hotfix starts from the released code, so it can go out quickly without including unfinished features from <code>dev</code>.</p>
<h3>Rules</h3>
<ul>
<li>Nobody pushes directly to <code>main</code> or <code>dev</code>. Both are protected and only accept pull requests.</li>
<li>Every pull request needs <strong>1 approving review</strong> and a link to its issue.</li>
<li>Version tags follow <code>v&lt;major&gt;.&lt;minor&gt;.&lt;patch&gt;</code>: the major number is the sprint release, the patch number is a hotfix.</li>
</ul></body></html>