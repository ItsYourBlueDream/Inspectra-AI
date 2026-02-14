# Design Document: Inspectra AI

## Overview

Inspectra AI is an AI-powered code review system that provides instant, beginner-friendly feedback on code quality. The system architecture follows a pipeline pattern where code snippets flow through language detection, multi-dimensional analysis (bugs, best practices, performance, security), and report generation stages. The design emphasizes modularity, allowing each analysis dimension to operate independently while contributing to a unified report.

The system leverages Large Language Models (LLMs) for intelligent code analysis, combined with static analysis tools for deterministic checks. This hybrid approach balances the flexibility of AI-driven insights with the reliability of traditional static analysis.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[Student Developer] -->|Submit Code| Input[Input Handler]
    Input -->|Validate| Detector[Language Detector]
    Detector -->|Route| Analyzer[Analysis Orchestrator]
    
    Analyzer -->|Dispatch| Bug[Bug Analyzer]
    Analyzer -->|Dispatch| BP[Best Practices Analyzer]
    Analyzer -->|Dispatch| Perf[Performance Analyzer]
    Analyzer -->|Dispatch| Sec[Security Analyzer]
    
    Bug -->|Issues| Aggregator[Report Aggregator]
    BP -->|Issues| Aggregator
    Perf -->|Issues| Aggregator
    Sec -->|Issues| Aggregator
    
    Aggregator -->|Format| Explainer[Explanation Generator]
    Explainer -->|Report| Presenter[Report Presenter]
    Presenter -->|Display| User
    
    Storage[(Temporary Storage)] -.->|Cache| Analyzer
    Storage -.->|Auto-Delete| Cleanup[Cleanup Service]
```

### Component Interaction Flow

1. **Input Phase**: User submits code → Input Handler validates and sanitizes
2. **Detection Phase**: Language Detector identifies programming language
3. **Analysis Phase**: Analysis Orchestrator dispatches to specialized analyzers in parallel
4. **Aggregation Phase**: Report Aggregator collects and prioritizes all issues
5. **Explanation Phase**: Explanation Generator creates beginner-friendly descriptions
6. **Presentation Phase**: Report Presenter formats and displays results to user

## Components and Interfaces

### 1. Input Handler

**Responsibility**: Validate and sanitize incoming code submissions

**Interface**:
```typescript
interface InputHandler {
  validateSubmission(code: string): ValidationResult
  sanitizeCode(code: string): string
  checkSizeLimit(code: string): boolean
}

type ValidationResult = {
  isValid: boolean
  errorMessage?: string
  sanitizedCode?: string
}
```

**Key Operations**:
- Reject empty or whitespace-only submissions
- Enforce 10,000 line limit
- Sanitize input to prevent injection attacks
- Normalize line endings and encoding

### 2. Language Detector

**Responsibility**: Identify the programming language of submitted code

**Interface**:
```typescript
interface LanguageDetector {
  detectLanguage(code: string): DetectionResult
  getSupportedLanguages(): string[]
}

type DetectionResult = {
  language: string | null
  confidence: number
  requiresManualSelection: boolean
}
```

**Key Operations**:
- Use heuristics (file extensions, syntax patterns, keywords)
- Return confidence score for detection
- Support Python, JavaScript, Java, C++
- Flag ambiguous cases for manual selection

### 3. Analysis Orchestrator

**Responsibility**: Coordinate parallel analysis across all dimensions

**Interface**:
```typescript
interface AnalysisOrchestrator {
  analyzeCode(code: string, language: string): Promise<AnalysisResult>
  getProgress(): AnalysisProgress
}

type AnalysisResult = {
  bugs: Issue[]
  bestPractices: Issue[]
  performance: Issue[]
  security: Issue[]
  analysisTime: number
}

