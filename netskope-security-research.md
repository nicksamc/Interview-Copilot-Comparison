# Netskope Security Research: Monitoring Capabilities Analysis

## Overview

This document analyzes the monitoring capabilities of **Netskope** (note: spelled with a 'k', not NetScope) when deployed with full configuration on an employee's work computer, particularly when combined with a managed browser.

---

## 1. SSL/TLS Decryption & Man-in-the-Middle (MITM)

### Yes, Netskope Performs MITM SSL Interception

**How it works:**
- Netskope intercepts SSL/TLS connections between your browser and websites
- It installs a root certificate authority (CA) certificate on your device (usually via MDM - Mobile Device Management)
- When you visit an HTTPS site, Netskope:
  1. Intercepts the initial SSL handshake
  2. Presents its own certificate (signed by the installed root CA) to your browser
  3. Establishes a separate encrypted connection to the actual website
  4. Acts as a proxy in the middle, decrypting and re-encrypting all traffic

**Technical verification:**
- Check website certificates - if you see "ca.<tenant-name>.goskope.com" in the certificate chain, your traffic IS being SSL-inspected
- Visit `chrome://policy` or `edge://policy` to see if Netskope policies are active

### What Netskope Claims vs Reality

Netskope documentation states it's "unlike a Man-in-The-Middle (MITM) design" because it uses enterprise-trusted certificates. **This is marketing language.** From a technical perspective:
- ✅ It IS intercepting encrypted traffic
- ✅ It IS decrypting your HTTPS connections
- ✅ It CAN read plaintext content before re-encrypting
- ✅ The only difference from traditional MITM is that it's "authorized" by your employer

---

## 2. What Content Can Netskope See After Decryption?

### Full Visibility Into:

**✅ Website URLs and domains** you visit

**✅ Complete HTTP/HTTPS request and response bodies**, including:
- Form data (username/password fields, search queries, messages)
- API calls and responses
- File uploads and downloads
- Web chat messages
- Posted comments or text submissions

**✅ Specific activities** such as:
- "Upload," "download," "share," "edit," "delete" actions in cloud services
- Rich metadata about users, devices, locations
- Which specific cloud apps you're using (Facebook, Dropbox, Box, Google Drive, etc.)

**✅ Data Loss Prevention (DLP) scanning** for:
- Passwords (contextual, secure, common patterns)
- Credit card numbers
- Social Security Numbers
- API keys and tokens
- Personal Identifiable Information (PII)
- Protected Health Information (PHI)
- Any custom sensitive data patterns configured by your employer

### Web Form Inspection

**Critical finding:** Netskope explicitly captures "textual inputs entered into web forms, chat fields, or other text submission areas." This includes:
- Login credentials typed into web forms
- Messages in web-based chat applications
- Search queries
- Any text pasted or typed into browser forms

**Requirement:** This capability requires SSL decryption to be enabled (which it likely is if fully configured).

### What About Passwords?

**Short answer: YES, passwords typed into websites can be seen.**

Here's why:
1. Netskope decrypts SSL traffic, reducing HTTPS to plaintext
2. Form POST data (including username/password fields) becomes visible
3. Netskope's DLP specifically scans for password patterns
4. Form data inspection is an advertised feature

---

## 3. Screenshots and Keylogging?

### Netskope Client Itself: NO

**Good news:** Based on extensive research, Netskope Client does NOT appear to have:
- ❌ Keylogging capabilities
- ❌ Screenshot capture features
- ❌ Screen recording

Netskope is primarily a **network security and traffic steering** agent, not endpoint surveillance software.

### BUT: Managed Browser Changes Everything

If you're using a **managed browser** (Chrome or Edge with "Managed by your organization"), your employer can:

**✅ Force-install browser extensions** that can:
- Read all data on every website you visit
- Capture form inputs including passwords
- Monitor your browsing history in real-time
- Read and modify webpage content
- Track keystrokes within the browser

**✅ Access browser data:**
- Browsing history
- Bookmarks
- Extensions installed
- Settings and configurations

**✅ Deploy monitoring policies:**
- Block certain websites or extensions
- Restrict developer tools
- Enforce specific security settings

### The Combination is Highly Invasive

**Netskope + Managed Browser** gives your employer:
1. Network-level visibility (via Netskope SSL decryption)
2. Application-level visibility (via managed browser policies)
3. The ability to see decrypted content AND browser behavior simultaneously

---

## 4. Can They Read "Everything" on Websites You Visit?

### YES - With SSL Decryption Enabled

When Netskope's SSL inspection is active:

