# TASK 2 – ANALYZE A PHISHING EMAIL SAMPLE

## 1. Introduction

Phishing is one of the common cyber threats in which attackers send fake emails or messages pretending to be trusted organizations or individuals. Their main intention is to trick users into revealing sensitive information, clicking malicious links, downloading harmful attachments, or making unauthorized payments.

The main objective of this task is to understand how phishing emails work and learn how to identify suspicious characteristics in an email.

For this analysis, I created a fictional job recruitment email that contains several common phishing indicators. I examined the sender information, email content, suspicious links, urgency, and other warning signs.

## 2. Phishing Email Sample

For this task, I selected a fake job recruitment email as the sample for analysis. Recruitment-related phishing is a common technique because attackers may use fake job opportunities to attract applicants and collect their personal information.

**Email Details:**

- **Subject:** Congratulations! You Have Been Selected for a Job Opportunity
- **From:** HR Recruitment Team
- **Sender Address:** careers@techmahindra-careers.example
- **To:** applicant@example.com

**Email Content:**

Dear Applicant,

Congratulations!

Your profile has been shortlisted for an exciting job opportunity at our company.

To confirm your selection, you must complete the registration process within 24 hours.

Please click the link below and submit your personal details to proceed with the recruitment process.

**Complete Registration:** http://job-verification.example.invalid/register

A processing fee may be required to confirm your application.

Regards,  
HR Recruitment Team

*Note: This is a fictional sample created for educational and cybersecurity analysis purposes.*

## 3. Sender Email Address Analysis

The first step was to examine the sender's email address to identify possible signs of impersonation or spoofing.

The email claims to represent a recruitment team from a known company, but the sender address uses the domain careers@techmahindra-careers.example.

**Observations:**

1. The sender domain is unfamiliar and does not establish an official connection with the claimed company.
2. The domain contains additional wording that could make it appear related to the company.
3. The email does not provide the name of a specific HR representative.
4. The sender's identity cannot be confirmed using the email address alone.

**Result:**

The sender address is suspicious and requires independent verification. It may be an attempt to impersonate a company recruitment team.

## 4. Email Header Analysis

Email headers contain important information about the sender, receiver, mail servers, and authentication results. They can help identify inconsistencies and verify whether an email passed certain authentication checks.

For this part, I used Gmail's **Show Original** feature to examine an email's original headers.

The following authentication results were observed in a separate email-header demonstration:

| Authentication | Result |
|---|---|
| SPF | PASS |
| DKIM | PASS |
| DMARC | PASS |

**Explanation:**

- **SPF (Sender Policy Framework):** Checks whether the sending server is authorized to send emails for the domain.
- **DKIM (DomainKeys Identified Mail):** Verifies the digital signature associated with the email.
- **DMARC (Domain-based Message Authentication, Reporting and Conformance):** Checks domain alignment and applies the domain's email authentication policy.

**Observations:**

All three authentication checks showed PASS in the examined email. This indicates that the email passed these authentication checks.

However, passing these checks does not guarantee that the email content is genuine or safe. The sender's identity and message content must also be verified.

*Note: The Gmail header demonstration used a separate DCG Coimbatore meetup email, not the fictional phishing sample. No original headers were available for the fictional sample.*

## 5. Suspicious Links and Attachments Analysis

The next step was to examine the links and attachments included in the sample email.

The email contains the following registration link:

`http://job-verification.example.invalid/register`

**Observations:**

1. The domain is unfamiliar and does not match the claimed company's identity.
2. The URL uses HTTP instead of HTTPS.
3. The link asks the applicant to submit personal information.
4. The email does not provide a verified official recruitment website.
5. No attachments are included in the sample email.

A suspicious link can redirect users to a fake website designed to collect personal or account information.

**Result:**

The registration link is considered suspicious because its domain does not establish a connection with the claimed organization. It should not be opened without verification.

## 6. Urgent and Threatening Language Analysis

Phishing emails often use urgency or fear to make recipients act quickly without checking whether the message is genuine.

In the selected sample, the sender asks the applicant to complete the registration process within 24 hours.

The email also states that a processing fee may be required to confirm the application.

**Suspicious phrases identified:**

- "Complete the registration process within 24 hours."
- "A processing fee may be required to confirm your application."

**Observations:**

1. The 24-hour deadline creates pressure on the applicant.
2. The processing fee may be an attempt to obtain money from job seekers.
3. The email does not provide enough information about the job opportunity.
4. The sender encourages the recipient to act before properly verifying the recruitment process.

**Result:**

The email uses urgency and financial pressure to influence the recipient. These are common social engineering techniques used in phishing and recruitment scams.

## 7. Spelling and Grammar Analysis

Another important step in phishing detection is checking the spelling, grammar, and overall writing style of the email.

Some phishing emails contain spelling mistakes, incorrect sentence structures, or unusual wording. However, professionally written emails can also be used in phishing attacks.

**Observations:**

1. The sample does not contain major spelling mistakes.
2. The email uses a generic greeting such as "Dear Applicant".
3. It does not mention a specific job title or department.
4. No recruiter name or official contact details are provided.
5. The message contains limited information about the company and recruitment process.

**Result:**

Although the email is grammatically correct, its generic content and lack of specific recruitment details make it less trustworthy.

## 8. Summary of Phishing Indicators

After examining the sample email, the following suspicious characteristics were identified:

| No. | Phishing Indicator | Observation |
|---|---|---|
| 1 | Sender Address | Unfamiliar sender domain |
| 2 | Email Content | Generic job selection message |
| 3 | Suspicious Link | Unfamiliar registration URL |
| 4 | Urgent Language | 24-hour registration deadline |
| 5 | Financial Request | Mentions a processing fee |
| 6 | Personal Information | Requests applicant details |
| 7 | Grammar | No major errors, but lacks specific information |
| 8 | Attachments | No attachments included |

These indicators suggest that the email may be a recruitment-related phishing attempt.

## 9. Precautions Against Phishing Emails

Based on this analysis, the following precautions should be followed when receiving suspicious emails:

1. Always verify the sender's email address and domain.
2. Avoid clicking links from unknown or unexpected emails.
3. Do not share passwords, banking details, or personal information through unverified links.
4. Check the official company website for recruitment announcements.
5. Be careful with emails that create unnecessary urgency.
6. Never make payments based only on an email requesting a recruitment fee.
7. Report suspicious emails to the appropriate email security team.

## 10. Conclusion

Through this task, I gained a better understanding of phishing emails and the different techniques used by attackers to deceive users.

I learned how to examine sender addresses, understand email headers, identify suspicious links, and recognize urgent or misleading language in email messages.

I also explored SPF, DKIM, and DMARC authentication and understood how these checks help improve email security.

One important thing I learned is that not every suspicious email contains spelling mistakes or fails authentication checks. Therefore, multiple indicators should be examined before deciding whether an email is trustworthy.

Overall, this task helped me improve my basic email analysis skills and understand the importance of identifying phishing attempts before interacting with suspicious messages.
