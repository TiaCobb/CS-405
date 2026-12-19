# CS-405

# Before taking CS 405, I viewed coding simply: if my C++ program compiled without errors and gave the expected output, the job was done. Looking back over these eight weeks, from building the Green Pace Secure Development Policy to running unit tests and static analysis, I realize how risky that habit was. These modules pushed me to stop focusing solely on features and start thinking like an adversary trying to break them. Security can’t be a final checkbox before deployment; it has to be built into every step of the lifecycle.
# Something I have taken away from this course is adopting a secure coding standard early rather than leaving security until the end. Writing C++ code showed me how easily a small oversight, like reading uninitialized memory or overflowing a container, creates serious vulnerabilities. As Gaynor (2018) points out, telling developers to “‘try harder not to have bugs’ is not a viable strategy”. Instead, DORA research emphasizes “making security a part of everyone’s daily work instead of testing for security concerns at the end of the process” (DORA, n.d.). Enforcing SEI CERT C++ rules and actively “heed[ing] compiler warnings” (Seacord, 2018) alongside Google Test and Cppcheck catches flaws early when they are cheap to fix, avoiding costly post-release patches or outages.
# Building Green Pace’s risk matrix taught me that teams can’t fix everything at once, making risk assessment and cost-benefit analysis essential. Cairns and Somerfield (2017) note that security often gets pushed “way down at the bottom of the list of requirements, behind fast, cheap, and flexible… until something goes wrong”. Ranking our ten C++ standards by severity, likelihood, and remediation cost showed me how to prioritize high-risk, low-cost fixes, like memory allocation checks and parameterized SQL queries, over lower-likelihood edge cases. Automated pipeline gates cost a fraction of a breach, while avoiding over-engineered checks keeps projects moving.
# This course reshaped how I view trust through Zero Trust. Rather than assuming internal modules or authenticated traffic are safe, Zero Trust enforces a “never trust, always verify” posture (Palo Alto Networks, 2026) while “creating smaller, isolated networks to prevent unauthorized access and limit the potential impact of a breach” (Fortra, 2024). As my Equifax analysis showed, relying on a single perimeter fails when attackers move laterally. Combining “default deny” access, strict input validation, and least privilege shrinks the blast radius if one layer fails (Seacord, 2018). 
# Coding rules only stick when backed by clear, enforceable security policies. Dunham (2020) explains that policies align daily work with the CIA triad and act as “a mechanism to hold individuals accountable for compliance”. Developing Green Pace’s Authentication, Authorization, and Accounting (AAA) rules (Fortinet, 2026), encryption standards, and C++ exception-handling guidelines (Microsoft, 2025) showed me how policies turn good intentions into consistent habits when enforced through automated DevSecOps quality gates rather than left sitting on a shelf.
# Wrapping up this course leaves me with two questions for further investigation from my Project Two gap analysis: First, how can teams integrate Software Bill of Materials (SBOM) dependency scanning and continuous runtime fuzzing into tight agile sprints without causing false-positive build delays? Second, what emerging tools will make migrating legacy C++ codebases toward memory-safe architectures most cost-effective? Exploring these questions will help me carry this proactive security mindset into my future engineering career.
# References
# Cairns, C., & Somerfield, D. (2017, January 5). The basics of web application security. Martin
# Fowler. https://martinfowler.com/articles/web-security-basics.html
# DORA. (n.d.). Capabilities: Pervasive security. https://dora.dev/capabilities/pervasive-security/
# Dunham, R. (2020, May 6). Information security policies: Why they are important to your
organization. Linford & Company LLP. https://linfordco.com/blog/information-security
-policies/
# Fortinet. (2026). What is authentication, authorization, and accounting (AAA) security?
https://www.fortinet.com/resources/cyberglossary/aaa-security
# Fortra. (2024, October 23). Understanding the Zero Trust security model to safeguard digital
infrastructure. https://www.fortra.com/blog/understanding-zero-trust-security-model-safeguard-digital-infrastructure
# Gaynor, A. (2018, November 15). The Internet has a huge C/C++ problem and developers don’t
want to deal with it. VICE. https://www.vice.com/en/article/the-internet-has-a-huge-cc-problem-and-developers-dont-want-to-deal-with-it/
# Microsoft. (2025, June 19). Modern C++ best practices for exceptions and error handling.
Microsoft Learn. https://learn.microsoft.com/en-us/cpp/cpp/errors-and-exception-handling-modern-cpp?view=msvc-180
# Palo Alto Networks. (2026). What is defense-in-depth? https://www.paloaltonetworks.com
/cyberpedia/what-is-defense-in-depth
# Seacord, R. (2018, May 2). Top 10 secure coding practices. Carnegie Mellon University Software
Engineering Institute. https://web.archive.org/web/20251029033703/https://wiki.sei.
edu/confluence/display/seccode/Top+10+Secure+Coding+Practices?focusedCommentId=88044413
