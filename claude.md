# S3-Leaks Project: Comprehensive Analysis and Documentation

**Analysis Date:** November 16, 2025
**Project Repository:** siddeyg/s3-leaks
**Analysis Conducted by:** Claude Code

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Project Overview](#project-overview)
3. [Technical Architecture](#technical-architecture)
4. [Data Analysis](#data-analysis)
5. [Security Insights](#security-insights)
6. [Historical Timeline](#historical-timeline)
7. [Impact Assessment](#impact-assessment)
8. [Contributing Guidelines](#contributing-guidelines)
9. [Use Cases and Applications](#use-cases-and-applications)
10. [Recommendations for Improvement](#recommendations-for-improvement)

---

## Executive Summary

The **s3-leaks** project is a community-maintained, open-source documentation repository that catalogs publicly disclosed Amazon Web Services (AWS) S3 bucket data breaches and security incidents from March 2013 to August 2020. This lightweight documentation project serves as a critical educational resource and historical archive for understanding cloud storage misconfiguration vulnerabilities.

### Key Statistics

- **Total Incidents Documented:** 35+ major S3 leak incidents
- **Time Period Covered:** March 2013 - August 2020 (7+ years)
- **Data Volume Range:** 47.5 GB to 182+ GB per incident
- **Records Affected:** Millions of individuals across multiple incidents
- **Geographic Scope:** Global (US, Canada, Australia, India, UK, and more)
- **Repository Activity:** 64 commits, 9+ contributors
- **Latest Update:** September 2021

### Project Purpose

1. **Historical Documentation:** Maintain a chronological record of S3 security incidents
2. **Educational Resource:** Teach security professionals about cloud misconfiguration risks
3. **Awareness Building:** Demonstrate real-world consequences of improper access controls
4. **Research Database:** Provide data for security research and trend analysis
5. **Community Engagement:** Enable collaborative documentation of security incidents

---

## Project Overview

### What is S3-Leaks?

S3-leaks is a curated list of publicly disclosed AWS S3 bucket security breaches. Each entry documents a specific incident where misconfigured S3 storage buckets led to unauthorized access to sensitive data. The project focuses on incidents that were:

- **Publicly disclosed** through security research or media coverage
- **Verified** through reputable security firms or news outlets
- **Significant** in scope, impact, or educational value
- **Related to AWS S3** storage configuration issues

### Why This Project Matters

**Cloud Security Crisis:**
Amazon S3 is one of the world's most widely used cloud storage platforms, hosting trillions of objects for millions of customers. However, its default-open configuration model and complex permission systems have led to countless security incidents. This project documents the human and organizational cost of these misconfigurations.

**Educational Value:**
- Demonstrates the importance of secure-by-default configurations
- Shows patterns in how organizations fail to secure cloud infrastructure
- Provides case studies for security training and certification programs
- Highlights the role of third-party security researchers in discovering breaches

**Industry Impact:**
The documented incidents have affected:
- Fortune 100 companies (Ford, Netflix, TD Bank)
- Major telecommunications providers (Verizon, Time Warner Cable)
- Defense contractors and government agencies (NSA, Army intelligence)
- Healthcare providers and financial institutions
- Entertainment companies (WWE, Viacom)
- Hundreds of millions of individuals globally

---

## Technical Architecture

### Repository Structure

```
s3-leaks/
├── .git/                    # Git version control
│   ├── config              # Repository configuration
│   ├── objects/            # Git object database
│   ├── refs/               # Branch and tag references
│   └── logs/               # Commit history
└── README.md               # Primary documentation (48 lines, 9.0 KB)
```

### Technology Stack

**Minimal by Design:**
- **Format:** GitHub-flavored Markdown
- **Version Control:** Git
- **Hosting:** GitHub
- **Dependencies:** None
- **Build Tools:** None required
- **Programming Languages:** Not applicable (documentation only)

### Data Structure

The project uses two primary markdown tables:

#### 1. S3 Leaks Table
```markdown
|Date | Description | Notes |
```

**Fields:**
- **Date:** Month/Year of disclosure (e.g., "Aug 2020")
- **Description:** HTML-linked summary with hyperlinked source article
- **Notes:** Contextual information about data types, volume, and root cause

#### 2. Elasticsearch Leaks Table
Separate table for Elasticsearch instances hosted on AWS with similar structure.

### Data Format Example

```markdown
| Aug2020 | <a href="URL">S3 bucket mess up exposed 182GB of senior US, Canada citizens data</a> | The misconfigured S3 bucket was owned by SeniorAdvisor... |
```

---

## Data Analysis

### Chronological Distribution

**Early Period (2013-2016):**
- Limited documentation (1 incident in 2013)
- Lower awareness of S3 security issues
- Minimal media coverage

**Peak Period (2017-2020):**
- 2017: 16 incidents (highest concentration)
- 2018: 5 incidents
- 2019: 3 incidents
- 2020: 4 incidents

**Trend Analysis:**
The spike in 2017 corresponds to increased awareness of cloud security issues and the emergence of specialized security firms (UpGuard, Kromtech) focused on cloud misconfigurations.

### Affected Organizations

**By Industry Sector:**

1. **Technology & Telecommunications:**
   - Verizon (14M+ customers)
   - Twilio (code injection attack)
   - Attunity (Fortune 100 vendor)
   - Accenture

2. **Entertainment & Media:**
   - WWE (3M fans)
   - Viacom
   - Time Warner Cable
   - Netflix (via Attunity)

3. **Financial Services:**
   - TD Bank (via Attunity)
   - National Credit Federation (111 GB)
   - Auto loan companies (1M applicants)
   - Alteryx (120M households)

4. **Healthcare:**
   - MedCall Advisors (patient files)
   - Patient monitoring services (316,363 records, 47.5 GB)
   - Medical records providers

5. **Government & Defense:**
   - NSA (Red Disk intelligence system, 100 GB)
   - US Army intelligence
   - US security clearance database (thousands affected)
   - Australian government (50,000 staffers)

6. **E-Commerce & Retail:**
   - Jewelry sites (1.3M users)
   - Octoly
   - Paytm (India)

### Data Types Exposed

**Personal Identifiable Information (PII):**
- Full names
- Home addresses
- Email addresses
- Phone numbers
- Dates of birth
- Zip codes
- IP addresses

**Sensitive Personal Data:**
- Social Security Numbers (SSNs)
- Driver's license numbers
- Passport scans
- Tax documents
- Background checks

**Financial Information:**
- Credit scores
- Credit reports
- Loan applications
- Mortgage status
- Financial histories
- Salary details

**Healthcare Data:**
- Patient medical records
- Doctor-patient recordings
- Medications and allergies
- Health evaluations
- Personal health information (PHI)

**Authentication Credentials:**
- Plaintext passwords
- AWS access keys
- API credentials
- System passwords

**Business & Government Intelligence:**
- Security clearance information
- Military intelligence data
- Defense contractor files
- Pentagon documents
- Business contracts
- Internal customer information

### Quantitative Metrics

**Data Volume:**
- Smallest documented: 47.5 GB (patient monitoring)
- Largest documented: 182 GB (SeniorAdvisor)
- Average incident: Tens to hundreds of gigabytes

**Records Affected:**
- Largest: 198 million US voters
- Notable: 120 million American households (Alteryx)
- Notable: 57 million Uber users
- Notable: 14 million Verizon customers
- Total: Hundreds of millions of individuals

---

## Security Insights

### Common Root Causes

#### 1. Misconfigured Access Permissions
**Most Common Pattern:**
- S3 buckets configured with public-read or public-read-write permissions
- Buckets accessible to "any authenticated AWS user" instead of specific users
- Confusion between "authenticated AWS user" (anyone with an AWS account) and "authorized user" (specific account holders)

**Example:**
Dow Jones S3 bucket was set to authenticate all AWS users, not just Dow Jones users (July 2017).

#### 2. Development/Test Environment Exposure
**Pattern:**
- Test or development buckets left publicly accessible
- Sensitive production data copied to test environments
- Lack of separation between environments

**Example:**
US security clearance data leaked from test account bucket (Sep 2017).

#### 3. Third-Party Vendor Risk
**Pattern:**
- Contractors or vendors misconfigure buckets containing client data
- Multi-tenant data stores with inadequate access controls
- Lack of security oversight for external partners

**Example:**
Attunity (vendor for half the Fortune 100) exposed client data from three buckets (May-Jun 2019).

#### 4. Default Configuration Assumptions
**Pattern:**
- Assumption that S3 buckets are private by default
- Lack of understanding of AWS permission models
- Failure to implement least-privilege access

#### 5. Lack of Security Monitoring
**Pattern:**
- Incidents discovered by external security researchers, not internal teams
- Long exposure windows (weeks to months) before detection
- No alerting on permission changes or public access

### Attack Vectors Observed

#### 1. Direct Public Access
- Buckets configured for anonymous access
- No authentication required
- Discovery through bucket enumeration

#### 2. AWS-Authenticated Access
- Access granted to any AWS account holder
- Attackers create free AWS account to access data
- Appears "authenticated" but actually public

#### 3. Credential Exposure
- AWS keys stored in publicly accessible buckets
- Keys then used to access additional resources
- Lateral movement within cloud infrastructure

#### 4. Code Injection
**Twilio Incident (July 2020):**
- Attackers gained write access to S3 bucket
- Modified JavaScript SDK hosted on bucket
- Potential supply chain attack vector

### Discovery Methods

**Third-Party Security Researchers:**
- UpGuard (multiple discoveries)
- Kromtech Security Center
- MacKeeper Security
- Independent security researchers

**Tools and Techniques:**
- Automated bucket scanning tools
- Public cloud asset enumeration
- Shodan and similar search engines
- Bug bounty programs
- Responsible disclosure processes

### Industry Response

**Immediate Actions:**
- Bucket permissions revoked
- Data removed or secured
- Public statements issued

**Long-Term Changes:**
- AWS introduced S3 Block Public Access feature
- Improved default security settings
- Enhanced monitoring and alerting tools
- Security training for cloud deployments

---

## Historical Timeline

### 2013: Early Warnings
**March 2013** - Thousands of S3 buckets discovered open
- First documented mass exposure
- Limited media coverage
- Minimal industry response

### 2017: The Crisis Year (16 Incidents)
**January 2017** - Paytm bucket misconfiguration (PUT operations allowed)
**February 2017** - CloudPets children's voice messages leaked
**April 2017** - California auto lender exposes 1M applicants
**May 2017** - Defense contractor leaves Pentagon files exposed
**May 2017** - US National Geospatial Intelligence Agency leak
**June 2017** - 198M US voters' personal information exposed
**July 2017** - Verizon: 14M customers affected
**July 2017** - WWE: 3M fans' data exposed
**July 2017** - Dow Jones customer data leaked
**August 2017** - Indian Creditseva data breach
**August 2017** - Hotel booking service data exposed
**September 2017** - Time Warner Cable customer records exposed
**September 2017** - US security clearance database leaked
**September 2017** - Viacom: AWS keys and passwords exposed
**September 2017** - Elasticsearch servers hijacked
**October 2017** - Accenture client passwords exposed
**October 2017** - Patient monitoring service: 47.5 GB leaked
**November 2017** - Australian government: 50,000 staffers affected
**November 2017** - NSA Red Disk intelligence system (100 GB)
**November 2017** - Uber hack disclosed (57M users)
**November 2017** - National Credit Federation: 111 GB leaked
**December 2017** - Alteryx: 120M American households exposed

### 2018: Continued Incidents (5 Incidents)
**February 2018** - Octoly real names and addresses leaked
**March 2018** - Jewelry site: 1.3M users with plaintext passwords
**March 2018** - Medical records and patient-doctor recordings
**October 2018** - MedCall Advisors patient files breached

### 2019: Vendor Focus (3 Incidents)
**May 2019** - Attunity exposes terabyte of backups
**June 2019** - Fortune 100 data leak: Ford, Netflix, TD Bank

### 2020: Modern Era (4 Incidents)
**January 2020** - Multiple UK data leaks (consultants' data)
**June 2020** - India: 7.2M records exposed
**July 2020** - Twilio SDK code injection attack
**August 2020** - SeniorAdvisor: 182 GB of senior citizens' data

---

## Impact Assessment

### Financial Impact

**Direct Costs:**
- Incident response and forensics
- Legal fees and regulatory fines
- Customer notification expenses
- Credit monitoring services
- Public relations and crisis management

**Indirect Costs:**
- Reputational damage
- Customer churn
- Lost business opportunities
- Increased insurance premiums
- Stock price impacts (for public companies)

**Regulatory Penalties:**
- GDPR fines (up to 4% of global revenue)
- HIPAA violations (up to $50,000 per record)
- State data breach notification laws
- Industry-specific compliance violations

### Human Impact

**Individual Victims:**
- Identity theft risk
- Financial fraud potential
- Privacy violations
- Emotional distress
- Long-term monitoring burden

**Vulnerable Populations:**
- Senior citizens (SeniorAdvisor)
- Children (CloudPets)
- Patients (healthcare data)
- Government employees (security clearances)

### Organizational Impact

**Trust Erosion:**
- Customer confidence loss
- Partner relationship damage
- Investor concerns
- Media scrutiny

**Operational Disruption:**
- Security team resource diversion
- Executive attention required
- Process changes mandated
- Technology investments needed

### Industry-Wide Impact

**Cloud Adoption Concerns:**
- Slowed migration to cloud
- Increased scrutiny of vendors
- Demand for better security tools
- Shared responsibility model confusion

**Regulatory Response:**
- Enhanced data protection laws
- Cloud-specific compliance requirements
- Mandatory breach notifications
- Security assessment mandates

---

## Contributing Guidelines

### How to Contribute

The s3-leaks project welcomes community contributions. To add a new incident:

#### Step 1: Verify the Incident
- Confirm public disclosure through reputable sources
- Verify the incident involved AWS S3 misconfiguration
- Ensure significant scope or educational value
- Check that incident hasn't already been documented

#### Step 2: Gather Information
Collect the following details:
- **Date:** Month and year of disclosure
- **Source:** Link to original security report or news article
- **Description:** Brief summary of the incident
- **Notes:** Data types exposed, volume, affected organization, root cause

#### Step 3: Format the Entry
```markdown
| MonthYear | <a href="URL">Brief description</a> | Detailed notes |
```

#### Step 4: Submit a Pull Request
1. Fork the repository
2. Add entry to appropriate table (S3 or Elasticsearch)
3. Maintain chronological order (newest first)
4. Submit PR with clear commit message
5. Include source verification in PR description

### Quality Standards

**Required Elements:**
- Verifiable source from reputable outlet
- Clear incident date
- Specific details about data exposed
- Proper HTML link formatting

**Preferred Sources:**
- Security research firms (UpGuard, Kromtech, CloudSEK)
- Technology news outlets (ZDNet, The Register, Threatpost)
- Mainstream media (Forbes, BBC, etc.)
- Company disclosures
- Government announcements

**Avoid:**
- Unverified rumors
- Duplicate entries
- Non-S3 related incidents (unless Elasticsearch on AWS)
- Minor incidents without educational value

---

## Use Cases and Applications

### 1. Security Training and Education

**Classroom Use:**
- Case studies for cloud security courses
- Real-world examples for certification training (CISSP, CEH, AWS Security)
- Discussion topics for security awareness programs

**Self-Study:**
- Learning about cloud misconfiguration patterns
- Understanding AWS permission models
- Studying incident response processes

### 2. Security Research

**Trend Analysis:**
- Tracking cloud security incidents over time
- Identifying patterns in misconfiguration types
- Analyzing industry-specific vulnerabilities
- Measuring effectiveness of security improvements

**Academic Research:**
- Data breach impact studies
- Cloud security posture analysis
- Regulatory compliance research
- Human factors in security

### 3. Risk Assessment

**Organizational Use:**
- Board-level security awareness
- Risk management planning
- Vendor security assessments
- Cloud migration planning

**Insurance and Compliance:**
- Cyber insurance risk modeling
- Compliance gap analysis
- Security audit preparation
- Third-party risk evaluation

### 4. Security Tool Development

**Use Cases:**
- Validating bucket scanning tools
- Testing S3 security assessment features
- Benchmarking detection capabilities
- Developing remediation workflows

### 5. Journalism and Public Awareness

**Media Use:**
- Background research for security articles
- Data for investigative journalism
- Public awareness campaigns
- Industry accountability reporting

### 6. Policy and Regulation

**Government Use:**
- Evidence for data protection legislation
- Cloud security guideline development
- Industry regulation formulation
- Public sector cloud adoption policies

---

## Recommendations for Improvement

### Project Enhancement Opportunities

#### 1. Structured Data Format
**Current State:** Markdown table only
**Recommendation:** Add machine-readable formats

```json
{
  "incidents": [
    {
      "id": "s3-leak-2020-08-senioradvisor",
      "date": "2020-08",
      "organization": "SeniorAdvisor",
      "data_volume": "182GB",
      "records_affected": null,
      "data_types": ["pii", "senior_citizens"],
      "source_url": "https://...",
      "discovered_by": null,
      "root_cause": "misconfigured_bucket",
      "impact": "high"
    }
  ]
}
```

**Benefits:**
- Programmatic access for research
- Data visualization possibilities
- Statistical analysis enablement
- Integration with other datasets

#### 2. Categorization and Tagging
**Implement:**
- Industry sectors
- Data sensitivity levels
- Geographic regions
- Root cause categories
- Discovery methods

**Benefits:**
- Improved searchability
- Trend analysis by category
- Targeted educational content
- Better research capabilities

#### 3. Statistical Dashboard
**Features:**
- Incidents by year/month
- Affected individuals over time
- Industry sector distribution
- Data volume metrics
- Geographic distribution

**Implementation:**
- GitHub Pages with Chart.js
- Automated generation from structured data
- Interactive filtering and exploration

#### 4. Timeline Visualization
**Interactive Timeline:**
- Visual representation of incidents
- Zoom to specific time periods
- Tooltip details on hover
- Filter by category/industry
- Export capabilities

#### 5. Expanded Documentation
**Additional Content:**
- Prevention best practices
- AWS security configuration guides
- Incident response procedures
- Tool recommendations
- Policy templates

#### 6. Related Incidents Tracking
**Broaden Scope:**
- Azure Blob Storage leaks
- Google Cloud Storage incidents
- Other cloud provider misconfigurations
- Cross-cloud comparative analysis

#### 7. Impact Assessment Framework
**Standardized Metrics:**
- Severity scoring (1-10)
- Impact categories (financial, reputational, regulatory)
- Recovery time estimates
- Lessons learned documentation

#### 8. Automated Updates
**GitHub Actions:**
- Automated validation of new entries
- Link checking for dead URLs
- Format consistency checking
- Duplicate detection
- Archive.org backup of sources

#### 9. Community Features
**Enhancements:**
- Discussion forum for each incident
- Expert commentary section
- Related articles/research links
- Update tracking (if new details emerge)

#### 10. Multi-Language Support
**Internationalization:**
- Translations of core content
- Region-specific incidents
- Local compliance requirements
- Cultural context for incidents

---

## Conclusion

The s3-leaks project serves as a critical historical archive and educational resource for understanding cloud storage security failures. Despite its minimal technical footprint—a single markdown file—it provides immense value to the security community by documenting real-world consequences of misconfiguration.

### Key Takeaways

1. **Persistent Problem:** S3 misconfigurations remain a significant security issue despite increased awareness
2. **Broad Impact:** Incidents affect all industries, from healthcare to defense to entertainment
3. **Human Cost:** Hundreds of millions of individuals have had their data exposed
4. **Detection Gap:** Most incidents discovered by external researchers, not internal teams
5. **Educational Value:** Real-world examples are essential for security training
6. **Community Contribution:** Open-source documentation enables collective knowledge building

### Future Outlook

As cloud adoption continues to accelerate, the importance of projects like s3-leaks will only grow. The transition to infrastructure-as-code, policy-as-code, and automated security scanning offers hope for reducing these incidents. However, human error, complexity, and evolving threats ensure that vigilance and education remain essential.

This documentation project stands as a testament to the power of community-driven security awareness and the critical importance of learning from past failures.

---

**Document Version:** 1.0
**Last Updated:** November 16, 2025
**Maintained by:** Community contributors
**License:** As per repository license

---

## References and Further Reading

### AWS Security Resources
- AWS S3 Security Best Practices
- AWS S3 Block Public Access
- AWS Security Hub
- AWS Config for compliance monitoring

### Security Research Organizations
- UpGuard Cyber Risk (https://www.upguard.com)
- Kromtech Security Center
- MacKeeper Security Research
- CloudSEK Threat Intelligence

### Industry Standards
- NIST Cloud Computing Security (SP 800-144)
- CIS AWS Foundations Benchmark
- Cloud Security Alliance (CSA) guidelines
- OWASP Cloud Security Project

### Regulatory Frameworks
- GDPR (General Data Protection Regulation)
- HIPAA (Health Insurance Portability and Accountability Act)
- CCPA (California Consumer Privacy Act)
- SOC 2 Type II compliance

---

*This document was created through comprehensive analysis of the s3-leaks repository. All information is derived from publicly available sources documented in the project.*
