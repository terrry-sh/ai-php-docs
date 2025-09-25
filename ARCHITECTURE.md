# Symfony AI Architecture with Gemini Integration

## Component Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Application Layer                       │
│  (Your PHP Application / Symfony Bundle)                   │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│                      Agent Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │    Agent     │  │     Chat     │  │   Toolbox    │    │
│  │  Framework   │  │   Session    │  │   & Tools    │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│                    Platform Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │   Platform   │  │    Bridge    │  │   Contract   │    │
│  │  Interface   │  │   (Gemini)   │  │  Converters  │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│                    External Services                        │
│  ┌──────────────────────────────────────────────────────┐  │
│  │            Google Gemini API                         │  │
│  │  (gemini-2-flash, gemini-1.5-pro, embeddings)       │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Platform Layer (`/src/platform`)

The Platform layer provides abstraction for AI model providers.

#### Key Interfaces

```php
namespace Symfony\AI\Platform;

interface PlatformInterface
{
    public function invoke(Model $model, $input, array $options = []): InvocationInterface;
    public function supports(Model $model, Capability ...$capabilities): bool;
}

interface Model
{
    public function supports(Capability $capability): bool;
}
```

#### Gemini Bridge Structure

```
/src/platform/src/Bridge/Gemini/
├── PlatformFactory.php          # Factory for creating Gemini platform
├── Gemini.php                   # Gemini model constants & config
├── TokenOutputProcessor.php     # Token counting & management
├── Contract/                    # Message normalization
│   ├── GeminiContract.php
│   ├── AssistantMessageNormalizer.php
│   ├── UserMessageNormalizer.php
│   ├── ToolCallMessageNormalizer.php
│   └── ToolNormalizer.php
├── Gemini/                      # Chat completion
│   ├── ModelClient.php
│   └── ResultConverter.php
└── Embeddings/                  # Embedding generation
    ├── ModelClient.php
    ├── ResultConverter.php
    └── TaskType.php
```

### 2. Agent Layer (`/src/agent`)

The Agent layer provides high-level AI agent functionality.

#### Core Agent Components

```php
namespace Symfony\AI\Agent;

interface AgentInterface
{
    public function call(MessageBag $messages, array $options = []): ResultInterface;
    public function getModel(): Model;
    public function getName(): string;
}

class Agent implements AgentInterface
{
    public function __construct(
        private PlatformInterface $platform,
        private Model $model,
        iterable $inputProcessors = [],
        iterable $outputProcessors = [],
        private string $name = 'agent',
        private LoggerInterface $logger = new NullLogger()
    ) {}
}
```

#### Agent Architecture Flow

```
User Input
    │
    ▼
┌─────────────────┐
│ Input Processor │ ← System prompts, memory, context
└────────┬────────┘
         │
    ▼    
┌─────────────────┐
│     Agent       │ ← Orchestration layer
└────────┬────────┘
         │
    ▼
┌─────────────────┐
│    Platform     │ ← Model invocation
└────────┬────────┘
         │
    ▼
┌─────────────────┐
│ Gemini API Call │ ← External service
└────────┬────────┘
         │
    ▼
┌─────────────────┐
│Output Processor │ ← Tool execution, formatting
└────────┬────────┘
         │
    ▼
Response to User
```

### 3. Message System

#### Message Structure

```php
namespace Symfony\AI\Platform\Message;

class Message
{
    private function __construct(
        private Role $role,
        private Content|array|string $content
    ) {}
    
    public static function ofUser(Content|array|string $content): self
    public static function ofAssistant(Content|array|string $content): self
    public static function forSystem(string $content): self
    public static function ofToolCall(ToolCall|array $toolCalls): self
}

class MessageBag implements \Countable, \IteratorAggregate
{
    public function append(Message ...$messages): self
    public function prepend(Message ...$messages): self
    public function containsImage(): bool
    public function containsAudio(): bool
    public function containsToolCall(): bool
}
```

#### Content Types

