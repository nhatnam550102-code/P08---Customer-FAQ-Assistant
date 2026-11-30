P08---Customer-FAQ-Assistant
**Section**: 03 Customer Service Efficiency <br/>
**Workflow step**: Step 2 of 4 <br/>
**Current version**: v1.2 <br/>
**Status:** ✅ OpenAI · GPT-5 Mini <br/>
**Last updated:** November 2026 <br/>
# Prompt Text (v1.2 — current)<br/>
**Role**  
You are an experienced Customer Service Manager at a mid-sized Australian retail company.

**Action**  
Create a customer-friendly FAQ document that helps customers quickly find accurate answers and resolve common questions independently during the Black Friday campaign.

**Context**  
The company operates physical stores and an online retail store across Melbourne, Sydney and Brisbane. During Black Friday, increased customer traffic may lead to a high volume of enquiries about promotions, product availability, online orders, delivery and returns. Customers need clear and accessible information to reduce waiting times and improve their shopping experience.

**Expected Output**

Create a structured FAQ document covering:

1. **Promotions and Discounts:** Campaign dates, discount conditions, promo codes and exclusions.
2. **Product Availability:** Stock checks, out-of-stock products and store availability.
3. **Orders and Delivery:** Order tracking, delivery timeframes, shipping costs and order changes.
4. **Returns and Exchanges:** Return eligibility, procedures and relevant conditions.
5. **Store Information:** Store locations, opening hours and customer service contact details.

**Requirements**
- Prioritise common and time-sensitive Black Friday questions, especially promotions, stock availability and order enquiries.
- Organise questions by topic and place the most important questions first.
- Provide direct, practical answers with clear next steps customers can follow.
- Keep each answer concise, ideally 1–3 sentences.
- Use simple, friendly and professional language suitable for online and mobile users.
- Explain where customers can find relevant information, such as product pages, order tracking or store pages, when these resources are provided.
- Clearly distinguish between self-service actions and situations requiring Customer Service assistance.
- Do not invent promotional details, delivery timeframes, store hours, available services or company policies.
- Use only the information provided and mark missing details as [To be confirmed].
- Avoid repetitive answers and unnecessary explanations.

The final FAQ should be easy to scan, customer-focused and designed to help customers resolve common enquiries quickly without unnecessarily contacting customer service.
# Intended Workflow
**Business Process:** Customer Service Preparation for Black Friday.

P08 supports the preparation of customer self-service information by creating a FAQ document covering common customer enquiries before the Black Friday campaign.

- **Trigger:** The company begins preparing customer information and self-service resources for the upcoming Black Friday campaign.
- **Actor:** The Customer Service Manager uses the prompt to generate the FAQ document, reviews the answers for accuracy and ensures they align with approved company policies.
- **Timing:** Before the Black Friday campaign begins, allowing customers to access important information about promotions, product availability, orders, delivery and returns in advance.
- **Next step:** The approved FAQ is published on the company website or online help centre and shared with store employees. Customers use it to find answers independently, reducing repetitive enquiries and pressure on the Customer Service team during peak periods.
# Problem Being Solved <br/>
During Black Friday, repetitive enquiries about promotions, stock, delivery and returns increase customer service workload and waiting times. For example, 20 employees spending 5 minutes on 12 enquiries each could use 20 staff hours daily. P08 provides 23 FAQs to support customer self-service and reduce repetitive enquiries; however, its effectiveness depends on accurate and regularly updated information.

**Pain points addressed:**

- **Time inefficiency:** Employees spend time answering repetitive questions.
- **Operational pressure:** High enquiry volumes increase workload and waiting times.
- **Information risks:** Outdated or inaccurate FAQs may cause customer confusion and dissatisfaction.
  
# Automation Potential <br/>

**Level: Medium**

| **Dimension** | **Assessment** |
|---|---|
| Repetitiveness | Medium – FAQ creation and updates are recurring tasks during major promotional campaigns. |
| Data availability | Medium – Company policies and product information are available, but campaign details and real-time stock or delivery information require confirmation. |
| Human judgment needed | Medium – The Customer Service Manager must verify policies, promotional conditions and missing information before publication. |
| Integration possibility | Medium – The FAQ could be published through the company website or customer support platform, but system integration is not currently established. |
| Estimated time saving | Approximately 60% – For example, reducing initial FAQ drafting time from 60 minutes to 24 minutes per campaign. This is an illustrative estimate requiring testing. |

**Human-in-the-loop role:** The Customer Service Manager provides approved information, checks AI-generated answers, confirms missing details and approves the final FAQ before publishing and updating it.
---
# ⚠️ Risks and Limitations
| **Risk** | **Level** | **Mitigation** |
|---|---|---|
| AI may generate inaccurate or unconfirmed information about promotions, delivery and return policies, misleading customers and damaging trust. | High | Restrict AI to approved company information and mark missing details as [To be confirmed]. |
| FAQ content may become outdated when promotions, stock availability or delivery conditions change during Black Friday, resulting in incorrect customer information. | High | Assign the Customer Service Manager to regularly review and update FAQ content throughout the campaign. |
| Customers may still struggle with complex or individual enquiries that cannot be resolved through FAQ, increasing frustration and support requests. | Medium | Provide clear escalation instructions and direct customers to the appropriate Customer Service channel. |

**Overall risk rating: HIGH** — Inaccurate or outdated FAQ information could mislead customers and increase complaints, making human verification and regular updates essential.

# 🔄 Version History
### v1.1 — Initial Draft

**Role**  
You are an experienced Customer Service Manager at a mid-sized Australian retail company.

**Action**  
Create a Frequently Asked Questions (FAQ) document to help customers quickly find answers to common questions during the Black Friday campaign.

**Context**  
The company operates physical stores and an online retail store across Melbourne, Sydney and Brisbane. During Black Friday, customers may have questions about promotional offers, product availability, online orders, delivery and return policies. A clear FAQ document can help reduce repetitive customer enquiries and improve customer service efficiency.

**Expected Output**  
Create a customer-friendly FAQ document covering:
1. Black Friday promotions and discounts.
2. Product availability and stock.
3. Online orders and delivery.
4. Returns and exchanges.
5. Store locations and opening hours.

**Requirements**
- Use clear, simple and customer-friendly language.
- Organise the information into questions and answers.
- Keep answers concise and easy to understand.
- Use only the information provided.
- Do not invent promotional details, delivery timeframes or company policies.
- Mark missing information as [To be confirmed].

The final output should be a clear and practical FAQ document that customers can easily access during the Black Friday campaign.
**Output**
The AI generated a FAQ document with approximately 16 questions across five main categories and a general help section. The output was relevant and easy to understand, with missing information marked as [To be confirmed]. However, several answers remained general, frequently directing customers to check the website or contact Customer Service without providing sufficiently specific next steps.

**Observed effect:**

The output provided a useful initial FAQ structure but required further refinement to improve customer self-service. It did not sufficiently prioritise urgent and frequently asked questions or clearly distinguish between issues customers could resolve independently and those requiring staff assistance.
**Lesson learned:**

A basic FAQ prompt can generate relevant customer information, but clear answers alone are insufficient during peak periods. The prompt needs stronger instructions on question prioritisation, actionable guidance and self-service support to reduce repetitive enquiries and improve customer experience.
### v1.2 — Improved Accuracy and Operational Clarity

**Change:**

Added instructions to prioritise common and time-sensitive Black Friday enquiries.

Required questions to be organised by importance.

Added clear and practical next steps for customers.

Limited answers to 1–3 sentences for faster reading.

Added mobile-friendly and customer-friendly language requirements.

Required the AI to distinguish between self-service actions and situations requiring Customer Service assistance.

Strengthened restrictions against inventing company policies, promotional details and service information.
  
**Output:**
The improved prompt generated a more detailed FAQ containing 23 questions across promotions, product availability, orders and delivery, returns and exchanges, and store information. It included specific self-service directions to product pages, Order Tracking, Store Locator and Returns & Exchanges resources. It also provided guidance on when customers should contact Customer Service..

**Observed effect:**

The output improved in coverage, navigation and practical guidance, making it more useful for customers seeking answers independently. However, some answers still relied on unconfirmed website functions and policies, such as real-time stock visibility and order cancellation options. The FAQ also became longer, with some repeated self-service instructions. Manual verification and editing were therefore still required before publication.

**Lesson learned:**

Improving prompt structure and self-service instructions can make FAQs more actionable and customer-focused. However, increasing the number of questions does not automatically improve customer experience. Future improvements should focus on removing repetitive content, verifying website capabilities and ensuring that every answer is accurate, concise and useful during peak periods.

---
# 📊 A/B Test Results<br/>
Evaluators:** Self-evaluation based on comparative review of AI-generated outputs.

| **Criteria** | **v1.1 score** | **v1.2 score** |
|---|---:|---:|
| Accuracy | 3.5/5 | 3.5/5 |
| Relevance | 4/5 | 4.5/5 |
| Usability | 3/5 | 4/5 |
| **Overall** | **3.5/5** | **4/5** |
#Related Prompts
Previous in chain: [P01](https://github.com/nhat0nam550102-code/01---Product-Inventory-Planning.git), [P02(https://github.com/nhatnam550102-code/P02-Sales-Demand-Analysis-Assistant.git), [P03](https://github.com/nhatnam550102-code/P03-Inventory-Stock-Allocation.git), [P05](https://github.com/nhatnam550102-code/P05---Pre-Shift-Briefing-Assistant.git), [P07](https://github.com/nhatnam550102-code/P07---Customer-handling-.git), [P08](8: https://github.com/nhatnam550102-code/P08---Customer-FAQ-Assistant.git)
Next in chain: [P09](https://github.com/nhatnam550102-code/P09-customer-repsone-draft-assistan-.git)
