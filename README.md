<a href="https://github.com/zerofernhq"><img src="./visuals/identity.svg" width="100%" alt="Rafasha Alfiandi — Full-stack developer, security researcher and founder of Zerofern"></a>

<p align="center">
  <a href="https://github.com/rafashaalfiandi?tab=repositories"><img width="136" src="./visuals/repos.svg" alt="Repositories"></a>
  <a href="https://www.linkedin.com/in/rafashaalfiandi/"><img width="136" src="./visuals/linkedin.svg" alt="LinkedIn"></a>
  <a href="https://zerofern.com"><img width="136" src="./visuals/zerofern.svg" alt="Zerofern"></a>
  <a href="https://www.youtube.com/@Rafashaalfiandi"><img width="136" src="./visuals/youtube.svg" alt="YouTube"></a>
</p>

I'm **Rafasha Alfiandi Passage**, a full-stack developer and security researcher based in Indonesia. I founded [**Zerofern**](https://github.com/zerofernhq), where I build web applications and teach people how the web works.

I like working across the stack, from the interface to the Linux service behind it. When I design a feature, I ask two questions. *Who should be able to use it? What happens if they use it twice?*

## Selected work

<a href="https://news.zerofern.com"><img src="./visuals/news.svg" width="100%" alt="01 · Web engineering — Zerofern News"></a>

I work on the article editor and the mobile reading experience at [Zerofern News](https://news.zerofern.com). One design challenge is making sure the watermark an editor sees in a preview lands in the same place on the published image.

<p><img src="./visuals/invoice.svg" width="100%" alt="02 · Automation — Invoice editor"></p>

I built an invoice editor that handles itemized services, optional tax, and signatures. Clients get a print-ready A4 invoice. I keep an editable HTML copy that I can reopen offline.

<a href="https://github.com/zerofernhq"><img src="./visuals/network.svg" width="100%" alt="03 · Education — How the web works"></a>

For the [Zerofern community](https://github.com/zerofernhq), I write networking lessons in Indonesian. The first module follows a browser from the moment you type a URL to the first response, with diagrams for DNS, routing, and HTTPS.

## Engineering notes

<details>
<summary><strong>What happens if a user submits the same invoice twice?</strong></summary>

A disabled button gives the user feedback, but a second request can still arrive after a timeout. For an API-backed editor, I'd give each save operation a unique ID. A retry with the same ID and payload should return the original result. A deliberate new invoice gets a new ID.

The test I'd write first sends two matching requests at the same time and checks that the database contains exactly one invoice.

</details>

<details>
<summary><strong>How do I approach application security?</strong></summary>

I start with a rule the application should enforce. For example, a customer should only see invoices that belong to their account. That rule gives me a concrete test for both the permitted and denied cases.

When I report a finding, I share the expected behavior, evidence, and impact privately with the maintainer. I include a way to check the fix.

</details>

<details>
<summary><strong>How do I explain a technical idea to a beginner?</strong></summary>

I start with something they can see. In [my animated cube tutorial](https://youtu.be/NJMbFQfho8o), the result is a shape moving in the browser. For networking, it's a page loading on a phone. From there, I work backward through the pieces that made it happen.

</details>

## Toolkit

- **Web** · JavaScript, React, Next.js, Node.js, PHP, Laravel, MySQL
- **Infrastructure** · Linux, Apache, Cloudflare, Git, Bash, Python
- **Security** · Burp Suite, Wireshark, OWASP ZAP

<p><img src="./visuals/wave.svg" width="100%" alt=""></p>

<p align="center">
  <strong>Have a project or workshop in mind?</strong><br>
  <a href="mailto:hello@zerofern.com">hello@zerofern.com</a> ·
  <a href="https://www.linkedin.com/in/rafashaalfiandi/">LinkedIn</a> ·
  <a href="https://www.instagram.com/zerofernhq/">Instagram</a>
</p>