**They can see:**
- ✅ Every URL you visit
- ✅ Full page content (after decryption)
- ✅ Form submissions (login credentials, search queries, messages)
- ✅ API requests and responses
- ✅ Downloaded files
- ✅ Uploaded files
- ✅ Real-time activity (what you're doing: upload, download, share, edit, delete)

**Limitations:**
- ❌ Cannot decrypt traffic if the site uses certificate pinning (rare for general websites)
- ❌ Cannot see content in applications that don't respect the system certificate store
- ❌ Some sites may be explicitly excluded from SSL inspection by policy

### Managed Browser Adds More

Force-installed browser extensions with "read all your data on websites you visit" permission can:
- ✅ Capture everything you type before it's even sent
- ✅ Monitor form autofill including saved passwords
- ✅ Track mouse movements and clicks
- ✅ Inject code into webpages
- ✅ Extract data from any webpage in real-time

---

## 5. Summary: Worst-Case Scenario (Fully Configured)

If Netskope is deployed with **all features enabled** on a **managed browser**, your employer can:

| Capability | Can They See It? | How? |
|------------|-----------------|------|
| Website URLs visited | ✅ YES | Netskope SSL inspection |
| HTTPS content | ✅ YES | SSL decryption + proxy |
| Passwords typed | ✅ YES | Form POST inspection + managed browser extensions |
| Private messages | ✅ YES | Web form inspection + SSL decryption |
| Downloaded files | ✅ YES | Traffic inspection + DLP |
| Uploaded files | ✅ YES | Traffic inspection + DLP |
| Form submissions | ✅ YES | HTTP body inspection |
| Screenshots | ⚠️ UNLIKELY | Netskope doesn't do this, but managed browser extensions theoretically could |
| Keystrokes outside browser | ❌ NO | Netskope is network-level, not OS-level |

---

## 6. Privacy Recommendations

If you're using a work computer with Netskope and a managed browser:

### Assume Zero Privacy for:
- Any website visited on the work browser
- Any credentials entered on the work device
- Any files uploaded/downloaded through the work network
- Any messages sent through web applications

### What You Should NEVER Do:
- ❌ Access personal banking on work devices
- ❌ Enter personal passwords on work computers
- ❌ Visit sensitive personal websites (medical, legal, financial)
- ❌ Use personal social media accounts
- ❌ Apply for jobs on work devices
- ❌ Store personal files on work computers

### Safer Alternatives:
- ✅ Use your personal device on cellular data (not work WiFi)
- ✅ Keep work and personal activities completely separated
- ✅ Use a personal computer for any sensitive browsing
- ✅ Assume everything on work devices is monitored

---

## 7. How to Verify You're Being Monitored

### Check for SSL Interception:
1. Visit any HTTPS website (like https://google.com)
2. Click the padlock icon in your browser
3. View the certificate details
4. Look for "ca.<something>.goskope.com" or similar Netskope references
5. If present, your SSL traffic is being decrypted

### Check for Managed Browser:
1. Open Chrome and type `chrome://policy` (or Edge: `edge://policy`)
2. Look for policies listed - if there are many, your browser is managed
3. Check your Chrome menu - if you see "Managed by your organization" at the bottom, it's managed
4. In Chrome, go to `chrome://extensions`
5. Look for extensions marked "Installed by enterprise policy"

### Check Installed Certificates:
- **Windows:** Open `certmgr.msc` → Trusted Root Certification Authorities
- **Mac:** Open Keychain Access → System Roots
- Look for Netskope, your company name, or suspicious CAs

---

## 8. Legal and Ethical Considerations

### Employer Rights:
- Employers generally have the legal right to monitor work devices
- Company-owned equipment typically has no expectation of privacy
- Most jurisdictions allow monitoring if employees are notified

### Your Rights:
- Check your employment agreement and acceptable use policy
- Some jurisdictions require explicit consent for monitoring
- You may have rights to know what's being monitored

### Best Practice:
**Treat any work device as if your employer is watching every action in real-time**, because with Netskope + managed browser, they essentially can.

---

## Conclusion

**Yes, with Netskope fully configured plus a managed browser, your employer can:**
- ✅ Perform SSL man-in-the-middle attacks (authorized by enterprise certificates)
- ✅ Decrypt and read all HTTPS content
- ✅ See passwords, form data, messages, and webpage content
- ✅ Monitor real-time activity across cloud services and websites
- ⚠️ Potentially capture browser-based activity through force-installed extensions

**Netskope does NOT:**
- ❌ Take screenshots (but browser extensions could)
- ❌ Use keyloggers at the OS level
- ❌ Record your screen

**The combination is highly invasive.** Treat your work computer as having zero privacy for any web activity.

---

*Research conducted: November 2025*
*Sources: Netskope documentation, Chrome Enterprise policies, security research forums, technical documentation*
