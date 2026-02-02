# Design Document: LokSaathi

## Overview

LokSaathi is a voice-first, local-language AI assistant designed to help Indian citizens access government schemes, civic resources, and educational opportunities. The system follows an offline-first architecture with multi-language support for Hindi, Gujarati, and English. The design prioritizes simplicity, accessibility, and reliability in low-connectivity environments.

The system processes voice queries through a pipeline: speech-to-text conversion → intent classification → information retrieval → response generation → text-to-speech output. All components are designed to work offline with periodic synchronization when connectivity is available.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Mobile App Layer"
        UI[User Interface]
        VE[Voice Engine]
        IC[Intent Classifier]
        IR[Information Retriever]
        RG[Response Generator]
        AH[Action Handler]
    end
    
    subgraph "Data Layer"
        CM[Cache Manager]
        CD[Civic Database - SQLite]
        ML[ML Models Cache]
    end
    
    subgraph "External Services"
        STT[Speech-to-Text API]
        TTS[Text-to-Speech API]
        GDS[Government Data Sync]
    end
    
    UI --> VE
    VE --> STT
    VE --> IC
    IC --> IR
    IR --> CD
    IR --> RG
    RG --> VE
    VE --> TTS
    UI --> AH
    CM --> CD
    CM --> ML
    CM --> GDS
    
    style UI fill:#e1f5fe
    style CD fill:#f3e5f5
    style ML fill:#f3e5f5
```

### Component Architecture

The system follows a modular architecture with clear separation of concerns:

1. **Presentation Layer**: Mobile-friendly UI with voice interaction controls
2. **Processing Layer**: Voice processing, intent classification, and response generation
3. **Data Layer**: Local SQLite database with caching mechanisms
4. **Integration Layer**: External API integrations with fallback mechanisms

## Components and Interfaces

### Voice Engine

**Responsibilities:**
- Speech-to-text conversion for Hindi, Gujarati, and English
- Text-to-speech output with natural pronunciation
- Audio preprocessing and noise filtering
- Language detection and switching

**Key Interfaces:**
```typescript
interface VoiceEngine {
  startListening(language: SupportedLanguage): Promise<void>
  stopListening(): Promise<string>
  speak(text: string, language: SupportedLanguage): Promise<void>
  detectLanguage(audioBuffer: ArrayBuffer): Promise<SupportedLanguage>
}

type SupportedLanguage = 'hi' | 'gu' | 'en'
```

**Implementation Strategy:**
- Primary: Bhashini API for Indian languages with high accuracy
- Fallback: Local Whisper-based models for offline operation
- Caching: Store frequently used audio patterns locally

### Intent Classifier

**Responsibilities:**
- Categorize user queries into predefined intents
- Extract entities (location, eligibility, scheme type)
- Handle multi-intent queries with prioritization
- Provide confidence scores for classification

**Key Interfaces:**
```typescript
interface IntentClassifier {
  classifyIntent(text: string, language: SupportedLanguage): Promise<ClassificationResult>
  extractEntities(text: string, intent: Intent): Promise<EntityMap>
}

interface ClassificationResult {
  primaryIntent: Intent
  confidence: number
  secondaryIntents: Intent[]
  entities: EntityMap
}

type Intent = 'student_query' | 'farmer_query' | 'job_seeker' | 'health_query' | 'general_citizen'
type EntityMap = Record<string, string | number>
```

**Implementation Strategy:**
- Use fine-tuned BERT models for Indian languages
- Rule-based entity extraction for government-specific terms
- Local model storage for offline operation

### Information Retriever

**Responsibilities:**
- Search local civic database for relevant schemes
- Rank results by relevance, eligibility, and location
- Handle fuzzy matching for scheme names and categories
- Provide fallback suggestions when no exact matches found

**Key Interfaces:**
```typescript
interface InformationRetriever {
  searchSchemes(query: SearchQuery): Promise<SchemeResult[]>
  getSchemeDetails(schemeId: string): Promise<SchemeDetails>
  getSimilarSchemes(schemeId: string): Promise<SchemeResult[]>
}

interface SearchQuery {
  intent: Intent
  entities: EntityMap
  location?: string
  userProfile?: UserProfile
}

interface SchemeResult {
  id: string
  name: string
  description: string
  eligibility: string[]
  documents: string[]
  deadline?: Date
  relevanceScore: number
}
```

### Response Generator

**Responsibilities:**
- Create actionable responses with clear next steps
- Simplify complex government procedures
- Generate responses appropriate for 12-year-old comprehension
- Include specific deadlines, forms, and contact information

**Key Interfaces:**
```typescript
interface ResponseGenerator {
  generateResponse(schemes: SchemeResult[], query: SearchQuery): Promise<Response>
  simplifyLanguage(text: string, targetLevel: number): Promise<string>
}