type AnalysisProgress = {
  stage: string
  percentComplete: number
  estimatedTimeRemaining: number
}
```

**Key Operations**:
- Dispatch code to all analyzers concurrently
- Track progress across all analysis dimensions
- Aggregate results from all analyzers
- Handle timeouts and errors gracefully

### 4. Bug Analyzer

**Responsibility**: Detect syntax errors, logical errors, and type issues

**Interface**:
```typescript
interface BugAnalyzer {
  analyze(code: string, language: string): Issue[]
}

type Issue = {
  id: string
  category: IssueCategory
  severity: Severity
  location: CodeLocation
  title: string
  description: string
  codeSegment: string
  suggestedFix?: string
}

type IssueCategory = 'Bug' | 'BestPractice' | 'Performance' | 'Security'
type Severity = 'Critical' | 'High' | 'Medium' | 'Low'

type CodeLocation = {
  startLine: number
  endLine: number
  startColumn: number
  endColumn: number
}
```

**Key Operations**:
- Parse code using language-specific parsers
- Detect syntax errors with precise locations
- Identify logical errors (infinite loops, unreachable code)
- Check for type mismatches and null pointer risks
- Prioritize issues by severity

### 5. Best Practices Analyzer

**Responsibility**: Identify code quality and maintainability issues

**Interface**:
```typescript
interface BestPracticesAnalyzer {
  analyze(code: string, language: string): Issue[]
  getLanguageConventions(language: string): Convention[]
}

type Convention = {
  name: string
  description: string
  examples: string[]
}
```

**Key Operations**:
- Check naming conventions (camelCase, PascalCase, snake_case)
- Detect code duplication using similarity algorithms
- Measure function complexity (cyclomatic complexity)
- Identify missing documentation
- Check SOLID principle violations

### 6. Performance Analyzer

**Responsibility**: Identify performance bottlenecks and inefficiencies

**Interface**:
```typescript
interface PerformanceAnalyzer {
  analyze(code: string, language: string): Issue[]
  estimateComplexity(codeSegment: string): ComplexityEstimate
}

type ComplexityEstimate = {
  timeComplexity: string  // e.g., "O(n^2)"
  spaceComplexity: string // e.g., "O(n)"
  explanation: string
}
```

**Key Operations**:
- Detect inefficient algorithms (nested loops, redundant operations)
- Identify memory leaks and unnecessary allocations
- Calculate time and space complexity
- Suggest optimization opportunities
- Detect redundant computations

### 7. Security Analyzer

**Responsibility**: Identify security vulnerabilities and risks

**Interface**:
```typescript
interface SecurityAnalyzer {
  analyze(code: string, language: string): Issue[]
  checkVulnerability(pattern: string): VulnerabilityType[]
}

type VulnerabilityType = 
  | 'SQLInjection'
  | 'XSS'
  | 'HardcodedCredentials'
  | 'InsecureCrypto'
  | 'ImproperValidation'
```

**Key Operations**:
- Scan for SQL injection patterns
- Detect XSS vulnerabilities in web code
- Identify hardcoded secrets and credentials
- Check cryptographic implementations
- Validate input sanitization practices

### 8. Report Aggregator

**Responsibility**: Collect, prioritize, and organize all detected issues

**Interface**:
```typescript
interface ReportAggregator {
  aggregateIssues(analysisResult: AnalysisResult): AggregatedReport
  prioritizeIssues(issues: Issue[]): Issue[]
  generateSummary(issues: Issue[]): ReportSummary
}

type AggregatedReport = {
  summary: ReportSummary
  issuesByCategory: Map<IssueCategory, Issue[]>
  issuesBySeverity: Map<Severity, Issue[]>
  totalIssues: number
}

type ReportSummary = {
  bugCount: number
  bestPracticeCount: number
  performanceCount: number
  securityCount: number
  criticalCount: number
}
```

**Key Operations**:
- Merge issues from all analyzers
- Remove duplicate issues
- Sort by severity and category
- Generate summary statistics

### 9. Explanation Generator

**Responsibility**: Create beginner-friendly explanations for each issue

**Interface**:
```typescript
interface ExplanationGenerator {
  generateExplanation(issue: Issue): BeginnerExplanation
  simplifyTechnicalTerms(text: string): string
}

