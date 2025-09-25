# Quick Start Guide: Symfony AI with Gemini

## 5-Minute Setup

### 1. Install Dependencies
```bash
composer require symfony/ai-platform symfony/ai-agent
```

### 2. Set API Key
```bash
# .env
GEMINI_API_KEY=your_gemini_api_key
```

### 3. Basic Chat Example
```php
<?php
require 'vendor/autoload.php';

use Symfony\AI\Platform\Bridge\Gemini\PlatformFactory;
use Symfony\AI\Platform\Bridge\Gemini\Gemini;
use Symfony\AI\Platform\Message\Message;
use Symfony\AI\Platform\Message\MessageBag;

// Setup
$platform = PlatformFactory::create($_ENV['GEMINI_API_KEY']);
$model = new Gemini(Gemini::GEMINI_2_FLASH);

// Chat
$messages = new MessageBag(
    Message::ofUser('Hello! What can you help me with?')
);

$result = $platform->invoke($model, $messages);
echo $result->getResult()->getContent();
```

### 4. Agent with Tools Example
```php
<?php
use Symfony\AI\Agent\Agent;
use Symfony\AI\Agent\Toolbox\AgentProcessor;
use Symfony\AI\Agent\Toolbox\Tool\Clock;
use Symfony\AI\Agent\Toolbox\Toolbox;

// Create agent with tools
$toolbox = new Toolbox([new Clock()]);
$processor = new AgentProcessor($toolbox);

$agent = new Agent(
    platform: $platform,
    model: $model,
    inputProcessors: [$processor],
    outputProcessors: [$processor]
);

// Use agent
$messages = new MessageBag(
    Message::ofUser('What time is it?')
);

$result = $agent->call($messages);
echo $result->getContent();
```

## Common Use Cases

### 1. Chatbot
```php
use Symfony\AI\Agent\Chat;
use Symfony\AI\Agent\Chat\MessageStore\InMemoryStore;

$chat = new Chat($agent, new InMemoryStore());

// Conversation with memory
$response1 = $chat->send('My name is Alice');
$response2 = $chat->send('What is my name?'); // Remembers "Alice"
```

### 2. Image Analysis
```php
use Symfony\AI\Platform\Message\Content\Image;

$messages = new MessageBag(
    Message::ofUser([
        'What do you see in this image?',
        Image::fromPath('/path/to/image.jpg')
    ])
);

$result = $platform->invoke($model, $messages);
```

### 3. Structured Data Extraction
```php
class ProductInfo {
    public string $name;
    public float $price;
    public string $category;
}

$result = $agent->call($messages, [
    'output_structure' => ProductInfo::class
]);

$product = json_decode($result->getContent());
echo "Product: {$product->name} - ${$product->price}";
```

## Environment Variables

```bash
# Required
GEMINI_API_KEY=your_api_key

# Optional
GEMINI_MODEL=gemini-2-flash        # Default model
GEMINI_TIMEOUT=30                  # Request timeout in seconds
GEMINI_MAX_RETRIES=3              # Retry attempts
```

## Testing Your Setup

```php
<?php
// test.php
require 'vendor/autoload.php';

use Symfony\AI\Platform\Bridge\Gemini\PlatformFactory;
use Symfony\AI\Platform\Bridge\Gemini\Gemini;
use Symfony\AI\Platform\Message\Message;
use Symfony\AI\Platform\Message\MessageBag;

try {
    $platform = PlatformFactory::create($_ENV['GEMINI_API_KEY']);
    $model = new Gemini(Gemini::GEMINI_2_FLASH);
    
    $messages = new MessageBag(
        Message::ofUser('Say "Hello, Gemini is working!"')
    );
    
    $result = $platform->invoke($model, $messages);
    echo "✅ " . $result->getResult()->getContent() . PHP_EOL;
    
} catch (\Exception $e) {
    echo "❌ Error: " . $e->getMessage() . PHP_EOL;
}
```

Run test:
```bash
php test.php
```

## Next Steps

1. **Explore Examples**: Check `/examples/gemini/` directory
2. **Add Tools**: Implement custom tools for your use case
3. **Setup Logging**: Add PSR-3 logger for debugging
4. **Implement Caching**: Add response caching for repeated queries
5. **Read Full Guide**: See [GEMINI_INTEGRATION_GUIDE.md](GEMINI_INTEGRATION_GUIDE.md)

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "API key not valid" | Check key in Google AI Studio |
| "Model not found" | Use supported model constant |
| "Connection timeout" | Increase timeout in HTTP client |
| "Rate limit exceeded" | Implement retry with backoff |

## Useful Links

- [Get Gemini API Key](https://makersuite.google.com/app/apikey)
- [Symfony AI GitHub](https://github.com/symfony/ai)
- [Gemini Model Docs](https://ai.google.dev/models/gemini)