interface Response {
  mainMessage: string
  actionSteps: ActionStep[]
  additionalInfo?: string
  suggestedActions: ActionButton[]
}

interface ActionStep {
  stepNumber: number
  description: string
  deadline?: Date
  requiredDocuments?: string[]
  contactInfo?: ContactInfo
}
```

### Cache Manager

**Responsibilities:**
- Manage offline data synchronization
- Handle ML model caching and updates
- Implement data compression for bandwidth efficiency
- Provide cache invalidation and refresh mechanisms

**Key Interfaces:**
```typescript
interface CacheManager {
  syncData(): Promise<SyncResult>
  getCachedSchemes(filters?: CacheFilter): Promise<SchemeResult[]>
  updateCache(data: CacheData): Promise<void>
  getCacheStatus(): Promise<CacheStatus>
}

interface SyncResult {
  success: boolean
  updatedRecords: number
  lastSyncTime: Date
  errors?: string[]
}
```

## Data Models

### Core Data Structures

```typescript
interface Scheme {
  id: string
  name: LocalizedText
  description: LocalizedText
  category: SchemeCategory
  eligibility: EligibilityRule[]
  benefits: LocalizedText
  applicationProcess: ProcessStep[]
  requiredDocuments: Document[]
  deadlines: Deadline[]
  contactInfo: ContactInfo
  location: LocationFilter
  lastUpdated: Date
}

interface LocalizedText {
  en: string
  hi: string
  gu: string
}

interface EligibilityRule {
  type: 'age' | 'income' | 'location' | 'category' | 'education'
  operator: 'eq' | 'lt' | 'gt' | 'in' | 'contains'
  value: string | number | string[]
}

interface ProcessStep {
  stepNumber: number
  description: LocalizedText
  estimatedTime: string
  onlineAvailable: boolean
  offlineLocation?: string
}

interface ContactInfo {
  helplineNumber: string
  email?: string
  website?: string
  officeAddress?: LocalizedText
  operatingHours: string
}