type BeginnerExplanation = {
  simpleDescription: string
  whyItMatters: string
  example: CodeExample
  suggestedFix: CodeExample
  learningResources: Resource[]
  glossary: Map<string, string>
}

type CodeExample = {
  before: string
  after: string
  explanation: string
}

type Resource = {
  title: string
  url: string
  type: 'documentation' | 'tutorial' | 'article'
}
```

**Key Operations**:
- Convert technical descriptions to simple language
- Generate before/after code examples
- Provide inline definitions for technical terms
- Curate relevant learning resources
- Create contextual explanations

### 10. Report Presenter

**Responsibility**: Format and display the analysis report to users

**Interface**:
```typescript
interface ReportPresenter {
  formatReport(report: AggregatedReport, explanations: Map<string, BeginnerExplanation>): FormattedReport
  highlightCode(code: string, locations: CodeLocation[]): string
  filterIssues(report: AggregatedReport, filters: ReportFilters): AggregatedReport
}

type FormattedReport = {
  summary: string
  sections: ReportSection[]
  originalCode: string
  highlightedCode: string
}

type ReportSection = {
  category: IssueCategory
  issues: FormattedIssue[]
}

type FormattedIssue = {
  issue: Issue
  explanation: BeginnerExplanation
  highlighted: boolean
}

type ReportFilters = {
  categories?: IssueCategory[]
  severities?: Severity[]
  searchTerm?: string
}
```

**Key Operations**:
- Organize issues by category
- Highlight problematic code segments
- Apply user-selected filters
- Generate summary view
- Format for display (HTML, JSON, or plain text)

### 11. Temporary Storage Service

**Responsibility**: Manage temporary storage of code snippets during analysis

**Interface**:
```typescript
interface TemporaryStorage {
  store(sessionId: string, code: string, ttl: number): Promise<void>
  retrieve(sessionId: string): Promise<string | null>
  delete(sessionId: string): Promise<void>
  scheduleCleanup(sessionId: string, delay: number): void
}
```

**Key Operations**:
- Store code with session ID
- Set time-to-live (TTL) of 1 hour
- Retrieve code for analysis
- Auto-delete after TTL expires
- Support immediate deletion on user request

### 12. Cleanup Service

**Responsibility**: Automatically remove expired code snippets

**Interface**:
```typescript
interface CleanupService {
  scheduleCleanup(sessionId: string, expiryTime: Date): void
  runCleanup(): Promise<number>
  getScheduledCleanups(): CleanupTask[]
}

type CleanupTask = {
  sessionId: string
  expiryTime: Date
  status: 'scheduled' | 'completed' | 'failed'
}
```

**Key Operations**:
- Schedule automatic cleanup tasks
- Run periodic cleanup sweeps
- Track cleanup status
- Handle cleanup failures

## Data Models

### Code Submission

```typescript
type CodeSubmission = {
  sessionId: string
  code: string
  language: string | null
  manualLanguageSelection: boolean
  submittedAt: Date
  ipAddress: string  // for rate limiting
}
```

### Analysis Session

```typescript
type AnalysisSession = {
  sessionId: string
  submission: CodeSubmission
  status: SessionStatus
  startTime: Date
  endTime?: Date
  result?: AggregatedReport
  error?: string
}

type SessionStatus = 
  | 'pending'
  | 'analyzing'
  | 'completed'
  | 'failed'
  | 'expired'
