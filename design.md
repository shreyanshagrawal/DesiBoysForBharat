# Design Document: Bharat Mitra AI

## Overview

Bharat Mitra AI is architected as a modular, conversational AI system that unifies three distinct civic assistance capabilities into a single, intelligent interface. The system employs a pipeline architecture where user queries flow through language processing, intent classification, module-specific processing, and response generation stages.

The design prioritizes simplicity, accessibility, and personalization. Rather than requiring users to navigate complex menus or understand bureaucratic structures, the system engages in natural conversation, asks clarifying questions, and provides tailored guidance. The architecture supports multilingual interaction, context-aware conversations, and graceful degradation when complete answers are unavailable.

Key design principles:
- **Conversational-first**: All interactions happen through natural dialogue
- **Modular**: Welfare, civic, and legal capabilities are independent but coordinated
- **Context-aware**: The system remembers conversation history and user-provided information
- **Language-agnostic**: Core logic operates independently of input/output language
- **Fail-safe**: Partial answers and fallback resources are always available

## Architecture

### High-Level Architecture

```mermaid
graph TD
    User[User] -->|Query| LangProc[Language Processor]
    LangProc -->|Normalized Query| QC[Query Classifier]
    QC -->|Intent| Router[Router]
    Router -->|Welfare Query| WM[Welfare Module]
    Router -->|Civic Query| CM[Civic Module]
    Router -->|Legal Query| LM[Legal Module]
    
    WM -->|Response| RG[Response Generator]
    CM -->|Response| RG
    LM -->|Response| RG
    
    RG -->|Formatted Response| LangProc
    LangProc -->|Translated Response| User
    
    ConvMgr[Conversation Manager] -.->|Context| QC
    ConvMgr -.->|Context| WM
    ConvMgr -.->|Context| CM
    ConvMgr -.->|Context| LM
    
    WM -->|Update Context| ConvMgr
    CM -->|Update Context| ConvMgr
    LM -->|Update Context| ConvMgr
    
    WM -->|Query| SchemeDB[(Scheme Database)]
    CM -->|Query| AuthDB[(Authority Database)]
    LM -->|Query| LegalKB[(Legal Knowledge Base)]
```

### Component Interaction Flow

1. **Input Processing**: User query → Language Processor (language detection, normalization)
2. **Intent Classification**: Normalized query + conversation context → Query Classifier → Intent
3. **Routing**: Intent → Router → Appropriate module (Welfare/Civic/Legal)
4. **Module Processing**: Module processes query using context and domain-specific data
5. **Response Generation**: Module output → Response Generator → Structured response
6. **Output Processing**: Response → Language Processor (translation) → User
7. **Context Update**: Conversation Manager updates session context throughout

### Deployment Architecture

```mermaid
graph LR
    Client[Client Interface] -->|HTTPS| API[API Gateway]
    API -->|Route| Core[Core Service]
    Core -->|Query| NLP[NLP Service]
    Core -->|Classify| Classifier[Classification Service]
    Core -->|Process| Modules[Module Services]
    
    Modules -->|Read| Cache[(Redis Cache)]
    Modules -->|Query| DB[(PostgreSQL)]
    Modules -->|Search| Search[(Elasticsearch)]
    
    NLP -->|Translate| TransAPI[Translation API]
```

## Components and Interfaces

### 1. Language Processor

**Responsibility**: Handle multilingual input/output, language detection, and translation.

**Interface**:
```typescript
interface LanguageProcessor {
  detectLanguage(text: string): Language;
  normalizeText(text: string, language: Language): string;
  translate(text: string, fromLang: Language, toLang: Language): string;
  handleCodeMixing(text: string): { language: Language, normalizedText: string };
}

type Language = 'hi' | 'en' | 'bn' | 'te' | 'mr' | 'ta' | 'gu' | 'kn' | 'ml' | 'pa' | 'or' | 'as';
```