type SchemeCategory = 'education' | 'agriculture' | 'employment' | 'health' | 'housing' | 'social_welfare'
```

### Database Schema

The local SQLite database will store:

1. **Schemes Table**: Core scheme information with JSON fields for localized content
2. **Eligibility_Rules Table**: Normalized eligibility criteria for efficient querying
3. **User_Sessions Table**: Anonymous session data for improving recommendations
4. **Cache_Metadata Table**: Tracking cache freshness and sync status
5. **Search_Index Table**: Full-text search index for scheme names and descriptions

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, I need to analyze the acceptance criteria from the requirements to determine which ones are testable as properties.

Based on the prework analysis, I'll now define the correctness properties that validate the system's behavior:

### Property 1: Multi-language Voice Processing
*For any* supported language (Hindi, Gujarati, English) and any valid audio input, the Voice_Engine should convert speech to text with acceptable accuracy and convert response text back to natural-sounding speech in the same language.
**Validates: Requirements 1.1, 5.1, 5.2**

### Property 2: Noise Filtering and Error Handling
*For any* audio input with background noise or unclear speech, the Voice_Engine should either process the primary voice successfully or prompt the user for clarification.
**Validates: Requirements 1.2, 1.3**

### Property 3: Intent Classification Accuracy
*For any* user query in supported languages, the Intent_Classifier should correctly categorize it into the appropriate intent category and extract relevant entities with acceptable confidence scores.
**Validates: Requirements 2.1, 2.2**

### Property 4: Multi-intent Query Handling
*For any* query containing multiple intents, the Intent_Classifier should identify the primary intent, acknowledge secondary intents, and request clarification for ambiguous queries.
**Validates: Requirements 2.3, 2.4**

### Property 5: Information Retrieval and Ranking
*For any* classified query, the Information_Retriever should return relevant schemes from the database, properly ranked by relevance, eligibility, and location proximity.
**Validates: Requirements 3.1, 3.2**

### Property 6: Location-based Filtering
*For any* location-specific query, the Information_Retriever should filter results by geographic relevance and suggest similar schemes when no exact matches exist.
**Validates: Requirements 3.3, 3.4**

### Property 7: Response Completeness and Clarity
*For any* scheme information, the Response_Generator should create responses that include all required actionable elements (forms, deadlines, contacts) and use language appropriate for 12-year-old comprehension level.
**Validates: Requirements 4.1, 4.2, 4.3**

### Property 8: Chronological Step Ordering
*For any* multi-step process, the Response_Generator should present steps in chronological order with clear priorities and proper sequencing.
**Validates: Requirements 4.4**

### Property 9: Voice Playback Controls
*For any* long text response, the Voice_Engine should provide pause, repeat, and skip controls, and pronounce technical terms clearly with appropriate emphasis.
**Validates: Requirements 5.3, 5.4**

### Property 10: Offline Data Availability
*For any* frequently requested scheme when offline, the Cache_Manager should serve the information from local storage and clearly indicate offline mode limitations.
**Validates: Requirements 6.1, 6.2**

### Property 11: Data Synchronization
*For any* connectivity restoration event, the Cache_Manager should synchronize with updated government data and optimize bandwidth usage by prioritizing essential transfers.
**Validates: Requirements 6.3, 6.4**

### Property 12: User Interface Compliance
*For any* result display, the User_Interface should provide required action buttons, ensure mobile-friendly sizing, and include proper navigation controls.
**Validates: Requirements 7.1, 7.3, 7.4**

### Property 13: Action Execution
*For any* action button press, the Action_Handler should execute the appropriate action or provide relevant contact information as expected.
**Validates: Requirements 7.2**

### Property 14: Response Time Performance
*For any* voice query under normal conditions, the LokSaathi should provide a response within 3 seconds and provide progress feedback for complex queries.
**Validates: Requirements 8.1, 8.2**

### Property 15: Load Management and Delay Communication
*For any* high system load or processing delay, the LokSaathi should maintain acceptable response times through prioritization and inform users of delays with estimated completion times.
**Validates: Requirements 8.3, 8.4**

### Property 16: Data Privacy and Anonymization
*For any* user query processing, the LokSaathi should anonymize personal data, encrypt temporary storage, and provide clear AI-generated content disclaimers.
**Validates: Requirements 9.1, 9.2, 9.3**

### Property 17: Data Deletion Compliance
*For any* user data deletion request, the LokSaathi should completely remove all associated personal information from local storage.
**Validates: Requirements 9.4**

### Property 18: Language Switching Consistency
*For any* language selection change, the LokSaathi should switch all interactions and content display to the selected language while maintaining accuracy of critical information.
**Validates: Requirements 10.1, 10.2, 10.3**

### Property 19: Cultural Context Adaptation
*For any* language-specific cultural context, the LokSaathi should adapt explanations appropriately for the target language and regional context.
**Validates: Requirements 10.4**

## Error Handling

### Voice Processing Errors
- **Audio Quality Issues**: Implement noise reduction and request re-recording for poor quality audio
- **Language Detection Failures**: Fallback to user's preferred language setting
- **Speech Recognition Timeouts**: Provide clear timeout messages and retry options

### Data Retrieval Errors
- **Database Connection Issues**: Graceful fallback to cached data with clear offline indicators
- **Scheme Data Inconsistencies**: Validate data integrity and flag inconsistent records
- **Search Result Failures**: Provide alternative search suggestions and broader category results

### Network and Synchronization Errors
- **Connectivity Loss**: Seamless transition to offline mode with feature limitation notifications
- **Sync Failures**: Retry mechanisms with exponential backoff and user notifications
- **API Rate Limiting**: Queue requests and provide estimated wait times

### User Input Errors
- **Invalid Queries**: Provide helpful suggestions and example queries
- **Ambiguous Requests**: Ask clarifying questions with multiple choice options
- **Unsupported Languages**: Clear messaging about supported languages with alternatives

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of voice processing with known inputs and expected outputs
- Edge cases like empty queries, malformed audio, and boundary conditions
- Integration points between components (Voice Engine ↔ Intent Classifier)
- Error conditions and exception handling scenarios

**Property-Based Tests** focus on:
- Universal properties that hold across all valid inputs (Properties 1-19 above)
- Comprehensive input coverage through randomized test generation
- Cross-language consistency and behavior validation
- Performance characteristics under varying load conditions

### Property-Based Testing Configuration

**Framework Selection**: Use Hypothesis (Python) or fast-check (TypeScript/JavaScript) for property-based testing
**Test Configuration**: Minimum 100 iterations per property test to ensure statistical significance
**Test Tagging**: Each property test must include a comment referencing its design document property

**Tag Format**: 
```
# Feature: loksaathi, Property 1: Multi-language Voice Processing
# Feature: loksaathi, Property 5: Information Retrieval and Ranking
```

### Testing Implementation Requirements

1. **Property Test Coverage**: Each of the 19 correctness properties must be implemented as a separate property-based test
2. **Unit Test Balance**: Focus unit tests on specific examples and edge cases rather than comprehensive input coverage
3. **Integration Testing**: Test component interactions and end-to-end user flows
4. **Performance Testing**: Validate response time requirements under various load conditions
5. **Offline Testing**: Verify functionality in disconnected environments with cached data
6. **Multi-language Testing**: Ensure consistent behavior across Hindi, Gujarati, and English

### Test Data Management

- **Synthetic Data Generation**: Create realistic government scheme data for testing
- **Audio Sample Library**: Maintain diverse audio samples for each supported language
- **Anonymized Test Queries**: Use privacy-compliant test data that mirrors real user queries
- **Performance Benchmarks**: Establish baseline metrics for response times and accuracy