# Mohamed Emad

I’m a software engineer in Giza, Egypt. I handle hosting, DNS, email migrations and application support at MotorsportsHub.

I’m open to **technical support, cloud operations and junior DevOps** roles.

[CV (PDF)](https://evelx.com/resume.pdf) · [Portfolio](https://evelx.com/) · [LinkedIn](https://www.linkedin.com/in/mohamedemadeldin5x/) · [Contact me](https://evelx.com/contact)

## Selected projects

### [MikroTik HotSpot lab](https://github.com/MohamedEmad-1/mikrotik-hotspot-lab)

In my RouterOS 7 lab, a phone and a laptop signed in as `demo02` share **2 Mbps** for internet downloads. Local file transfers stay outside that limit.

[Follow one login through RADIUS](https://github.com/MohamedEmad-1/mikrotik-hotspot-lab#follow-one-login) · [Run the tests without a router](https://github.com/MohamedEmad-1/mikrotik-hotspot-lab#try-it-without-a-router)

### [Evelx Blog](https://github.com/MohamedEmad-1/LordBlog)

I used Cloudflare Workers to serve [my Astro blog](https://evelx.com/blog/) under `/blog/` alongside my Next.js portfolio. [GitHub Actions](https://github.com/MohamedEmad-1/LordBlog/blob/main/.github/workflows/ci.yml) builds the site and checks generated links on pull requests.

### [Cloudflare AI Proxy Worker](https://github.com/MohamedEmad-1/Cloudflare-AI-Proxy-Worker)

I built an OpenAI-compatible proxy so backend clients can use Gemini without storing provider keys. If every key in a pool hits its rate limit, [the Worker returns a retry time](https://github.com/MohamedEmad-1/Cloudflare-AI-Proxy-Worker/blob/169f4bcff9a9f61fbe26919f3975e56b1a22aca2/src/index.js#L418-L425).

## My work at MotorsportsHub

- After I [moved our live WordPress site](https://evelx.com/showcase/motorsports-hub), switched DNS and tuned performance, reported load time fell from **28 seconds to 7–9 seconds**.
- I migrated **20+ mailboxes** from Microsoft to Google Workspace and configured MX, SPF and DKIM. Email costs fell **30%**.
- During **two ERP rollouts**, I worked with vendors on staff requirements, set permissions and helped users resolve issues after launch.
- I used Apps Script to [connect Google Sheets to WhatsApp](https://evelx.com/showcase/motorsportshub-sales-automation). The sales team sent **300 messages in six hours**, compared with 40–50 on a typical day before the change.

## Troubleshooting notes

- [Who returned the 429? Comparing Cloudflare and hosting logs](https://evelx.com/blog/posts/tracing-an-intermittent-429/)
- [The form saved the message. Why didn’t the email arrive?](https://evelx.com/blog/posts/contact-form-saved-but-no-email/)
- [The blog loaded. Why did the next link drop `/blog/`?](https://evelx.com/blog/posts/when-a-blog-link-drops-the-prefix/)

---

I also take on freelance website migrations, WooCommerce fixes and workflow automation through [Evelx](https://evelx.com/contact).
