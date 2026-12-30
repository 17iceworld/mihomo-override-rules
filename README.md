# Mihomo Override Rules

Modular Mihomo override rules for Sparkle. This repository keeps routing, DNS policy, icons, and public rule-provider wiring separate from private VPS subscription data.

## What This Includes

- Three generated overrides:
  - `mihomo-override.yaml`: light profile for common AI, Google, YouTube, Telegram, GitHub/GitLab, domestic, non-China, private, ad-block, and final routing.
  - `mihomo-override_full.yaml`: expanded profile with Apple CN/Global, Microsoft/OneDrive, TikTok, X/Twitter, Instagram, Reddit, Game, and extra AI routing.
  - `verge-override.yaml`: lightweight Clash Verge Rev Merge override (7 core groups, omits `allow-lan` and `mode` so Verge UI controls remain active, keeps full DNS leak protection, safe `sniffer`, Parsec, RustDesk, Anime1, Bilibili PCDN, QUIC reject, and China game download direct routing).
- Clean strategy group names such as `PROXY`, `Auto`, `Anime1`, `AI`, `AdBlock`, `Domestic`, and `Final`.
- PNG proxy group icons from `icons/`, referenced through GitHub raw URLs.
- Inline custom domain rules under `rules/` for Anime1, AI, Apple CN, Bilibili, Bilibili PCDN, direct CN, direct global, X, Instagram, and Reddit.
- Remote MetaCubeX MRS rule providers for private domains/IPs, common services, China geosite/geoip, China game download/game CDNs, ads, and game platforms.
- Domain sniffer (`modules/sniffer.yaml`) enabled in safe mode (`override-destination: false`, `force-dns-mapping: true`, `parse-pure-ip: true`) with `skip-domain` and private `skip-dst-address` exclusions.
- Global connection tuning (`unified-delay`, `tcp-concurrent`, TCP keep-alive) and non-China QUIC (`UDP/443`) rejection for better stability over TCP-based self-hosted proxies.
- Process-aware Parsec routing: private and mainland China peer IPs use `DIRECT`, all other Parsec traffic uses `PROXY`, and Parsec STUN remains direct for P2P negotiation.
- Process-aware RustDesk routing: `admin.rustdesk.com` and `api.rustdesk.com` use `PROXY`, while STUN (including UDP/443), rendezvous, and peer traffic use `DIRECT`, with `rs-ny.rustdesk.com` and `+.ts.net` added to `fake-ip-filter`.
- DNS policy using `fake-ip` (with IPv6 `fake-ip-range6: fc00::/18`), AliDNS/DNSPod DoH for private, China, Bilibili, China game downloads, mainland China AI, Apple CN, and general Microsoft/OneDrive rules, and Cloudflare/Google DoH for AI and other proxied or global rules.
- Explicitly closed LAN access and routed DNS transports (`#DIRECT` for bootstrap and direct-DNS exceptions, and `#PROXY` for AI and other global queries). AI DNS policies precede Microsoft/OneDrive so overlapping services such as Copilot keep using proxy DNS.

## Profile Differences

### Light

`mihomo-override.yaml` is built from:

- `modules/dns.yaml`
- `modules/sniffer.yaml`
- `modules/proxy-groups.yaml`
- `modules/rule-providers.yaml`
- `modules/rules.yaml`

Light groups:

```text
Auto, Anime1, PROXY, AI, AdBlock, YouTube, Google, Telegram, GitHub, NonChina, Private, Domestic, Final
```

Light routing covers direct/private traffic, custom direct domains, ads, mainland China AI, global AI, OpenAI, YouTube, Google, Telegram, GitHub/GitLab, China domain/IP, non-China domains, Google IP, Telegram IP, and final fallback. Mainland China AI such as DeepSeek, Kimi, Doubao, and Tongyi uses the `Domestic` group so it stays direct by default.

`anime1.me`, `hanime1.me`, and their subdomains use the dedicated `Anime1` latency-test group. The group includes subscription nodes automatically but excludes common Japanese country, flag, and city labels. If no non-Japanese node remains, it rejects the connection instead of falling back to an unrestricted group.

Google and GitHub default to the `AI` group so Gemini and Copilot authentication use the same selected exit as their AI service traffic. Full applies the same default to Microsoft for shared Copilot login endpoints. Existing profiles with `store-selected` may retain an older manual group selection; select `AI` once in those groups to opt into the shared exit.

### Full

`mihomo-override_full.yaml` is built from:

- `modules/full-dns.yaml`
- `modules/sniffer.yaml`
- `modules/full-proxy-groups.yaml`
- `modules/full-rule-providers.yaml`
- `modules/full-rules.yaml`

