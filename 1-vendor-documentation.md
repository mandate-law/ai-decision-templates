# Vendor documentation sheet

> **Drafting notes (delete before use).** For companies that sell, license, or otherwise make available a tool used in decisions about people.
>
> - Starting January 1, 2027, Colorado requires developers to make this information available when a tool was marketed, advertised, configured, contracted, sold, or licensed to materially influence consequential decisions. Give it to each business customer that uses the tool that way, and to any company that builds the tool into its own product.
> - Describe the product as it works today, and make sure this sheet matches your marketing, sales demos, and contracts. A statement that is wrong or out of date can create its own liability.
> - Known limitations and risks belong in Section 5, however you learned of them. If testing showed one, you must still disclose it, even if the result is unfavorable. Colorado's rules don't expressly require you to hand over full test reports. Get legal advice on how to describe the testing, not on whether to disclose the risk.
> - Don't claim the product is free of bias. If you haven't tested for bias, "no known bias" is misleading. Say what you haven't tested.
> - If your product includes another company's decision tool, pass along that company's documentation too (Section 9).

**Product:** [PRODUCT NAME]
**Version:** [VERSION NUMBER]
**Developer:** [LEGAL NAME OF COMPANY]
**Contact for questions:** [NAME OR ROLE, EMAIL]
**Date of this document:** [DATE]

## 1. What the product does

[PRODUCT NAME] processes [TYPES OF INFORMATION] about [JOB APPLICANTS / BORROWERS / TENANTS / OTHER] and produces [A SCORE FROM 0 TO 100 / A RANKED LIST / A RECOMMENDATION / A CLASSIFICATION / OTHER].

## 2. Intended uses

The product is intended to help customers make these types of decisions about people:

- [DECISION TYPE, for example: which applicants to invite to a first interview]
- [DECISION TYPE]

It is intended to be used by [ROLES, for example: trained recruiting staff], [TOGETHER WITH / WITHOUT] human review before the decision.

## 3. Inappropriate or harmful uses

Don't use the product for:

