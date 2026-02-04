# SevaVaani - AI Voice-based Public Service Helper for Rural Bharat

# Problem Statement
    In rural india, millions of citizens struggle to access government and public service due to:
    1. Low digital literacy
    2. Language barriers
    3. Lack of awareness about schemes
    4. Complex online processes

    Citizens often depend on middlemen, leading to delays, corruption and missed benefits.

# Proposed Solution
    A voice-first AI assistant that enables rural citizens to access public service in their own language through simple speech.

    The assistant will act as digital public service guide  that can:
    1. Explain schemes
    2. Check eligibility
    3. Guide application steps
    4. Locate nearest service centers
    5. Register complaints

# Target users

   1. Farmers
   2. Elderly Citizens
   3. Students seeking scholarships
   4. Women in rural households
   5. Citizens with limited smartphone skills

# Key Function

1. Voice interaction
   - Users interact completely via voice
   - Supports Hindi + regional languages

2. Scheme Discovery 
   - Search schemes by category(health, farming, education)
   - Explain benefits in simple language

3. Eligibility Check 
   - Ask basic questions(age, income, occupation)
   - Provide eligibility result

4. Step-by-step Guidance
   - Guide how to apply
   - Required documents list
   - Submission instructions

5. Service center Locator
   - Nearest CSC/ Panchayat office
   - Directions and contact info

6. Complaint & Helpdesk
   - Voice-based Complaint registration
   - Track complaint status

# Non-functional Requirements
  - Low latency responses(2)
  - Highly scalable for millions of users
  - Secure storage of personal information
  - 99.9% avaiability
  - Supports secure authentication for sensitive services
  - Easy to maintain and update scheme database

# AWS Service used
    1. Voice chatbot NLP - Amazon Lex
    2. Speech response - Amazon Polly 
    3. Backend logic - AWS Lambda
    4. User/session storage - Amazon DynamoDB
    5. Multiple-Language translation - Amazon Translate
    6. Phone-call based access - Amazon connect
    7. Hosting dashboards/API - Amazon API Gateway

# Expected OutComes
    1. A working voice-based assistant prototype that answer scheme/service queries
    2. Eligibility checking through conversation
    3. Voice-guided application support
    4. Complaint registration with tracking
    5. Multi-language rural-friendly interaction

# Impact : 
     Helps rural citizens access services without middlemen, reducing corruption and delays
    

# Future Scope
    1. Integration with DigiLocker and Aadhar-based vertification n- offline kiosks for remote villages
    2. AI-driven personlized scheme recommendations
    3. Government analytics dashboard for demand monitoring 
    4. Expansion into healthcare + emergency response services