**Key Operations**:
- **Language Detection**: Uses character n-gram analysis and script detection to identify input language
- **Text Normalization**: Removes diacritics, standardizes spelling variations, handles transliteration
- **Code-Mixing Handling**: Identifies dominant language in mixed-language input (e.g., Hinglish)
- **Translation**: Integrates with translation API for cross-language communication

**Data Structures**:
```typescript
interface NormalizedQuery {
  originalText: string;
  normalizedText: string;
  detectedLanguage: Language;
  confidence: number;
}
```

### 2. Query Classifier

**Responsibility**: Determine the intent of user queries and route to appropriate modules.

**Interface**:
```typescript
interface QueryClassifier {
  classifyIntent(query: NormalizedQuery, context: ConversationContext): Intent;
  extractEntities(query: NormalizedQuery): Entity[];
  isAmbiguous(query: NormalizedQuery): boolean;
  generateClarifyingQuestion(query: NormalizedQuery): string;
}

type IntentType = 'welfare' | 'civic' | 'legal' | 'clarification' | 'unknown';

interface Intent {
  type: IntentType;
  confidence: number;
  subIntent?: string;
  entities: Entity[];
}

interface Entity {
  type: 'location' | 'age' | 'income' | 'issue_type' | 'scheme_name' | 'date' | 'person';
  value: string;
  confidence: number;
}
```

**Classification Strategy**:
- **Primary Classification**: Uses keyword matching, pattern recognition, and ML-based classification
- **Entity Extraction**: Identifies key information (age, location, issue type) from query
- **Ambiguity Detection**: Checks confidence scores and entity completeness
- **Multi-Intent Handling**: Identifies primary intent, queues secondary intents for follow-up

**Data Structures**:
```typescript
interface ClassificationResult {
  intent: Intent;
  alternativeIntents: Intent[];
  requiresClarification: boolean;
  clarifyingQuestion?: string;
}
```

### 3. Conversation Manager

**Responsibility**: Maintain conversation state, context, and history across multiple turns.

**Interface**:
```typescript
interface ConversationManager {
  createSession(userId: string): SessionId;
  getContext(sessionId: SessionId): ConversationContext;
  updateContext(sessionId: SessionId, update: ContextUpdate): void;
  addMessage(sessionId: SessionId, message: Message): void;
  resolveReference(sessionId: SessionId, reference: string): Entity | null;
  clearSession(sessionId: SessionId): void;
}

interface ConversationContext {
  sessionId: SessionId;
  userId: string;
  language: Language;
  currentModule: 'welfare' | 'civic' | 'legal' | null;
  collectedInfo: Map<string, any>;
  messageHistory: Message[];
  startTime: Date;
  lastActivity: Date;
}

interface Message {
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  intent?: Intent;
}

interface ContextUpdate {
  field: string;
  value: any;
}
```

**Context Management Strategy**:
- **Session Lifecycle**: 30-minute timeout or explicit end
- **Information Storage**: Key-value store for collected user information
- **Reference Resolution**: Tracks entities mentioned in conversation for pronoun/reference resolution
- **Context Pruning**: Removes irrelevant information when topic shifts

### 4. Welfare Module

**Responsibility**: Handle government scheme queries, eligibility checks, and application guidance.

