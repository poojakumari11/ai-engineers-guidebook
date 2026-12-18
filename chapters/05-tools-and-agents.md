# Chapter 5: Tools and agents

RAG lets the model read. Tools let it act. A tool is simply one of your existing APIs, described to the model so that it can ask your code to call it.

## How tool calling works

The model never runs your code. It returns a structured request such as "call `getOrderStatus` with `orderId = 123`". Your Java service decides whether to run it, runs it, and sends the result back.

```mermaid
sequenceDiagram
    participant U as User
    participant S as Java service
    participant M as LLM
    participant API as Order API
    U->>S: Where is my order 123?
    S->>M: Question + tool definitions
    M-->>S: Request: getOrderStatus(orderId=123)
    S->>S: Validate arguments and permissions
    S->>API: GET /orders/123
    API-->>S: Status: shipped
    S->>M: Tool result: shipped
    M-->>S: Your order has shipped.
    S-->>U: Your order has shipped.
```

Because your code stays in control, this is where your backend experience matters most.

## Describing a tool

A tool has a name, a description and an input schema. The description is part of the prompt, so write it carefully.

```json
{
  "name": "getOrderStatus",
  "description": "Look up the current status of one order for the signed-in customer.",
  "input_schema": {
    "type": "object",
    "properties": {
      "orderId": { "type": "string", "description": "The order identifier" }
    },
    "required": ["orderId"]
  }
}
```

In Java, keep a registry that maps tool names to handlers:

```java
public interface Tool {
    String name();
    ToolResult execute(JsonNode args, UserContext user);
}

public ToolResult dispatch(String name, JsonNode args, UserContext user) {
    Tool tool = registry.get(name);
    if (tool == null) return ToolResult.error("Unknown tool");
    validator.validate(tool.name(), args);          // schema check
    authz.requireAllowed(user, tool.name());        // permission check
    return tool.execute(args, user);
}
```

## Agents

An agent is a loop: the model decides what to do, calls tools, reads results, and repeats until the task is complete.

```mermaid
flowchart TD
    A[Goal from user] --> B[Model decides next step]
    B --> C{Needs a tool?}
    C -- Yes --> D[Run tool in Java]
    D --> E[Add result to context]
    E --> B
    C -- No --> F[Final answer]
```

More freedom means more risk, so add limits.

## Safety rules for tools

1. **Least privilege.** Give the model read-only tools first. Add write tools carefully.
2. **Authorise as the user.** The tool runs with the end user's permissions, never a powerful service account.
3. **Validate every argument.** Treat model output like untrusted user input.
4. **Confirm risky actions.** Refunds, deletions and emails need explicit human approval.
5. **Make writes idempotent.** The model may repeat a call. Use idempotency keys.
6. **Cap the loop.** Set a maximum number of steps, a time limit and a token budget.
7. **Log every call.** Record tool name, arguments, result and user for audit and debugging.

## Key takeaways

- The model requests tool calls. Your service executes them.
- Treat tool arguments as untrusted input and enforce authorisation yourself.
- Agents are loops. Bound them with step, time and cost limits.

## Check yourself

- Why must the tool run with the user's permissions?
- What could go wrong if a refund tool is not idempotent?
- How would you stop an agent that loops forever?
