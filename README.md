 ![A Go gopher at the keyboard, a retro terminal, and the Bangkok skyline along the Chao Phraya River](.//profile-banner.png)

# Hi, I’m Ashok Kumar

**Backend engineer · Go (Golang) · Bangkok, Thailand**

I build HTTP services and command-line tools in Go. I like finding the smallest test that reproduces a bug. In Mattermost, that meant simulating a PostgreSQL deadlock. In 2fa, it took one missing newline.

![Go](https://img.shields.io/badge/Go-007D91?style=flat-square&logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-345D88?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-B63730?style=flat-square&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-B94A0B?style=flat-square&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-176BC0?style=flat-square&logo=docker&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-2A627F?style=flat-square&logo=mysql&logoColor=white)

## Open-source contributions in Go

| Project | What I proposed |
| :--- | :--- |
| [**Mattermost**](https://github.com/mattermost/mattermost/pull/41112)<br>[![PR #41112](https://img.shields.io/github/pulls/detail/state/mattermost/mattermost/41112?label=%2341112&style=flat-square&labelColor=123044)](https://github.com/mattermost/mattermost/pull/41112) | Restore the original IDs on rollback so Mattermost can retry a post insert after a PostgreSQL deadlock. |
| [**Hugo**](https://github.com/gohugoio/hugo/pull/15784)<br>[![PR #15784](https://img.shields.io/github/pulls/detail/state/gohugoio/hugo/15784?label=%2315784&style=flat-square&labelColor=123044)](https://github.com/gohugoio/hugo/pull/15784) | When a page and a leaf bundle share a path, name both files in a warning and show which page Hugo publishes. |
| [**Glow**](https://github.com/charmbracelet/glow/pull/1134)<br>[![PR #1134](https://img.shields.io/github/pulls/detail/state/charmbracelet/glow/1134?label=%231134&style=flat-square&labelColor=123044)](https://github.com/charmbracelet/glow/pull/1134) | Give an explicit filename priority over piped input while keeping `glow -` available for standard input. |
| [**rsc/2fa**](https://github.com/rsc/2fa/pull/44)<br>[![PR #44](https://img.shields.io/github/pulls/detail/state/rsc/2fa/44?label=%2344&style=flat-square&labelColor=123044)](https://github.com/rsc/2fa/pull/44) | Keep `2fa -add` from joining two records when the file ends without a newline. |

<details>
<summary><strong>Why did Mattermost reject the retry before it reached PostgreSQL?</strong></summary>

The first insert assigned an ID to the post in memory. PostgreSQL rolled back the transaction, but the Go struct kept that ID. On retry, the store rejected the post before it could issue another insert.

I added a regression test that simulates a deadlock on the first attempt and checks that the retry saves exactly one post. During review, I extended the fix to cover the IDs on attached files and burn-on-read messages.

[See the implementation and tests](https://github.com/mattermost/mattermost/pull/41112/files)

</details>

[View all my pull requests →](https://github.com/search?q=is%3Apr+author%3Aashokjangra1003&type=pullrequests)

## Go projects

<table>
  <tr>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/ashokjangra1003/email-dispatch">Email Dispatch</a></h3>
      <p><code>Goroutines</code> <code>Channels</code> <code>SMTP</code></p>
      <p>A CLI that sends personalized email from a CSV. An unbuffered channel pauses the reader when all workers are busy.</p>
      <a href="https://github.com/ashokjangra1003/email-dispatch/blob/main/main.go">See the worker pool →</a>
    </td>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/ashokjangra1003/url-shortner">URL Shortener</a></h3>
      <p><code>net/http</code> <code>JSON</code> <code>Redirects</code></p>
      <p>A Go service that stores short links in memory. Its HTTP handler returns a 302 redirect or a 404 for an unknown ID.</p>
      <a href="https://github.com/ashokjangra1003/url-shortner/blob/main/main.go">See the HTTP handlers →</a>
    </td>
  </tr>
</table>

## Currently building · GridWise TH

**Can I serve the same 256 reports with less energy and still meet every deadline?**

GridWise TH started as a Go project to forecast electricity and water demand around Bangkok. I’m now testing a Go API backed by PostgreSQL in Docker on my Mac.

I compare calculating totals on demand with reading precomputed summaries. For each database connection pool size, I measure energy per report and count how often requests wait for a connection or miss a deadline.

## GitHub activity

<p>
  <img width="39%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ashokjangra1003&amp;theme=github_dark" alt="Ashok’s GitHub contributions and pull request statistics">
  <img width="58%" src="https://streak-stats.demolab.com/?user=ashokjangra1003&amp;theme=github-dark-blue&amp;hide_border=true" alt="Ashok’s current and longest GitHub contribution streaks">
</p>

## Connect with me

I’ve spent seven years in IT, including work on payment integrations, inventory, and order processing with Magento 2, Adobe Commerce, and Shopify. I’m open to Go backend roles and part-time API integration projects.

[Connect on LinkedIn](https://www.linkedin.com/in/ashok-kumar-1405b51aa/) · [Browse my repositories](https://github.com/ashokjangra1003?tab=repositories)

---

<sub>Banner illustration adapted from the <a href="https://go.dev/wiki/Gopher">Go gopher</a> by Renee French, licensed under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
