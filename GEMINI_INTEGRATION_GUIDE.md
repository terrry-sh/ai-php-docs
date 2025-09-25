# Symfony AI Platform & Agent Integration with GCP Gemini

## Table of Contents
1. [Overview](#overview)
2. [Installation & Setup](#installation--setup)
3. [Platform Integration](#platform-integration)
4. [Agent Framework](#agent-framework)
5. [Advanced Features](#advanced-features)
6. [Examples](#examples)
7. [Best Practices](#best-practices)

## Overview

Symfony AI provides a unified interface for integrating Google's Gemini AI models into PHP applications through two main components:

- **AI Platform**: Provides abstraction layer for various AI services including Gemini
- **AI Agent**: Framework for building intelligent agents with tool usage, memory, and structured outputs

### Supported Gemini Models
- `GEMINI_2_FLASH` - Fast, cost-effective model
- `GEMINI_1_5_FLASH` - Balanced performance model  
- `GEMINI_1_5_PRO` - High-capability model

## Installation & Setup

### Prerequisites
```bash
composer require symfony/ai-platform symfony/ai-agent
```

### Configuration

1. **Obtain Gemini API Key**
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create new API key
   - Store securely in environment variables

2. **Environment Setup**
```bash
# .env
GEMINI_API_KEY=your_api_key_here
```

## Platform Integration

### Basic Platform Setup

```php
use Symfony\AI\Platform\Bridge\Gemini\PlatformFactory;
use Symfony\AI\Platform\Bridge\Gemini\Gemini;
use Symfony\Component\HttpClient\HttpClient;

// Create HTTP client (optional, uses default if not provided)
$httpClient = HttpClient::create();

// Initialize Gemini platform
$platform = PlatformFactory::create(
    apiKey: $_ENV['GEMINI_API_KEY'],
    httpClient: $httpClient
);

// Create model instance
$model = new Gemini(Gemini::GEMINI_2_FLASH);
```

### Simple Chat Completion

```php
use Symfony\AI\Platform\Message\Message;
use Symfony\AI\Platform\Message\MessageBag;

// Create message bag with conversation
$messages = new MessageBag(
    Message::forSystem('You are a helpful assistant.'),
    Message::ofUser('What is Symfony?')
);

// Get completion
$result = $platform->invoke($model, $messages);
echo $result->getResult()->getContent();
```

### Streaming Responses

```php
// Enable streaming for real-time responses
$stream = $platform->invoke($model, $messages, ['stream' => true]);

foreach ($stream as $chunk) {
    echo $chunk->getContent();
    flush();
}
```

## Agent Framework

### Basic Agent Setup

```php
use Symfony\AI\Agent\Agent;
use Psr\Log\NullLogger;

$agent = new Agent(
    platform: $platform,
    model: $model,
    inputProcessors: [],
    outputProcessors: [],
    name: 'my-agent',
    logger: new NullLogger()
);

// Use agent for conversation
$result = $agent->call($messages);
echo $result->getContent();
```

### Agent with Tools (Function Calling)

```php
use Symfony\AI\Agent\Toolbox\Toolbox;
use Symfony\AI\Agent\Toolbox\AgentProcessor;
use Symfony\AI\Agent\Toolbox\Tool\Clock;
use Symfony\AI\Agent\Toolbox\Tool\Wikipedia;
use Symfony\AI\Agent\Toolbox\Tool\OpenMeteo;

// Create toolbox with available tools
$toolbox = new Toolbox([
    new Clock(),           // Get current time
    new Wikipedia(),       // Search Wikipedia
    new OpenMeteo(),      // Get weather data
]);

// Create processor for tool handling
$processor = new AgentProcessor($toolbox);

// Initialize agent with tool support
$agent = new Agent(
    platform: $platform,
    model: $model,
    inputProcessors: [$processor],
    outputProcessors: [$processor],
    logger: $logger
);

// Agent can now use tools automatically
$messages = new MessageBag(
    Message::ofUser('What time is it in New York and what\'s the weather?')
);
$result = $agent->call($messages);
```

### Custom Tool Implementation

```php
use Symfony\AI\Agent\Toolbox\Attribute\AsTool;

class DatabaseLookup
{
    #[AsTool(
        name: 'database_search',
        description: 'Search customer database by ID or name'
    )]
    public function search(string $query): array
    {
        // Your database logic here
        return [
            'found' => true,
            'customer' => [
                'id' => 123,
                'name' => $query,
                'status' => 'active'
            ]
        ];
    }
}

// Register custom tool
$toolbox = new Toolbox([new DatabaseLookup()]);
```

### Structured Output

```php
use Symfony\AI\Agent\StructuredOutput\AgentProcessor;

// Define output structure class
class MathSolution
{
    public string $problem;
    public array $steps;
    public string $finalAnswer;
    public string $explanation;
}

// Use structured output processor
$processor = new AgentProcessor();
$agent = new Agent(
    platform: $platform,
    model: $model,
    inputProcessors: [$processor],
    outputProcessors: [$processor]
);

// Request structured response
$messages = new MessageBag(
    Message::forSystem('You are a math tutor. Provide structured solutions.'),
    Message::ofUser('Solve: 2x + 5 = 15')
);

$result = $agent->call($messages, [
    'output_structure' => MathSolution::class
]);

// Result will be structured according to MathSolution class
$solution = json_decode($result->getContent());
```

## Advanced Features

### Multimodal Input (Images, Audio, Documents)

```php
use Symfony\AI\Platform\Message\Content\Image;
use Symfony\AI\Platform\Message\Content\Audio;
use Symfony\AI\Platform\Message\Content\Document;

// Image input
$messages = new MessageBag(
    Message::ofUser([
        'Describe this image:',
        Image::fromPath('/path/to/image.jpg')
    ])
);

// Audio input
$messages = new MessageBag(
    Message::ofUser([
        'Transcribe this audio:',
        Audio::fromPath('/path/to/audio.mp3')
    ])
);

// PDF document input
$messages = new MessageBag(
    Message::ofUser([
        'Summarize this document:',
        Document::fromPath('/path/to/document.pdf')
    ])
);

$result = $platform->invoke($model, $messages);
```

### Embeddings

```php
use Symfony\AI\Platform\Bridge\Gemini\Embeddings;
use Symfony\AI\Platform\Bridge\Gemini\Embeddings\TaskType;

// Create embeddings model
$embeddingModel = new Embeddings(
    model: Embeddings::TEXT_EMBEDDING_004,
    taskType: TaskType::RETRIEVAL_DOCUMENT
);

// Generate embeddings
$texts = [
    'Symfony is a PHP framework',
    'Laravel is also a PHP framework',
    'Python is a programming language'
];

foreach ($texts as $text) {
    $result = $platform->invoke($embeddingModel, $text);
    $embedding = $result->getResult()->getEmbedding();
    // Store embedding vector for similarity search
}
```

### Memory and Context Management

```php
use Symfony\AI\Agent\Memory\Memory;
use Symfony\AI\Agent\Memory\StaticMemoryProvider;
use Symfony\AI\Agent\Memory\MemoryInputProcessor;

// Create memory provider
$memories = [
    new Memory('Company founded in 2010'),
    new Memory('Main product: AI-powered CRM'),
    new Memory('CEO: Jane Smith'),
];

$memoryProvider = new StaticMemoryProvider($memories);

// Add memory processor to agent
$memoryProcessor = new MemoryInputProcessor($memoryProvider);

$agent = new Agent(
    platform: $platform,
    model: $model,
    inputProcessors: [$memoryProcessor],
    outputProcessors: []
);

// Agent now has access to memory context
$messages = new MessageBag(
    Message::ofUser('Who is our CEO?')
);
$result = $agent->call($messages);
// Will respond with "Jane Smith" based on memory
```

### Chat Session Management

```php
use Symfony\AI\Agent\Chat;
use Symfony\AI\Agent\Chat\MessageStore\InMemoryStore;

// Create chat with message history
$messageStore = new InMemoryStore();
$chat = new Chat($agent, $messageStore);

// First message
$response1 = $chat->send('My name is John');
echo $response1->getContent();

// Second message (remembers context)
$response2 = $chat->send('What is my name?');
echo $response2->getContent(); // Will remember "John"

// Get conversation history
$history = $chat->getHistory();
```

## Examples

### 1. Customer Support Agent

```php
class CustomerSupportAgent
{
    private Agent $agent;
    private Toolbox $toolbox;
    
    public function __construct(string $apiKey)
    {
        $platform = PlatformFactory::create($apiKey);
        $model = new Gemini(Gemini::GEMINI_2_FLASH);
        
        // Setup tools
        $this->toolbox = new Toolbox([
            new OrderLookup(),
            new RefundProcessor(),
            new TicketCreator(),
        ]);
        
        $processor = new AgentProcessor($this->toolbox);
        
        $this->agent = new Agent(
            platform: $platform,
            model: $model,
            inputProcessors: [$processor],
            outputProcessors: [$processor]
        );
    }
    
    public function handleQuery(string $customerQuery): string
    {
        $messages = new MessageBag(
            Message::forSystem('You are a helpful customer support agent.'),
            Message::ofUser($customerQuery)
        );
        
        $result = $this->agent->call($messages);
        return $result->getContent();
    }
}
```

### 2. RAG (Retrieval-Augmented Generation) System

```php
use Symfony\AI\Platform\Bridge\Gemini\Embeddings;

class RAGSystem
{
    private PlatformInterface $platform;
    private Model $chatModel;
    private Model $embeddingModel;
    private VectorStore $vectorStore;
    
    public function __construct(string $apiKey)
    {
        $this->platform = PlatformFactory::create($apiKey);
        $this->chatModel = new Gemini(Gemini::GEMINI_1_5_PRO);
        $this->embeddingModel = new Embeddings(Embeddings::TEXT_EMBEDDING_004);
    }
    
    public function indexDocument(string $content): void
    {
        // Generate embedding
        $result = $this->platform->invoke($this->embeddingModel, $content);
        $embedding = $result->getResult()->getEmbedding();
        
        // Store in vector database
        $this->vectorStore->store($content, $embedding);
    }
    
    public function query(string $question): string
    {
        // Embed question
        $result = $this->platform->invoke($this->embeddingModel, $question);
        $queryEmbedding = $result->getResult()->getEmbedding();
        
        // Retrieve relevant documents
        $relevantDocs = $this->vectorStore->search($queryEmbedding, limit: 5);
        
        // Create augmented prompt
        $context = implode("\n\n", $relevantDocs);
        $messages = new MessageBag(
            Message::forSystem("Use the following context to answer: \n$context"),
            Message::ofUser($question)
        );
        
        // Generate answer
        $response = $this->platform->invoke($this->chatModel, $messages);
        return $response->getResult()->getContent();
    }
}
```

### 3. Multi-Agent System

```php
class MultiAgentOrchestrator
{
    private array $agents = [];
    
    public function __construct(string $apiKey)
    {
        $platform = PlatformFactory::create($apiKey);
        
        // Research Agent
        $this->agents['researcher'] = new Agent(
            platform: $platform,
            model: new Gemini(Gemini::GEMINI_1_5_PRO),
            inputProcessors: [new AgentProcessor(new Toolbox([new Wikipedia()]))],
            name: 'researcher'
        );
        
        // Writer Agent
        $this->agents['writer'] = new Agent(
            platform: $platform,
            model: new Gemini(Gemini::GEMINI_2_FLASH),
            name: 'writer'
        );
        
        // Reviewer Agent
        $this->agents['reviewer'] = new Agent(
            platform: $platform,
            model: new Gemini(Gemini::GEMINI_1_5_PRO),
            name: 'reviewer'
        );
    }
    
    public function generateArticle(string $topic): array
    {
        // Step 1: Research
        $researchResult = $this->agents['researcher']->call(
            new MessageBag(Message::ofUser("Research topic: $topic"))
        );
        
        // Step 2: Write
        $writeResult = $this->agents['writer']->call(
            new MessageBag(
                Message::forSystem("Use this research: " . $researchResult->getContent()),
                Message::ofUser("Write an article about: $topic")
            )
        );
        
        // Step 3: Review
        $reviewResult = $this->agents['reviewer']->call(
            new MessageBag(
                Message::ofUser("Review and improve this article: " . $writeResult->getContent())
            )
        );
        
        return [
            'research' => $researchResult->getContent(),
            'draft' => $writeResult->getContent(),
            'final' => $reviewResult->getContent()
        ];
    }
}
```

## Best Practices

### 1. API Key Security
```php
// Never hardcode API keys
$apiKey = $_ENV['GEMINI_API_KEY'] ?? throw new \RuntimeException('API key not configured');

// Use sensitive parameter attribute
public function __construct(
    #[\SensitiveParameter] string $apiKey
) {
    // ...
}
```

### 2. Error Handling
```php
use Symfony\AI\Agent\Exception\MissingModelSupportException;
use Symfony\AI\Agent\Exception\InvalidArgumentException;
use Symfony\AI\Agent\Exception\RuntimeException;

try {
    $result = $agent->call($messages);
} catch (MissingModelSupportException $e) {
    // Model doesn't support required capability
    $this->logger->error('Model limitation: ' . $e->getMessage());
} catch (InvalidArgumentException $e) {
    // Invalid request parameters (4xx errors)
    $this->logger->warning('Invalid request: ' . $e->getMessage());
} catch (RuntimeException $e) {
    // Server errors or network failures (5xx errors)
    $this->logger->error('Platform error: ' . $e->getMessage());
}
```

### 3. Rate Limiting & Retry Logic
```php
use Symfony\Component\HttpClient\RetryableHttpClient;
use Symfony\Component\HttpClient\HttpClient;

$httpClient = new RetryableHttpClient(
    HttpClient::create(),
    maxRetries: 3,
    delayMs: 1000
);

$platform = PlatformFactory::create($apiKey, $httpClient);
```

### 4. Token Usage Monitoring
```php
// Monitor token usage for cost management
$result = $platform->invoke($model, $messages);
$metadata = $result->getMetadata();

if (isset($metadata['token_usage'])) {
    $this->logger->info('Token usage', [
        'prompt_tokens' => $metadata['token_usage']['prompt_tokens'],
        'completion_tokens' => $metadata['token_usage']['completion_tokens'],
        'total_tokens' => $metadata['token_usage']['total_tokens'],
    ]);
}
```

### 5. Model Selection Guidelines

| Use Case | Recommended Model | Reasoning |
|----------|------------------|-----------|
| Quick responses, high volume | `GEMINI_2_FLASH` | Fast, cost-effective |
| Balanced performance | `GEMINI_1_5_FLASH` | Good speed/quality ratio |
| Complex reasoning, critical tasks | `GEMINI_1_5_PRO` | Highest capability |
| Embeddings | `TEXT_EMBEDDING_004` | Optimized for vector search |

### 6. Context Window Management
```php
class ContextManager
{
    private const MAX_TOKENS = 32000; // Adjust based on model
    
    public function truncateMessages(MessageBag $messages): MessageBag
    {
        // Implement sliding window or summarization
        // to stay within token limits
        $truncated = new MessageBag();
        $tokenCount = 0;
        
        foreach (array_reverse($messages->toArray()) as $message) {
            $messageTokens = $this->estimateTokens($message);
            if ($tokenCount + $messageTokens > self::MAX_TOKENS) {
                break;
            }
            $truncated->prepend($message);
            $tokenCount += $messageTokens;
        }
        
        return $truncated;
    }
}
```

### 7. Caching Strategies
```php
use Symfony\Contracts\Cache\CacheInterface;

class CachedAgent
{
    public function __construct(
        private Agent $agent,
        private CacheInterface $cache
    ) {}
    
    public function call(MessageBag $messages, array $options = []): ResultInterface
    {
        $cacheKey = md5(serialize([$messages, $options]));
        
        return $this->cache->get($cacheKey, function() use ($messages, $options) {
            return $this->agent->call($messages, $options);
        });
    }
}
```

## Troubleshooting

### Common Issues

1. **API Key Issues**
   - Verify key is active in Google AI Studio
   - Check for typos or extra spaces
   - Ensure proper environment variable loading

2. **Model Capability Errors**
   - Not all models support all features
   - Check model documentation for capabilities
   - Use appropriate model for your use case

3. **Rate Limiting**
   - Implement exponential backoff
   - Use request batching where possible
   - Monitor quota usage in Google Cloud Console

4. **Timeout Issues**
   - Increase HTTP client timeout for large requests
   - Use streaming for long responses
   - Consider breaking large tasks into smaller chunks

## Resources

- [Symfony AI Documentation](https://github.com/symfony/ai)
- [Google AI Studio](https://makersuite.google.com/)
- [Gemini API Documentation](https://ai.google.dev/docs)
- [Symfony HTTP Client](https://symfony.com/doc/current/http_client.html)