Full includes every light group plus:

```text
Apple CN, Apple, Microsoft, TikTok, X, Instagram, Reddit, Game
```

Full also adds rule providers for `anthropic`, `apple-cn`, `apple`, `microsoft`, `onedrive`, `tiktok`, `twitter`, `instagram`, `reddit`, `category-games`, `steam`, `epicgames`, `xbox`, `playstation`, and `nintendo`. Both profiles now include MetaCubeX `category-ai-cn` ahead of global AI rules.

## Repository Layout

```text
.
├── README.md
├── mihomo-override.yaml
├── mihomo-override_full.yaml
├── verge-override.yaml
├── icons/
│   ├── adblock.png
│   ├── ai.png
│   ├── anime1.png
│   ├── apple-cn.png
│   ├── apple.png
│   ├── auto.png
│   ├── domestic.png
│   ├── final.png
│   ├── game.png
│   ├── github.png
│   ├── google.png
│   ├── instagram.png
│   ├── microsoft.png
│   ├── nonchina.png
│   ├── private.png
│   ├── proxy.png
│   ├── reddit.png
│   ├── telegram.png
│   ├── tiktok.png
│   ├── x.png
│   └── youtube.png
├── modules/
│   ├── dns.yaml
│   ├── full-dns.yaml
│   ├── full-proxy-groups.yaml
│   ├── full-rule-providers.yaml
│   ├── full-rules.yaml
│   ├── proxy-groups.yaml
│   ├── rule-providers.yaml
│   ├── rules.yaml
│   ├── sniffer.yaml
│   ├── verge-dns.yaml
│   ├── verge-proxy-groups.yaml
│   └── verge-rules.yaml
├── rules/
│   ├── anime1.yaml
│   ├── ai.yaml
│   ├── apple-cn.yaml
│   ├── bilibili-pcdn.yaml
│   ├── bilibili.yaml
│   ├── direct-cn.yaml
│   ├── direct-global.yaml
│   ├── instagram.yaml
│   ├── reddit.yaml
│   └── x.yaml
├── scripts/
│   └── build-override.js
├── tests/
│   └── cases.yaml
└── package.json
```

`icons/anime1.png` is a 128×128 derivative of the transparent 260×260 site image published by Anime1 at `https://sta.anicdn.com/logo/260x260.png`.

## Build And Test

```bash
npm run build
npm test
```

`npm run build` merges the configured module files in `scripts/build-override.js`, expands each `payload-from` rule file, applies the selected rule mirror, then writes both generated override files. The default mirror remains `gh-proxy` for restricted networks; choose another source when building if needed:

```bash
RULE_MIRROR=direct npm run build
RULE_MIRROR=jsdelivr npm run build
```

Supported values are `direct`, `gh-proxy`, and `jsdelivr`. Use the same value with `npm test` when checking a non-default generated profile.

`npm test` runs the build in check mode. It validates:

- no tab indentation in modules, rule files, or test cases
- no duplicate top-level YAML keys within each generated profile
- all `RULE-SET`, `GEOIP`, and `MATCH` outbounds reference existing groups
- all referenced rule providers exist
- HTTP rule providers include required fields
- generated rule-provider URLs do not use unproxied raw GitHub URLs
- DNS `rule-set:` policies reference existing providers
- Microsoft/OneDrive DNS exceptions use `#DIRECT`, while higher-priority overlapping AI policies use `#PROXY`
- generated overrides are current and check mode never rewrites them
- proxy groups have no unknown references or dependency cycles
- the Anime1 group is an automatic group with strict Japanese-node exclusion, no unrestricted fallback, and representative JP/non-JP node-name coverage
- rules contain no duplicates, end in exactly one `MATCH`, and IP rules use `no-resolve`
- Parsec process rules enter an ordered private/CN-IP/direct-else-proxy sub-rule, while only its STUN endpoints receive unconditional direct exceptions
- RustDesk process rules enter an ordered sub-rule that proxies `admin.rustdesk.com` and `api.rustdesk.com` and routes remaining traffic `DIRECT` ahead of general service and QUIC reject rules, with `rs-ny.rustdesk.com` and `+.ts.net` in `fake-ip-filter`
- encrypted DNS bootstrap, `fake-ip-range6`, closed LAN access, safe `sniffer` mode, global connection tuning, and explicit direct-exception/proxy DNS routes
- non-China QUIC (`UDP/443`) reject placement, Bilibili PCDN precedence over `direct-cn-domain` and `bilibili-domain`, and China game download/game direct precedence over `Game`
- cases in `tests/cases.yaml` reference valid rules in the full profile
- inline-domain cases resolve to the expected first matching inline provider and outbound