```

### Issue (Detailed)

```typescript
type Issue = {
  id: string
  category: IssueCategory
  severity: Severity
  location: CodeLocation
  title: string
  description: string
  codeSegment: string
  suggestedFix?: string
  complexity?: ComplexityEstimate
  vulnerability?: VulnerabilityType
  relatedIssues?: string[]  // IDs of related issues
}
```

### User Preferences

```typescript
type UserPreferences = {
  sessionId: string
  preferredLanguages: string[]
  filterSettings: ReportFilters
  explanationLevel: 'beginner' | 'intermediate' | 'advanced'
}
```

## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Input Validation Properties

**Property 1: Input validation rejects invalid submissions**
*For any* code submission, if it is empty, contains only whitespace, or exceeds 10,000 lines, the system should reject it and return an appropriate error message.
**Validates: Requirements 1.4, 1.5**

**Property 2: Valid input acceptance**
*For any* non-empty code string under 10,000 lines, the system should accept it for analysis without errors.
**Validates: Requirements 1.1**

**Property 3: Language detection consistency**
*For any* code snippet with clear language indicators (syntax, keywords, patterns), the language detector should return the same language across multiple detection attempts.
**Validates: Requirements 1.2**

**Property 4: Manual language selection availability**
*For any* code submission where automatic detection returns low confidence or null, the system should provide a manual language selection option.
**Validates: Requirements 1.3**

### Analysis Detection Properties

**Property 5: Syntax error detection completeness**
*For any* code snippet containing syntax errors, the bug analyzer should detect at least one syntax error and report its location with line and column numbers.
**Validates: Requirements 2.1**

**Property 6: Logical error detection**
*For any* code snippet containing infinite loops, unreachable code, or incorrect conditional logic, the bug analyzer should detect and report these issues.
**Validates: Requirements 2.2**

**Property 7: Type safety checking**
*For any* code snippet with type mismatches or null pointer risks, the bug analyzer should detect and report these issues.
**Validates: Requirements 2.3**

**Property 8: Naming convention validation**
*For any* code snippet violating language-specific naming conventions, the best practices analyzer should detect and report these violations.
**Validates: Requirements 3.1**

**Property 9: Code duplication detection**
*For any* code snippet containing duplicated code blocks, the best practices analyzer should detect the duplication and suggest refactoring.
**Validates: Requirements 3.2**

**Property 10: Complexity threshold detection**
*For any* function with cyclomatic complexity above the language-specific threshold, the best practices analyzer should flag it for simplification.
**Validates: Requirements 3.3**

**Property 11: Documentation completeness checking**
*For any* public function or class without documentation, the best practices analyzer should flag it as missing documentation.
**Validates: Requirements 3.4**

**Property 12: SOLID principle validation**
*For any* code snippet violating SOLID principles (Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion), the best practices analyzer should detect and report the violation.
**Validates: Requirements 3.5**

**Property 13: Algorithm efficiency detection**
*For any* code snippet using inefficient algorithms (e.g., O(n²) when O(n log n) is possible), the performance analyzer should detect and suggest optimizations.
**Validates: Requirements 4.1**

**Property 14: Memory leak detection**
*For any* code snippet with unnecessary memory allocations or resource leaks, the performance analyzer should detect and report these issues.
**Validates: Requirements 4.2**

**Property 15: Nested loop complexity analysis**
*For any* code snippet with nested loops, the performance analyzer should calculate and report the time complexity.
**Validates: Requirements 4.3, 4.5**

**Property 16: Redundant computation detection**
*For any* code snippet with redundant computations that could be cached, the performance analyzer should detect and suggest caching.
**Validates: Requirements 4.4**

**Property 17: SQL injection detection**
*For any* code snippet with SQL injection vulnerabilities (string concatenation in queries, unsanitized input), the security analyzer should detect and report these issues.
**Validates: Requirements 5.1**

**Property 18: XSS vulnerability detection**
*For any* code snippet with cross-site scripting risks (unescaped user input in HTML), the security analyzer should detect and report these issues.
**Validates: Requirements 5.2**

**Property 19: Hardcoded credentials detection**
*For any* code snippet containing hardcoded passwords, API keys, or sensitive data, the security analyzer should detect and report these issues.
**Validates: Requirements 5.3**

**Property 20: Insecure cryptography detection**
*For any* code snippet using weak cryptographic algorithms or improper implementations, the security analyzer should detect and report these issues.
**Validates: Requirements 5.4**

**Property 21: Input validation checking**
*For any* code snippet with improper input validation or missing sanitization, the security analyzer should detect and report these issues.
**Validates: Requirements 5.5**

### Report Structure Properties

**Property 22: Issue report completeness**
*For any* detected issue, the report should include severity, location (line and column), description, code segment, and suggested fix (when applicable).
**Validates: Requirements 2.4, 8.3**

**Property 23: Issue prioritization by severity**
*For any* analysis result with multiple bugs, the issues should be ordered by severity (Critical, High, Medium, Low) within each category.
**Validates: Requirements 2.5**

**Property 24: Report summary completeness**
*For any* completed analysis, the report summary should include total counts for each category (Bugs, Best Practices, Performance, Security).
**Validates: Requirements 8.1**

**Property 25: Issue categorization**
*For any* analysis result, all issues should be organized by their category (Bugs, Best Practices, Performance, Security).
**Validates: Requirements 8.2**

**Property 26: Code highlighting consistency**
*For any* issue with a code location, the report presenter should highlight the corresponding code segment in the displayed code.
**Validates: Requirements 8.4**

**Property 27: Report filtering correctness**
*For any* filter applied to a report (by category or severity), the filtered result should only contain issues matching the filter criteria.
**Validates: Requirements 8.5**

### Explanation Properties

**Property 28: Explanation completeness**
*For any* reported issue, the beginner-friendly explanation should include a simple description, concrete example, before-and-after code, and at least one learning resource link.
**Validates: Requirements 6.2, 6.3, 6.4**

**Property 29: Technical term definitions**
*For any* explanation containing technical terms, the system should provide inline definitions or glossary entries for those terms.
**Validates: Requirements 6.5**

**Property 30: Language simplicity**
*For any* explanation, the description should avoid overly technical jargon and use simple, beginner-friendly language.
**Validates: Requirements 6.1**

### Performance Properties

**Property 31: Analysis response time**
*For any* code submission, the system should begin analysis within 1 second of submission.
**Validates: Requirements 7.1**

**Property 32: Small snippet analysis time**
*For any* code snippet under 500 lines, the analysis should complete within 10 seconds.
**Validates: Requirements 7.2**

**Property 33: Medium snippet analysis time**
*For any* code snippet between 500 and 5,000 lines, the analysis should complete within 30 seconds.
**Validates: Requirements 7.3**

**Property 34: Progress indicator presence**
*For any* analysis in progress, the system should display a progress indicator with percentage complete.
**Validates: Requirements 7.4**

### Data Privacy Properties

**Property 35: Temporary storage only**
*For any* code submission, the code should not be stored in permanent storage after analysis completion.
**Validates: Requirements 10.1**

**Property 36: Automatic cleanup timing**
*For any* code snippet in temporary storage, it should be automatically deleted within 1 hour of analysis completion.
**Validates: Requirements 10.2**

**Property 37: Encrypted transmission**
*For any* code submission or report transmission, the connection should use HTTPS/TLS encryption.
**Validates: Requirements 10.3**

## Error Handling

### Error Categories

1. **Input Validation Errors**
   - Empty or whitespace-only submissions
   - Code exceeding size limits
   - Invalid character encoding

2. **Language Detection Errors**
   - Ambiguous language detection
   - Unsupported language
   - Corrupted or malformed code

3. **Analysis Errors**
   - Timeout during analysis
   - Parser failures
   - LLM API failures
   - Resource exhaustion

4. **Storage Errors**
   - Temporary storage unavailable
   - Cleanup failures
   - Session expiration

5. **Network Errors**
   - Connection timeouts
   - TLS/SSL errors
   - Rate limiting

### Error Handling Strategies

**Input Validation Errors**:
- Return immediate feedback with specific error message
- Suggest corrections (e.g., "Code exceeds 10,000 lines. Please reduce to 9,847 lines or less.")
- Do not proceed to analysis

**Language Detection Errors**:
- For ambiguous detection: Prompt user for manual selection with top 3 candidates
- For unsupported languages: Display list of supported languages
- For malformed code: Attempt best-effort analysis with warning

**Analysis Errors**:
- For timeouts: Return partial results if available, notify user of timeout
- For parser failures: Fall back to LLM-only analysis
- For LLM failures: Use static analysis tools only, notify user of reduced capability
- For resource exhaustion: Queue request for retry, notify user of delay

**Storage Errors**:
- For unavailable storage: Use in-memory processing only, warn about no caching
- For cleanup failures: Log for manual intervention, continue operation
- For session expiration: Prompt user to resubmit

**Network Errors**:
- For connection timeouts: Retry up to 3 times with exponential backoff
- For TLS errors: Reject connection, log security event
- For rate limiting: Return 429 status with retry-after header

### Error Response Format

```typescript
type ErrorResponse = {
  error: true
  errorCode: string
  errorMessage: string
  userMessage: string  // Beginner-friendly explanation
  suggestedAction: string
  retryable: boolean
  timestamp: Date
}
```

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit tests and property-based tests to ensure comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs

Both approaches are complementary and necessary. Unit tests catch concrete bugs and validate specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Property-Based Testing Configuration

**Library Selection**:
- **Python**: Use `hypothesis` library
- **JavaScript/TypeScript**: Use `fast-check` library
- **Java**: Use `jqwik` library
- **C++**: Use `RapidCheck` library

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `Feature: inspectra-ai, Property {number}: {property_text}`

**Example Property Test Structure**:
```typescript
// Feature: inspectra-ai, Property 1: Input validation rejects invalid submissions
test('property: input validation rejects invalid submissions', () => {
  fc.assert(
    fc.property(
      fc.oneof(
        fc.constant(''),
        fc.stringOf(fc.constantFrom(' ', '\t', '\n')),
        fc.array(fc.string(), { minLength: 10001 }).map(arr => arr.join('\n'))
      ),
      (invalidInput) => {
        const result = inputHandler.validateSubmission(invalidInput);
        expect(result.isValid).toBe(false);
        expect(result.errorMessage).toBeDefined();
      }
    ),
    { numRuns: 100 }
  );
});
```

### Unit Testing Focus Areas

Unit tests should focus on:

1. **Specific Examples**: Concrete code snippets that demonstrate correct behavior
2. **Edge Cases**: Boundary conditions (exactly 10,000 lines, single character, Unicode)
3. **Error Conditions**: Specific error scenarios (network failures, malformed JSON)
4. **Integration Points**: Component interactions (analyzer → aggregator → presenter)

**Example Unit Test**:
```typescript
test('rejects code with exactly 10,001 lines', () => {
  const code = Array(10001).fill('print("hello")').join('\n');
  const result = inputHandler.validateSubmission(code);
  expect(result.isValid).toBe(false);
  expect(result.errorMessage).toContain('10,000 lines');
});
```

### Test Coverage Goals

- **Code Coverage**: Minimum 80% line coverage
- **Property Coverage**: Each correctness property must have at least one property test
- **Integration Coverage**: All component interfaces must have integration tests
- **Error Path Coverage**: All error handling paths must be tested

### Testing Phases

1. **Unit Testing Phase**: Test individual components in isolation
2. **Property Testing Phase**: Verify universal properties across components
3. **Integration Testing Phase**: Test component interactions and data flow
4. **End-to-End Testing Phase**: Test complete user workflows
5. **Performance Testing Phase**: Verify timing requirements (7.1, 7.2, 7.3)
6. **Security Testing Phase**: Verify encryption and data privacy requirements

### Continuous Testing

- Run unit tests on every commit
- Run property tests on every pull request
- Run integration tests nightly
- Run performance tests weekly
- Run security audits monthly