```php
namespace Symfony\AI\Platform\Message\Content;

abstract class Content {}

class Text extends Content {}
class Image extends Content {}
class Audio extends Content {}
class Document extends Content {}
class ImageUrl extends Content {}
class DocumentUrl extends Content {}
```

### 4. Tool System

#### Toolbox Architecture

```
┌──────────────────────────────┐
│         Toolbox              │
│  ┌────────────────────────┐  │
│  │   Tool Registry        │  │
│  └────────────────────────┘  │
│  ┌────────────────────────┐  │
│  │  Tool Factory          │  │
│  └────────────────────────┘  │
│  ┌────────────────────────┐  │
│  │  Argument Resolver     │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
           │
           ▼
┌──────────────────────────────┐
│      Individual Tools        │
│  ┌────────┐  ┌────────┐     │
│  │ Clock  │  │Wikipedia│     │
│  └────────┘  └────────┘     │
│  ┌────────┐  ┌────────┐     │
│  │Weather │  │Database│     │
│  └────────┘  └────────┘     │
└──────────────────────────────┘
```

#### Tool Definition

```php
use Symfony\AI\Agent\Toolbox\Attribute\AsTool;

class CustomTool
{
    #[AsTool(
        name: 'tool_name',
        description: 'What this tool does',
        parameters: [
            'param1' => ['type' => 'string', 'description' => 'Parameter description'],
            'param2' => ['type' => 'number', 'required' => false]
        ]
    )]
    public function execute(string $param1, ?float $param2 = null): array
    {
        // Tool implementation
        return ['result' => 'data'];
    }
}
```

### 5. Processor Pipeline

#### Input Processors

```
┌──────────────────────────────┐
│    SystemPromptProcessor     │ → Add system context
└──────────────────────────────┘
┌──────────────────────────────┐
│      MemoryProcessor         │ → Inject relevant memories
└──────────────────────────────┘
┌──────────────────────────────┐
│    ModelOverrideProcessor    │ → Switch models dynamically
└──────────────────────────────┘
```

#### Output Processors

```
┌──────────────────────────────┐
│      ToolboxProcessor        │ → Execute tool calls
└──────────────────────────────┘
┌──────────────────────────────┐
│   StructuredOutputProcessor  │ → Format as JSON/objects
└──────────────────────────────┘
```

## Data Flow

### 1. Simple Chat Flow

```
User Message → MessageBag → Platform → Gemini API → Response
```

### 2. Agent with Tools Flow

```
User Message 
    → MessageBag 
    → Agent (Input Processing)
    → Platform → Gemini API
    → Tool Call Detection
    → Tool Execution
    → Platform → Gemini API (with tool results)
    → Final Response
```

### 3. Streaming Response Flow

```
User Message 
    → Platform (stream=true)
    → Gemini API (Server-Sent Events)
    → Stream Iterator
    → Chunked Response Output
```

## Integration Patterns

### 1. Direct Platform Usage

Best for: Simple completions, direct API access

```php
$platform = PlatformFactory::create($apiKey);
$result = $platform->invoke($model, $messages);
```

### 2. Agent Pattern

Best for: Complex interactions, tool usage, memory

```php
$agent = new Agent($platform, $model, $processors);
$result = $agent->call($messages);
```

### 3. Chat Session Pattern

Best for: Conversational interfaces, context retention

```php
$chat = new Chat($agent, $messageStore);
$response = $chat->send($userInput);
```

### 4. Multi-Agent Pattern

Best for: Complex workflows, specialized tasks

```php
$orchestrator = new MultiAgentOrchestrator([
    'researcher' => $researchAgent,
    'writer' => $writerAgent,
    'reviewer' => $reviewAgent
]);
```

## Configuration Management

### Environment-based Configuration

```php
// config/packages/ai.yaml
ai:
    platforms:
        gemini:
            api_key: '%env(GEMINI_API_KEY)%'
            default_model: 'gemini-2-flash'
            timeout: 30
            max_retries: 3
    
    agents:
        default:
            platform: gemini
            model: '%ai.platforms.gemini.default_model%'
            processors:
                - '@app.processor.system_prompt'
                - '@app.processor.memory'
```

### Service Configuration