- [DECISION TYPE, for example: decisions to fire, demote, or discipline employees]
- [GROUP, LOCATION, OR LANGUAGE THE PRODUCT WASN'T BUILT OR TESTED FOR]
- [OTHER KNOWN HARMFUL OR INAPPROPRIATE USE]

## 4. Training data

To the extent known, the product was trained on these categories of data:

| Category of data | Source | Personal data? | Sensitive or biometric data? |
|---|---|---|---|
| [CATEGORY] | [SOURCE] | [YES / NO / UNKNOWN] | [YES, WHICH TYPE / NO / UNKNOWN] |
| [CATEGORY] | [SOURCE] | [YES / NO / UNKNOWN] | [YES, WHICH TYPE / NO / UNKNOWN] |

What we don't know about the training data: [GAPS, for example: the full training data of the third-party model the product is built on].

## 5. Known limitations and risks

> **Drafting note (delete before use).** Common ones include lower accuracy for some groups or languages, missing or outdated input data, settings that make results less reliable, and limits passed on from another company's model.

| Limitation or risk | When it matters, and how it could affect the decision | What the customer should do |
|---|---|---|
| [LIMITATION, for example: less accurate when a resume is a scanned image] | [CIRCUMSTANCE AND EFFECT, for example: may miss experience and lower the score] | [STEP, for example: check the original resume] |
| [RISK] | [CIRCUMSTANCE AND EFFECT] | [STEP] |

Don't use the product when: [CIRCUMSTANCES].

What we haven't tested: [GROUPS, LANGUAGES, OR CONDITIONS].

## 6. Information the product uses for each decision

| Type of personal data | Where it comes from (name each source) | Required or optional |
|---|---|---|
| [TYPE, for example: work history] | [SOURCE, for example: the applicant's resume, supplied by the customer] | [REQUIRED / OPTIONAL] |
| [TYPE] | [SOURCE, including any data broker or other vendor by name] | [REQUIRED / OPTIONAL] |

Profiles or inferences the product creates about a person: [LIST, or "None"].

## 7. Instructions for use, monitoring, and human review

**Appropriate use.** [SETUP STEPS, PERMITTED SETTINGS, AND WHO SHOULD OPERATE THE PRODUCT.]

**Adjusting the product.** Customers can control or change it by [SETTINGS, THRESHOLDS, WEIGHTS, OR SUPPORT REQUEST].

**Understanding one result.** To see the reasoning and main factors behind a specific output, [STEPS]. If the product can't show this, say so: [EXPLANATION].

**Monitoring over time.** To collect and analyze results in the aggregate, [STEPS, REPORTS, OR EXPORTS]. Look into [WARNING SIGNS, for example: a sudden change in average scores].

**Human review.** A reviewer should:

- have authority to approve, change, or override the decision
- be trained on the product's intended use, limits, inputs, and main factors
- look at the underlying evidence, such as [THE RESUME / THE APPLICATION], and not only the output
- consider the person's circumstances and anything they send
- not default to the product's output
- record the reasons for the result

To record a changed decision in the product, [STEPS].

## 8. Information for customers' own notices

Customers can use these details when they notify people or answer their questions:

| Detail | Answer |
|---|---|
| Name of the tool | [PRODUCT NAME] |
| Version | [VERSION NUMBER, and where the customer can find the version used for a past decision] |
| Developer | [LEGAL NAME OF COMPANY] |
| Types, categories, and sources of personal data | See Section 6 |
| Type of output | [SCORE / RANK / RECOMMENDATION / OTHER, and its range] |
| How the output is meant to be used | [ONE PLAIN SENTENCE] |
| How the tool reaches an output | [TWO OR THREE PLAIN SENTENCES A MEMBER OF THE PUBLIC WOULD UNDERSTAND] |

When a customer receives a request from a person about a decision, we will help by providing [LOGS / INDIVIDUAL RESULTS / PERSONAL DATA WE HOLD] within [NUMBER] days. Send requests to [EMAIL].

> **Drafting note (delete before use).** This is a promise to customers, so make sure you can keep it and that it matches your contract. Colorado gives customers 15 days to answer a person's questions about the tool, so choose a shorter time. Confirm that the request really comes from that customer before you release personal data, and send it securely.

## 9. Other companies' tools inside this product

> **Option A.** This product doesn't include another company's automated decision tool.
>
> **Option B.** This product includes the tools below. Their documentation is attached or linked, and the relevant parts are reflected in this document.

| Tool | Developer | Documentation |
|---|---|---|
| [TOOL] | [COMPANY] | [LINK OR ATTACHMENT] |

## 10. Information for California risk assessments

> **Drafting note (delete before use).** Include this section if the tool was trained using personal information and customers use it for significant decisions about California residents. California requires you to give those customers the facts you have that they need for their own risk assessments.

Facts not already covered above: [PURPOSE OF THE PROCESSING, HOW LONG DATA IS KEPT, WHO RECEIVES IT, SAFEGUARDS, OTHER FACTS THE CUSTOMER NEEDS].

## 11. Information we are withholding

> **Drafting note (delete before use).** You can withhold required information only if it is a trade secret or the law protects it from disclosure. Calling it confidential isn't enough. Even if a testing method is a trade secret, still describe the known risks it revealed.

> **Option A.** We haven't withheld any required information.
>
> **Option B.** We have withheld the information below. We've told you as much as we can without revealing it.

| What is withheld | Legal authority | What we can tell you instead |
|---|---|---|
| [ITEM] | [TRADE SECRET, C.R.S. § 7-74-102(4) / OTHER LAW] | [SUMMARY THAT DOESN'T REVEAL THE SECRET] |

## 12. Updates

We will notify each customer directly, by [EMAIL / IN-PRODUCT MESSAGE], within a reasonable time after a material update, a substantial modification, or a change to the product's intended use, limitations, or risk mitigation. If we publish release notes, the notice will link to them.

| Version | Date | What changed | Date customers were told |
|---|---|---|---|
| [VERSION] | [DATE] | [CHANGE] | [DATE] |

> **Drafting note (delete before use).** Keep each version of this document, your changelog, your customer notices, and any documentation you received from other developers for at least three years after you create or receive them.

## Where each part comes from (delete before use)

| Section | Source |
|---|---|
| 1–3 | C.R.S. § 6-1-1702(1)(a); 4 CCR 904-6, Rule 5.2(C) |
| 4 | § 6-1-1702(1)(b); Rule 5.2(E) |
| 5 | § 6-1-1702(1)(c); Rule 5.2(A)–(B) |
| 6 | Rules 5.2(D)(1), 7.6(A)(4)–(5) |
| 7 | §§ 6-1-1701(15), 6-1-1702(1)(d); Rules 5.2(D), 8.7(C) |
| 8 | §§ 6-1-1702(1)(e), 6-1-1704(3)(b); Rule 7.6(A)(1), (3); Cal. Code Regs. tit. 11, §§ 7220(c)(5), 7222(b), (i) |
| 9 | Rules 4.2, 5.2(B) |
| 10 | Cal. Code Regs. tit. 11, § 7153 |
| 11 | § 6-1-1702(1)(e); Rule 5.3 |
| 12 | §§ 6-1-1702(2), (4) |

---
General information, not legal advice. Template by [Mandate Law](https://mandatelaw.ai). Attorney advertising. Using it doesn't create an attorney-client relationship.