**Interface**:
```typescript
interface WelfareModule {
  processQuery(query: NormalizedQuery, context: ConversationContext): WelfareResponse;
  checkEligibility(userProfile: UserProfile, schemes: Scheme[]): EligibilityResult[];
  getSchemeDetails(schemeId: string): SchemeDetails;
  generateApplicationPlan(scheme: Scheme, userProfile: UserProfile): ActionPlan;
}

interface UserProfile {
  age?: number;
  income?: number;
  location?: Location;
  category?: 'general' | 'sc' | 'st' | 'obc' | 'ews';
  gender?: 'male' | 'female' | 'other';
  occupation?: string;
  education?: string;
}

interface Scheme {
  id: string;
  name: string;
  description: string;
  eligibilityCriteria: EligibilityCriteria;
  benefits: string[];
  requiredDocuments: string[];
  applicationProcess: string[];
  authority: string;
  website?: string;
  helpline?: string;
}

interface EligibilityCriteria {
  ageMin?: number;
  ageMax?: number;
  incomeMax?: number;
  categories?: string[];
  locations?: string[];
  otherConditions?: Condition[];
}

interface Condition {
  field: string;
  operator: 'equals' | 'greater_than' | 'less_than' | 'in' | 'not_in';
  value: any;
}

interface EligibilityResult {
  scheme: Scheme;
  isEligible: boolean;
  matchedCriteria: string[];
  unmatchedCriteria: string[];
  confidence: number;
}

interface WelfareResponse {
  needsMoreInfo: boolean;
  followUpQuestions: string[];
  eligibleSchemes: EligibilityResult[];
  explanation: string;
  actionPlan?: ActionPlan;
}
```

**Eligibility Engine Logic**:
- **Criteria Matching**: Evaluates user profile against scheme eligibility criteria
- **Partial Matching**: Identifies schemes where user meets most criteria
- **Information Gathering**: Determines what additional information is needed
- **Ranking**: Prioritizes schemes by relevance and eligibility confidence

**Data Structures**:
```typescript
interface SchemeDatabase {
  schemes: Scheme[];
  lastUpdated: Date;
}

interface Location {
  state: string;
  district?: string;
  city?: string;
  pincode?: string;
}
```

### 5. Civic Module

**Responsibility**: Handle civic issue reporting, complaint formatting, and authority identification.

**Interface**:
```typescript
interface CivicModule {
  processQuery(query: NormalizedQuery, context: ConversationContext): CivicResponse;
  classifyIssue(description: string): IssueCategory;
  formatComplaint(issue: CivicIssue): FormattedComplaint;
  identifyAuthority(issue: CivicIssue): Authority;
  generateSubmissionPlan(complaint: FormattedComplaint, authority: Authority): ActionPlan;
}

type IssueCategory = 
  | 'water_supply' 
  | 'sanitation' 
  | 'roads' 
  | 'electricity' 
  | 'garbage' 
  | 'street_lights'
  | 'drainage'
  | 'public_transport'
  | 'noise_pollution'
  | 'other';

interface CivicIssue {
  category: IssueCategory;
  description: string;
  location: Location;
  severity: 'low' | 'medium' | 'high' | 'urgent';
  duration?: string;
  affectedPeople?: number;
  images?: string[];
}

interface FormattedComplaint {
  subject: string;
  body: string;
  category: IssueCategory;
  location: Location;
  severity: string;
  reportedDate: Date;
}

interface Authority {
  name: string;
  department: string;
  jurisdiction: string;
  contactEmail?: string;
  contactPhone?: string;
  website?: string;
  complaintPortal?: string;
}

interface CivicResponse {
  needsMoreInfo: boolean;
  followUpQuestions: string[];
  issueCategory?: IssueCategory;
  formattedComplaint?: FormattedComplaint;
  authority?: Authority;
  actionPlan?: ActionPlan;
}
```

**Issue Classification Strategy**:
- **Keyword Matching**: Maps common terms to issue categories
- **Context Analysis**: Uses location and description to refine classification
- **Severity Assessment**: Evaluates urgency based on keywords and duration

**Authority Mapping Logic**:
- **Jurisdiction Mapping**: Maps location to administrative boundaries
- **Category-Authority Mapping**: Links issue categories to responsible departments
- **Fallback**: Provides general municipal/district helplines when specific authority unknown

**Data Structures**:
```typescript
interface AuthorityDatabase {
  authorities: Map<string, Authority[]>; // Keyed by location
  categoryMapping: Map<IssueCategory, string[]>; // Category to department names
}
```

### 6. Legal Module

**Responsibility**: Provide legal rights information and guidance for common legal situations.

