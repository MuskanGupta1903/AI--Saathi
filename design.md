# Design Document: AI Saathi

## 1. System Overview

AI Saathi is a web-based AI accessibility platform that empowers non-technical users—parents, grandparents, and first-time digital users—to interact with AI technology safely and confidently. The system uses a voice-first, guided approach to help users accomplish everyday tasks without requiring technical knowledge or precise prompting.

### Core Principles

- **Voice-First**: Natural speech input with text fallback
- **Guided Interaction**: Step-by-step workflows instead of open-ended prompts
- **Transparency**: Preview and explain before any AI action
- **Privacy-First**: No data persistence, no authentication required
- **Simplicity**: Large buttons, clear language, minimal cognitive load

### User Interaction Model

Users interact with AI Saathi through a conversational, guided experience:
1. User arrives at the website and selects their preferred language
2. User speaks or types what they need help with
3. System detects intent and initiates appropriate guided workflow
4. System asks clarifying questions step-by-step
5. System previews what it will generate and asks for confirmation
6. System generates content and allows user to review, modify, or copy
7. Session ends with no data retained

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        User's Browser                        │
│  ┌────────────────────────────────────────────────────────┐ │
│  │              Frontend (React/Vue SPA)                   │ │
│  │  - Voice Interface  - Guided Workflows  - UI Components│ │
│  └────────────────────────────────────────────────────────┘ │
└───────────────────────────┬─────────────────────────────────┘
                            │ HTTPS/REST API
┌───────────────────────────▼─────────────────────────────────┐
│                      Backend API Layer                       │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  - Request Handler  - Workflow Manager  - Validator    │ │
│  └────────────────────────────────────────────────────────┘ │
└───────────────────────────┬─────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼────────┐  ┌──────▼──────┐  ┌────────▼────────┐
│  Speech-to-Text│  │     LLM     │  │ Text-to-Speech  │
│   Service      │  │   Service   │  │    Service      │
│  (Web Speech   │  │  (OpenAI/   │  │  (Web Speech    │
│   API/Cloud)   │  │   Gemini)   │  │   API/Cloud)    │
└────────────────┘  └─────────────┘  └─────────────────┘
```

### Architecture Characteristics

- **Stateless**: No database, no session persistence across visits
- **Privacy-Focused**: User data processed in-memory only, cleared after session
- **Scalable**: Stateless design allows horizontal scaling
- **Resilient**: Graceful degradation when services fail

## 3. Component Breakdown

### 3.1 Frontend Components

#### Home Screen Component
**Purpose**: Entry point for users, language selection, and task initiation

**Elements**:
- Language selector (English/Hindi) - prominent, top-right
- Welcome message explaining what AI Saathi can do
- Large microphone button for voice input
- Text input field as alternative
- Three task cards: "Write a Letter", "Understand a Document", "Explain Something"

**Behavior**:
- Displays in selected language
- Activates voice interface on mic button click
- Routes to appropriate workflow based on task selection or detected intent

#### Voice Interface Component
**Purpose**: Handle speech input and audio output

**Elements**:
- Microphone button with visual states (idle, listening, processing)
- Live transcription display
- Audio playback controls (pause, stop, replay)
- Fallback to text input button

**Behavior**:
- Activates browser Speech Recognition API or cloud service
- Displays real-time transcription
- Confirms transcription with user before processing
- Reads responses aloud using Text-to-Speech
- Handles errors gracefully with text fallback

#### Guided Workflow Component
**Purpose**: Lead users through step-by-step task completion

**Elements**:
- Progress indicator (e.g., "Step 2 of 4")
- Current step instruction in large, clear text
- Input area (voice button + text field)
- Back button (always visible)
- Start Over button (always visible)
- Next/Continue button (enabled when step is complete)

**Behavior**:
- Validates input before allowing progression
- Maintains workflow state in browser memory
- Allows navigation to previous steps
- Clears state on "Start Over"

#### Preview Screen Component
**Purpose**: Show users what AI will generate before creating it

**Elements**:
- Clear heading: "Here's what I'll create for you"
- Plain language description of the action
- Key details summary (recipient, purpose, etc.)
- Two large buttons: "Yes, Create This" and "No, Go Back"

**Behavior**:
- Displays before any AI generation
- Requires explicit confirmation
- Returns to previous step on rejection
- Proceeds to generation on confirmation

#### Output Display Component
**Purpose**: Show generated content and provide action options

**Elements**:
- Generated content in readable format
- Action buttons: "Copy to Clipboard", "Modify", "Start Over"
- Text-to-speech playback of content
- Disclaimer: "Please review this content before using"

**Behavior**:
- Displays formatted output
- Copies to clipboard on button click
- Returns to modification step if requested
- Clears content on "Start Over"

### 3.2 Backend Components

#### Request Handler
**Purpose**: Receive and route API requests from frontend

**Responsibilities**:
- Validate incoming requests
- Route to appropriate service (intent detection, content generation)
- Handle errors and return appropriate responses
- Enforce rate limiting to prevent abuse

**API Endpoints**:
- `POST /api/detect-intent` - Analyze user input to determine task type
- `POST /api/generate-content` - Generate content based on workflow data
- `POST /api/simplify-text` - Simplify complex text for understanding
- `POST /api/speech-to-text` - Convert audio to text (if not using browser API)
- `POST /api/text-to-speech` - Convert text to audio (if not using browser API)

#### Intent Detection Module
**Purpose**: Interpret vague natural language to identify user's goal

**Responsibilities**:
- Analyze user input using LLM
- Classify intent into task categories (letter writing, document understanding, explanation)
- Extract key entities (recipient type, document type, topic)
- Return confidence score and clarifying questions if needed

**Logic**:
```
Input: "I need to write to the bank"
↓
LLM Prompt: "Classify this request into: letter_writing, document_understanding, 
            or explanation. Extract entities."