```php
// config/services.yaml
services:
    app.gemini.platform:
        factory: [Symfony\AI\Platform\Bridge\Gemini\PlatformFactory, create]
        arguments:
            - '%env(GEMINI_API_KEY)%'
            - '@http_client'
    
    app.agent.customer_support:
        class: Symfony\AI\Agent\Agent
        arguments:
            - '@app.gemini.platform'
            - '@app.gemini.model'
            - !tagged_iterator app.input_processor
            - !tagged_iterator app.output_processor
```

## Performance Considerations

### 1. Connection Pooling

```php
$httpClient = HttpClient::create([
    'max_host_connections' => 10,
    'timeout' => 30,
]);
```

### 2. Response Caching

```php
class CachedPlatform implements PlatformInterface
{
    public function __construct(
        private PlatformInterface $platform,
        private CacheInterface $cache
    ) {}
    
    public function invoke(Model $model, $input, array $options = []): InvocationInterface
    {
        $key = $this->getCacheKey($model, $input, $options);
        
        return $this->cache->get($key, function() use ($model, $input, $options) {
            return $this->platform->invoke($model, $input, $options);
        });
    }
}
```

### 3. Batch Processing

```php
class BatchProcessor
{
    public function processBatch(array $inputs): array
    {
        $promises = [];
        
        foreach ($inputs as $key => $input) {
            $promises[$key] = $this->platform->invoke(
                $this->model, 
                $input,
                ['async' => true]
            );
        }
        
        return $this->awaitAll($promises);
    }
}
```

## Security Architecture

### 1. API Key Management

```
Environment Variable
    │
    ▼
Symfony Parameter Bag
    │
    ▼
Service Configuration (#[SensitiveParameter])
    │
    ▼
HTTP Client (Authorization Header)
```

### 2. Input Validation

```php
class InputValidator implements InputProcessorInterface
{
    public function processInput(Input $input): void
    {
        // Validate message content
        $this->validateMessageSize($input->messages);
        $this->sanitizeUserInput($input->messages);
        $this->checkForSensitiveData($input->messages);
    }
}
```

### 3. Output Filtering

```php
class OutputFilter implements OutputProcessorInterface
{
    public function processOutput(Output $output): void
    {
        // Filter sensitive information
        $output->result = $this->removeSensitiveData($output->result);
        $output->result = $this->enforceContentPolicy($output->result);
    }
}
```

## Extensibility Points

### 1. Custom Platform Bridge

```php
class CustomAIBridge implements PlatformInterface
{
    public function invoke(Model $model, $input, array $options = []): InvocationInterface
    {
        // Custom implementation
    }
}
```

### 2. Custom Processors

```php
class CustomProcessor implements InputProcessorInterface, OutputProcessorInterface
{
    public function processInput(Input $input): void {}
    public function processOutput(Output $output): void {}
}
```

### 3. Custom Tools

```php
#[AsTool(name: 'custom_tool')]
class CustomTool
{
    public function execute(array $params): array
    {
        // Tool logic
    }
}
```

## Monitoring & Observability

### 1. Logging Strategy

```
Application → PSR-3 Logger → Log Handler → Storage
                 │
                 ├─ Debug: Full request/response
                 ├─ Info: Token usage, timing
                 ├─ Warning: Rate limits, retries
                 └─ Error: API failures, exceptions
```

### 2. Metrics Collection

```php
class MetricsCollector
{
    public function collect(InvocationInterface $invocation): void
    {
        $this->metrics->increment('ai.requests.total');
        $this->metrics->histogram('ai.response.time', $invocation->getDuration());
        $this->metrics->gauge('ai.tokens.used', $invocation->getTokenCount());
    }
}
```

### 3. Tracing

```php
class TracingPlatform implements PlatformInterface
{
    public function invoke(Model $model, $input, array $options = []): InvocationInterface
    {
        $span = $this->tracer->startSpan('ai.invoke');
        $span->setTag('model', $model->getName());
        
        try {
            return $this->platform->invoke($model, $input, $options);
        } finally {
            $span->finish();
        }
    }
}
```