**Interface**:
```typescript
interface LegalModule {
  processQuery(query: NormalizedQuery, context: ConversationContext): LegalResponse;
  identifyRelevantRights(situation: string): LegalRight[];
  generateGuidance(rights: LegalRight[], situation: string): string;
  recommendResources(situation: string): Resource[];
  generateActionPlan(rights: LegalRight[], situation: string): ActionPlan;
}

interface LegalRight {
  id: string;
  title: string;
  description: string;
  source: string; // e.g., "Constitution Article 21", "Consumer Protection Act"
  applicableScenarios: string[];
  limitations?: string[];
  relatedRights?: string[];
}

type ResourceType = 'helpline' | 'legal_aid' | 'ngo' | 'government_portal' | 'court';

interface Resource {
  type: ResourceType;
  name: string;
  description: string;
  contact?: string;
  website?: string;
  availability?: string;
}

interface LegalResponse {
  needsMoreInfo: boolean;
  followUpQuestions: string[];
  relevantRights: LegalRight[];
  explanation: string;
  disclaimer: string;
  resources: Resource[];
  actionPlan?: ActionPlan;
}
```

**Rights Identification Strategy**:
- **Scenario Matching**: Maps user situation to applicable legal rights
- **Keyword Analysis**: Identifies legal domains (tenant, consumer, labor, etc.)
- **Contextual Ranking**: Prioritizes most relevant rights for the situation

**Guidance Generation**:
- **Simplification**: Translates legal language to plain language
- **Contextualization**: Explains how rights apply to user's specific situation
- **Action-Oriented**: Focuses on what user can do, not just what rights exist

**Data Structures**:
```typescript
interface LegalKnowledgeBase {
  rights: LegalRight[];
  resources: Resource[];
  scenarioIndex: Map<string, string[]>; // Keywords to right IDs
}
```

### 7. Response Generator

**Responsibility**: Format module outputs into conversational, user-friendly responses.

**Interface**:
```typescript
interface ResponseGenerator {
  generateResponse(moduleOutput: ModuleResponse, context: ConversationContext): FormattedResponse;
  formatActionPlan(plan: ActionPlan): string;
  formatList(items: string[], style: 'numbered' | 'bulleted'): string;
  addClarityCheck(response: string): string;
}

interface ActionPlan {
  steps: ActionStep[];
  estimatedTime?: string;
  difficulty?: 'easy' | 'moderate' | 'complex';
}

interface ActionStep {
  stepNumber: number;
  instruction: string;
  details?: string;
  requiredDocuments?: string[];
  contacts?: string[];
  estimatedTime?: string;
}

interface FormattedResponse {
  text: string;
  actionPlan?: string;
  followUpPrompt?: string;
  requiresUserInput: boolean;
}

type ModuleResponse = WelfareResponse | CivicResponse | LegalResponse;
```

**Response Formatting Strategy**:
- **Chunking**: Breaks long responses into digestible messages
- **Structuring**: Uses numbering, bullets, and spacing for clarity
- **Tone**: Maintains conversational, supportive tone
- **Clarity Checks**: Adds "Does this make sense?" or "Any questions?" prompts

### 8. Router

**Responsibility**: Direct queries to appropriate modules based on classified intent.

**Interface**:
```typescript
interface Router {
  route(intent: Intent, query: NormalizedQuery, context: ConversationContext): ModuleResponse;
}
```

**Routing Logic**:
- Simple switch based on intent type
- Passes query and context to selected module
- Handles unknown intents with fallback responses

## Data Models

### Core Data Models

