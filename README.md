# phishing-email-analyzer
Phishing email analyzer that scores sender, SPF/DKIM/DMARC, link, and attachment red flags. Runs as a Python CLI, a Gmail add-on, an Outlook add-in, and a browser checker for any email app. All analysis is local.

# Phishing Email Analyzer

A phishing detection tool that inspects an email's headers, links, and attachments, scores the red flags it finds, and gives a verdict: **LIKELY PHISHING**, **SUSPICIOUS**, or **LOW RISK**.

It runs as a **Python command-line tool**, a **Gmail add-on**, an **Outlook add-in**, and a **browser page for any email app**. All four share the same detection logic, and every version analyzes the email **locally**: nothing is uploaded, stored, or sent to a server.

## Features

| Area | What it detects |
|---|---|
| **Sender** | Reply-To address pointing to a different domain than the sender |
| **Authentication** | Failed or missing SPF, DKIM, and DMARC results |
| **Links** | Link text that shows one site but goes to another · links to raw IP addresses · URL shorteners · punycode look-alike domains |
| **Attachments** | Risky file types (`.exe`, `.js`, `.iso`…) · double extensions (`invoice.pdf.exe`) · files whose **bytes** reveal a Windows executable even when the name looks harmless · SHA-256 hashes for VirusTotal lookups |
| **Scoring** | Each finding is weighted (strong 3 / medium 2 / weak 1) and summed into a risk score and verdict |

## How it works (and why each check matters)

**Reply-To mismatch.** Attackers spoof the visible *From* address but set *Reply-To* to a mailbox they control, so replies go to them.

**SPF, DKIM, DMARC.** The receiving mail server records these results in the `Authentication-Results` header. SPF checks whether the sending server is allowed to send for the domain. DKIM verifies a cryptographic signature. DMARC ties both to the *From* address the reader actually sees, which makes `dmarc=fail` the strongest single signal. The tool reads only the **first** (top-most) header, because that one is added by the recipient's own server; attackers can insert fake ones lower down.

**Deceptive links.** Every link has visible text and a real destination (`href`). Phishing exploits the gap between them: text saying `https://www.paypal.com` while the link goes to `185.22.33.44`. Legitimate companies rarely link to raw IP addresses. Shorteners hide the destination. Punycode domains (`xn--…`) can display as look-alikes using characters from other alphabets (a homograph attack).

**Attachments.** Windows hides known extensions by default, so `invoice.pdf.exe` appears as `invoice.pdf`. The tool also checks **magic bytes**: Windows executables start with `MZ`, so a file named `invoice.pdf` that starts with `MZ` is a program in disguise. Filenames are controlled by the attacker; file contents can't be faked without breaking the file.

**Design principle:** never trust data the attacker controls. Content-Type labels, filenames, and display names are all written by the sender, so the checks rely on evidence that's harder to fake.

## Usage

### 1. Python command-line tool

Requires Python 3.8+ and no extra packages.

```
python analyzer.py samples/practice_phish.eml
```

Sample output:

```
==================================================
Subject: URGENT: Your account has been suspended
From:    "PayPal Support security@paypal.com" <alerts@paypa1-secure.xyz>
Verdict: LIKELY PHISHING (score 23)
--------------------------------------------------
[2] Reply-To domain (random-mailbox.ru) differs from From domain (paypa1-secure.xyz)
[3] SPF failed (fail)
[1] No DKIM result
[3] DMARC failed (fail)
[3] Link uses a raw IP address: 185.22.33.44
[3] Link text shows www.paypal.com but goes to 185.22.33.44
[2] Link uses a URL shortener: bit.ly
[3] Risky attachment type: invoice.pdf.exe
[3] Double extension (disguised file): invoice.pdf.exe
==================================================
```

### 2. Any email app (browser checker)

Save the suspicious email as an `.eml` file, then open `web/eml-checker/index.html` (or the hosted version on GitHub Pages) and drop the file in. It works with Gmail, Outlook, Apple Mail, Thunderbird, Yahoo, and any client that can export `.eml`. The file is analyzed inside the browser and never uploaded.

### 3. Gmail add-on

1. Go to [script.google.com](https://script.google.com) and create a new project.
2. Open **Project Settings** and check *Show "appsscript.json" manifest file in editor*.
3. Replace the contents of `appsscript.json` with `gmail-addon/appsscript.json`.
4. Create a script file named `Analyzer` and paste in `gmail-addon/Analyzer.gs`. Replace `Code.gs` with `gmail-addon/Code.gs`.
5. Click **Deploy → Test deployments → Install**.
6. Open Gmail, open any email, and click the add-on's shield icon in the right sidebar.

It requests only `gmail.addons.current.message.readonly`, which grants access to **the email that's open, not your whole inbox**.

### 4. Outlook add-in

The task pane is hosted on GitHub Pages:

1. In the repository settings, enable **Pages** (deploy from the `main` branch, root folder).
2. In `web/outlook-addin/manifest.xml`, replace every `YOUR-USERNAME` with your GitHub username, then commit and push.
3. Optional: validate it with `npx office-addin-manifest validate web/outlook-addin/manifest.xml` (requires Node.js).
4. In Outlook on the web or the new Outlook, go to **Get Add-ins → My add-ins → Add a custom add-in → Add from file**, and choose `manifest.xml`.
5. Open an email and click **Check for phishing**.

It requests only the `ReadItem` permission and requires Mailbox API 1.8 (Outlook on the web, new Outlook, and Microsoft 365 desktop).

## Project structure

```
phishing-email-analyzer/
├── analyzer.py               # Python command-line tool
├── samples/                  # Safe, made-up test emails
│   ├── practice_phish.eml
│   └── legit_email.eml
├── web/
│   ├── core/
│   │   ├── analyzer.js       # Shared detection logic (JavaScript port)
│   │   ├── report.js         # Shared results display
│   │   └── style.css
│   ├── eml-checker/          # Drag-and-drop page for any email app
│   └── outlook-addin/        # Outlook task pane, manifest, icons
└── gmail-addon/              # Gmail add-on (Apps Script)
```

The JavaScript version uses an **adapter** design: each platform collects the email into the same simple object (from, reply-to, authentication results, HTML, attachments) and passes it to one shared analyzer. Supporting another email platform only needs a new adapter. `gmail-addon/Analyzer.gs` is a copy of `web/core/analyzer.js` because Apps Script can't load files from the web; keep them identical.

## Security and privacy

- **Local analysis only.** No servers, no logging, no stored emails.
- **Least privilege.** Both add-ons can read only the email that's currently open.
- **Safe display.** Findings contain attacker-controlled text (hostnames, filenames), so the browser versions insert it as plain text, never as HTML, to prevent script injection.
- **Safe samples.** The test emails are fabricated. The "attachment" is 12 harmless bytes that only begin with an executable signature.

## Limitations

- **Phishing from real accounts.** If an attacker takes over a legitimate account, SPF, DKIM, and DMARC all pass. A low score does not mean an email is safe.
- **Regex HTML parsing.** Links are found with a regular expression, which unusual or deliberately malformed HTML can evade. A full HTML parser would be more robust.
- **Look-alike domains without punycode** (like `paypa1.com`) are not detected yet.
- **Malicious documents.** Macros or exploits inside Office files or PDFs are not analyzed; only the file type and signature are checked.
- **Header trust.** The tool assumes the top `Authentication-Results` header comes from the recipient's own server.
- **Hand-tuned weights.** The scores were chosen by judgment and tuned on a small set of samples, not measured against a large dataset.

## Future plans

- Look-alike domain detection by comparing against well-known brands
- Threat-intelligence lookups (VirusTotal, URLhaus) with user-supplied API keys
- Analysis of the `Received` header chain
- Automated tests with `unittest`
- Measuring detection and false-positive rates against public phishing datasets