↓
Output: {
  intent: "letter_writing",
  confidence: 0.95,
  entities: { recipient_type: "bank" }
}
```

#### Workflow Manager
**Purpose**: Orchestrate guided workflows based on detected intent

**Responsibilities**:
- Maintain workflow definitions for each task type
- Determine next step based on current state and user input
- Validate step completion
- Prepare data for content generation

**Workflow Definitions**:
- Letter Writing: recipient_type → purpose → key_details → preview → generate
- Document Understanding: input_method → document_text → analyze → explain
- Simple Explanation: topic → generate_explanation → clarify_if_needed

#### Content Generator
**Purpose**: Use LLM to create appropriate content based on workflow data

**Responsibilities**:
- Construct prompts for LLM based on task type and collected data
- Format LLM responses appropriately
- Handle generation errors
- Apply content safety filters

**Prompt Templates**:
- Letter: "Write a formal {recipient_type} letter about {purpose} including {details}. Use professional tone."
- Explanation: "Explain {topic} in simple language suitable for someone with basic education. Use everyday examples."
- Document Summary: "Summarize this document in simple terms: {document_text}. Highlight key dates, amounts, and required actions."

### 3.3 AI Service Components

#### Speech-to-Text Service
**Options**:
- Browser Web Speech API (free, works offline, limited accuracy)
- Cloud service (Google Cloud Speech-to-Text, Azure Speech) for better accuracy

**Integration**:
- Frontend uses Web Speech API as primary
- Falls back to cloud service if available and browser API fails
- Supports English and Hindi language codes

#### Large Language Model (LLM) Service
**Options**:
- OpenAI GPT-3.5/4 (good multilingual support)
- Google Gemini (strong Hindi support)
- Anthropic Claude (good safety features)

**Integration**:
- Backend calls LLM API with structured prompts
- Implements retry logic for transient failures
- Caches common responses to reduce API costs
- Applies content filtering and safety checks

#### Text-to-Speech Service
**Options**:
- Browser Web Speech API (free, works offline)
- Cloud service (Google Cloud TTS, Azure TTS) for better quality

**Integration**:
- Frontend uses Web Speech API as primary
- Falls back to cloud service for better voice quality if configured
- Supports English and Hindi voices

## 4. User Flow

### Main User Journey: Writing a Letter

```
1. Landing Page
   ↓
   User selects language (English/Hindi)
   ↓
2. Home Screen
   ↓
   User clicks "Write a Letter" OR speaks "I need to write a letter"
   ↓
3. Intent Confirmation
   ↓
   System: "I'll help you write a letter. Who is this letter for?"
   ↓
4. Step 1: Recipient Type
   ↓
   User speaks/types: "Bank" or selects from options
   ↓
5. Step 2: Purpose
   ↓
   System: "What is the letter about?"
   User: "I need to update my address"
   ↓
6. Step 3: Key Details
   ↓
   System: "What details should I include?"
   User provides: old address, new address, account number
   ↓
7. Preview Screen
   ↓
   System: "I'll create a formal letter to your bank requesting an address 
           update from [old address] to [new address] for account [number]."
   Buttons: "Yes, Create This" | "No, Go Back"
   ↓
8. Generation (if confirmed)
   ↓
   System generates letter, displays loading indicator
   ↓
9. Output Display
   ↓
   System shows formatted letter
   Reads it aloud (optional)
   Buttons: "Copy to Clipboard" | "Modify" | "Start Over"
   ↓
10. User copies letter and leaves site
    ↓
    Session ends, all data cleared
```

### Alternative Flow: Understanding a Document

```
1-2. [Same as above]
   ↓
3. User selects "Understand a Document"
   ↓
