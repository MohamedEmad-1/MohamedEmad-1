<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="./assets/giza-mobile.png">
    <source media="(max-width: 600px)" srcset="./assets/giza-mobile.gif">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/giza.png">
    <img src="./assets/giza.gif" alt="Mohamed Emad, software engineer in Giza, Egypt" width="100%">
  </picture>
</p>

<p align="center">
  I handle hosting, DNS, email migrations and application support at <strong>MotorsportsHub</strong>.<br>
  I’m open to <strong>technical support, cloud operations and junior DevOps</strong> roles.
</p>

<p align="center">
  <a href="https://evelx.com/resume.pdf"><img src="./assets/cv.svg" alt="View CV (PDF)" width="116" height="38"></a>&nbsp;<a href="https://evelx.com/"><img src="./assets/portfolio.svg" alt="Portfolio" width="116" height="38"></a>
  <a href="https://www.linkedin.com/in/mohamedemadeldin5x/"><img src="./assets/linkedin.svg" alt="LinkedIn" width="116" height="38"></a>&nbsp;<a href="https://evelx.com/contact"><img src="./assets/contact.svg" alt="Contact me" width="116" height="38"></a>
</p>

## <img src="./assets/projects.svg" alt="" width="24" height="24" align="absmiddle"> Selected projects

### <img src="./assets/router.svg" alt="" width="26" height="26" align="absmiddle"> MikroTik HotSpot lab

In my RouterOS 7 lab, a phone and laptop signed in as `demo02` share **2&nbsp;Mbps** for downloads. Local file transfers stay outside that limit.

[Code](https://github.com/MohamedEmad-1/mikrotik-hotspot-lab) · [RADIUS guide](https://github.com/MohamedEmad-1/mikrotik-hotspot-lab#follow-one-login) · [Offline tests](https://github.com/MohamedEmad-1/mikrotik-hotspot-lab#try-it-without-a-router)

### <img src="./assets/blog.svg" alt="" width="26" height="26" align="absmiddle"> Evelx Blog

I use Cloudflare Workers to serve an Astro blog under `/blog/` alongside my Next.js portfolio. GitHub Actions builds the site and checks links on pull requests.

[Code](https://github.com/MohamedEmad-1/LordBlog) · [Read the blog](https://evelx.com/blog/) · [Build workflow](https://github.com/MohamedEmad-1/LordBlog/blob/main/.github/workflows/ci.yml)

### <img src="./assets/cloud.svg" alt="" width="26" height="26" align="absmiddle"> Cloudflare AI Proxy

I built an OpenAI-compatible proxy so backend clients can use Gemini without storing provider keys. When a whole pool hits its rate limit, the Worker tells clients when to retry.

[Code](https://github.com/MohamedEmad-1/Cloudflare-AI-Proxy-Worker) · [Architecture](https://github.com/MohamedEmad-1/Cloudflare-AI-Proxy-Worker#architecture-overview) · [Retry logic](https://github.com/MohamedEmad-1/Cloudflare-AI-Proxy-Worker/blob/169f4bcff9a9f61fbe26919f3975e56b1a22aca2/src/index.js#L418-L425)

## <img src="./assets/impact.svg" alt="" width="24" height="24" align="absmiddle"> MotorsportsHub

I [moved our live WordPress site](https://evelx.com/showcase/motorsports-hub) to company-managed hosting, switched DNS and tuned performance.

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/load-time-mobile.svg">
    <img src="./assets/load-time.svg" width="100%" alt="Reported page load time fell from 28 seconds before the migration to 7–9 seconds after the migration and performance work.">
  </picture>
</p>

- **Email migration** · I moved 20+ mailboxes from Microsoft to Google Workspace and configured MX, SPF and DKIM. Email costs fell **30%**.
- **ERP support** · During two rollouts, I worked with vendors on staff requirements, set permissions and helped users after launch.
- **[Sales automation](https://evelx.com/showcase/motorsportshub-sales-automation)** · I connected Google Sheets to WhatsApp with Apps Script. The team sent **300 messages in six hours**, compared with 40–50 on a typical day before the change.

## <img src="./assets/notes.svg" alt="" width="24" height="24" align="absmiddle"> Troubleshooting

- [Who returned the 429? Comparing Cloudflare and hosting logs](https://evelx.com/blog/posts/tracing-an-intermittent-429/)
- [The form saved the message. Why didn’t the email arrive?](https://evelx.com/blog/posts/contact-form-saved-but-no-email/)
- [The blog loaded. Why did the next link drop `/blog/`?](https://evelx.com/blog/posts/when-a-blog-link-drops-the-prefix/)

<p align="center"><img src="./assets/divider.svg" width="400" alt=""></p>

<p align="center">I also take on freelance website migrations, WooCommerce fixes and workflow automation through <a href="https://evelx.com/contact">Evelx</a>.</p>
