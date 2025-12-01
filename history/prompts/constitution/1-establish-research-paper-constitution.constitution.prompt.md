---
id: 1
title: "Establish Research Paper Constitution"
stage: constitution
date_iso: 2025-12-01
surface: "agent"
model: "gemini-2.5-flash"
feature: "none"
branch: "main"
user: "user"
command: "None"
labels:
  - "research"
  - "planning"
  - "ai-in-education"
links:
  spec: "null"
  ticket: "null"
  adr: "null"
  pr: "null"
files_yaml: |
  - "history/prompts/constitution/1-establish-research-paper-constitution.constitution.prompt.md"
tests_yaml: |
  - "none"
prompt_text: |
  I want to write a research paper on AI's impact on K-12 classroom efficiency.
  Before I write the formal spec, help me think through:

  1. What aspects of "AI in education" should I focus on?
  2. Who is my target audience?
  3. What does success look like for this paper?
  4. What edge cases or constraints should I consider?
response_text: |
  Excellent topic. A focused approach is critical for a strong research paper. Let's break down these key questions.

  ### 1. Aspects of "AI in Education" to Focus On

  Your theme is **classroom efficiency**. To keep your paper focused, you could concentrate on one or two of these specific applications where AI demonstrates a clear impact on efficiency:

  *   **Automated Assessment and Feedback:** This is a primary efficiency driver. AI can instantly grade multiple-choice, fill-in-the-blank, and even short-answer questions, freeing up significant teacher time.
      *   *Research Angle:* How much time is saved? Does the quality/speed of feedback improve student learning outcomes compared to traditional methods?
  *   **Personalized Learning Platforms:** AI can tailor lesson content, pace, and difficulty to individual student needs. This creates efficiency by allowing students to master concepts at their own speed, preventing them from getting bored or left behind.
      *   *Research Angle:* Does this lead to faster mastery of subjects? How does it impact the teacher's role, shifting it from lecturer to facilitator?
  *   **Teacher Administrative Tools:** AI-powered tools can assist with lesson planning, generating teaching materials (e.g., worksheets, slides), managing communications with parents, and handling other administrative burdens.
      *   *Research Angle:* Quantify the reduction in teacher workload and burnout. Does this reclaimed time lead to more effective direct instruction?
  *   **Intelligent Tutoring Systems (ITS):** AI tutors can provide one-on-one support to students 24/7, offering immediate help when the teacher is unavailable. This is a force multiplier for the teacher.
      *   *Research Angle:* How does access to an ITS affect student homework completion rates and test scores? Does it reduce the need for remedial classes?

  **Recommendation:** Start with **Automated Assessment** or **Teacher Administrative Tools**, as their efficiency gains are often the most direct and easiest to measure.

  ### 2. Target Audience

  The choice of audience dictates the paper's tone, structure, and success metrics.

  *   **Academic Audience (Education Researchers, Technologists):** They will expect a rigorous, data-driven paper with a formal literature review, a clear methodology (quantitative, qualitative, or mixed-methods), and statistically significant results. The focus is on contributing new knowledge to the field.
  *   **Practitioner Audience (Teachers, School Administrators, Policymakers):** They want practical, actionable insights. They care about case studies, implementation costs, ease of use, and clear evidence of impact on student performance and teacher well-being. The focus is on informing real-world decisions.
  *   **General Audience (Parents, Journalists):** This audience needs a more narrative, high-level approach. They are interested in the broader implications, success stories, and ethical considerations, presented in an accessible, jargon-free way.

  **Recommendation:** Aim for a **Practitioner Audience**. It creates a clear goal: to produce a paper that a school principal could use to justify investing in a new AI tool.

  ### 3. What Success Looks Like

  Based on the recommended audience of practitioners, success would be:

  *   **Adoption:** The paper is cited by a school district in a proposal to adopt an AI tool.
  *   **Influence:** It informs a professional development session for teachers on how to use AI effectively.
  *   **Clarity:** A teacher reads it and feels equipped and optimistic about using AI in their classroom, rather than feeling threatened or overwhelmed.
  *   **Impact:** The paper provides a clear, evidence-based framework for evaluating the ROI (Return on Investment) of educational AI tools, balancing cost against time saved and student outcomes.

  ### 4. Edge Cases & Constraints to Consider

  A strong paper acknowledges limitations and potential negative consequences.

  *   **Ethical Constraints:**
      *   **Data Privacy:** How is sensitive student data collected, stored, and used?
      *   **Algorithmic Bias:** Do the AI tools perform equally well for students across all demographics (race, income, language background)?
  *   **Implementation Hurdles:**
      *   **The Digital Divide:** What about schools with limited funding, poor internet access, or older hardware? AI could widen the equity gap.
      *   **Teacher Training:** A tool is only as good as the person using it. Lack of proper training is a major barrier to effective implementation.
  *   **Pedagogical Risks:**
      *   **Over-reliance:** Does delegating tasks to AI lead to the "de-skilling" of teachers?
      *   **Measuring "Efficiency":** Is time saved the only metric? How do you measure the impact on harder-to-quantify skills like creativity, collaboration, and critical thinking? An efficiency focus could inadvertently penalize these.

  Considering these points will add depth and credibility to your research.

  Once you've settled on your focus and audience, we can start formalizing this with `/sp.specify`. I will now record this brainstorming session in your project history.
---