# Weekly radar source policy and watchlist

Sources below are **monitoring inputs**, not automatic endorsements. Website feeds/pages may move; re-verify URLs, publication dates and applicable terms on every scan.

## Tier 1 — preferred primary sources
| Pillar / reader | Sources to check | Signals worth exploring |
| --- | --- | --- |
| Agent engineering / reliability | [OpenAI Developers changelog](https://developers.openai.com/api/docs/changelog), [OpenAI engineering](https://openai.com/research/), [Anthropic engineering](https://www.anthropic.com/engineering), [GitHub Changelog](https://github.blog/changelog/) | durable state, retries, evals, failure modes, observability, context portability, tool security |
| Open-source AI / inference | [Hugging Face Blog](https://huggingface.co/blog), [PyTorch Blog](https://pytorch.org/blog/), [vLLM releases](https://github.com/vllm-project/vllm/releases), [llama.cpp releases](https://github.com/ggml-org/llama.cpp/releases) | model serving correctness, model/agent/harness portability, profiling, production benchmarks |
| Infra / application runtime | [Cloudflare Blog](https://blog.cloudflare.com/), [Vercel Changelog](https://vercel.com/changelog), [Kubernetes Blog](https://kubernetes.io/blog/), [CNCF](https://www.cncf.io/blog/) | resilience, deployment safety, inference cost, edge trade-offs, emerging standards |
| Frontend / product engineering | [web.dev](https://web.dev/blog), [Next.js blog](https://nextjs.org/blog), [GitHub engineering](https://github.blog/engineering/) | practical frontend architecture, UX/perf, AI developer tooling |
| Commerce / B2B product | [Shopify developer changelog](https://shopify.dev/changelog), [Wix developers](https://dev.wix.com/docs), [Google Search Central](https://developers.google.com/search/blog) | headless commerce, product discovery, procurement UX, agent-search answerability, practical SEO |
| Security / standards | [CISA advisories](https://www.cisa.gov/news-events/alerts), [IETF RFCs](https://www.rfc-editor.org/), [OWASP](https://owasp.org/) | actionable deployment and agent security implications |

## Additional technology sectors — rotate by consequence, not a quota
| Sector | First-party starting points | Questions |
| --- | --- | --- |
| Hardware / semiconductors / networking | [IEEE Spectrum](https://spectrum.ieee.org/), chip makers' technical release notes, [IETF](https://www.ietf.org/) | integration, interoperability, performance baselines, supply constraints |
| Energy / climate / industrial infrastructure | [IEA](https://www.iea.org/), [NREL](https://www.nrel.gov/), [NIST](https://www.nist.gov/) | cost curves, operational maturity, sensing, reliability, field conditions |
| Robotics / manufacturing / automation | [NIST manufacturing](https://www.nist.gov/manufacturing), manufacturer manuals and verifiable deployments | safety, integration cost, human-in-the-loop workflows |
| Space / earth observation / science | [NASA](https://www.nasa.gov/), [ESA](https://www.esa.int/), [ISRO](https://www.isro.gov.in/) | emerging capabilities, terrestrial transfer, extreme-environment constraints |
| Health / accessibility / public-interest technology | [WHO](https://www.who.int/), [NIH](https://www.nih.gov/), standards bodies | evidence quality, privacy, safety, practical adoption |
| Cross-sector technology | original research, specifications, government data and independent replications | overlooked connections and plausible secondary effects |

Source lists are starting points, not endorsements or mandatory weekly quotas. Use relevant primary documents and dated verification for the exact development.

## Audience and active-conversation scan
When authorized access exists, inspect current discussions in relevant technology communities across LinkedIn, X, Hacker News, Reddit, industry forums, research and open-source channels. Record source, publication date, audience question, objections, and visible activity; compare multiple independent discussions when calling something a trend. Relevance and substantive original contribution matter more than riding an unrelated viral topic. If social discovery is unavailable, label momentum unknown and continue evidence-based research rather than fabricate it.

## Tier 2 — corroboration and real problems
- [arXiv recent CS](https://arxiv.org/list/cs/recent) and cited peer-reviewed work (evaluate methodology, date, benchmarks and bias).
- [Hacker News](https://news.ycombinator.com/) and relevant [Reddit](https://www.reddit.com/) discussions for **user pain, criticism and counterexamples**, not factual confirmation.
- Maintainer release notes, GitHub issues and credible reproduction repos; track actual versions and open issues.
- Founder/operator field reports with concrete implementation and constraints, marked anecdotal.

## Tier 3 — weak signals only
Viral tweets, startup hype, unsourced charts, rumor accounts, promotional newsletters and press releases without technical detail. They can prompt investigation but cannot stand as final evidence.

## Topic coverage policy
No fixed allocation to AI, software or any other sector. Scan broadly for consequential changes, then rank candidates by reader relevance, original cross-field insight, evidence quality, practical application, and credible timeliness. Prioritize real mechanisms and overlooked constraints. A strong evergreen implementation insight can outrank a trend; a topical signal can be worth exploring without being worth posting. Track coverage over time to detect unintentional topical monoculture, not to force equal representation.

## Source verification rubric
Record exact URL, publication date, underlying event date, and whether the writer has a direct role or commercial incentive. Seek original technical detail. For 'X is 10x faster', preserve baseline, workload, metric definition and version; do not claim universal performance. For market access or export controls, distinguish proposal, law, enforcement, selected products and geography.
Deduplicate syndicated articles into one event. Don't copy long passages; synthesize and link.
