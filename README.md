<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="./assets/giza-mobile.png">
    <source media="(max-width: 600px)" srcset="./assets/giza-mobile.gif">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/giza.png">
    <img src="./assets/giza.gif" alt="Mohamed Emad, software engineer in Giza, Egypt" width="100%">
  </picture>
</p>

<p align="center">
  I’ve supported live systems at <strong>MotorsportsHub</strong> since 2022.<br>
  I’m looking for <strong>cloud operations and DevOps</strong> roles in Greater Cairo or remotely from Egypt.
</p>

<p align="center">
  <a href="https://evelx.com/resume.pdf"><img src="./assets/cv.svg" alt="View CV (PDF)" width="116" height="38"></a>&nbsp;<a href="https://evelx.com/"><img src="./assets/portfolio.svg" alt="Portfolio" width="116" height="38"></a>
  <a href="https://www.linkedin.com/in/mohamedemadeldin5x/"><img src="./assets/linkedin.svg" alt="LinkedIn" width="116" height="38"></a>&nbsp;<a href="https://evelx.com/contact"><img src="./assets/contact.svg" alt="Contact me" width="116" height="38"></a>
</p>

## <img src="./assets/impact.svg" alt="" width="24" height="24" align="absmiddle"> From customer support to operations

I started in back-office support at Xceed and moved into hosting, email and ERP administration at MotorsportsHub. I like tracing a problem from what a user sees to what failed. My long-term goal is platform engineering on a team that reviews changes together and takes responsibility for recovery.

I [moved our live WordPress site](https://evelx.com/showcase/motorsports-hub) from agency hosting to a Hostinger account our team could manage. I transferred the site data, switched DNS and tuned performance.

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/load-time-mobile.svg">
    <img src="./assets/load-time.svg" width="100%" alt="Reported page load time fell from 28 seconds before the migration to 7–9 seconds after the migration and performance work.">
  </picture>
</p>

- **Email migration** · I backed up and restored **20+ mailboxes** during the move from Microsoft to Google Workspace. I configured MX, SPF and DKIM records. Email costs fell **30%**.
- **ERP support** · During two vendor-led rollouts, I gathered staff requirements, configured permissions and helped users resolve access issues after launch.
- **[Sales automation](https://evelx.com/showcase/motorsportshub-sales-automation)** · I used Apps Script to let staff open a WhatsApp conversation from a Google Sheets row. The team sent **300 messages in six hours**, compared with 40–50 on a typical day before the change.

## <img src="./assets/projects.svg" alt="" width="24" height="24" align="absmiddle"> Projects and labs

### <img src="./assets/blog.svg" alt="" width="26" height="26" align="absmiddle"> Evelx Blog

My Next.js portfolio and [Astro blog](https://evelx.com/blog/) share a domain. Cloudflare Workers route live requests for `/blog/`. On pull requests, GitHub Actions builds the blog and [checks links and metadata](https://github.com/MohamedEmad-1/LordBlog/blob/main/scripts/check-seo.mjs).

I also packaged the blog for local practice with Docker. Node generates the static files in the first stage and Nginx serves them in the second. My next Linux lab goal is to spot a wrong release that still returns HTTP 200, roll it back and verify the page and its CSS.

[Code](https://github.com/MohamedEmad-1/LordBlog) · [Dockerfile](https://github.com/MohamedEmad-1/LordBlog/blob/main/Dockerfile) · [Nginx](https://github.com/MohamedEmad-1/LordBlog/blob/main/nginx.conf) · [CI workflow](https://github.com/MohamedEmad-1/LordBlog/blob/main/.github/workflows/ci.yml)

<details>
<summary><strong>Try a routing check</strong> · Both pages return 200. Which app answered?</summary>

Save this as <code>routes.mjs</code> and run <code>node routes.mjs</code> with Node.js 22 or newer. It makes two public GET requests and exits with a nonzero status if a route redirects, fails or serves the wrong title.

```js
const site = "https://evelx.com";
for (const [path, marker] of [["/", "Evelx"], ["/blog/", "LORD"]]) {
  const response = await fetch(site + path, {
    redirect: "manual", signal: AbortSignal.timeout(10000)
  });
  const html = await response.text();
  const title = html.match(/<title>([^<]*)<\/title>/i)?.[1] ?? "";
  const ok = response.status === 200 && title.includes(marker);
  console.log(ok ? "PASS" : "FAIL", path, response.status, title);
  if (!ok) process.exitCode = 1;
}
```

The portfolio title contains <code>Evelx</code> and the blog title contains <code>LORD</code>. This identifies the app. To distinguish two versions of the same app, I’d check a release identifier as well.

</details>

### <img src="./assets/router.svg" alt="" width="26" height="26" align="absmiddle"> MikroTik HotSpot lab

I designed a RouterOS 7 lab where a phone and laptop signed in as `demo02` share **2&nbsp;Mbps** for internet downloads. The offline tests model the policy. Testing on physical hardware is still ahead.

[Code](https://github.com/MohamedEmad-1/mikrotik-hotspot-lab) · [RADIUS guide](https://github.com/MohamedEmad-1/mikrotik-hotspot-lab#follow-one-login) · [Offline tests](https://github.com/MohamedEmad-1/mikrotik-hotspot-lab#try-it-without-a-router)

### <img src="./assets/cloud.svg" alt="" width="26" height="26" align="absmiddle"> Cloudflare AI Proxy

I built an OpenAI-compatible proxy so backend clients can use Gemini without storing provider keys. When a whole pool hits its rate limit, the Worker tells clients when to retry.

[Code](https://github.com/MohamedEmad-1/Cloudflare-AI-Proxy-Worker) · [Architecture](https://github.com/MohamedEmad-1/Cloudflare-AI-Proxy-Worker#architecture-overview) · [Retry logic](https://github.com/MohamedEmad-1/Cloudflare-AI-Proxy-Worker/blob/169f4bcff9a9f61fbe26919f3975e56b1a22aca2/src/index.js#L418-L425)

## <img src="./assets/notes.svg" alt="" width="24" height="24" align="absmiddle"> Troubleshooting

- [Who returned the 429? Comparing Cloudflare and hosting logs](https://evelx.com/blog/posts/tracing-an-intermittent-429/)
- [The form saved the message. Why didn’t the email arrive?](https://evelx.com/blog/posts/contact-form-saved-but-no-email/)
- [The blog loaded. Why did the next link drop `/blog/`?](https://evelx.com/blog/posts/when-a-blog-link-drops-the-prefix/)

<p align="center"><img src="./assets/divider.svg" width="400" alt=""></p>

<p align="center">I also take on freelance website migrations, WooCommerce fixes and workflow automation through <a href="https://evelx.com/contact">Evelx</a>.</p>
