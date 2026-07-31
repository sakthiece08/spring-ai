## Spring AI

In order to use OpenAI we need either subscription or credits. We can use below OpenAI compatible LLMs for free of cost:

* Gemini (Free with limitations)
* Groq (Free with limitations)
* OpenRouter (Free to use with free model)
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
