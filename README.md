# Enterprise-Cloud-Security-Assessment
Enterprise Cloud Security Assessment and Control Gap Analysis [NIST Cybersecurity Framework 2.0]

This project applies the NIST Cybersecurity Framework 2.0 (CSF 2.0) to evaluate the cybersecurity risks of outsourcing cloud storage to an external third-party vendor, modeled on a mid-sized public university in Alberta, Canada usingMicrosoft Azure and Microsoft 365 as its primary cloud environment. 

The university is subject to PIPEDA federally and Alberta PIPA provincially. It operates under a Microsoft Enterprise Agreement with BYOK key ownership via Azure Key Vault, a small internal cybersecurity team of 7–10 analysts, and a partially developed risk management program. A secondary AWS environment exists for research computing workloads but is treated as out of primary scope.

Step 1: Relevance Analysis —>

40 NIST CSF 2.0 subcategories  were assessed for relevance to the outsourcing scenario. Each subcategory received a relevance determination (Relevant / Not Relevant) with a written justification grounded in the university's specific context.

Step 2: Priority Ranking —>

All relevant subcategories were ranked as High, Medium, or Low priority using four criteria: (1) immediacy of risk if unaddressed, (2) breadth of impact across the outsourcing scenario, (3) regulatory/compliance weight, and (4) dependency relationships — controls that other subcategories rely on rank higher.

Step 3: Subcategory Evaluation —>

The 10 highest-priority subcategories were evaluated in full using the NIST CSF Subcategory Evaluation Template. Each evaluation covers: procedure, assessment description, criteria for evaluation, testing required for verification, architectural and capability requirements, expected results, actual results, and an overall result with recommendations.

Step 4: Final Recommendations —>

Consolidated recommendations for the outsourcing approach, drawing on all 10 Step 3 evaluations, covering both strengths of the vendor model and gaps requiring remediation.
