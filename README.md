# 🛡️ AI-Assisted SOC Intelligence Dashboard

### MS Information Technology Capstone Project

🚀 **[Try the Live Application](https://sumanth-ai-soc-dashboard.streamlit.app/)**

💻 **[View Source Code](https://github.com/SUMANTHKOMALLAPALLI/ai-soc-triage-dashboard)**

> An AI-assisted cybersecurity dashboard designed to help SOC analysts prioritize alerts, understand suspicious activity, and make faster investigation decisions.

---

## 👋 Project Overview

The **AI-Assisted SOC Intelligence Dashboard** is a capstone project designed to support Security Operations Center analysts during alert investigation and prioritization.

The platform combines cybersecurity analytics, automated risk scoring, security alert triage, and AI-assisted analysis in one dashboard. Analysts can review incident forecasts, traffic anomalies, at-risk applications, and upload security alerts in JSON format for investigation.

The system extracts important alert details such as severity, user, host, IP addresses, process, and command-line activity. It then identifies suspicious indicators, calculates a risk score, recommends investigation steps, and uses the **OpenAI API** to generate a short SOC-style analysis.

The AI is designed to **assist the analyst rather than replace them**. The final security decision remains with the human analyst.

**My Role:** I designed and developed the application, created the SOC triage logic, integrated the OpenAI API, improved the user interface, tested the prototype with users, and refined the application based on feedback.

**Target Role:** Security Automation / SOC Engineering
---

## 🚨 Problem Worth Solving

Security Operations Center teams receive large numbers of alerts every day, and many of them turn out to be false positives. This makes it difficult for analysts to quickly identify which alerts require immediate investigation.

According to Splunk's *State of Security 2025*, **59% of security teams say they have too many alerts, 55% report too many false positives, and 57% lose valuable investigation time because of data-management gaps**.

My project addresses this problem by bringing alert details, risk scoring, suspicious indicators, recommended investigation steps, and AI-assisted analysis into one dashboard. The goal is to help analysts prioritize alerts faster while keeping the final security decision with the human analyst.

**Business value:** Reduce repetitive manual triage, improve alert prioritization, and help analysts spend more time investigating higher-risk activity.
---

## 📈 Why Now: Cybersecurity and AI Landscape

Cybersecurity teams are under pressure from increasing alert volumes, complex threats, and limited analyst time. At the same time, AI is becoming an important part of modern security operations.

The World Economic Forum's *Future of Jobs Report 2025* ranks **AI and big data as the fastest-growing skill area**, followed by **networks and cybersecurity**. This shows strong demand for professionals who can combine security knowledge with automation and AI.

Splunk's *State of Security 2025* found that **59% of security teams have too many alerts**, while **59% also reported moderate or significant SOC efficiency improvements from AI**.

Microsoft's *Digital Defense Report 2025* also highlights AI as both a defensive tool and a security risk, with defenders using AI for threat analysis, faster response, and automation.

This makes AI-assisted SOC automation especially relevant now. My project demonstrates how AI can support analysts while keeping human review and decision-making in the workflow.
---
### Existing Solutions and Market Gap

Enterprise platforms such as Splunk SOAR and Microsoft Sentinel provide advanced security automation and investigation capabilities. However, implementing and maintaining these platforms requires integration, configuration, and technical expertise.

My project demonstrates a lightweight approach that combines risk scoring, predictive security analytics, and AI-assisted alert investigation in a single interface. It is designed to complement existing security platforms rather than replace them.

Market references: [Splunk SOAR](https://www.splunk.com/en_us/products/splunk-security-orchestration-and-automation.html) and [Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/automation/automation).
### SOC Market Statistics

![SOC Market Statistics](soc_market_statistics.png)

*Source: Splunk, State of Security 2025.*

## 🏗️ How I Built It

I built the dashboard as a lightweight cybersecurity prototype using **Python and Streamlit**. The application combines security analytics, rule-based SOC triage, and AI-assisted investigation.

### Tech Stack

- **Python** – application logic and security analysis
- **Streamlit** – web dashboard and user interface
- **Pandas** – security data processing
- **JSON** – security alert upload and parsing
- **OpenAI API** – AI-assisted SOC alert analysis
- **GitHub** – source-code management
- **Streamlit Community Cloud** – application hosting

### Security Alert Workflow

```mermaid
flowchart LR
    A[Security Alert] --> B[Parse Alert Details]
    B --> C[Rule-Based SOC Triage]
    C --> D[Risk Score & Indicators]
    D --> E[OpenAI API Analysis]
    E --> F[Investigation Recommendations]
    F --> G[Human Analyst Decision]
```

The system first extracts alert information such as severity, host, user, IP addresses, process, and command line. Rule-based logic then identifies suspicious indicators and calculates a risk score.

The alert information and triage results can then be sent to the **OpenAI API**, which generates a SOC-style summary and recommended investigation steps.

A key design decision was to keep the **human analyst in control**. AI provides investigation support, but it does not automatically close alerts, isolate systems, or make the final security decision.

### Design Tradeoff

The current prototype uses **synthetic security data and selected rule-based indicators** instead of connecting directly to production SIEM and EDR systems. This allowed me to demonstrate the workflow safely while avoiding exposure of real organizational security data.
---

## 🖥️ See It in Action
### 🎥 Project Demo Video

Watch this narrated walkthrough of the AI-Assisted SOC Intelligence Dashboard, demonstrating its key features, automated alert triage, risk scoring, and AI-assisted investigation.

[▶️ Watch the Project Demo on YouTube (3:54)](https://youtu.be/ysZSdeokDeQ)

### Main Dashboard

The dashboard provides a central view of security intelligence, forecasting, anomaly detection, application risk, and SOC alert triage.

![AI-Assisted SOC Intelligence Dashboard](dashboard%20.png)
### Automated SOC Alert Triage

The alert triage workflow extracts investigation evidence, calculates a risk score, identifies suspicious indicators, and recommends investigation steps.

![PowerShell Alert Triage](power%20shell.png)
---

## ✅ Proof It Works

I tested the prototype with **five participants** from different technical backgrounds, including a SOC Analyst, Network/IT Engineer, Computer Science student, Salesforce IT Systems Analyst, and Cloud Security Engineer.

### What I Learned

Users found the dashboard easy to understand, but they also identified areas that needed improvement:

- Make charts easier to interpret
- Explain risk scores more clearly
- Provide more investigation context
- Improve navigation and overall usability

### Improvements Made

Based on this feedback, I:

- Improved the incident trend visualization
- Corrected the risk-trend logic
- Added explanations for risk scores
- Added JSON security-alert upload and automated triage
- Added suspicious-indicator detection and investigation steps
- Added analyst disposition options
- Integrated AI-assisted alert analysis
- Improved navigation, About Us, Contact Us, and the overall user interface

The testing process helped move the project from a basic dashboard toward a more practical SOC investigation workflow.
### Testing Results

![Prototype Testing and Improvement Summary](testing_results_visual.png)
---

## 🤖 Responsible AI

AI in this project is used as an **assistant to the SOC analyst**, not as an autonomous decision-maker.

### AI Standards and Risk Management

The project's human oversight and risk-management approach is informed by the NIST AI Risk Management Framework and its Generative AI Profile (2024).

AI-generated recommendations may contain bias, incorrect conclusions, or incomplete information. Analysts must independently validate the evidence before making security decisions.

Users should avoid uploading confidential information, personal data, credentials, or production security logs to this public prototype.

Formal AI bias testing, security validation, and compliance assessment are planned for future versions.

Reference: [NIST Generative AI Risk Management Profile](https://doi.org/10.6028/NIST.AI.600-1)

### How AI Is Used

The OpenAI API receives security-alert details and triage results and generates:

- A short alert summary
- Reasons the activity may be suspicious
- Important evidence
- Recommended investigation steps
- A suggested disposition
- Missing evidence or limitations

### Human Oversight

The AI does **not** automatically close alerts, block users, isolate endpoints, or perform remediation. The analyst reviews the available evidence and makes the final decision.

### Privacy and Security

- The prototype uses **synthetic security data**
- No real customer or production security data is required for the demonstration
- API credentials are stored using Streamlit secrets rather than directly in the source code
- AI responses must be validated before being used for security decisions

### Limitations

AI can produce incomplete or incorrect conclusions. For this reason, the system clearly separates rule-based evidence from AI-generated recommendations and keeps a human analyst in the decision-making process.

The project follows a **human-in-the-loop approach** designed to support safe and responsible use of AI in cybersecurity.
---

## 💼 Business Impact & What’s Next

The goal of this project is to help SOC teams reduce repetitive alert-triage work and focus analyst time on higher-risk activity.

### Potential Business Value

- Faster initial alert review
- Better alert prioritization
- More consistent investigation steps
- Reduced repetitive manual triage
- Clearer analyst decision support
- Improved use of AI without removing human oversight

### Current Limitations

- Uses synthetic security data
- Uses selected rule-based indicators
- No live SIEM or EDR integration
- No live threat-intelligence enrichment
- No machine-learning anomaly detection
- AI responses still require analyst validation

### Next Version

Future improvements include:

- Splunk and Microsoft Sentinel integration
- CrowdStrike and Microsoft Defender enrichment
- Threat-intelligence lookups for IPs, domains, and hashes
- Real-time alert ingestion
- Machine-learning anomaly detection
- Expanded automated investigation workflows
- 
### Operational Costs

The current prototype uses free Streamlit Community Cloud hosting, open-source Python libraries, and a usage-based OpenAI API.

A production deployment would include costs for:

- Cloud hosting and infrastructure
- AI API usage based on alert volume
- Security data storage and retention
- SIEM and EDR integrations
- Application monitoring and maintenance

The proposed approach is to start with a small SOC pilot, measure investigation time savings, evaluate AI accuracy, and gradually expand based on business value.

Actual production costs and return on investment have not yet been measured.

### Adoption Path

A production version could begin as an analyst-assistance tool with limited permissions. After testing and validation, additional integrations and automation could be introduced gradually while keeping human approval for high-impact actions.
---

## 👤 About Me

I am an Information Technology graduate student with a strong interest in cybersecurity, SOC engineering, security automation, and AI-assisted security operations.

**Target Role:** Security Automation / SOC Engineering

### Skills Demonstrated in This Project

- SOC alert investigation and triage
- Python development
- Streamlit application development
- OpenAI API integration
- Security automation concepts
- Risk scoring and alert prioritization
- JSON alert parsing
- Data visualization
- User testing and feedback analysis
- Responsible AI and human-in-the-loop design

## 📝 Reflection

Building this project helped me understand how cybersecurity, automation, data analysis, and AI can work together in a Security Operations Center.

At the beginning, my project focused mainly on security forecasting and dashboard visualization. As I received feedback and continued development, I expanded it into a more complete SOC investigation workflow.

I learned how to design rule-based triage logic, calculate risk scores, process JSON security alerts, integrate an AI API, and present investigation results in a simple user interface. I also learned that AI should not be treated as a final decision-maker in cybersecurity. Analysts must validate the evidence and remain responsible for important security decisions.

User testing was also valuable because it showed me that a technically working application is not enough. The information must also be clear, easy to understand, and useful to the analyst.

This project strengthened my interest in security automation and SOC engineering and gave me practical experience building an AI-assisted cybersecurity prototype.
---

## 🤖 AI Use Disclosure

I used AI tools as development and writing assistants during this project.

- **OpenAI API** – integrated into the application to generate AI-assisted SOC alert analysis and investigation recommendations.
- **ChatGPT** – used to support brainstorming, code troubleshooting, documentation, UI improvements, and refinement of project content.
- **Human Review** – all AI-generated outputs, code changes, and project content were reviewed and validated before being used.

AI was used to support the project, but the final design decisions, implementation, testing, and project evaluation remained my responsibility.
---

## 🙏 Credits

This project was developed as part of my MS Information Technology capstone.

### Project Development

- **Developer:** Sumanth Komallapalli
- **Project:** AI-Assisted SOC Intelligence Dashboard
- **Program:** MS Information Technology

### Technologies and Third-Party Tools

- Python
- Streamlit
- Pandas
- OpenAI API
- GitHub
- Streamlit Community Cloud

The project uses synthetic cybersecurity data for demonstration and testing. No production customer data or confidential organizational data was used.

Special thanks to the participants who tested the prototype and provided feedback that helped improve the dashboard, alert-triage workflow, risk-score explanations, and overall usability.
---

## 📚 Sources

1. Splunk. (2025). *State of Security 2025: The stronger, smarter SOC of the future.*  
   https://www.splunk.com/en_us/campaigns/state-of-security.html

2. World Economic Forum. (2025). *The Future of Jobs Report 2025.*  
   https://www.weforum.org/publications/the-future-of-jobs-report-2025

3. Microsoft. (2025). *Microsoft Digital Defense Report 2025.*  
   https://www.microsoft.com/en-us/corporate-responsibility/cybersecurity/microsoft-digital-defense-report-2025/

4. Verizon. (2025). *2025 Data Breach Investigations Report.*  
   https://www.verizon.com/business/resources/reports/

5. IBM. (2025). *Cost of a Data Breach Report 2025.*  
   https://www.ibm.com/think/x-force/2025-cost-of-a-data-breach-navigating-ai

6. ISC2. (2025). *2025 ISC2 Cybersecurity Workforce Study.*  
   https://www.isc2.org/Insights/2025/12/2025-ISC2-Cybersecurity-Workforce-Study

7. CrowdStrike. (2025). *2025 Global Threat Report.*  
   https://www.crowdstrike.com/en-us/press-releases/crowdstrike-releases-2025-global-threat-report/

8. Palo Alto Networks Unit 42. (2025). *2025 Global Incident Response Report.*  
   https://www.paloaltonetworks.com/resources/research/unit-42-incident-response-report-2025

9. Google Cloud / Mandiant. (2025). *M-Trends 2025: Data, insights, and recommendations from the frontlines.*  
   https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2025

10. Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (NIST AI 600-1).* National Institute of Standards and Technology.  
    https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence
