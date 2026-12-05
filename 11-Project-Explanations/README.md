# Project Explanations

## CRIF High Mark — Commercial Banking / Credit Bureau Platform

### 1. Business overview
A commercial banking and credit-bureau platform supporting credit information, report management, and payment-related workflows through REST APIs for B2B/B2C use cases.

### 2. Responsibilities and contributions
Use only details that accurately reflect your implementation:
- Developed REST APIs to translate business requirements into backend services.
- Applied multi-level multithreading to reduce a reported API response time from roughly 30 seconds to 6–8 seconds.
- Built an automated UPI dispute-resolution workflow aligned with an RBI change-request mandate; reduced manual turnaround time by approximately 2–3 days.
- Used asynchronous messaging with RabbitMQ for email-related processing, including sharing generated PDF reports.
- Developed a Score Simulator product to model credit-health outcomes across predefined financial scenarios.

### 3. Interview explanation: multithreading performance improvement
Explain the original bottleneck, independent work units, executor configuration, task coordination, timeout/error handling, and how you measured the improvement. Be ready to explain whether the work was CPU-bound or I/O-bound and how you prevented thread-pool exhaustion.

### 4. Interview explanation: RabbitMQ PDF email flow
1. Business flow generates or identifies a report.
2. Producer publishes a message containing a report reference and recipient metadata.
3. Broker routes the message to a queue.
4. Consumer validates the message, retrieves the PDF, and sends the email.
5. Consumer acknowledges only after successful processing.
6. Failures follow bounded retry and dead-letter policies; processing should be idempotent.

Avoid putting large PDF payloads directly into messages unless there is a deliberate reason. A secured object-storage reference is often more suitable.

### 5. STAR story template
- **Situation:** What business or technical problem existed?
- **Task:** What outcome were you responsible for?
- **Action:** What design and implementation choices did you make?
- **Result:** Quantify impact and explain how it was measured.

### 6. Follow-up questions to prepare
- How did you partition work and combine results?
- How did you size the executor and handle rejected tasks?
- How did you guarantee messages were not lost?
- How did you handle duplicate messages?
- How were retries and dead-letter queues configured?
- How did you secure generated credit reports?
- How did you test performance and production behavior?