```typescript
// Session Management
interface Session {
  id: SessionId;
  userId: string;
  context: ConversationContext;
  createdAt: Date;
  expiresAt: Date;
}

type SessionId = string;

// Scheme Data Model
interface SchemeRecord {
  id: string;
  name: string;
  nameTranslations: Map<Language, string>;
  description: string;
  descriptionTranslations: Map<Language, string>;
  level: 'central' | 'state' | 'district';
  state?: string;
  eligibility: EligibilityCriteria;
  benefits: string[];
  documents: string[];
  applicationSteps: string[];
  authority: string;
  contactInfo: ContactInfo;
  isActive: boolean;
  lastUpdated: Date;
}

// Authority Data Model
interface AuthorityRecord {
  id: string;
  name: string;
  department: string;
  level: 'municipal' | 'district' | 'state' | 'central';
  jurisdiction: JurisdictionArea;
  responsibilities: IssueCategory[];
  contactInfo: ContactInfo;
  complaintMethods: ComplaintMethod[];
}

interface JurisdictionArea {
  state: string;
  districts?: string[];
  cities?: string[];
}

interface ComplaintMethod {
  type: 'email' | 'phone' | 'portal' | 'app' | 'in_person';
  details: string;
  instructions?: string;
}

// Legal Knowledge Model
interface LegalRightRecord {
  id: string;
  title: string;
  titleTranslations: Map<Language, string>;
  description: string;
  descriptionTranslations: Map<Language, string>;
  legalSource: string;
  category: 'constitutional' | 'consumer' | 'labor' | 'tenant' | 'civil' | 'criminal';
  keywords: string[];
  scenarios: string[];
  actionableSteps: string[];
  limitations: string[];
  relatedRights: string[];
  resources: string[];
}

// Common Models
interface ContactInfo {
  email?: string;
  phone?: string;
  website?: string;
  address?: string;
  helpline?: string;
}
```

### Database Schema

```sql
-- Schemes Table
CREATE TABLE schemes (
  id VARCHAR(50) PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  description TEXT,
  level VARCHAR(20),
  state VARCHAR(50),
  eligibility_json JSONB,
  benefits_json JSONB,
  documents_json JSONB,
  application_steps_json JSONB,
  authority VARCHAR(200),
  contact_info_json JSONB,
  is_active BOOLEAN DEFAULT true,
  last_updated TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_schemes_state ON schemes(state);
CREATE INDEX idx_schemes_level ON schemes(level);
CREATE INDEX idx_schemes_active ON schemes(is_active);

-- Authorities Table
CREATE TABLE authorities (
  id VARCHAR(50) PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  department VARCHAR(100),
  level VARCHAR(20),
  jurisdiction_json JSONB,
  responsibilities_json JSONB,
  contact_info_json JSONB,
  complaint_methods_json JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_authorities_level ON authorities(level);
CREATE INDEX idx_authorities_jurisdiction ON authorities USING GIN(jurisdiction_json);

-- Legal Rights Table
CREATE TABLE legal_rights (
  id VARCHAR(50) PRIMARY KEY,
  title VARCHAR(200) NOT NULL,
  description TEXT,
  legal_source VARCHAR(200),
  category VARCHAR(50),
  keywords_json JSONB,
  scenarios_json JSONB,
  actionable_steps_json JSONB,
  limitations_json JSONB,
  related_rights_json JSONB,
  resources_json JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_legal_rights_category ON legal_rights(category);
CREATE INDEX idx_legal_rights_keywords ON legal_rights USING GIN(keywords_json);

-- Sessions Table (Redis or PostgreSQL)
CREATE TABLE sessions (
  id VARCHAR(50) PRIMARY KEY,
  user_id VARCHAR(50),
  context_json JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP,
  last_activity TIMESTAMP
);

CREATE INDEX idx_sessions_user ON sessions(user_id);
CREATE INDEX idx_sessions_expires ON sessions(expires_at);

-- Translations Table
CREATE TABLE translations (
  entity_type VARCHAR(50),
  entity_id VARCHAR(50),
  field VARCHAR(50),
  language VARCHAR(10),
  translation TEXT,
  PRIMARY KEY (entity_type, entity_id, field, language)
);

CREATE INDEX idx_translations_entity ON translations(entity_type, entity_id);
```