Run the networked Mihomo integration suite separately:

```bash
npm run test:runtime
```

It discovers Mihomo from `MIHOMO_BIN`, the Clash Party sidecar, or `PATH`, then verifies that every remote MRS in the full profile downloads through the configured mirror and decodes with Mihomo. After decoding, every case in `tests/cases.yaml` must match its expected first inline or remote provider. The suite also starts isolated Mihomo instances to check `/rules` API order, runtime match logs, intentionally overlapping providers, IPv6-only loopback traffic, cached-provider offline restart, and a no-cache download failure that must not reach a DIRECT target. The suite needs network access and an installed Mihomo binary.

It also runs a compatibility audit against a credential-free three-node fixture. To audit a real subscription without modifying or printing its nodes:

```bash
npm run audit:subscription -- /absolute/path/to/subscription.yaml
```

For cross-platform TUN and performance verification, follow `tests/CROSS_PLATFORM_TESTS.zh-CN.md`. The benchmark commands require at least ten samples:

```bash
npm run benchmark -- --label baseline --profile light --network home --runs 10 --output baseline.json
npm run benchmark -- --label candidate --profile light --network home --runs 10 --output candidate.json
npm run benchmark:compare -- baseline.json candidate.json
```

Only compare adjacent runs from the same platform and network. The comparator rejects median DNS or request regressions above 10%.

Generated files start with:

```yaml
# Generated by scripts/build-override.js.
# Edit files under modules/ and rules/ instead.
```

Edit `modules/` and `rules/`, then rebuild.

## Sparkle Usage

1. Add your VPS subscription in Sparkle.
2. Add one override as a remote override.

Light:

```text
https://raw.githubusercontent.com/<your-user>/<your-repo>/main/mihomo-override.yaml
```

Full:

```text
https://raw.githubusercontent.com/<your-user>/<your-repo>/main/mihomo-override_full.yaml
```

3. Apply the profile and check that Mihomo starts without provider or strategy group errors.

## Verification Cases

The checked cases live in `tests/cases.yaml` and target the full profile:

- `chatgpt.com`, `claude.ai`, `claude.com`, `chat.com`, `gemini.google.com`, `copilot.microsoft.com`, `cursor.com`, and `grok.x.com` -> `AI`
- `deepseek.com` -> `Domestic`
- `anime1.me`, `hanime1.me`, and their subdomains -> `Anime1` using a non-Japanese node
- `apple.com.cn` -> `Apple CN`
- `icloud.com` -> `Apple`
- `microsoft.com` -> `Microsoft`
- `tiktok.com` -> `TikTok`
- `x.com` -> `X`
- `instagram.com` -> `Instagram`
- `reddit.com` -> `Reddit`
- `store.steampowered.com` -> `Game`
- `baidu.com` -> `Domestic`
- `dogni.work` -> `DIRECT`
- `stun.parsec.app` and `stun6.parsec.app` -> `DIRECT`
- `example.cn` -> `DIRECT`

Additional manual checks:

- `youtube.com` -> `YouTube`
- `google.com` -> `Google`
- `telegram.org` -> `Telegram`
- `github.com` and `gitlab.com` -> `GitHub`
- geolocation non-China domains -> `NonChina`
- domains from MetaCubeX `category-ads-all` -> `AdBlock`
- AI and other global DNS leak tests should not show the local ISP DNS; private, China, Apple CN, mainland China AI, and general Microsoft/OneDrive domains may resolve through AliDNS or DNSPod DoH

## Rule Order

Routing is intentionally ordered from specific to broad:

1. private and explicit custom exceptions
2. Parsec and RustDesk process routing sub-rules
3. ad blocking
4. service-specific rules
5. broad China domain/IP rules
6. non-China domain rules
7. Google and Telegram IP rules
8. final fallback

Put allow/direct exceptions before broad remote rule providers if a site is overmatched.

## Ad Blocking

Ad blocking uses the remote MetaCubeX `category-ads-all` MRS provider:

```yaml
RULE-SET,category-ads-all,AdBlock
```

If a site or app breaks because of overblocking, switch the `AdBlock` group to `DIRECT` temporarily or add a narrower allow/direct rule before the ad rule.

## Security Rules

Never commit:

- VPS subscription URLs
- proxy server addresses intended to stay private
- UUIDs, passwords, private keys, tokens, or cookies
- home IPs, personal domains that should stay private, or internal network details
