# Portfolio integration

Add `aws-registration-case-study.html` to the published website directory. Replace the existing university architecture card in the Projects grid with the markup below. It uses the same card classes as the original portfolio scaffold.

```html
<article class="card">
  <div class="icon" aria-hidden="true">◇</div>
  <div class="tag">AWS · Cloud architecture</div>
  <h3>University Event Registration on AWS</h3>
  <p>Designed a two-zone application tier and private database for peak university registration, with a plan to verify scaling, access controls, and database recovery.</p>
  <span class="muted">ALB · EC2 Auto Scaling · RDS MySQL · CloudWatch</span>
  <a href="./aws-registration-case-study.html">Read the case study ↗</a>
</article>
```

For GitHub, commit the README and case-study page together in the project directory. The README includes a Mermaid diagram that GitHub can display directly.