4. Input Method Selection
   ↓
   System: "How would you like to share the document?"
   Options: "I'll read it aloud" | "I'll paste the text"
   ↓
5. Document Input
   ↓
   User provides document text via voice or paste
   ↓
6. Preview Screen
   ↓
   System: "I'll analyze this document and explain it in simple language."
   ↓
7. Analysis & Explanation
   ↓
   System displays:
   - "This is a [document type]"
   - "Main purpose: [purpose]"
   - "Important dates: [dates]"
   - "What you need to do: [actions]"
   - "Difficult terms explained: [definitions]"
   ↓
8. Follow-up Questions
   ↓
   System: "Do you have any questions about this?"
   User can ask clarifying questions
   ↓
9. Session ends
```

## 5. AI Interaction Flow

### Intent Detection Flow

```
User Input (voice/text)
   ↓
Frontend sends to /api/detect-intent
   ↓
Backend constructs LLM prompt:
   "Analyze this user request and classify the intent.
    User said: '{user_input}'
    
    Possible intents:
    - letter_writing: User wants to write a formal letter
    - document_understanding: User has a document to understand
    - simple_explanation: User wants something explained
    - unclear: Cannot determine intent
    
    Respond in JSON format:
    {
      \"intent\": \"<intent_type>\",
      \"confidence\": <0-1>,
      \"entities\": {<extracted_info>},
      \"clarifying_question\": \"<question if confidence < 0.8>\"
    }"
   ↓
LLM processes and returns structured response
   ↓
Backend validates response format
   ↓
If confidence > 0.8: Return intent and start workflow
If confidence < 0.8: Return clarifying question to user
```

### Content Generation Flow

```
Workflow Manager collects all required data
   ↓
User confirms in Preview Screen
   ↓
Frontend sends to /api/generate-content with:
   {
     task_type: "letter_writing",
     language: "hindi",
     data: {
       recipient_type: "bank",
       purpose: "address update",
       details: {...}
     }
   }
   ↓
Backend constructs task-specific LLM prompt:
   "Generate a formal letter in Hindi to a bank.
    Purpose: Address update
    Details: [structured data]
    
    Requirements:
    - Use formal, respectful tone
    - Include proper letter format (date, address, salutation, body, closing)
    - Be clear and concise
    - Use simple language appropriate for official communication"
   ↓
LLM generates content
   ↓
Backend applies post-processing:
   - Format validation
   - Content safety check
   - Length validation
   ↓
Return formatted content to frontend
   ↓
Frontend displays with disclaimer and action buttons
```

### Refinement Flow

```
User clicks "Modify" on generated content
   ↓
System: "What would you like to change?"
   ↓
User provides modification request
   ↓
Backend sends to LLM:
   "Original content: {previous_output}
    User wants to change: {modification_request}
    
    Generate updated version incorporating the requested changes."
   ↓
LLM generates refined content
   ↓
