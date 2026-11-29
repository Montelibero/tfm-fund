# Pages cutover for tfm.fund

## Candidate artifact

The `check` job packages a clean checkout on both pull requests and `main`.
Download the **github-pages** artifact from the run for the revision under review.
It contains a single `artifact.tar`. Only `main` can reach the deployment job.
To reproduce the archive from the repository root on Linux with GNU tar:

```sh
RUNNER_TEMP=$(mktemp -d)
python3 scripts/check.py
tar --dereference --hard-dereference --directory public -cf "$RUNNER_TEMP/artifact.tar" .
python3 scripts/check-archive.py "$RUNNER_TEMP/artifact.tar"
```

The candidate contains 32 public files. They comprise the selector, four locales
and 404 page, shared CSS and copy script, 17 media files, domain and crawler
metadata, `llms.txt`, and the discovery index and Markdown guide under
`/.well-known/agent-skills/`. The archive check compares every file with the
checked publication tree and rejects extra members and links. CI serves the
extracted tar to Chromium. For nested 404 recovery, it serves the archived
error page at a missing URL and follows all four language links by keyboard.

The qualification pass exercised English, Russian, Spanish and Montenegrin at
320, 768 and 1280 CSS pixels with page JavaScript disabled. It covered language
switching, section links, disclosures, manual address selection and outbound
wallet and support links. All four locales also passed a touch-navigation check
in WebKit at 320 × 568. A local server returned the archived 404 page for a
nested missing URL. Its recovery links assume the production domain root.
Canonical, sitemap and social URLs name `https://tfm.fund/` even in a preview.

## Payment and content sign-off

| Reference | Expected value |
| --- | --- |
| Donation recipient on Stellar mainnet | `GCSAXEHZBQY65URLO6YYDOCTRLIGTNMGCQHVW2RZPFNPTEJN6VN7TFIN` |
| EURMTL issuer | `GACKTN5DAZGWXRWB2WLM6OPBDHAMT6SJNGLJZPQMEZBUR4JUGBX2UK7V` |
| Council multisig, for governance | `GDOJK7UAUMQX5IZERYPNBPQYQ3SHPKGLF5MBUKWLDL2UV2AY6BIS3TFM` |

