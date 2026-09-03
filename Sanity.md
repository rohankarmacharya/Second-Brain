# Sanity CMS Reference Notes

## 1. Studio Configuration: Writing & Fetching Data

> **Do we need to configure settings inside Sanity Studio to write and fetch?**

- We don't need to configure our company's Identity Provider (IdP) or write custom auth settings just to write blogs in Sanity and fetch them on our website.
- By default, fetching blog posts to read publicly requires zero login setup for our website visitors.

### Fetching Blogs to Our Website (Public Access)
- **No Login Required for Readers**: Our website visitors do not log into Sanity. Our website backend or frontend framework uses a simple **API client** with our `projectId` and `dataset` name to **fetch** the blog posts via **GROQ** or **GraphQL**.
- **CORS Origin Configuration**: The only setting we must configure inside our Sanity project settings (at `manage.sanity.io`) is our website's URL under CORS origins. This explicitly authorizes our domain to fetch content from Sanity's API.

### Writing Blogs Inside Sanity Studio (Editor Access)
- Only our content team needs to log into Sanity Studio.
- **Default Authentication**: Sanity Studio comes with built-in login options (Google, GitHub, or email/password). We don't need to set up a custom IdP to start writing.
- **When to Add Identity Providers**: We only configure a custom Identity Provider (like Okta, SAML SSO, or Entra ID) if our company has strict internal security mandates.

---

## 2. Programmatic Writing & Publishing from the Website

> **Can we write and publish blogs directly from our website?**

- Yes, we can. Sanity is a two-way database. Our website isn't restricted to just reading data; it can also create, edit, and delete data programmatically using **Sanity Mutations**.

### Understanding the 2 Patterns

- **Pattern A: Standard Setup (Studio Writes, Website Reads)**  
  Editors write inside Sanity Studio, and the website reads data via API.

- **Pattern B: Headless / Custom Setup (Website Writes & Reads)**  
  - **How it works**: We build a front-end form on our website. When a user submits a post, our backend uses `@sanity/client` with a **Write Token** to push the data directly into Sanity.

---

## 3. Custom Domain Hosting & Authentication Overrides

> **Does Sanity allow overriding both sign-ins and hosting the Studio under our own custom domain or subpath (such as `studio.sbrc.com` or `https://sbrc.com/studio`)?**

- Yes.

### Hosting on Our Own Domain or Subpath
Sanity Studio is an open-source React single-page application (SPA). While Sanity provides default hosting at `your-project.sanity.studio`, we can self-host the Studio on our own infrastructure.

- **Requirements**: To make a self-hosted Studio work, we just need to add our custom domain to our project's CORS Origins list in our Sanity management settings so the frontend can securely talk to the Content Lake.

---

## 4. Scheduled Publishing in Sanity

> **Can we schedule content publishing in Sanity?**

Yes, Sanity supports scheduling content out of the box:

- Sanity provides a **Scheduled Publishing** plugin/feature.
- Authors can write a blog post today and set a future date and time (e.g., next Monday at 9:00 AM) for it to automatically publish.
- When using modern frameworks (like Next.js), Sanity can trigger a **Webhook** on that schedule to automatically rebuild or update that specific page on our live site using Incremental Static Regeneration (ISR).
