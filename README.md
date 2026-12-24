# AI Voice Agent — Intelligent Virtual Receptionist

An AI-powered virtual receptionist designed for home improvement businesses to handle customer inquiries, capture project requirements and route conversations to the appropriate team.

[▶ Watch Video Demonstration](https://hassanbacha-ai.github.io/1.mp4) | [Try Interactive Demo](https://hassanbacha-ai.github.io/)

---

## The Business Problem

Home improvement businesses frequently miss potential customers because employees are busy on-site, handling existing projects or unavailable outside business hours.

An AI voice receptionist can help businesses respond to inquiries consistently while reducing repetitive administrative work.

## System Architecture

```mermaid
flowchart TD
    A[Customer Voice or Text] --> B[Speech Recognition / Text Input]
    B --> C[Python Application Server]
    C --> D[n8n Webhook]
    D --> E[Validate Request]
    E --> F[Build Conversation Context]
    F --> G[Groq AI Reasoning]
    G --> H[Validate AI Response]
    H --> I[Python Application Server]
    I --> J[(SQLite Database)]
    I --> K[Spoken Response]
    I --> L[Consultation Link]
    I --> M[Human Assistance Request]
```

## Technology Stack

| Technology | Purpose |
|------------|---------|
| n8n | Workflow orchestration |
| Groq | AI reasoning and natural conversation |
| Llama 3.3 70B | Language understanding |
| Python | Backend application server |
| SQLite | Conversation history and lead storage |
| Web Speech API | Speech recognition and voice responses |
| Cal.com | Consultation scheduling link |
| JavaScript | Interactive voice interface |

## Technical Highlights

- Conversation history and contextual memory
- Structured AI response validation
- Duplicate request prevention
- Authenticated webhook communication
- Persistent lead storage
- Retry handling for optional external integrations

The current implementation supports browser-based voice conversations and records escalation requests locally. Telephone integration and live call transfers are potential extensions.

---
## How It Works

1. **Incoming Inquiry** — The AI receptionist greets the customer and identifies their reason for calling.
2. **Intent Recognition** — Determines whether the caller is requesting a new project estimate or assistance with an existing project.
3. **Natural Conversation** — Asks relevant follow-up questions based on the customer's responses.
4. **Information Collection** — Captures project requirements and customer preferences.
5. **Lead Qualification** — Organizes the information needed for the sales team.
6. **Human Handoff** — Routes inquiries requiring personal assistance to the appropriate team.

## Example Conversation

**AI Receptionist:** Thanks for calling Northline Home Improvements. How can I help you today?

**Customer:** We're thinking about renovating our kitchen.

**AI Receptionist:** That sounds exciting! Are you considering a complete renovation or updating specific parts of your kitchen?

**Customer:** Mostly new countertops and flooring.

**AI Receptionist:** Got it. Do you have a budget in mind and an approximate timeline for getting started?

**Customer:** Around $15,000, hopefully within the next two months.

**AI Receptionist:** Thanks, that helps. What's the best way for our renovation team to reach you to discuss an estimate?

## Key Features

- Natural conversational interactions
- Customer intent recognition
- Automated lead qualification
- Context-aware follow-up questions
- Project requirement collection
- Human escalation and handoff
- Customizable business knowledge
- After-hours inquiry handling

## Business Benefits

- Fewer missed business opportunities
- Reduced receptionist workload
- Faster responses to customer inquiries
- Consistent customer experience
- Better organized sales opportunities
- More time for employees to focus on existing customers

## Potential Industries

- Home improvement and remodeling
- Real estate agencies
- Roofing and construction
- HVAC and plumbing
- Automotive services
- Appointment-based businesses

## Customization Options

The system can be adapted to different business requirements, including:

- Custom greetings and conversation scripts
- CRM integration
- Appointment scheduling
- SMS and email confirmations
- Multilingual customer support
- Industry-specific qualification criteria

---

## Interested in an AI Receptionist for Your Business?

I build custom AI agents and automation systems tailored to your business processes.

[View Full Portfolio](https://hassanbacha-ai.github.io/) · [Email Me](mailto:hshah2113@gmail.com) · [WhatsApp](https://wa.me/923102300629)