The recipient and Council account match the charter and the previous site's
configuration. The issuer publishes the same EURMTL key. Sunce Wallet 1.11.1's
parser read the archived SEP-7 link as a mainnet EURMTL payment to the address
above with the amount unset. Chrome offered to open Sunce on macOS. The OS
opened the wallet, but the test did not establish a visible payment preview.
[Fund statute](https://github.com/3TFM/Notary/blob/main/fund/002_Statute.md) ·
[Issuer metadata](https://mtlf.me/.well-known/stellar.toml) ·
[Legacy configuration](https://github.com/Montelibero/tfm-fund/blob/452c542/config.php) ·
[SEP-7](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0007.md)

- [ ] Open the native link in a compatible installed wallet. Verify mainnet,
  the full recipient and issuer above, and an editable amount in the payment
  form. Cancel. Hold cutover until a maintainer can verify the preview.
- [ ] Open each Telegram preset in MyMTLWalletBot. The public handoff and the old
  site agree on `eurmtl_tfm_voice-10`, `-50` and `-100`. The bot resolves the
  username internally. Verify the resolved recipient, EURMTL asset and displayed
  amount for each, then cancel before signing or confirming. Hold cutover if an
  identifier differs or cannot be verified. [Legacy redirect](https://github.com/Montelibero/tfm-fund/blob/452c542/donate.php) · [Wallet handler](https://github.com/attid/MyMTLWalletBot/blob/42ab2947cd549ea3990d7b6e7265d56244d9edc2/bot/routers/send.py#L358-L403)
- [ ] Confirm the Council still accepts the three listed assets and controls
  `TFM_contact_bot`, `TFM_talk` and `tfm_voice`. Their public destinations match
  the fund overview. The site links directly to payment requests only for EURMTL.
  [Fund overview and contacts](https://monte.wiki/ru/Третий_фонд_Монтелиберо)
- [ ] Approve the public AI guide and inherited `ai-train=yes` in `robots.txt`.
  The fund reports support a mapping grant in Montenegro, a LibertyCon booth
  and four MTL-TV episodes. A Bar-specific open-data grant, festival speaker
  costs and printing of *Free Private Cities* still need sources for publication.
  [Mapping grant](https://t.me/tfm_voice/18) · [Conference and TV report](https://t.me/tfm_voice/10)

## Prepare Pages while PHP serves production

1. Save the current apex and `www` web records and TTLs. Record the serving PHP
   revision, document root, virtual-host configuration and certificate renewal
   setup. If the old host deploys from `main` through a job, webhook or timer,
   disable that deployment or pin it to the currently served revision before
   merging. Keep the PHP site and its HTTPS certificate available for rollback.
2. In [repository Settings → Pages](https://github.com/Montelibero/tfm-fund/settings/pages),
   set **Build and deployment → Source** to **GitHub Actions**. Restrict the
   `github-pages` environment to `main` and require the PR's `check` job before
   merging `static-production` into `main`. Confirm `check` and `deploy` both
   pass on the resulting `main` commit. If needed after fixing Pages settings,
   run **Check and publish static site** from the Actions tab with `main` selected.
   [Publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
3. Open the deployment URL from the `github-pages` environment. Before attaching
   `tfm.fund`, smoke-test the selector, four locale pages, assets and discovery
   files under the project URL, normally `https://montelibero.github.io/tfm-fund/`.
   Test the custom 404 recovery and canonical URLs on `tfm.fund` after switching.
   Complete the payment and content sign-off above before moving traffic.
4. In the Montelibero organisation's **Settings → Pages**, add `tfm.fund`, add the
   TXT record GitHub supplies, and verify the domain. Keep that TXT record. Then
   set **Custom domain** to `tfm.fund` in the repository's Pages settings and save
   it before changing web DNS. `public/CNAME` records the intended domain. The
   custom Actions workflow uses the repository setting for the domain assignment.
   [Domain verification](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages) · [Custom domain setup](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

## Switch traffic

If the provider allows it, lower the web-record TTL in advance and wait out the
previous TTL. In a maintenance window, replace the old web records for the names
being moved with the GitHub Pages records below. Preserve mail records, unrelated
TXT records, and other subdomains. Remove stale apex AAAA records even if you are
publishing over IPv4 only. If DNS is proxied, use DNS-only records for direct
Pages hosting. If you already restrict certificate issuers with CAA, authorize
`letsencrypt.org` for Pages. [GitHub DNS and TLS troubleshooting](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages)

| Name | Type | Values |
| --- | --- | --- |
| `@` | `A` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| `@` | `AAAA` if using IPv6 | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
| `www` | `CNAME` if serving `www.tfm.fund` | `montelibero.github.io.` |

Each address is a separate record. Check the [current GitHub DNS values](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#dns-records-for-your-custom-domain)
at cutover. After GitHub's DNS check succeeds and a valid certificate is served
for `tfm.fund`, enable **Enforce HTTPS**. Allow time for TLS issuance after the DNS
switch. The old PHP site sent HSTS, so clients with that policy cached require
working HTTPS throughout. [Pages HTTPS setup](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)

## Verify the public site

Run these checks from outside the old host after the DNS change.

```sh
dig +noall +answer tfm.fund A
dig +noall +answer tfm.fund AAAA
dig +noall +answer www.tfm.fund CNAME
curl -fsSL -o /dev/null -w '%{url_effective} %{http_code}\n' http://tfm.fund/
# Run if www was migrated as well. Expect https://tfm.fund/ and HTTP 200.
curl -fsSL -o /dev/null -w '%{url_effective} %{http_code}\n' https://www.tfm.fund/
```

Expect the selector, four locale pages, styles, JavaScript, images and metadata
to return `200`. Expect the nested missing path, retired PHP endpoints and
repository-only files to return `404`. Open the nested error in a browser and
follow its language links. Verify the locale switch, the copy button and social
card URLs. Check that each payment link presents the intended asset and recipient
and cancel before confirming.

```sh
(
  set -eu
  base=https://tfm.fund
  status() { curl -sS -o /dev/null -w '%{http_code}' "$base$1"; }
  for path in / /eng/ /rus/ /spa/ /cnr/ /style.css /assets/copy.js \
    /media/cover.webp /robots.txt /sitemap.xml /llms.txt \
    /.well-known/agent-skills/index.json \
    /.well-known/agent-skills/montelibero-tfm-info/SKILL.md; do
    code=$(status "$path")
    [ "$code" = 200 ] || { printf '%s returned %s, expected 200\n' "$path" "$code"; exit 1; }
  done
  for path in /missing/nested/page /donate.php /set-lang.php /README.md /scripts/check.py; do
    code=$(status "$path")
    [ "$code" = 404 ] || { printf '%s returned %s, expected 404\n' "$path" "$code"; exit 1; }
  done
)
```

Check the two discovery responses. The index must serve `application/json` and
the guide `text/markdown` or `text/plain`. Download the guide and compare its
`shasum -a 256` output with the `sha256:` digest in the live index.

The old `/` locale redirect and language cookie give way to the static selector.
Existing locale paths still work. Update references to `donate.php` to the
relevant locale's `#donate` section. The HTML carries its CSP, referrer policy
and discovery links in the document. Any response headers formerly set by PHP
depend on the new host and should be verified separately if required.

## Roll back

- **Site regression** — if a known-good static release exists, restore it through
  a PR to `main`, deploy it and repeat the public smoke checks. If the initial
  static release needs to be taken out of service, restore DNS to the PHP host.
- **Hosting, DNS or TLS failure** — restore the saved web records to the verified
  PHP host. Check DNS, HTTPS, locales and the old donation handoff without sending
  funds. Keep the domain claimed on Pages until cached records have expired and
  retain the organisation's verification TXT record.