Display updated content with same action options
```

## 6. Responsible AI Design

### Explain-Before-Action Principle

Every AI generation must be preceded by a clear explanation:
- What the AI will create
- What information it will use
- What the output will look like

Implementation:
- Preview Screen component always shown before generation
- Plain language description of the action
- Explicit user confirmation required

### No Auto-Actions

The system never takes actions without user confirmation:
- No automatic content generation
- No automatic copying or sharing
- No automatic form filling
- User must explicitly click "Yes" to proceed

### No Data Persistence

Privacy-first approach:
- No user accounts or authentication
- No cookies beyond essential session management
- No logging of user input or generated content
- All data cleared when user leaves or closes tab
- Backend processes requests in-memory only

### User Confirmation and Transparency

Multiple confirmation points:
1. Voice transcription shown for user to verify
2. Preview screen before generation
3. Disclaimer on generated content
4. Explicit copy action required

Transparency measures:
- Clear language about what AI is doing
- Visible processing indicators
- Honest error messages
- Disclaimer that content should be reviewed

### Content Safety

Safety measures:
- LLM prompts include safety guidelines
- Backend filters inappropriate content
- System refuses harmful requests
- Clear error messages for rejected requests

Example safety prompt addition:
```
"Do not generate content that is:
- Harmful, illegal, or unethical
- Discriminatory or offensive
- Misleading or fraudulent
- Violating privacy or confidentiality"
```

### Limitations Disclosure

System clearly communicates:
- "AI-generated content should be reviewed before use"
- "I may make mistakes - please verify important details"
- "For legal or medical matters, consult a professional"

## 7. Scalability and Future Enhancements

### Current MVP Limitations

- Two languages only (English, Hindi)
- Three core workflows
- No user accounts or history
- No offline functionality
- Limited to web browsers

### Scalability Considerations

**Horizontal Scaling**:
- Stateless backend allows multiple instances
- Load balancer distributes requests
- No database means no scaling bottleneck

**Cost Optimization**:
- Cache common LLM responses
- Use browser APIs where possible (speech recognition/synthesis)
- Implement request rate limiting
- Optimize prompt length to reduce API costs

**Performance Optimization**:
- Lazy load components
- Compress assets
- Use CDN for static files
- Implement request debouncing for voice input

### Future Enhancement Roadmap

**Phase 2: Additional Languages**
- Add regional Indian languages (Tamil, Telugu, Bengali, Marathi)
- Support for other South Asian languages (Urdu, Nepali)
- Expand to other language families based on user demand

**Phase 3: More Guided Workflows**
- Job application writing
- Email composition
- Form filling assistance
- Bill/receipt explanation
- Medical document understanding
- Legal document simplification

**Phase 4: Enhanced Features**
- Document upload (PDF, image OCR)
- Voice-only mode (fully hands-free)
- Simplified mode for elderly users
- Tutorial/onboarding for first-time users
- Feedback mechanism for improving responses

**Phase 5: Offline and Low-Bandwidth**
- Progressive Web App (PWA) for offline access
- Cached responses for common requests
- Lightweight mode for 2G connections
- SMS-based interface for feature phones

**Phase 6: Personalization (Optional)**
- Optional user accounts for saving preferences
- History of past tasks (opt-in only)
- Customizable workflows
- Integration with popular services (email, messaging)

### Technical Debt Considerations

**Current Shortcuts for MVP**:
- Using browser Speech APIs (limited accuracy)
- No comprehensive error logging
- Minimal analytics
- No A/B testing framework
- Limited automated testing

**Future Technical Improvements**:
- Implement comprehensive logging and monitoring
- Add analytics for usage patterns (privacy-preserving)
- Build automated testing suite (unit, integration, E2E)
- Implement A/B testing for UX improvements
- Add performance monitoring
- Implement proper CI/CD pipeline

### Success Metrics for Future Iterations

- Task completion rate
- Time to complete tasks
- User satisfaction scores
- Error recovery rate
- Voice recognition accuracy
- Return user rate (if accounts added)
- Reduction in support requests

## 8. Technology Stack Recommendations

### Frontend
- **Framework**: React or Vue.js (component-based, good ecosystem)
- **Styling**: Tailwind CSS (rapid development, responsive design)
- **State Management**: React Context or Vuex (simple state needs)
- **Speech APIs**: Web Speech API (built-in browser support)

### Backend
- **Runtime**: Node.js with Express (JavaScript consistency, good for I/O)
- **Alternative**: Python with FastAPI (better AI library support)
- **API Style**: REST (simple, well-understood)
- **Hosting**: Vercel, Netlify, or cloud platforms (easy deployment)

### AI Services
- **LLM**: OpenAI GPT-3.5-turbo or Google Gemini (cost-effective, multilingual)
- **Speech-to-Text**: Web Speech API + Google Cloud Speech (fallback)
- **Text-to-Speech**: Web Speech API + Google Cloud TTS (fallback)

### Infrastructure
- **Hosting**: Cloud platform (AWS, GCP, Azure) or serverless (Vercel, Netlify)
- **CDN**: Cloudflare or cloud provider CDN
- **Monitoring**: Simple logging service (Sentry for errors)

### Development Tools
- **Version Control**: Git + GitHub
- **Package Manager**: npm or yarn
- **Build Tool**: Vite or Create React App
- **Testing**: Jest + React Testing Library
- **Linting**: ESLint + Prettier

## 9. Security Considerations

### Data Protection
- All API communication over HTTPS
- No storage of user input or generated content
- Minimal session data (language preference only)
- Clear session data on tab close

### API Security
- Rate limiting to prevent abuse
- Input validation and sanitization
- Content safety filtering
- API key protection (environment variables)

### Client-Side Security
- Content Security Policy headers
- XSS protection
- CSRF protection for API calls
- Secure cookie settings (if used)

## 10. Accessibility Compliance

### WCAG 2.1 Level AA Requirements

**Perceivable**:
- Text alternatives for non-text content
- Captions for audio content
- Adaptable layouts for different screen sizes
- Sufficient color contrast (4.5:1 minimum)

**Operable**:
- Keyboard accessible (all functions)
- No keyboard traps
- Sufficient time for interactions
- Clear focus indicators

**Understandable**:
- Simple, consistent language
- Predictable navigation
- Clear error messages with suggestions
- Labels for all form inputs

**Robust**:
- Valid HTML markup
- Screen reader compatibility
- Works across browsers and devices

### Implementation
- Semantic HTML elements
- ARIA labels where needed
- Keyboard navigation support
- High contrast mode support
- Scalable text (respects browser zoom)

---

This design provides a solid foundation for building AI Saathi as a simple, accessible, and privacy-focused MVP that empowers non-technical users to benefit from AI technology safely and confidently.
