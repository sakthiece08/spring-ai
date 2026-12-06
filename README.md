## Spring AI

In order to use OpenAI we need either subscription or credits. We can use below OpenAI compatible LLMs for free of cost:

* Gemini (Free with limitations)
* Groq (Free with limitations)
* DeepSeek (Need subscription)
* OpenRouter (Free to use with free model, supports both OpenAI and Anthropic models)
* Docker Model Runner (DMR) (Free - Running models locally)

**Technologies used in this project:**
* Java 25
* Spring Boot 4.1.0

### OpenAi compatible chat

**Dependencies used in this project are:**
* Spring Web
* Validation IO
* OpenAI library

```
@RestController
public class ChatController {

    private final ChatClient chatClient;

    public ChatController(ChatClient.Builder builder) {
        this.chatClient = builder
                .defaultAdvisors(new SimpleLoggerAdvisor())
                .build();
    }
    @PostMapping("/api/chat")
    Output chat(@RequestBody Input input) {
        String content = chatClient.prompt(input.prompt()).call().content();
        return new Output(content);
    }
```

```shell
#spring.ai.openai.base-url=https://api.openai.com
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.model=gpt-4.1
# Between 0 to 1.
# higher number -> more creative and random
# lower number -> more deterministic
# gpt-5 supports temperature=1 only
spring.ai.openai.chat.temperature=1

logging.level.org.springframework.ai.chat.client.advisor=DEBUG
```

### Gemini Config
- Go to [Google AI Studio](https://aistudio.google.com/app/apikey) and create an API Key.
- Set the environment variable: `GEMINI_API_KEY=YOUR_TOKEN_VALUE_HERE`.

### Groq Config
- Go to [Groq Console](https://console.groq.com/keys) and create an API Key.
- Set the environment variable: `GROQ_API_KEY=YOUR_TOKEN_VALUE_HERE`.

### DeepSeek Config
- Go to [DeepSeek Platform](https://platform.deepseek.com/api_keys) and create an API Key.
- Set the environment variable: `DEEPSEEK_API_KEY=YOUR_TOKEN_VALUE_HERE`.

### OpenRouter Config
- Go to [OpenRouter Settings](https://openrouter.ai/settings/keys) and create an API Key.
- Set the environment variable: `OPENROUTER_API_KEY=YOUR_TOKEN_VALUE_HERE`.
- To view the free models, visit [OpenRouter Models](https://openrouter.ai/models) and search for "free".

### Docker Model Runner
- Install Docker Desktop and set up Docker Model Runner by following the [Docker Model Runner Documentation](https://docs.docker.com/ai/model-runner/).
- No API key is required for Docker Model Runner as it runs models locally.

### Starters
```

<dependency>
    <groupId>org.springframework.ai</groupId>
     <artifactId>spring-ai-starter-model-openai</artifactId>
  </dependency>
  
 <dependency>
	 <groupId>org.springframework.ai</groupId>
	 <artifactId>spring-ai-starter-model-ollama</artifactId>
</dependency>
		
<dependency>
	<groupId>org.springframework.ai</groupId>
	<artifactId>spring-ai-starter-model-anthropic</artifactId>
</dependency>
```

**Prompt:**
* System Message
* User Message
```
Prompt prompt = new Prompt(List.of(systemMessage, userMessage));
```