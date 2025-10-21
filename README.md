# cyber-intern-task2
Analyze a Phishing Email Sample. This analysis identifies key phishing characteristics in a sample email simulating a Wells Fargo alert sent via LinkedIn. Indicators identified include sender address spoofing, a suspicious URL pointing to a malicious domain, the use of urgent language, and grammatical errors.
### 1. Obtain a sample phishing email
A sample phishing email was obtained. The email is disguised as a security alert from Wells Fargo but delivered through the LinkedIn platform.

*Sample:*
![wellsfargo_linked-in-2a-2](https://github.com/user-attachments/assets/219d5de5-1f29-45de-befd-e1f313d661e3)


### 2. Examine sender's email address for spoofing
* *Finding:* The sender's address is inmail-hit-reply@linkedin.com.
* *Analysis:* This is a clear sign of spoofing. The email claims to be from "Wells Fargo Support," but the "From" address is a generic LinkedIn InMail address, not an official @wellsfargo.com domain.

### 3. Check email headers for discrepancies
* *Finding:* As this analysis is from a screenshot, the full email headers are not available.
* *Analysis:* However, even without a header analyzer, the visible information (like the sender's address and the LinkedIn footer) shows a major discrepancy. The email's origin (LinkedIn) does not match its claimed sender (Wells Fargo).

### 4. Identify suspicious links or attachments
* *Finding:* The email contains a primary link: http://cabinetkijanima.com/Wellsfargo_keys_account/5page2.html
* *Analysis:* This URL is highly suspicious. It does not point to the official wellsfargo.com domain. Instead, it leads to an unknown domain (cabinetkijanima.com), which is a classic tactic to host a fake login page and steal credentials. No attachments were present

### 5. Look for urgent or threatening language
* *Finding:* The email body states, "your Personal Security Key... has expired, as a result, is no longer valid."
* *Analysis:* This is a social engineering tactic. It creates a sense of urgency and panic, pressuring the user to "reinstate your key" by clicking the malicious link immediately without thinking.

### 6. Note any mismatched URLs
* *Finding:* The URL text and the actual link destination are the same (http://cabinetkijanima.com...).
* *Analysis:* While there isn't a "hover" mismatch (where text says wellsfargo.com but links elsewhere), the URL itself is a contextual mismatch. The link is for an unknown site but is presented as a solution for a Wells Fargo account, which is a major red flag.

### 7. Verify presence of spelling or grammar errors
* *Finding:* A clear grammatical error was found in the email body.
* *Analysis:* The email says, "...for your *for your* Wells Fargo Account...". This repetition is unprofessional and a common sign of a phishing scam. Legitimate corporate communications are almost always proofread.

### 8. Summarize phishing traits found in the email
This email is definitively a phishing attempt. It combines several classic phishing traits:
1.  *Sender Spoofing:* The "From" address (@linkedin.com) does not match the claimed sender ("Wells Fargo Support").
2.  *Suspicious Link:* The link directs to a non-official, malicious domain.
3.  *Urgent Language:* It uses fear ("key has expired") to force a quick, emotional reaction.
4.  *Poor Quality:* The email contains a simple grammatical error, indicating a lack of professionalism.
5.  *Context Mismatch:* The entire email is wrapped in a LinkedIn interface, which makes no sense for a Wells Fargo security alert.
